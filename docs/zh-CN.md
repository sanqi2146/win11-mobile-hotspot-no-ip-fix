# Windows 11 移动热点「能开、能连、卡在正在获取 IP」排障指南

> 适用场景：Windows 11 24H2 / 25H2 / 26H2，尤其是 **WiFiCx（NetAdapterCx）新架构无线网卡**（MediaTek MT7921/7922/7925/7927、RZ608/RZ616 等常见；Intel/Realtek 新驱动同理）
>
> 典型症状：移动热点可以打开，手机/平板能搜到、能输密码、能关联，但一直卡在“正在获取 IP 地址”，十几秒后断开（或提示“连接超时”）；手机手动设静态 IP（192.168.137.x）能 ping 通电脑，甚至能打开本机页面，但上不了网。
>
> 本文来自一台 **Dell G16 7630 + HP OEM MediaTek MT7925（驱动 mtkwecx 26.40.3.71）+ Windows 11 家庭中文版 26H2（26300.10253）** 的完整排障实例。在该机上实测有效，同类环境可先按本文自检；不同机型/版本请注意文末说明。

---

## 0. 先看 TL;DR（3 分钟速查）

管理员 PowerShell 依次执行：

```powershell
# 1) 热点开着时：有没有进程在 192.168.137.1 上监听 UDP 67（DHCP）？
netstat -ano -p udp | findstr ":67"

# 2) 热点服务/共享服务在不在跑？
Get-Service icssvc,SharedAccess | Format-Table Name,Status,StartType

# 3) 关键虚拟化网络栈组件是否缺失/功能包是否被关？
Get-Service hns,vmcompute,HvHost -ErrorAction SilentlyContinue | Format-Table Name,Status,StartType
foreach($f in 'HostNetSvc.dll','vmcompute.exe','vmsif.dll','VmSynthNic.dll'){ "$f : " + (Test-Path "C:\Windows\System32\$f") }
Get-WindowsOptionalFeature -Online | Where-Object { $_.FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform' } | Format-Table FeatureName,State
```

**如果是这个组合**：

- `:67` **没有任何监听**；`SharedAccess` 在跑但几乎没有 socket（甚至 0 个）；`icssvc` 在跑；
- `hns` 服务不存在 / `HostNetSvc.dll` 等文件缺失 / `HypervisorPresent=False`；
- `VirtualMachinePlatform`、`HypervisorPlatform` 状态为 **Disabled**；

那么**十有八九是本文说的问题**：新 WiFiCx 架构下移动热点的共享/NAT 依赖 **HNS/HCS（Host Network Service / Host Compute Service）** 虚拟网络栈，而这套组件随可选功能 `VirtualMachinePlatform` 部署。**启用它 + 重启**即可：

```powershell
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
# 可选（给第三方虚拟化用 WHP，见 §4；不装它热点也能好，但与 VMware/VirtualBox 共存时可能需要）
dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart
```

**重启**。开机后再看：`hns` 应为 Running，且开热点后 `UDP 192.168.137.1:67` 出现（属 `SharedAccess` 进程），手机自动拿到 `192.168.137.x`、正常上网。**不需要重装系统、不需要换驱动、不需要第三方工具。**

> 若上面第 1 条与第 3 条不匹配（例如 `VirtualMachinePlatform` 已 Enabled、`hns` 在跑但 `:67` 仍无），转到 §5 其他分支。

---

## 1. 先理解机制：移动热点的执行链长什么样

别急着修。先画出链路，再定位，能省掉几个小时。

```
设置/快捷开关 → WinRT NetworkOperatorTetheringManager
   └─ icssvc（Windows Mobile Hotspot Service，tetheringservice.dll）
        ├─ 让 WlanSvc / WcmSvc 在无线网卡上启动 SoftAP（GO）
        │    · 旧架构 NDIS/WDI 驱动（如 mtkwl6ex 3.x）：
        │      INF 带 netvwifibus（UpperFilters=vwifibus）→ 系统生成
        │      「Microsoft Wi-Fi Direct Virtual Adapter / 本地连接* N」
        │      它是普通 INetConnection，出现在 ncpa.cpl 与 HNetCfg 枚举里
        │
        │    · 新架构 WiFiCx / NetAdapterCx 驱动（如 mtkwecx 5.x/25.x/26.x）：
        │      不再生成 Microsoft WFD 虚拟适配器；GO 是厂商驱动自建的隐藏 netdev
        │      （常见叫 WLAN 3 / WLAN 2-5 多个接口），同时被配上 192.168.137.1/24
        └─ 启用共享 / NAT / DHCP：
             · 老式 ICS（SharedAccess + ipnathlp.dll / HNetCfg）只认
               ncpa.cpl / HNetCfg.HNetShare 能枚举到的 INetConnection；
               隐藏 netdev 既不在 ncpa 也不在 HNetCfg 枚举里 → 手动共享下拉框也看不到它
             · 新 WiFiCx 路径依赖 HNS/HCS 虚拟网络栈：
               hns / HostNetSvc.dll / vmcompute / vmsif / VmSynthNic 等
               （这些组件随可选功能 VirtualMachinePlatform 部署）
             · 成功后 SharedAccess(ipnathlp) 才在私有接口上启动：
               UDP 67/68（DHCP 分配器）、53（DNS 代理）、以及 NAT 转发
```

由此得到几个反直觉但很重要的结论：

1. **开热点后 `WLAN 3` 拿到 `192.168.137.1/24`，不等于共享已启用。** 那只说明 GO 接口起来了、地址配上了；判断共享是否真的启用，只看 **`UDP 192.168.137.1:67` 有没有进程监听**。
2. **手机设静态 IP 能 ping 通电脑**，只证明二层/加密正常，不证明 ICS 正常——还要看 67。
3. `tetheringservice.dll` 等文件里搜不到 `HNS` 字符串 **不能**证明“热点与 HNS 无关”——运行时依赖可以是服务/COM/动态加载。判定要靠**启用/禁用对照实验**。
4. 老式 `netsh wlan set hostednetwork` 在 Win11 已废弃/移除，别在这上浪费时间。

---

## 2. 症状分型：先分清是哪一层

| 现象 | 大概率在哪层 | 看什么 |
|---|---|---|
| 热点开关灰/报"无法设置移动热点" | 驱动/WFD 能力/服务 | `netsh wlan show drivers`、`icssvc`、设备管理器 |
| 热点能开、手机能搜到、**关联认证成功但卡"正在获取 IP"** | **DHCP/ICS 未被真正启用** | `netstat -ano -p udp \| findstr ":67"`、`SharedAccess` socket 数、`hns/HNS`、功能包状态 |
| 手机拿到 `169.254.x.x` | DHCP 无应答 | 同上 |
| 手机能拿到 IP 但上不了网 | NAT/上游/公共连接选错 | 共享源选择、`Forwarding`、ICS 引擎、上游是否真联网 |
| 手机静态 IP 下能 ping 通电脑但不能上网 | 无 NAT / 无 DNS（ICS 未启用） | 同上，看 67 与 NAT |
| 2.4G/5G 都失败 | 基本与频段/信道无关 | 别先折腾国家码/信道 |

**最省事的判定一句话**：热点开着时 `netstat -ano -p udp | findstr ":67"` 没有输出 → ICS 的 DHCP 分配器没启动 → 直接进入 §3 的自检。

---

## 3. 自检清单（管理员 PowerShell，全部只读）

逐条运行并对照：

```powershell
"===== 1. 基础 ====="
Get-ComputerInfo | Select-Object WindowsProductName,WindowsVersion,OsBuildNumber   # 或 winver
Get-Service icssvc,SharedAccess,WcmSvc,NlaSvc,Dhcp,nsi,Netprofm,RasMan,Netman,BFE,mpssvc |
  Format-Table Name,Status,StartType -AutoSize

"===== 2. 热点接口形态（先打开热点再跑）====="
Get-NetAdapter -IncludeHidden | Format-Table Name,InterfaceDescription,Status,ifIndex -AutoSize
Get-PnpDevice -Class Net | Where-Object { $_.FriendlyName -match 'Direct|Virtual|MediaTek|Intel|Realtek' } |
  Format-Table Status,FriendlyName,InstanceId -AutoSize
pnputil /enum-drivers | Select-String -Pattern 'mtk|netw|rtw|wx|wireless' -Context 1,1
netsh wlan show drivers | Select-String -Pattern '类型|Type|版本|Version|802.11|11be|无线|Wireless'

"===== 3. ICS / DHCP 是否真的起来 =====
netstat -ano -p udp | Select-String -Pattern ':67\b|:68\b'
$sa=(Get-CimInstance Win32_Service -Filter "Name='SharedAccess'").ProcessId
"SharedAccess PID=$sa sockets=" + ((netstat -ano | Select-String -Pattern "\s$sa\s*$" | Measure-Object).Count)
Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias 'WLAN 3' -ErrorAction SilentlyContinue |
  Select-Object InterfaceAlias,IPAddress,PrefixLength

"===== 4. HNS/HCS 组件与功能包（本文重点）====="
Get-Service hns,vmcompute,HvHost -ErrorAction SilentlyContinue | Format-Table Name,Status,StartType -AutoSize
foreach($f in 'HostNetSvc.dll','vmcompute.exe','vmsif.dll','VmSynthNic.dll'){ "$f : " + (Test-Path "C:\Windows\System32\$f") }
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
Get-WindowsOptionalFeature -Online | Where-Object { $_.FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform|Hyper-V' } |
  Format-Table FeatureName,State -AutoSize

"===== 5. 失败事件 =====
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-SharedAccess_NAT'} -MaxEvents 10 -ErrorAction SilentlyContinue |
  Select-Object TimeCreated,Id,LevelDisplayName,Message
```

### 判读表（对照本次故障机）

| 项 | 故障时（启用功能前） | 修复后 |
|---|---|---|
| 热点 GO 接口 | `WLAN 3`（MTK 描述，非“本地连接* N”） | 同左 |
| PnP 里的 Microsoft Wi-Fi Direct Virtual Adapter | **没有** | 仍然没有（新架构正常） |
| `ncpa.cpl` / HNetCfg 枚举 | **不含 WLAN 3**（只有 蓝牙/VMnet/以太网/WLAN） | 同左（不影响） |
| `SharedAccess` 进程 socket | **0 个** | 11 个 |
| UDP 192.168.137.1:67 | **无** | **有**（SharedAccess 监听） |
| `hns` 服务 / `HostNetSvc.dll` | **不存在 / False** | Running / True |
| `HypervisorPresent` | False | False（见 §6 两者兼得）或 True |
| VirtualMachinePlatform / HypervisorPlatform | **Disabled** | Enabled |
| System 日志 `SharedAccess_NAT` 事件 | 0 条（因分配器从未启动） | 无错误事件 |

> 提示：`DISM /Online /Cleanup-Image /ScanHealth` 若报“可以修复组件存储”，且 CBS 日志里缺失载荷全是 `HostNetSvc.dll / vmcompute / vmsif / VmSynthNic / NetNat…` 这类，恰是本问题的旁证；但 **`RestoreHealth` 走 Windows Update 可能报 `0x800f0915`（找不到修复内容）**——这不代表你镜像坏了，也不一定需要重装，先把功能包启用看 §4。

---

## 4. 修复主线：启用 `VirtualMachinePlatform`（+ 可选 `HypervisorPlatform`）

### 4.1 先分清两个功能包（很多人搞混）

| 可选功能 | 是什么 | 包含 | 对移动热点 | 代价/备注 |
|---|---|---|---|---|
| **`VirtualMachinePlatform`**（虚拟机平台） | Hyper-V 架构子集，面向 WSL2/容器/轻量虚机 | Hypervisor + **HCS（`vmcompute`）** + **HNS（`HostNetSvc.dll` / `hns`）** + `vmsif`/`VmSynthNic` 等 | **必需**（新 WiFiCx 热点路径） | 家庭版也有；默认 Disabled；开启后开机跑 Windows hypervisor |
| **`HypervisorPlatform`**（Windows 虚拟机监控程序平台，WHP） | 给第三方 hypervisor 的应用层 API（`WinHvPlatform.dll`） | VirtualBox 6+/QEMU/Android Emulator/WHPX 等用来在 Windows hypervisor 上跑 | **不是热点必需**，是“搭子” | Windows 11 Home 也有；与 WSL2/第三方虚机共存相关 |

依据（可自行复核）：
- CBS 日志里启用 `VirtualMachinePlatform` 时安装的包包含 `Containers-Client-SDN-Package`、`HyperV-Compute-Host-VirtualMachines-Package` 等，随后出现组件 `Microsoft-Windows-Host-Network-Service / Microsoft-Windows-Host-Network-Management`；
- 启用 `HypervisorPlatform` 只涉及 `HyperV-HypervisorPlatform-Package` 等 WHP 自身包，无 Host-Network 组件。

### 4.2 启用

管理员 PowerShell：

```powershell
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
# 如果平时用 VirtualBox 6+/QEMU/Android 模拟器，或者 VMware 需要与 Hyper-V 共存（见 §6），也把它开了：
dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart
```

看到两条“操作成功完成”即可（本机约 2 秒/条，**离线本地源**，不需要联网）。然后**重启**（重启时可能比平时久一点，正在部署组件）。

> 只在命令行看到“成功”但没重启 = 还没生效。`HostNetSvc.dll` 等文件会在重启后出现，`hns` 服务才会出现。

### 4.3 重启后验证

```powershell
Get-Service hns,vmcompute,HvHost -ErrorAction SilentlyContinue | Format-Table Name,Status,StartType
foreach($f in 'HostNetSvc.dll','vmcompute.exe','vmsif.dll','VmSynthNic.dll'){ "$f : " + (Test-Path "C:\Windows\System32\$f") }
# 打开移动热点，等 5 秒
netstat -ano -p udp | findstr ":67"
```

应看到：`hns` Running（`vmcompute` 为 Stopped/Manual 正常，按需）；`:67` 由 `SharedAccess` 持有；手机自动获取 `192.168.137.x`，可上网。

### 4.4 注意

- **永远不要把 `VirtualMachinePlatform` 再禁用**——热点会立刻回到“卡获取 IP”。
- `ScanHealth` 如之前报“可修复”，启用重启后建议跑一次 `DISM /Online /Cleanup-Image /ScanHealth` 复核（多为“未检测到组件存储损坏”）。
- 这套机制**不需要**改驱动、不需要动 `ScopeAddress`、不需要重装系统。
- 若热点已恢复正常但 `Get-CimClass MSFT_NetNat` 仍不存在：那是 **WinNAT 的 WMI 类**，只影响 `New-NetNat`/Hyper-V NAT 等场景，与 ICS 热点无关，可忽略。

---

## 5. 如果不是这个原因：其他分支怎么查

### 5.1 一分钟判定：ICS 引擎本身是否正常（VMnet1 对照法）

在 `ncpa.cpl` 里右键 **WLAN**（上网那张）→ 属性 → 共享 → 勾“允许其他网络用户通过此计算机的 Internet 连接来连接” → 下拉选 **VMware Network Adapter VMnet1** → 确定。随后：

```powershell
netstat -ano -p udp | findstr ":67"
Get-NetIPAddress -InterfaceAlias 'VMware Network Adapter VMnet1' -AddressFamily IPv4 | Select IPAddress,PrefixLength
```

- **VMnet1 立刻有了 `192.168.137.1` 且出现 `:67` 监听** → SharedAccess/ipnathlp 引擎、DHCP、NAT 都正常；问题在热点接口侧（新架构的 HNS 路径 / 驱动形态），先看 §4。
- **VMnet1 也没有 67** → ICS 引擎自身问题，去看：
  - `SharedAccess` 服务启动类型/状态、`DependOnService` 应至少含 `BFE`（常见还有 Netman/WinMgmt，社区资料不一，别盲改）；
  - `HKLM\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters` 的 `ScopeAddress`/`ScopeAddressBackup`/`StandaloneDhcpAddress` 是否被写坏（默认 192.168.137.1 / 192.168.137.1 / 192.168.173.1）；
  - 3113：有没有别处已占用 `192.168.137.0/24`（重复网段时 ICS 会自停或开不了）；
  - `NlaSvc`（网络位置感知）、`WcmSvc`、`Netman`、`RasMan`、`nsi` 等是否被禁用/停止；组策略 `Network Connections` 是否禁了 Internet 连接共享（`NC_ShowSharedAccessUI`、PolicyManager `AllowInternetSharing`）；
  - 完事**记得取消 WLAN 的共享勾选**恢复原状（避免 VMnet1 一直占着 192.168.137.1）。

### 5.2 这些常见但低概率的因素（排在后面）

- 防火墙/安全软件/第三方网络过滤驱动拦截（先取消勾选共享、退火绒等看变化；注意纯防火墙通常挡不了 DHCP 广播）；
- VPN/虚拟网卡冲突（VMware bridge、TAP、虚拟交换机）；
- 系统国家/地区与驱动 `CountryRegionString`、`IEEE80211H`、5GHz/2.4GHz、PHY 模式：**本类故障中 2.4G/5G 都一样失败时基本可排除**；
- 驱动版本：媒体/社区反馈 MediaTek 某些旧/新驱动版本热点异常（如 3.0.1.x、3.4.0.x），可尝试厂商官网/Windows Update 可选驱动更新或回退；换版本前备份/记录现有驱动。

### 5.3 旧架构驱动（仅背景知识，不建议作为首选）

旧 NDIS/WDI 驱动（如 MediaTek 的 `mtkwl6ex.sys 3.x`）的 INF 会 `Include=netvwifibus.inf` + `Needs=VWiFiBus.*`，由系统生成 “Microsoft Wi-Fi Direct Virtual Adapter（本地连接* N）”，于是老式 ICS 能枚举它，热点天然正常。新 WiFiCx 驱动（`mtkwecx.sys` 5.x/25.x/26.x）不再走这个形态，所以才依赖 HNS 路径。
**不建议**降级旧驱动：需要改 INF/SUBSYS 匹配（OEM 子系统 ID 常不在旧 INF 列表）甚至测试签名/关 Secure Boot，Win11 26H2 上无验证、可能丢 Wi-Fi 7/6GHz/蓝牙功能。先把 §4 的功能包开了再说。

---

## 6. 与虚拟机共存：VMware 提示“侧信道缓解降低性能”怎么办

启用 `VirtualMachinePlatform`（尤其还开了 `HypervisorPlatform`）后，Windows hypervisor 会开机常驻并接管 CPU 虚拟化。此时打开 VMware Workstation 可能看到：

> **You are running this virtual machine with side channel mitigations enabled. Side channel mitigations provide enhanced security but also lower performance.**
> （你正在启用侧信道缓解的情况下运行此虚拟机：更安全但性能降低。）

原因：hypervisor 已被 Windows hypervisor 占用，VMware 改走 **WHP/Hyper-V 兼容模式**，默认强制 CPU 侧信道缓解。

三种处理方式：

1. **接受**：勾“不再显示此提示”→ 确定，VMware 仍可用只是略慢。
2. **只关这台 VM 的缓解（要性能）**：关闭 VM → 虚拟机设置 → **高级（Advanced）** → **Side channel mitigations / 侧信道缓解** → **Disable/禁用**（或关机后在该 VM 的 `.vmx` 加 `ulm.disableMitigations = "TRUE"`）。代价：跨 VM/宿主侧信道隔离变弱，不可信代码别这么跑。
3. **两者兼得（实测有效，推荐）**：保留两个功能包 Enabled，但让 Windows hypervisor 开机不启动——
   ```powershell
   bcdedit /set hypervisorlaunchtype off
   ```
   **重启**。之后：
   - `(Get-CimInstance Win32_ComputerSystem).HypervisorPresent` 为 `False`；
   - `HostNetSvc.dll` 等文件仍在，**`hns` 服务仍 Running**，热点照常 `:67` 监听、手机正常上网（已实测）；
   - VMware 回到原生 VT-x，不再出现侧信道提示/降速。
   
   代价：依赖 hypervisor 运行时的功能不可用——**WSL2、Hyper-V 虚拟机、VBS/内存完整性、Windows 沙盒、WHPX 类应用**。需要时：
   ```powershell
   bcdedit /set hypervisorlaunchtype auto
   ```
   重启即可（VMware 会回到 WHP 兼容模式）。
   
   提醒：大版本更新/某些功能开关可能把 `hypervisorlaunchtype` 改回 `auto`：若之后 VMware 又提示变慢 → 重新 `off` + 重启；若热点又卡获取 IP → 先查两个功能包是否 Enabled、`hns` 服务是否在、`HypervisorPresent`。

> 两岸观察：`HypervisorPlatform`（WHP）只在“hypervisor 正在跑”时对 VMware/VirtualBox/QEMU/Android 模拟器有意义；如果 `hypervisorlaunchtype off`，WHP 开不开都行（留着无妨）。

---

## 7. 常见误区和血泪教训

1. **不要上来就网络重置/重装系统/下几十 GB ISO**：先跑 §0 的三条命令（3 分钟），很多问题在功能包/服务状态层就定了。
2. **不要把“ScanHealth 变绿 / 组件完整性”当成排障目标**：你要的是热点能用。本案例即使 `ScanHealth` 报可修复、`RestoreHealth` 报 `0x800f0915`，真正修复只是启用两个功能包。
3. **不要用「DLL 里搜不到 HNS 字符串」推断热点与 HNS 无关**：字符串 grep 只能证明没有静态引用，运行时依赖可能是服务/COM/动态加载；用启用/禁用的对照实验下结论。
4. **不要迷信“必须用 HNetCfg 手动共享”**：新 WiFiCx 架构下 `WLAN 3` 既不在 `ncpa.cpl` 也不在 `HNetCfg.HNetShare` 枚举里（`ncpa` 里只有“本地连接* N”的是老 WFD 形态）；手动共享下拉框选不到是正常现象。
5. **别被“家庭版没有 Hyper-V”误导**：`VirtualMachinePlatform` 与 `HypervisorPlatform` 在家庭版都有、只是默认 Disabled；家庭版缺的是完整 Hyper-V 角色。
6. **卸载火绒/杀毒/卸 VMware 之前先看 §0**：本案例里火绒、VMware 桥接全是无辜的，卸了也没用（反而花时间）。
7. **半装的 Hyper-V（脚本强装/精简工具）会留下假象**：包注册了但载荷缺失 → CBS 报 120+ 缺失载荷、`RestoreHealth 0x800f0915`；先别急着归罪“镜像被精简”，先看 `Get-WindowsOptionalFeature` 里官方的 `VirtualMachinePlatform`/`HypervisorPlatform` 状态。
8. **启用功能包后一定要重启**：DISM 报“操作成功完成”但 `HostNetSvc.dll`/`hns` 要到重启后才出现。
9. **别忘了手机端历史设置**：曾为应急填过的手动代理（如 `192.168.137.1:8080`）、静态 IP（如 `192.168.137.100`）要清掉，恢复 IP=自动（DHCP）、代理=无；否则热点修好后手机反而上不了网。
10. **临时用户态应急方案**（仅当原生热点短时间修不好时）：自建小型 DHCP 服务（`192.168.137.1:67`，池 `.100-.120`，网关/DNS 填外网可达 DNS）+ 本机 HTTP/CONNECT 代理（`192.168.137.1:8080`），手机手动代理指向它——只能让走系统代理的 App 上网，不叫原生热点，不要当作长期方案。

---

## 8. 命令速查卡

```powershell
# 症状确认
netstat -ano -p udp | findstr ":67"                             # 有没有 DHCP 监听
Get-Service icssvc,SharedAccess,hns,vmcompute,HvHost -ErrorAction SilentlyContinue | ft Name,Status,StartType
Get-NetAdapter -IncludeHidden | ft Name,InterfaceDescription,Status,ifIndex
Get-PnpDevice -Class Net | ? { $_.FriendlyName -match 'Direct|Virtual|MediaTek|Intel|Realtek' } | ft Status,FriendlyName

# 功能包
Get-WindowsOptionalFeature -Online | ? FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform|Hyper-V' | ft FeatureName,State
dism /online /enable-feature  /featurename:VirtualMachinePlatform /all /norestart
dism /online /enable-feature  /featurename:HypervisorPlatform    /all /norestart
# 重启后
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent

# 与 VMware 共存的两者兼得
bcdedit /set hypervisorlaunchtype off      # 再重启（需 WSL2 时改回 auto）
bcdedit /enum "{current}" | findstr /i hypervisorlaunchtype

# 组件健康（可选）
DISM /Online /Cleanup-Image /ScanHealth
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-SharedAccess_NAT'} -MaxEvents 10

# 出事回滚
bcdedit /set hypervisorlaunchtype auto
# （功能包不要禁用 VirtualMachinePlatform，否则热点复发）
```

---

## 9. 已知事实边界与免责

- 本文的机制结论（HNS/HCS 依赖、WHP 非必需、`hypervisorlaunchtype off` 不影响热点）是在一台具体机器上通过启用/禁用对照实测得出；**不能保证所有机型/版本都完全一致**。
- 把 `VirtualMachinePlatform` 与 `HypervisorPlatform` 启用后，系统会常驻/占用虚拟化技术：老版本 VMware/VirtualBox 可能不兼容 Hyper-V 共存，请自行确认版本（VMware 15.5.5+、VirtualBox 6+ 一般可配合 WHP 或 hypervisorlaunchtype off）。
- 修改 `bcdedit`、启用可选功能需要管理员权限且需重启；如你在双系统（Windows + Linux/GRUB）环境，`bcdedit` 只改 Windows 引导项，不会动 Linux 分区与 GRUB，若固件启动顺序被改可用 F12 选 Linux 后在 Linux 里用 `efibootmgr -o` 调回。
- 文中未提到的修改（注册表、驱动替换、系统镜像等）不在本指南担保范围；做之前请建还原点并记录原值。

---

**如果这篇指南帮你把热点修好了**，欢迎给个 Star，或把你机器的机型/网卡/Windows 版本/`Get-WindowsOptionalFeature` 结果补充到 Issue，让样本更全。
