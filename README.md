# ASRock Z490M-ITX/ac Hackintosh OpenCore EFI

![macOS Ventura](https://img.shields.io/badge/macOS-Ventura_13.x-blue.svg)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.0-green.svg)
![SMBIOS](https://img.shields.io/badge/SMBIOS-Macmini8,1-orange.svg)

> **⚠️ 重要声明：纯核显环境专用 (iGPU-Only)**
> 本 EFI 配置专为 **无独立显卡（仅使用 Intel UHD 630 核显）** 的环境打造。
> SMBIOS 已配置为 `Macmini8,1` 以实现完美的 H.264/HEVC 硬件解码和多屏输出。如果你有独立显卡（如 RX 580），请不要直接使用本配置，否则可能会遇到黑屏或解码异常！

This repository contains the OpenCore EFI configuration for the **ASRock Z490M-ITX/ac** motherboard, highly optimized for **10th Gen Intel CPUs (Comet Lake)** running strictly on Intel UHD Graphics 630 (No Discrete GPU).

## 🖥 Hardware Specifications

| Component | Model / Details |
| :
### 4. 🔌 USB 映射方案切换指南 (备选方案)
当前 EFI 默认启用了精确适配 15 端口限制的原生无代码驱动 `USBPorts.kext`（已洗白匹配 `Macmini8,1` 机型），带来纯净的原生映射体验。

**备用方案（推荐在遇到特定设备兼容性问题时启用）：**
我们在 EFI 中保留了 `USBToolBox.kext` + `UTBMap.kext` 的组合方案，但默认处于禁用状态。若使用原生驱动遇到异常需要切换：
1. 打开 OpenCore Configurator。
2. 在 Kernel (内核) 设置中，**取消勾选** `USBPorts.kext` 以禁用它。
3. **勾选启用** `USBToolBox.kext` 和 `UTBMap.kext`。
4. 保存重启，并建议在启动菜单重置一次 NVRAM。

--- | :--- |
| **Motherboard** | ASRock Z490M-ITX/ac |
| **CPU** | Intel Core i9-10900T ES (QTB0) |
| **IGPU** | Intel UHD Graphics 630 |
| **Audio** | Realtek ALC892 |
| **Network** | Realtek 2.5GbE (RTL8125BG) + Intel Gigabit (I219V) |
| **Wi-Fi / BT** | Dell DW1560 (Broadcom BCM94352Z) |
| **Storage** | Lexar / Colorful NVMe, FORESEE SATA SSD |

## ✨ What Works

- [x] **Intel UHD 630 IGPU**: Dual display output via DisplayPort and HDMI.
- [x] **Hardware Acceleration**: Full H.264 and HEVC (H.265) hardware decoding/encoding in VideoProc.
- [x] **Audio**: Realtek ALCS1200A with `layout-id=49`. Rear line-out, rear microphone (pink jack) and line-in verified. (`layout-id=69` routes the rear mic and the front-panel jack through the same ADC, so macOS only offers "Line In" and the microphone is unusable.)
- [x] **USB Ports**: Custom mapped using native `USBPorts.kext` under the 15-port limit.
- [x] **Sleep / Wake**: Native power management.
- [x] **Wi-Fi & Bluetooth**: Native AirDrop / Handoff / Sidecar via DW1560 on **SimpleBCM 1.2.1** (no root patch, no `IOSkywalkFamily` downgrade). Intel cards remain available as a disabled fallback.
- [x] **External Display Brightness & Volume**: Native brightness slider (DDC/CI) and DP/HDMI audio volume via `DisplayHelper` 0.4.4 + `DisplayAudio` 0.0.10 on **Lilu 1.7.3**, verified working on macOS Tahoe 26.7.3. See [section 6a](#6a-外接屏亮度与音量调节displayhelper--displayaudio).

---

## 🛠 BIOS Settings (Recommended)

Before booting with this EFI, please ensure your BIOS is configured correctly:

**Disable:**
- Fast Boot
- Secure Boot
- CFG Lock (Very important! If no option is available, ensure `AppleXcpmCfgLock` is enabled in `config.plist` Quirks)
- VT-d
- CSM

**Enable:**
- VT-x
- Above 4G Decoding
- Hyper-Threading
- Execute Disable Bit
- EHCI/XHCI Hand-off
- OS type: Windows 8.1/10 UEFI Mode
- DVMT Pre-Allocated: **64MB** or higher

---

## 🚀 The Configuration Journey & Key Fixes

This EFI was painstakingly built and refined through multiple debugging sessions. If you are building a similar machine, here are the specific hurdles we overcame:

### 1. NVMe Kernel Panic (`AppleNVMe Assert failed`)
**The Issue:** Lexar and Colorful NVMe drives are notoriously hostile to macOS, causing the installer to hang instantly with an `AppleNVMe` kernel panic.
**The Fix:** We injected `NVMeFix.kext` and strongly recommend installing macOS onto a standard SATA SSD (like the FORESEE SSD used here) or a known compatible NVMe (like Western Digital or Samsung) to bypass the panic.

### 2. USB Installer Disconnect (`Waiting for Root Device`)
**The Issue:** The installer would boot, but the USB drive would disconnect right when mounting `BaseSystem.dmg` due to macOS 15-port limits enforcing an XHCI reset.
**The Fix:** Created a custom `UTBMap.kext`. During installation, we forcefully mapped `HS01` to `HS14` (ensuring every single USB 2.0 interface, including fallbacks, was kept alive) to ensure the installer flash drive survived the boot transition.

### 3. The "Black Screen" & HEVC Decoding Nightmare
**The Issue:** Running as `iMac20,2` required a headless IGPU profile for HEVC, which broke display output. Switching to `Macmini8,1` (which macOS expects to have a native IGPU with display) led to black screens or broken HEVC decoding due to framebuffers overflowing or misaligned BusIDs.
**The Fix (The "Excalibur" Patch):** 
We adopted the highly optimized ASRock Z490M-ITX IGPU configuration from the community (credit to Xmingbai) with specific modifications:
- **Platform-ID**: `07009B3E` (Native Mac mini Desktop)
- **Device-ID**: `3E9B0000` (Native Coffee Lake disguise)
- **Unified Memory Injection**: `framebuffer-unifiedmem` set to `AAAAgA==` (**2048MB**). Without this, initializing the HEVC engine causes an instant VRAM overflow and black screen.
- **Precise BusID Mapping**: Mapped exact physical motherboard routing (`alldata`) for DP (`BusID 0x04`) and HDMI (`BusID 0x02`), ensuring both ports light up flawlessly.
- **GuC Firmware**: `igfxfw=2` injected to force load Apple's graphics micro-controller firmware to enable the media engine.

### 5. 📶 Wi-Fi & Bluetooth 方案切换 (Broadcom vs Intel)
当前 EFI 默认配置为支持 **Dell DW1560 (Broadcom BCM94352Z, `14e4:43b1`)** 网卡，以实现原生的隔空投送 (AirDrop)、接力 (Handoff) 与随航 (Sidecar)。WiFi 由 `SimpleBCM.kext` 驱动；蓝牙仍由 `BrcmPatchRAM3` / `BrcmFirmwareData` / `BlueToolFixup` 三件套驱动，与 WiFi 方案互相独立。

**如果你使用的是主板自带的 Intel 网卡（如 AC3168/AX200 等）：**
请勿直接启动，否则会导致网卡无法识别或内核崩溃。请在 `config.plist` 中进行如下调整：
1. **禁用 Broadcom 驱动**：在 Kernel -> Add 中，将 `SimpleBCM.kext`、`BrcmFirmwareData.kext`、`BrcmPatchRAM3.kext`、`BlueToolFixup.kext`、`AirportBrcmFixup.kext` 及其 Injector 插件的 `Enabled` 设为 `False`。
2. **启用 Intel 驱动**：在 Kernel -> Add 中，将 `AirportItlwm.kext`、`IntelBluetoothFirmware.kext` 和 `IntelBTPatcher.kext` 的 `Enabled` 设为 `True`。
3. **移除引导参数**：在 NVRAM 的 `boot-args` 中，删除 `brcmfx-driver=2` 和 `brcmfx-country=#a`。

#### macOS 14/15/26/27 上的无线方案：SimpleBCM 1.2.1（本分支）

macOS 14 起 Apple 移除了旧博通驱动，本仓库 `imac` 分支原先采用 OCLP-Mod 方案：
EFI 注入 `IOSkywalkFamily.kext` (1.0) + `IO80211FamilyLegacy.kext` + `AirPortBrcmNIC.kext`、
`Kernel → Block` 排除系统原生 Skywalk，配合 `AMFIPass.kext` 与用户态 root patch
（`IO80211.framework`、`WiFiPeerToPeer.framework`、`/usr/libexec/wifip2pd`）。
该方案每次系统更新都会被冲掉，无线失效并复现约 4 分半的 PXSX 黑屏停摆，
且系统卷封印被破坏（`Snapshot Sealed: Broken`），只能下载完整安装器做更新。

本分支改用 [SimpleBCM](https://github.com/laobamac/SimpleBCM) **v1.2.1 正式版**（RELEASE 包，
非 alpha）：单个 Lilu 插件内嵌 Legacy / AirPort 载荷，直接适配各系统**原生**
`IOSkywalkFamily`，不改系统卷、不需要 root patch。同款 DW1560 (`14e4:43b1`) 已在
Sequoia / Tahoe 上有实机成功案例。v1.2.1 相比 1.2.0 修复了「互联网共享 / WiFi 热点」
导致的黑屏重启、热点关闭后 AWDL 恢复，并新增 macOS 27 (GoldenGate) 支持。

**config.plist 净变化**

| 项 | 状态 |
| --- | --- |
| `SimpleBCM.kext` | 新增并启用，`MinKernel=23.0.0` / `MaxKernel` 留空（官方 1.2.1 片段，覆盖 macOS 27） |
| `AirportBrcmFixup.kext` + `AirPortBrcmNIC_Injector.kext` | 保留（43b1 需要注入 personality） |
| 加载顺序 | `Lilu → AirportBrcmFixup → SimpleBCM → AirPortBrcmNIC_Injector`（官方 `Extra/config.AirportBrcmFixup.fragment.plist` 指定） |
| `IOSkywalkFamily.kext` / `IO80211FamilyLegacy.kext` / 其 `AirPortBrcmNIC.kext` 插件 | `Enabled=false`；文件保留作回退，**必须禁用，否则 Panic** |
| `Kernel → Block` 的 `com.apple.iokit.IOSkywalkFamily` (Exclude) | `Enabled=false`，原生 Skywalk 必须加载 |
| `AMFIPass.kext` | **保持启用**：系统卷仍残留 OCLP-Mod 用户态补丁，需要它放行 AMFI；只有恢复封印后才可禁用 |
| `csr-active-config` | **保持 `0xA03`**：不启用 authenticated-root，封印破损也能启动；恢复封印后可选收紧为 `0x803` |
| `boot-args` | 不变，`brcmfx-driver=2 brcmfx-country=#a` 继续供 Fixup 使用 |
| `DisableIoMapper` | 保持 `true`（BIOS 中 VT-d 为 Disable，见 BIOS 章节） |
| 蓝牙三件套 + NVRAM 蓝牙变量 | 完全不变 |

> 收益：系统更新不再冲掉无线；原生 Skywalk 正常工作，RTL8125BG 2.5G 与 I219V
> 不再受降级影响；随航 / 隔空等功能可用（OCLP 方案随航会黑屏）。

**当前状态就是最终方案，日常无需运行任何脚本**

ESP 上的 `config.plist` 与仓库 `EFI/OC/config.plist` 逐字节一致，且已实机验证
（见下方验证记录）。SimpleBCM 不依赖系统卷状态 —— **不需要恢复封印、不需要装回
OCLP-Mod、不需要 Reset NVRAM**。

**可选进阶：恢复系统卷封印并收紧 SIP（非必需）**

不恢复封印的取舍：系统卷仍是 `Snapshot Sealed: Broken`、SIP 为自定义配置、
`authenticated-root disabled`；macOS 更新只能下载完整安装器（不能增量 OTA）；
系统里残留的 11-01 用户态补丁可能与原生栈混用，影响部分 Continuity 功能。
这些都不影响 SimpleBCM 驱动无线。

若哪天想清掉这些历史包袱，装回 OCLP-Mod **只是借用它的「删除已安装的补丁」
功能**，不是退回 OCLP 方案：

1. 装回 [OCLP-Mod](https://github.com/laobamac/OCLP-Mod) → `Post Install Root Patch`
   → `Revert Root Patches`（回退到封印快照），完成后可再次卸载；
   或原地重装 macOS 15.8.2（保留数据）。
2. 重启，确认 `diskutil apfs list` 显示 `Snapshot Sealed: Yes`。
3. 把 `config.plist` 的 `csr-active-config` 收紧为 `0x803`，`AMFIPass.kext` 设为 `Enabled=false`。
4. 执行 `Tools/Apply-SimpleBCM-EFI.sh` 把改动同步到 ESP（此时才需要跑这个脚本，
   它会在 `csr=0x803` 时强制检查封印），再 Reset NVRAM 重启。

**`Tools/Apply-SimpleBCM-EFI.sh` 是干什么的**：它只是一个「把仓库 EFI 同步到 ESP」的
部署工具 —— 校验 config、复用/新建整份 ESP 备份、rsync 同步 `BOOT/` 与 `OC/`、
校验结果。**只有改了 config 或走上面的可选进阶时才需要运行**；当前 ESP 与仓库已一致，
不需要跑。脚本不修改系统卷，也不删除 ESP 上已有的 config 备份、日志与 `.comate`
文档（`NEW_BACKUP=1` / `REUSE_BACKUP=<目录>` 可控制备份行为）。

**验证清单**

```sh
kmutil showloaded | grep -iE "simplebcm|skywalk|80211|brcm|amfipass"
system_profiler SPAirPortDataType      # WiFi 已连接、AirDrop / Auto Unlock Supported
system_profiler SPBluetoothDataType   # State: On
csrutil authenticated-root status     # disabled（当前方案预期）
diskutil apfs list | grep "Snapshot Sealed"   # Broken（当前方案预期）
```

另外实测 AirDrop 双向、Handoff、睡眠唤醒后自动重连、RTL8125 / I219V 有线网络。

**回退**：`Tools/Rollback-SimpleBCM-EFI.sh /Volumes/EFI/EFI-Backup-<时间戳>`。
注意回退到 OCLP 方案后，若系统卷已 revert，需重新用 OCLP-Mod 打网卡 root patch，
否则无线不可用并会复现 4 分半停摆。

**已知限制**

- **AirDrop 双向已实测正常**（2026-12-13，见下方验证记录）。此前在 macOS 15.8.2 上曾出现
  「iPhone → 本机正常、本机 → iPhone 搜得到但卡在等待中」，GitHub
  [issue #12](https://github.com/laobamac/SimpleBCM/issues/12) /
  [#18](https://github.com/laobamac/SimpleBCM/issues/18) /
  [#20](https://github.com/laobamac/SimpleBCM/issues/20) 有同款 DW1560 报告，
  当时一度判断为 BCM20702A0 蓝牙侧硬件限制。**该判断已被本机实测推翻**：
  升级到 15.8.3 + SimpleBCM 1.2.1 后，系统更新冲掉了残留的 OCLP 用户态
  `IO80211/WiFiPeerToPeer.framework` 与 `wifip2pd` 补丁，原生 Skywalk / AWDL 栈恢复干净，
  双向隔空投送随即正常。若以后再遇到单向卡住，应优先检查系统卷是否被 root patch 污染
  （`diskutil apfs list | grep "Snapshot Sealed"`、上述 framework 是否存在），
  而不是归咎于网卡硬件。issue 中提到的 `USBPorts.kext` 端口类型切换 /
  `SupportsMultipleAdvertising` 调整只作为排查无果后的最后手段。
- v1.2.0 的「互联网共享 / WiFi 热点」黑屏重启 bug 已在 v1.2.1 正式版修复。
- 不要使用 alpha 版；日常一律选 RELEASE 包。
- 可选启动参数：`sbcmdelay=<毫秒>` 延迟加载内嵌驱动、`-simplebcmoff` 整体禁用；
  `-sbcmawdlcc` / `-sbcmdma` 仅对 Tahoe 生效且默认关闭。

#### 实机验证记录（2026-11-22）：当前即最终方案

**2026-11-22 22:09 重启实测**（未 Reset NVRAM，macOS 15.8.2 / 24H232）：

| 检查 | 结果 |
| --- | --- |
| `kmutil showloaded` | `cn.laobamac.SimpleBCM (1.2.0)` + 原生 `com.apple.iokit.IO80211Family (1200.13.1)` + `IOSkywalkFamily (1.0)`；旧的 `IO80211FamilyLegacy` / `AirPort.BrcmNIC` 不再加载 |
| Wi-Fi | `en2` 已连接 `192.168.31.113`，`Status: Connected`，`AirDrop: Supported`、`Auto Unlock: Supported` |
| 蓝牙 | `State: On`，firmware `v8718 c5668` |
| 有线 | `en0` `192.168.31.40` active（另一口未接线） |
| 启动日志 | 无 `stall[...] 'PXSX'`，旧的 4 分半黑屏停摆未复现 |
| NVRAM / 系统卷 | `csr-active-config=0xA03`（与 config 一致，故无需 Reset NVRAM）；封印仍 `Broken`、`authenticated-root disabled` |

> 该结果证明「SimpleBCM + 原生 Skywalk」在本机可正常驱动无线与蓝牙。
> 系统里仍残留 11-01 的 OCLP-Mod 用户态 framework 补丁，与原生栈混用可能影响
> AirDrop / Handoff / 随航，这些仍需人工实测；如确有功能异常，再考虑走上面的
> 可选进阶恢复封印后重测。

#### 升级到 1.2.1 + AirDrop 双向恢复（2026-12-13）

- 本机实际加载版本原为 `cn.laobamac.SimpleBCM (1.2.0)`，GitHub 最新**正式版**是
  `v1.2.1`（2026-11-22 发布，RELEASE 包 sha256 `3fbe9243…`，非 prerelease）。
  已将 `EFI/OC/Kexts/SimpleBCM.kext` 换成 1.2.1（二进制 sha256 `3e3a46ec…`，
  与包内 `manifest.json` 一致），config 条目标注 `1.2.1`、`MaxKernel` 按官方片段留空，
  同步到 ESP（config 与仓库逐字节一致，md5 `8835f68f…`）。**需重启后运行时才变为 1.2.1**。
- 系统已由 15.8.2 升到 **15.8.3 (24H241)**，用户态 `IO80211/WiFiPeerToPeer.framework`
  补丁已被系统更新冲掉，系统卷现为 `Snapshot Sealed: Yes`；`csr=0xA03`、AMFIPass
  启用保持不变，方案无需改动。
- 升级前 AirDrop 症状：iPhone → 本机正常，本机 → iPhone 搜得到、点击后「等待中」超时。
  当时参考 [issue #12](https://github.com/laobamac/SimpleBCM/issues/12) 等同款 DW1560
  报告，判断为蓝牙侧（BCM20702A0 BLE 广播实例不足）的硬件限制，认为升级 1.2.1 无效。

**2026-12-13 18:05 重启实测：双向 AirDrop 均正常**（本机 → iPhone 亦成功发送）。
升级 1.2.1 + 系统更新到 15.8.3 后，残留的 OCLP 用户态
`IO80211.framework` / `WiFiPeerToPeer.framework` 已不存在，`wifip2pd` 为系统原版
（mtime 2026-11-05）；系统卷 `Snapshot Sealed: Yes`。

| 检查 | 结果 |
| --- | --- |
| 运行时 kext | `cn.laobamac.SimpleBCM (1.2.1)` + 原生 `IO80211Family (1200.13.1)` + `IOSkywalkFamily (1.0)`；AMFIPass 1.4.1 仍在 |
| AirDrop | 双向实测通过（含本机 → iPhone 发送）；`AirDrop: Supported`、`Auto Unlock: Supported` |
| AWDL | `awdl0` UP / RUNNING / `status: active` |
| 日志 | 本次启动无 AirDrop / AWDL / wifip2pd 相关错误，无 `stall[...] 'PXSX'` |
| 系统卷 | `Snapshot Sealed: Yes`、`csr=0xA03`、`authenticated-root disabled`（预期，未收紧 SIP） |

结论：本机的单向故障是**残留用户态 root patch 与原生 Skywalk 栈混用**导致的，
随系统更新清理补丁 + 升级 1.2.1 一并消失，**不需要换网卡、不需要 revert / 收紧 SIP**。
之前「蓝牙硬件限制、只能换 Apple 原装卡」的结论作废。

**当前状态**：仓库 `EFI/OC/config.plist` 与 ESP 逐字节一致（md5 `8835f68f…`，
`csr=0xA03`、`AMFIPass` 启用、SimpleBCM 1.2.1）。没有「临时版 / 正式版」两套，
也没有待执行的收尾步骤。

**回退**：`Tools/Rollback-SimpleBCM-EFI.sh /Volumes/EFI/EFI-Backup-20261122-220244`
（旧 OCLP-Mod 配置）。若进不了 macOS，在恢复模式挂载 ESP，把备份里的
`OC/config.plist` 拷回 `EFI/OC/config.plist`。

官方配置片段、第三方许可与 kext 校验清单见 `Docs/SimpleBCM/`。


---

### 6a. 外接屏亮度与音量调节（DisplayHelper + DisplayAudio）

本机是 iMac20,2 + RX 580，接一台 4K 外接显示器（DP/Thunderbolt），**没有内置背光屏**，
所以 macOS 控制中心原本既没有亮度滑块、DP 数字输出的音量滑块也是灰的。本 EFI 加入两个
Lilu 插件，让两者都能在控制中心 / 系统设置 / 键盘快捷键里原生调节。最终方案于
2026-12-13 在 **macOS Tahoe 26.7.3 (25G342) + OpenCore 1.0.8** 上实测通过：

| kext | 版本 | 作用 | 来源 |
| --- | --- | --- | --- |
| `DisplayHelper.kext` | 0.4.4 RELEASE | 在 `AppleDisplay::registerService()` **之前**注入 `IODisplayParameters.brightness` + EDM 模型，让系统在注册阶段就承认亮度控件，再经 DDC/CI 写入显示器 | [iceunlim/DisplayHelper](https://github.com/iceunlim/DisplayHelper) |
| `DisplayAudio.kext` | 0.0.10 RELEASE | 为 HDMI/DP 音频输出注册音量/静音控件（衰减 Mac 发出的音频流，不改显示器硬件音量） | [Xiaoheixu/DisplayAudio](https://github.com/Xiaoheixu/DisplayAudio) |

- 两者都是 Lilu 插件，要求 **Lilu ≥ 1.7.0 / 1.7.3**；本机 Lilu 为 **1.7.3**。本机从 1.7.2
  升级而来，其余插件要求的最高版本即 1.7.3，兼容性已逐个核对。
- config 中两条 `Kernel → Add` 紧跟 `Lilu.kext` 之后（顺序 Lilu → DisplayHelper →
  DisplayAudio → 其它插件）。`boot-args` 追加 **`-dhnoaudio`** —— 关闭 DisplayHelper 的
  音量注入，避免与已验证正常的 DisplayAudio 重复挂钩，音量仍由 DisplayAudio 负责。
- `boot-args` 里的 `-sbcmawdlcc -sbcmdma` 是 SimpleBCM 的 Tahoe/Darwin 25 通用开关
  （AWDL 信道共存 / DMA 优化，Sequoia 下被忽略）；`-dacompat` 保留用于向下兼容
  macOS 15 Sequoia——DisplayAudio 在该系统必须靠它匹配 profile，在 Tahoe 下被忽略、无影响。
  早期试过且无效的 `-dbcompat -dbnoedm` 已移除。
- 两个 RELEASE zip 的 sha256 均与上游公布值一致；DisplayHelper 的来源、摘要与取舍记录
  见 `EFI/OC/Kexts/DisplayHelper.kext/NOTICE.txt`。许可见各 kext 包内 LICENSE。

**为什么最终选 DisplayHelper（踩坑记录）**：
最初用 `DisplayBrightness` 0.0.45，DDC/CI 读取正常（能读到亮度 20/100），但系统始终
不承认这个控件：`DisplayServicesCanChangeBrightness()` 一直是 false、控制中心滑块灰色/不显示。
在 Sequoia 15.8.3 上试 `-dbcompat`、`-dbnoedm` 无效；升级到 Tahoe 26.7.3、OpenCore 1.0.8
后 profile 虽自动匹配 `25G332`、DDC 探测也 publish 成功，滑块依旧无效。根因是驱动在设备
注册**之后**才发布亮度能力，晚于 `corebrightnessd` 的快照。DisplayHelper 改为注册前注入，
正好绕开这个时序问题——**这是本机实测确认的判据，与任何其它机器的实测结果无关**。
两个 kext 都 hook IODisplay，**不可共存**，故 DisplayBrightness 已移除。

**前置条件 / 验证**：
- 亮度依赖显示器支持 **DDC/CI**，若显示器 OSD 里有 DDC/CI 开关须先打开；扩展坞/KVM
  可能影响 I²C 路径。本机 4K 屏走 DP 直连。
- 声音需先在「系统设置 → 声音 → 输出」里选中 DP/显示器输出，滑块才生效；板载
  `Built-in Output`（AppleALC + AppleHDA 600.2）不受影响、照常可调。
- 已验证通过的检查：`kmutil showloaded | grep -iE "displayhelper|displayaudio|lilu"` 三个都在；
  `ioreg -lw0 -r -c AppleDisplay | grep DisplayHelperBrightnessRange` 返回
  `{"min"=0,"max"=100,"value"=55,"DisplayHelperBrightness"=Yes}`；系统 API
  `DisplayServicesCanChangeBrightness()` = **true**；控制中心亮度滑块可拖动、屏幕真实变亮变暗，
  DP 输出音量可调。
- DisplayHelper 排障开关：`-dhoff` / `-dhnobrightness` / `-dhnoaudio` / `-dhtrace` / `-dhbeta`。
- **回退**：`Tools/Rollback-SimpleBCM-EFI.sh /Volumes/EFI/EFI-Backup-20261122-220244`
  （该备份为加入显示/音量 kext 之前的完整可启动 EFI；回退后 Lilu 也回到 1.7.2）。
  git 历史中 DisplayHelper 之前的稳定配置见提交 `c9aec69`。

> DisplayHelper 是较新的社区项目（v0.4.4，2026-11 发布），上游实测平台为 RX 6900 XT + DP；
> 本机 RX 580 + DELL 4K 已实测可用。macOS 大版本更新后仍需重新确认滑块是否正常。

---

### 6. macOS 13 → 15 升级后的启动与耗时问题

**The Issue:** 升级到 macOS 15.7.9 后出现三个现象：升级途中反复失败（ESP 上留下 0 字节的 OpenCore 日志）、
verbose 跑完后黑屏 4 分半、verbose 末段输出极慢。

**The Fixes:**
- **APFS 驱动版本错配**：原先靠手动放置的 `apfs_aligned.efi`（APFS `2332.120.31.0.2`）加载，
  而容器已被 macOS 15 升级到 `2332.140.13.702.2`。改为 `UEFI -> APFS -> EnableJumpstart = True`
  并停用 `apfs_aligned.efi`，由容器自带的 apfs.efi 提供，版本永远匹配。
- **4 分半黑屏**：`kernelmanagerd` 在等一个永远匹配不上的 PCIe 设备（无线网卡），
  由 OCLP-Mod 方案下 root patch 被系统更新冲掉、驱动缺失引起；本分支改用 SimpleBCM 后
  不再依赖 root patch，详见上面 Wi-Fi 章节。
- **verbose 输出慢**：`UEFI -> Output -> Resolution` 原为 `Max`，在 4K 显示器上使 EFI framebuffer
  工作在 3840×2160，内核文字靠软件滚动。改为 `1920x1080@32`。历史日志中唯一的 OpenCore 报错
  `Changed resolution to 0x0@0 ... from Max - Unsupported` 也来自这里。
- **清理无效项**：停用 `XHCI-unsupported.kext`（Z490 原生支持 XHCI）与 `USBWakeFixup.kext`（2018 年遗留），
  移除 `igfxonln=1`（它使集显加速器每次启动多 5 秒 `waitForStamp` 超时），
  `PanicNoKextDump` 改为 `False` 以便 panic 时能看到 kext 列表。

---

## ⚠️ Post-Installation Steps

**Generate Your Own SMBIOS!**
This EFI comes with generated `Macmini8,1` serial numbers for testing, but they **must be changed** before logging into your Apple ID to prevent your account from being flagged.
1. Download [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).
2. Generate a valid `Macmini8,1` profile.
3. Replace the `SystemSerialNumber`, `MLB`, and `SystemUUID` inside `config.plist -> PlatformInfo -> Generic`.

*(Note: Currently, `AppleDebug` and `Target=67` are enabled in this EFI to capture boot logs (`opencore-xxxx.txt`) at the root of the EFI partition for further phase 2 system refinement. Please delete these logs periodically so your EFI partition does not run out of space, or set `Target=0` and disable `AppleDebug` when you are done troubleshooting. Note that the log filename uses the firmware RTC, i.e. **UTC**, so it is 8 hours behind CST.)*

## Credits
- [Acidanthera](https://github.com/acidanthera) for OpenCore and crucial kexts.
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install Guide.
- [Xmingbai](https://github.com/Xmingbai) for the baseline ASRock Z490M-ITX IGPU physical mapping logic.