# Windows 11 Mobile Hotspot: stuck on "Obtaining IP Address"

中文版 [完整指南](docs/zh-CN.md) · English: [full guide](docs/en.md)

A bilingual troubleshooting guide for Windows 11 Mobile Hotspot that turns on successfully, accepts clients, but never hands out an IP address. Based on a verified case with MediaTek MT7925 (WiFiCx) on Windows 11 26H2.

适用于 Windows 11 24H2 / 25H2 / 26H2，尤其是 WiFiCx 新架构无线网卡（MT7921/7922/7925/7927、RZ616 等）。移动热点能开、手机能连上，但一直卡在“正在获取 IP 地址”。

---

## English quick start

With the hotspot **ON**, run in elevated PowerShell:

```powershell
netstat -ano -p udp | findstr ":67"
Get-Service icssvc,SharedAccess,hns,vmcompute,HvHost -ErrorAction SilentlyContinue | ft Name,Status,StartType
Get-WindowsOptionalFeature -Online | ? FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform' | ft FeatureName,State
```

If **nothing listens on UDP 67**, `SharedAccess` has ~0 sockets, `hns` is missing and both features are **Disabled**, the fix is:

```powershell
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart
# then REBOOT
```

After reboot the hotspot should work natively: `SharedAccess` listens on `192.168.137.1:67` and clients get `192.168.137.x`.

Optional for VMware native performance: `bcdedit /set hypervisorlaunchtype off` + reboot (both features stay Enabled; WSL2/Hyper-V VMs then require `auto`).

See [docs/en.md](docs/en.md) for the execution chain, triage table, A/B tests and pitfalls.

---

## 中文速查

热点**开着**时，以管理员 PowerShell 执行：

```powershell
netstat -ano -p udp | findstr ":67"
Get-Service icssvc,SharedAccess,hns,vmcompute,HvHost -ErrorAction SilentlyContinue | ft Name,Status,StartType
Get-WindowsOptionalFeature -Online | ? FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform' | ft FeatureName,State
```

如果 **UDP 67 无任何监听**、`SharedAccess` 几乎无 socket、`hns` 不存在且两个功能均为 **Disabled**，修复是：

```powershell
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart
# 然后重启
```

重启后热点恢复原生工作：`SharedAccess` 监听 `192.168.137.1:67`，手机自动获取 `192.168.137.x`。

可选：想让 VMware 保持原生 VT-x 性能，执行 `bcdedit /set hypervisorlaunchtype off` 并重启；需要 WSL2/Hyper-V 时改回 `auto`。

完整机制、判读表、对照实验和误区见 [docs/zh-CN.md](docs/zh-CN.md)。

---

## Repository layout

| File | Content |
|---|---|
| `README.md` | Bilingual quick start / 中英双语速查 |
| `docs/zh-CN.md` | Full Chinese guide / 中文完整指南 |
| `docs/en.md` | Full English guide / 英文完整指南 |

## Note / 说明

Findings were verified on one machine; they are a checklist, not a universal guarantee. Always record original values before changing features or BCD settings. Contributions with additional hardware/Windows-version samples are welcome via Issues.

结论来自单台机器的对照实测，不保证所有机型/版本一致。修改功能或 BCD 前请记录原值。欢迎在 Issue 补充你的机型、网卡和 Windows 版本样本。
