Here is a clean, natural English translation of the README.md, formatted to be ready for direct use in your GitHub repository (docs/README.en.md):
**语言 / Languages:** [简体中文](../README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [हिन्दी](README.hi.md) · [Tiếng Việt](README.vi.md) · [한국어](README.ko.md)

# VioletToolBox

<img src="../VioletToolBox/logo2.ico" width="112" alt="VioletToolBox Logo">

An all-in-one Android modding and development utility featuring ~110 built-in tools—making it one of the most comprehensive free Android toolkits available. Supporting most major Android brands and covering nearly all essential ADB and Fastboot operations, it's the only toolbox you need for modding, flashing, and learning Android internals.

[![Release](https://img.shields.io/github/v/tag/Smart-Paocai/VioletToolBox?label=Release&color=7c3aed)](https://github.com/Smart-Paocai/VioletToolBox/releases) [![Telegram](https://img.shields.io/badge/Telegram-%40violettoolbox-26A5E4?logo=telegram&logoColor=white)](https://t.me/violettoolbox) [![Website](https://img.shields.io/badge/Website-violettool.top-7C3AED?logo=googlechrome&logoColor=white)](https://violettool.top/) [![License](https://img.shields.io/github/license/Smart-Paocai/VioletToolBox?label=License)](../LICENSE)

## Features Overview

### 1. Home & Device Connection

- Automatically detects device connection states with quick actions for rebooting, wireless debugging, and A/B slot switching.
- Quick-launch shortcuts in the bottom status bar for Command Prompt (CMD) and Windows Device Manager.

### 2. Screen Mirroring

Built on top of **scrcpy**, supporting:

- Virtual navigation buttons and fully automated screen mirroring.
- Customizable window dimensions, frame rate, and resolution/bitrate.
- Custom mirror window titles.

### 3. Basic Flashing

- Standard image flashing for common partitions such as `boot` and `init_boot`, complete with quick reboot options.
- Bootloader unlock/relock commands, official Xiaomi Fastboot flashing, device formatting, and FRP erasure.
- Fixes for common ADB issues and one-click enabling of Xiaomi USB debugging security settings.
- ADB utilities to read OnePlus DDR versions, force-enable baseband diagnostic ports, and switch USB file transfer modes.
- OPLUS OCDT analysis.

### 4. Visual Partition Manager

- Reads device partition tables in both ADB (booted) and Fastboot modes for visual read, write, and erase operations.
- Supports partition and GPT readback in ADB mode, generating `.bin` files ready for hardware programmers.
- Supports both `.img` and `.bin` formats, and automatically generates XML flashing scripts after readback.
- Supports visual execution of Xiaomi Fastboot scripts as well as Slot A lite flashing mode.

### 5. OPLUS Fastboot Flashing

- Quickly extract partition images from cloud or local URLs.
- **Full ROM Mode:** Standard flashing, force flashing, dual A/B slot flashing, FastbootD-only flashing, FastbootD repair, Anti-Rollback (ARB) fuse detection, hard-bricked `super` partition repair, and Payload unpacking.
- **Service / After-Sales Firmware Mode:** Flash loose service packages with Fastboot (FB), FastbootD (FBD), and fully automated unbrick modes.

### 6. EDL (9008) Flashing

Designed for Qualcomm devices in Emergency Download (EDL / 9008) mode, supporting Sahara and Firehose protocols:

- Read partition tables; read, write, and erase individual partitions; reboot to target modes.
- Factory reset, write GPT, format specific LUNs, and back up baseband fingerprints and GPT.
- Force-enable OEM unlocking, manage A/B slots, read firmware metadata, and more.

### 7. Downgrade Assistant

Supports OTA firmware downgrades for OPPO and OnePlus devices, combining the reliability of official tools with greater flexibility. Allows manual pasting of downgrade package URLs and automatic parsing of firmware version details.

### 8. Module Manager

- Batch-install root modules from your PC to your mobile device.
- Automatically detects installed root managers and supports automated root hiding.

### 9. Resumable Downloads

Supports multi-threaded downloading for OPLUS ColorOS 16 dynamic OTA full packages. If a download URL expires mid-transfer, simply replace it with a fresh link to resume seamlessly.

### 10. File Transfer

- Batch push and pull files via ADB.
- Batch-install APKs directly from your PC.
- Browse internal storage (root access is required to browse the device's root directory `/`).

### 11. Offline Boot Patching

- Patch `boot` and `init_boot` images offline without needing an on-device root manager app.
- Fully automated root workflow for OnePlus devices.
- Build GKI images and sign images with Lenovo AVB keys.
- Supports non-chained, chained, and newer Lenovo AOSP signing schemes; automatically inspects `vbmeta` to identify the device's signature type.

### 12. App Manager

- List installed packages, view frozen apps, and freeze/unfreeze specific applications.
- Extract APKs from your device directly to your PC.
- Freeze Xiaomi system updates, clear app data, and uninstall specific apps.

### 13. Universal Android Tools

- Merge split OPLUS `super` images, unpack OFP/OPS firmware files, and merge segmented OFP files into a complete `super` image.
- Generate TXT Fastboot flashing scripts to convert Android Payload recovery OTAs into Fastboot-flashable packages.
- Read partition tables and read, write, or erase partitions while booted into TWRP Recovery.
- Generate OCDT files online for OPLUS devices.

### 14. Payload Inspector

Visually inspect metadata inside local or remote (URL) full OTA `payload.bin` ZIP packages and extract specific partition images on demand.

### 15. Backup Assistant

Back up device photos, videos, and contacts directly to your PC.

### 16. Flashing Resources

Quickly download essential flashing tools, drivers, and utility files.

### 17. ROM Hub

Quickly download or copy links for OTA recovery packages, Fastboot ROMs, and boot images across OPPO, OPLUS, realme, Meizu, Lenovo, Xiaomi, Redmi, and more.

> **Note:** The ROM Hub API is open to developers. Please use it responsibly and avoid abusing server resources.

## Building from Source

**Environment:** Windows 10/11 with .NET 8 SDK or later.

```powershell
dotnet restore VioletToolBox/SmartTool.csproj
dotnet build VioletToolBox/SmartTool.csproj -c Debug

Publish an x64 desktop build:
dotnet publish VioletToolBox/SmartTool.csproj -c Release -r win-x64 --self-contained false

Download & Usage
Download the complete release archive from [suspicious link removed], extract all files, and run VioletToolBox.exe. Do not delete any bundled DLLs, .exe binaries, avbtool, .pem keys, or other runtime dependencies. If building from source, extract the dependency files from VioletToolBox-win-x64.zip into your Release output directory before running.
Star History
<a href="https://www.star-history.com/?repos=smart-paocai%2Fviolettoolbox&type=timeline&legend=bottom-right">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=smart-paocai/violettoolbox&type=timeline&theme=dark&legend=top-left" />
<source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=smart-paocai/violettoolbox&type=timeline&legend=top-left" />
<img alt="Star History Chart" src="https://api.star-history.com/chart?repos=smart-paocai/violettoolbox&type=timeline&legend=top-left" />
</picture>
</a>
License
This project is licensed under the GNU General Public License v3.0 (GPL-3.0) or later. See [suspicious link removed] for details.

*(Note: Relative links like `../README.md`, `../VioletToolBox/logo2.ico`, and `../LICENSE` were adjusted assuming this file lives inside `docs/README.en.md` as indicated by your language switcher header.)*

<ElicitationsGroup message="Would you like to localize this README into any of the other linked languages or refine the tone?">
  <Elicitation label="Translate into Japanese (README.ja.md)" query="Translate the VioletToolBox README into natural Japanese for docs/README.ja.md."/>
  <Elicitation label="Translate into Korean (README.ko.md)" query="Translate the VioletToolBox README into natural Korean for docs/README.ko.md."/>
  <Elicitation label="Polish into a more concise English version" query="Rewrite the English README to be shorter and punchier while keeping all technical details."/>
</ElicitationsGroup>

