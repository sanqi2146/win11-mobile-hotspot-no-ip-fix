# Windows 11 Mobile Hotspot: "Connected, stuck on Obtaining IP Address" Troubleshooting Guide

> Applies to: Windows 11 24H2 / 25H2 / 26H2, especially **WiFiCx (NetAdapterCx) wireless adapters** (MediaTek MT7921/7922/7925/7927, RZ608/RZ616, etc.; newer Intel/Realtek drivers behave similarly).
>
> Typical symptoms: Mobile Hotspot turns on; a phone/tablet finds the SSID, accepts the password and associates, but hangs at "Obtaining IP address" and drops after ~15 seconds. Setting a static IP manually (192.168.137.x) lets the device ping the PC, sometimes even reach local pages, but there is still no Internet.
>
> Based on a real case: **Dell G16 7630 + HP OEM MediaTek MT7925 (mtkwecx 26.40.3.71) + Windows 11 Home China 26H2 (26300.10253)**. Verified on that machine; use it as a checklist for similar setups. See the disclaimer at the end.

---

## 0. TL;DR (3-minute check)

Run in an elevated PowerShell:

```powershell
# 1) With the hotspot ON: is anything listening on UDP 67 (DHCP) at 192.168.137.1?
netstat -ano -p udp | findstr ":67"

# 2) Are the hotspot/ICS services running?
Get-Service icssvc,SharedAccess | Format-Table Name,Status,StartType

# 3) Are the virtualization network-stack components missing / features disabled?
Get-Service hns,vmcompute,HvHost -ErrorAction SilentlyContinue | Format-Table Name,Status,StartType
foreach($f in 'HostNetSvc.dll','vmcompute.exe','vmsif.dll','VmSynthNic.dll'){ "$f : " + (Test-Path "C:\Windows\System32\$f") }
Get-WindowsOptionalFeature -Online | Where-Object { $_.FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform' } | Format-Table FeatureName,State
```

**If all of the following match**:

- **nothing** listens on `:67`; `SharedAccess` is running but has almost no sockets (often 0); `icssvc` is running;
- `hns` service is absent / `HostNetSvc.dll` etc. are missing / `HypervisorPresent=False`;
- `VirtualMachinePlatform` and `HypervisorPlatform` show **Disabled**;

then this guide likely applies: on the new WiFiCx architecture, hotspot sharing/NAT depends on the **HNS/HCS (Host Network Service / Host Compute Service)** virtualization stack, which is deployed with the optional feature `VirtualMachinePlatform`. **Enable it and reboot**:

```powershell
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
# Optional: WHP for third-party hypervisors (see §4). Not required for the hotspot,
# but useful for VMware/VirtualBox coexistence.
dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart
```

**Reboot.** After reboot: `hns` should be Running; with the hotspot on, `UDP 192.168.137.1:67` should be owned by `SharedAccess`; phones get a `192.168.137.x` lease and Internet works. **No OS reinstall, no driver swap, no third-party tools needed.**

> If check 1 and check 3 do **not** match (e.g. `VirtualMachinePlatform` is already Enabled and `hns` is running but `:67` is still absent), go to §5.

---

## 1. Understand the mechanism first: the hotspot execution chain

Do not start "fixing" before you can draw the chain. It saves hours.

```
Settings / Quick Settings → WinRT NetworkOperatorTetheringManager
   └─ icssvc (Windows Mobile Hotspot Service, tetheringservice.dll)
        ├─ WlanSvc / WcmSvc start SoftAP (GO) on the Wi-Fi adapter
        │    · Legacy NDIS/WDI drivers (e.g. mtkwl6ex 3.x):
        │      INF includes netvwifibus (UpperFilters=vwifibus) → Windows creates
        │      "Microsoft Wi-Fi Direct Virtual Adapter / Local Area Connection* N",
        │      a regular INetConnection visible in ncpa.cpl and HNetCfg.
        │
        │    · New WiFiCx / NetAdapterCx drivers (e.g. mtkwecx 5.x/25.x/26.x):
        │      no Microsoft WFD adapter; GO is a vendor-created hidden netdev
        │      (often WLAN 3 / WLAN 2-5) assigned 192.168.137.1/24.
        └─ Enabling sharing / NAT / DHCP:
             · Classic ICS (SharedAccess + ipnathlp.dll / HNetCfg) only accepts
               INetConnections enumerated by ncpa.cpl / HNetCfg.HNetShare.
               A hidden netdev is in neither → it cannot be picked in the
               manual "home networking connection" dropdown either.
             · The new WiFiCx path depends on the HNS/HCS virtualization stack:
               hns / HostNetSvc.dll / vmcompute / vmsif / VmSynthNic etc.
               (deployed with the optional feature VirtualMachinePlatform)
             · Only after that does SharedAccess(ipnathlp) start on the private
               interface: UDP 67/68 (DHCP allocator), 53 (DNS proxy), and NAT.
```

Counter-intuitive but important takeaways:

1. **`WLAN 3` having `192.168.137.1/24` does NOT mean sharing is enabled.** It only means the GO interface is up and addressed. Check **whether anything listens on `UDP 192.168.137.1:67`**.
2. **A phone with a static IP can ping the PC** only proves L2/encryption works; it says nothing about ICS. Check port 67.
3. **Not finding the string `HNS` in `tetheringservice.dll` does NOT prove the hotspot is unrelated to HNS** — runtime dependencies can be services, COM or dynamic loads. Prove it with an enable/disable A/B test.
4. Legacy `netsh wlan set hostednetwork` is deprecated/removed in Windows 11; do not waste time there.

---

## 2. Classify the symptom: which layer is broken?

| Symptom | Likely layer | Check |
|---|---|---|
| Hotspot toggle greyed out / "Can't set up Mobile Hotspot" | driver / WFD capability / services | `netsh wlan show drivers`, `icssvc`, Device Manager |
| Hotspot on, phone finds SSID, **authentication succeeds but hangs on "Obtaining IP"** | **DHCP/ICS not actually enabled** | `netstat -ano -p udp \| findstr ":67"`, SharedAccess socket count, `hns/HNS`, feature states |
| Phone gets `169.254.x.x` | no DHCP reply | same as above |
| Phone gets an IP but no Internet | NAT / upstream / wrong public connection | sharing source, `Forwarding`, ICS engine, upstream connectivity |
| Static IP can ping PC but no Internet | no NAT / no DNS (ICS not enabled) | same; check 67 and NAT |
| Both 2.4 GHz and 5 GHz fail | not a band/channel issue | don't start with country code/channel tweaks |

One-line triage: with the hotspot on, if `netstat -ano -p udp | findstr ":67"` prints nothing, the ICS DHCP allocator never started → go to §3.

---

## 3. Read-only self-check (elevated PowerShell)

Run and compare:

```powershell
"===== 1. Basics ====="
Get-ComputerInfo | Select-Object WindowsProductName,WindowsVersion,OsBuildNumber   # or winver
Get-Service icssvc,SharedAccess,WcmSvc,NlaSvc,Dhcp,nsi,Netprofm,RasMan,Netman,BFE,mpssvc |
  Format-Table Name,Status,StartType -AutoSize

"===== 2. Hotspot interface shape (turn the hotspot ON first) ====="
Get-NetAdapter -IncludeHidden | Format-Table Name,InterfaceDescription,Status,ifIndex -AutoSize
Get-PnpDevice -Class Net | Where-Object { $_.FriendlyName -match 'Direct|Virtual|MediaTek|Intel|Realtek' } |
  Format-Table Status,FriendlyName,InstanceId -AutoSize
pnputil /enum-drivers | Select-String -Pattern 'mtk|netw|rtw|wx|wireless' -Context 1,1
netsh wlan show drivers | Select-String -Pattern 'Type|Version|802.11|11be|Wireless'

"===== 3. Is ICS/DHCP really up? ====="
netstat -ano -p udp | Select-String -Pattern ':67\b|:68\b'
$sa=(Get-CimInstance Win32_Service -Filter "Name='SharedAccess'").ProcessId
"SharedAccess PID=$sa sockets=" + ((netstat -ano | Select-String -Pattern "\s$sa\s*$" | Measure-Object).Count)
Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias 'WLAN 3' -ErrorAction SilentlyContinue |
  Select-Object InterfaceAlias,IPAddress,PrefixLength

"===== 4. HNS/HCS components & features (the key section) ====="
Get-Service hns,vmcompute,HvHost -ErrorAction SilentlyContinue | Format-Table Name,Status,StartType -AutoSize
foreach($f in 'HostNetSvc.dll','vmcompute.exe','vmsif.dll','VmSynthNic.dll'){ "$f : " + (Test-Path "C:\Windows\System32\$f") }
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent
Get-WindowsOptionalFeature -Online | Where-Object { $_.FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform|Hyper-V' } |
  Format-Table FeatureName,State -AutoSize

"===== 5. Failure events ====="
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-SharedAccess_NAT'} -MaxEvents 10 -ErrorAction SilentlyContinue |
  Select-Object TimeCreated,Id,LevelDisplayName,Message
```

### Interpretation (from the reference broken machine)

| Item | Broken (before enabling features) | Fixed |
|---|---|---|
| GO interface | `WLAN 3` (MediaTek, not "Local Area Connection* N") | same |
| Microsoft Wi-Fi Direct Virtual Adapter in PnP | **absent** | still absent (normal on new architecture) |
| `ncpa.cpl` / HNetCfg enumeration | **no WLAN 3** (only Bluetooth/VMnet/Ethernet/WLAN) | same (harmless) |
| SharedAccess process sockets | **0** | 11 |
| UDP 192.168.137.1:67 | **none** | **present** (SharedAccess) |
| `hns` service / `HostNetSvc.dll` | **absent / False** | Running / True |
| `HypervisorPresent` | False | False (see §6) or True |
| VirtualMachinePlatform / HypervisorPlatform | **Disabled** | Enabled |
| `SharedAccess_NAT` events in System log | none (allocator never started) | no error events |

> Note: if `DISM /Online /Cleanup-Image /ScanHealth` says "component store is repairable" and the CBS log lists missing payloads like `HostNetSvc.dll / vmcompute / vmsif / VmSynthNic / NetNat...`, that supports this diagnosis. But **`RestoreHealth` via Windows Update may fail with `0x800f0915` (repair content not found)** — that does not prove a damaged image or require a reinstall. Enable the features first (§4).

---

## 4. Main fix: enable `VirtualMachinePlatform` (+ optional `HypervisorPlatform`)

### 4.1 Tell the two features apart

| Feature | What it is | Includes | For mobile hotspot | Notes |
|---|---|---|---|---|
| **`VirtualMachinePlatform`** | Subset of Hyper-V for WSL2 / containers / lightweight VMs | hypervisor + **HCS (`vmcompute`)** + **HNS (`HostNetSvc.dll` / `hns`)** + `vmsif` / `VmSynthNic` etc. | **Required** (new WiFiCx path) | Present on Home; disabled by default; after enabling, Windows hypervisor runs at boot |
| **`HypervisorPlatform`** (WHP) | User-mode API for third-party hypervisors (`WinHvPlatform.dll`) | VirtualBox 6+/QEMU/Android Emulator/WHPX | **Not required for the hotspot** | Present on Home; relevant for WSL2 / third-party VM coexistence |

Evidence you can re-check:
- In the CBS log, enabling `VirtualMachinePlatform` stages packages including `Containers-Client-SDN-Package` and `HyperV-Compute-Host-VirtualMachines-Package`, followed by `Microsoft-Windows-Host-Network-Service` / `Microsoft-Windows-Host-Network-Management`.
- Enabling `HypervisorPlatform` only touches `HyperV-HypervisorPlatform-Package` etc. — no Host-Network components.

### 4.2 Enable

Elevated PowerShell:

```powershell
dism /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
# If you use VirtualBox 6+/QEMU/Android Emulator, or need VMware to coexist
# with Hyper-V (see §6), enable this one too:
dism /online /enable-feature /featurename:HypervisorPlatform /all /norestart
```

Both should report success (about 2 seconds each, local offline source). Then **reboot** (may take a bit longer while components are deployed).

> "Success" without a reboot = not effective yet. `HostNetSvc.dll` / `hns` appear only after the reboot.

### 4.3 Verify after reboot

```powershell
Get-Service hns,vmcompute,HvHost -ErrorAction SilentlyContinue | Format-Table Name,Status,StartType
foreach($f in 'HostNetSvc.dll','vmcompute.exe','vmsif.dll','VmSynthNic.dll'){ "$f : " + (Test-Path "C:\Windows\System32\$f") }
# Turn on Mobile Hotspot, wait 5 seconds
netstat -ano -p udp | findstr ":67"
```

Expect: `hns` Running (`vmcompute` Stopped/Manual is normal, on demand); `:67` held by `SharedAccess`; phone obtains `192.168.137.x` and Internet works.

### 4.4 Notes

- **Never disable `VirtualMachinePlatform` again** — the hotspot will go back to "Obtaining IP".
- If `ScanHealth` previously said "repairable", re-run `DISM /Online /Cleanup-Image /ScanHealth` after enabling/rebooting (usually reports no component-store corruption).
- This fix needs **no driver changes, no `ScopeAddress` edits, no OS reinstall**.
- If the hotspot works but `Get-CimClass MSFT_NetNat` still fails: that is the WinNAT WMI class, relevant to `New-NetNat`/Hyper-V NAT, not ICS hotspots — ignore it.

---

## 5. If this is not the cause: other branches

### 5.1 One-minute test: is the ICS engine healthy? (VMnet1 control test)

In `ncpa.cpl`, right-click **WLAN** (the Internet-facing adapter) → Properties → Sharing → check "Allow other network users to connect through this computer's Internet connection" → choose **VMware Network Adapter VMnet1** → OK. Then:

```powershell
netstat -ano -p udp | findstr ":67"
Get-NetIPAddress -InterfaceAlias 'VMware Network Adapter VMnet1' -AddressFamily IPv4 | Select IPAddress,PrefixLength
```

- **VMnet1 immediately gets `192.168.137.1` and `:67` appears** → SharedAccess/ipnathlp, DHCP and NAT are fine; the problem is on the hotspot-interface side (HNS path / driver shape). Go back to §4.
- **VMnet1 also has no 67** → the ICS engine itself is broken. Check:
  - `SharedAccess` type/state and `DependOnService` (at least `BFE`; community sources also list Netman/WinMgmt — do not blindly add services);
  - `HKLM\SYSTEM\CurrentControlSet\Services\SharedAccess\Parameters`: `ScopeAddress`/`ScopeAddressBackup`/`StandaloneDhcpAddress` (defaults 192.168.137.1 / 192.168.137.1 / 192.168.173.1);
  - whether another adapter already occupies `192.168.137.0/24` (duplicate subnets stop ICS);
  - `NlaSvc`, `WcmSvc`, `Netman`, `RasMan`, `nsi` states; Group Policy `Network Connections` blocking ICS (`NC_ShowSharedAccessUI`, PolicyManager `AllowInternetSharing`);
  - **uncheck the WLAN sharing box afterwards** so VMnet1 does not keep 192.168.137.1.

### 5.2 Common but less likely factors

- Firewall/security software/third-party NDIS filters (uncheck sharing, try security software changes; a plain firewall usually does not block DHCP broadcasts);
- VPN / virtual adapter conflicts (VMware bridge, TAP, virtual switches);
- Country/region vs driver `CountryRegionString`, `IEEE80211H`, 5/6 GHz, PHY mode: **if both 2.4 and 5 GHz fail identically, this is almost certainly not it**;
- Driver version: media/community reports show some MediaTek versions (e.g. 3.0.1.x, 3.4.0.x) with hotspot issues; try OEM/Windows Update optional drivers or roll back, recording the current version first.

### 5.3 Legacy architecture (background only, not recommended as a fix)

Old NDIS/WDI drivers (e.g. MediaTek `mtkwl6ex.sys 3.x`) include `Include=netvwifibus.inf` + `Needs=VWiFiBus.*` in their INF, so Windows creates a "Microsoft Wi-Fi Direct Virtual Adapter" ("Local Area Connection* N") that classic ICS can enumerate. New WiFiCx drivers (`mtkwecx.sys` 5.x/25.x/26.x) no longer do this, hence the HNS dependency.
**Do not downgrade to old drivers**: it requires INF/SUBSYS hacking (OEM subsystem IDs are often absent), possibly test signing/Secure Boot off, unverified on Windows 11 26H2, and may lose Wi-Fi 7/6 GHz/Bluetooth. Enable the features in §4 first.

---

## 6. Coexistence with virtual machines: VMware says "side channel mitigations lower performance"

After enabling `VirtualMachinePlatform` (especially also `HypervisorPlatform`), Windows hypervisor owns CPU virtualization at boot. VMware Workstation may show:

> "You are running this virtual machine with side channel mitigations enabled. Side channel mitigations provide enhanced security but also lower performance."

Cause: VMware falls back to **WHP/Hyper-V compatibility mode** with CPU side-channel mitigations forced on.

Three choices:

1. **Accept it**: check "don't show again", OK. VMware works, slightly slower.
2. **Disable mitigations per VM**: power off VM → Settings → **Advanced** → **Side channel mitigations** → **Disable** (or add `ulm.disableMitigations = "TRUE"` to the `.vmx` while off). Trade-off: weaker VM/host isolation; do not use for untrusted code.
3. **Best of both worlds (verified, recommended)**: keep both features Enabled but stop Windows hypervisor from launching at boot:
   ```powershell
   bcdedit /set hypervisorlaunchtype off
   ```
   **Reboot.** After that:
   - `(Get-CimInstance Win32_ComputerSystem).HypervisorPresent` is `False`;
   - `HostNetSvc.dll` etc. remain, **`hns` stays Running**, hotspot still listens on `:67` and phones get online (verified);
   - VMware returns to native VT-x — no side-channel warning/slowdown.

   Trade-off: hypervisor-dependent features stop working — **WSL2, Hyper-V VMs, VBS/Memory Integrity, Windows Sandbox, WHPX apps**. When needed:
   ```powershell
   bcdedit /set hypervisorlaunchtype auto
   ```
   and reboot (VMware returns to WHP compatibility mode).

   Note: major updates or some feature toggles may reset `hypervisorlaunchtype` to `auto`. If VMware slows down again → set `off` + reboot; if the hotspot hangs on "Obtaining IP" → check both features Enabled, `hns` Running, and `HypervisorPresent`.

> Observation: `HypervisorPlatform` (WHP) only matters for VMware/VirtualBox/QEMU/Android Emulator while the hypervisor is running. With `hypervisorlaunchtype off`, it can stay enabled harmlessly.

---

## 7. Common mistakes / lessons learned

1. **Do not jump to network reset / OS reinstall / multi-GB ISO downloads.** Run the three commands in §0 first; many cases are settled at the feature/service state layer.
2. **Do not treat "ScanHealth is green / component store is clean" as the goal** — you want the hotspot to work. In the reference case `ScanHealth` said repairable and `RestoreHealth` returned `0x800f0915`; the real fix was two feature toggles.
3. **Do not infer "hotspot is unrelated to HNS" from a missing DLL string.** String grep only rules out static references; runtime dependencies can be services/COM/dynamic loads. Use enable/disable A/B tests.
4. **Do not insist on manual HNetCfg sharing.** On modern WiFiCx, `WLAN 3` appears in neither `ncpa.cpl` nor `HNetCfg.HNetShare` ("Local Area Connection* N" is the legacy WFD shape). An empty dropdown is expected.
5. **"Home has no Hyper-V" is only half true**: `VirtualMachinePlatform` and `HypervisorPlatform` exist on Home (disabled by default); Home lacks the full Hyper-V role.
6. **Before uninstalling security suites / VMware, check §0.** In this case they were innocent.
7. **Half-installed Hyper-V leaves false clues**: registered packages with missing payloads → CBS "120+ missing payloads", `RestoreHealth 0x800f0915`. Check the official `VirtualMachinePlatform` / `HypervisorPlatform` states before blaming a "stripped image".
8. **Reboot after enabling features.** DISM success does not deploy `HostNetSvc.dll`/`hns` until restart.
9. **Clean up old phone-side settings**: remove any manual proxy (`192.168.137.1:8080`) or static IP (`192.168.137.100`) used for workarounds; restore DHCP auto / no proxy.
10. **User-mode emergency workaround** (only short term): run a small DHCP server (`192.168.137.1:67`, pool `.100-.120`, gateway/DNS pointing to reachable DNS) plus an HTTP/CONNECT proxy (`192.168.137.1:8080`) and set the phone's Wi-Fi proxy manually. Only apps honoring the system proxy will work — not a native hotspot, not a long-term fix.

---

## 8. Command cheat sheet

```powershell
# Symptom
netstat -ano -p udp | findstr ":67"
Get-Service icssvc,SharedAccess,hns,vmcompute,HvHost -ErrorAction SilentlyContinue | ft Name,Status,StartType
Get-NetAdapter -IncludeHidden | ft Name,InterfaceDescription,Status,ifIndex
Get-PnpDevice -Class Net | ? { $_.FriendlyName -match 'Direct|Virtual|MediaTek|Intel|Realtek' } | ft Status,FriendlyName

# Features
Get-WindowsOptionalFeature -Online | ? FeatureName -match 'VirtualMachinePlatform|HypervisorPlatform|Hyper-V' | ft FeatureName,State
dism /online /enable-feature  /featurename:VirtualMachinePlatform /all /norestart
dism /online /enable-feature  /featurename:HypervisorPlatform    /all /norestart
# after reboot
(Get-CimInstance Win32_ComputerSystem).HypervisorPresent

# Best of both worlds with VMware
bcdedit /set hypervisorlaunchtype off      # reboot; set to auto when WSL2 is needed
bcdedit /enum "{current}" | findstr /i hypervisorlaunchtype

# Optional: component health
DISM /Online /Cleanup-Image /ScanHealth
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Microsoft-Windows-SharedAccess_NAT'} -MaxEvents 10

# Rollback
bcdedit /set hypervisorlaunchtype auto
# (do NOT disable VirtualMachinePlatform, or the hotspot breaks again)
```

---

## 9. Known boundaries and disclaimer

- The mechanism conclusions (HNS/HCS dependency, WHP not required, `hypervisorlaunchtype off` not breaking the hotspot) come from enable/disable A/B tests on one specific machine. **Other models/versions may differ.**
- Enabling both features makes the Windows hypervisor own CPU virtualization: older VMware/VirtualBox versions may not coexist (VMware 15.5.5+ / VirtualBox 6+ generally work with WHP or `hypervisorlaunchtype off`).
- Changing `bcdedit` and enabling optional features require admin and a reboot. On dual-boot Windows + Linux/GRUB, `bcdedit` only changes the Windows boot entry; Linux partitions and GRUB are untouched. If firmware boot order changes, choose Linux via F12 and fix with `efibootmgr -o`.
- Other changes not described here (registry, driver replacement, system images) are outside the scope; take a restore point and record original values first.

---

**If this guide fixed your hotspot**, a Star is welcome — or open an Issue with your model / NIC / Windows version / `Get-WindowsOptionalFeature` output to grow the sample set.
