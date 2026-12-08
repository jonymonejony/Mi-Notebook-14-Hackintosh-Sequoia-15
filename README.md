# Mi Notebook 14 – Hackintosh (macOS Sequoia 15)

OpenCore EFI for the **Xiaomi Mi Notebook 14 (Intel Core i5-10210U)** running **macOS Sequoia 15**.

> ⚠️ **Work in progress:** This EFI is **not fully optimized**. It works on my machine, but some things are still missing or untested. Use at your own risk, and always back up your data and your current EFI before testing.

---

## 💻 Hardware

| Component         | Details                                   |
|-------------------|-------------------------------------------|
| Model             | Xiaomi Mi Notebook 14                     |
| CPU               | Intel Core i5-10210U (Comet Lake)         |
| iGPU              | Intel UHD Graphics 620                    |
| dGPU              | NVIDIA (if present on your model) – not supported, disabled |
| RAM               | [e.g. 8 GB DDR4]                          |
| Storage           | [e.g. NVMe SSD]                           |
| Wi-Fi / Bluetooth | [e.g. Intel AX200 / stock card]           |
| Display           | 14" 1920x1080                             |

## ⚙️ Software

| Item         | Version                  |
|--------------|--------------------------|
| macOS        | Sequoia 15.x             |
| OpenCore     | [e.g. 1.0.x]             |
| SMBIOS       | [e.g. MacBookPro16,2]    |
| BIOS version | [version]                |

---

## ✅ What Works

- [x] Intel UHD 620 graphics acceleration
- [x] Brightness control
- [x] Audio (internal speakers + headphone jack)
- [x] Trackpad
- [x] Keyboard
- [x] Wi-Fi
- [x] Bluetooth

## ❌ Not Working / Untested

- [ ] Webcam – untested / not working
- [ ] Internal microphone – untested / not working
- [ ] NVIDIA dGPU – not supported by macOS

> This laptop has no fingerprint reader, so there is nothing to configure there.

> Sleep / wake, USB ports, and other features are not listed above because I haven't confirmed them. Feel free to open an issue if you test them.

---

## 🔧 BIOS Settings

| Setting         | Value    |
|-----------------|----------|
| VT-d            | Disabled |
| Secure Boot     | Disabled |
| CFG Lock        | Disabled (or use the `AppleCpuPmCfgLock` / `AppleXcpmCfgLock` quirks) |
| DVMT Pre-Alloc  | 64 MB or higher |
| Fast Boot       | Disabled |
| SATA Mode       | AHCI     |

> Adjust to match what you actually use on your machine.

---

## 🚀 Installation

1. Download this repository (or just the `EFI` folder).
2. **Generate your own SMBIOS** (Serial, MLB, SmUUID, ROM) with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and put the values in `config.plist`.
3. Copy the `EFI` folder to the EFI partition of your USB installer.
4. Boot from the USB and follow the [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/).
5. After installing, copy the EFI to your internal drive's EFI partition.

## 📝 Notes

- This EFI is still being improved. Expect rough edges (power management, sleep, camera/mic).
- Never use someone else's serial number. Always generate your own.

---

## 🙏 Credits

- [Acidanthera](https://github.com/acidanthera) – OpenCore, Lilu, WhateverGreen, AppleALC, VirtualSMC
- [Dortania](https://dortania.github.io/) – OpenCore Install Guide
- Authors of any other kexts included in this EFI

## 📄 License

MIT License – see [LICENSE](LICENSE).
