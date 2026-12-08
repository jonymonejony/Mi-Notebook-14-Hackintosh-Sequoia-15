# Mi Notebook 14 – Hackintosh (macOS Sequoia 15)

OpenCore EFI for the Xiaomi Mi Notebook 14 running **macOS Sequoia 15**.

> ⚠️ **Disclaimer:** This EFI is provided as-is and works on my specific machine. Use at your own risk. Always back up your data and your current EFI before testing.

---

## 💻 Hardware Specs

| Component        | Details                          |
|------------------|----------------------------------|
| Model            | Xiaomi Mi Notebook 14 [year/version] |
| CPU              | [e.g. Intel Core i5-10210U]      |
| iGPU             | [e.g. Intel UHD Graphics]        |
| dGPU             | [e.g. NVIDIA MX350 – disabled]   |
| RAM              | [e.g. 8 GB DDR4]                 |
| Storage          | [e.g. NVMe SSD]                  |
| Wi-Fi / Bluetooth| [e.g. Intel AX201 / swapped card]|
| Audio codec      | [e.g. Realtek ALC256]            |
| Trackpad         | [e.g. I2C / PS2]                 |
| Display          | 14" 1920x1080                    |

## ⚙️ Software

| Item          | Version              |
|---------------|----------------------|
| macOS         | Sequoia 15.x         |
| OpenCore      | [e.g. 1.0.x]         |
| SMBIOS        | [e.g. MacBookPro16,2]|
| BIOS version  | [version]            |

---

## ✅ What Works

- [x] Intel iGPU acceleration
- [x] Audio (speakers / headphone jack)
- [x] Trackpad + gestures
- [x] Keyboard + brightness keys
- [x] Wi-Fi / Bluetooth
- [x] USB ports
- [x] Sleep / Wake
- [x] [add more]

## ❌ What Doesn't Work

- [ ] NVIDIA dGPU (unsupported in macOS)
- [ ] Fingerprint reader
- [ ] [add more]

---

## 🔧 BIOS Settings

| Setting                    | Value    |
|----------------------------|----------|
| VT-d                       | Disabled |
| Secure Boot                | Disabled |
| CFG Lock                   | Disabled |
| DVMT Pre-Alloc             | 64MB+    |
| Fast Boot                  | Disabled |
| SATA Mode                  | AHCI     |
| [other]                    | [value]  |

---

## 🚀 Installation

1. Download this repository (or just the `EFI` folder).
2. **Generate your own SMBIOS** (Serial, MLB, SmUUID, ROM) using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and put them in `config.plist`.
3. Copy the `EFI` folder to the root of your USB's EFI partition.
4. Boot from the USB and follow the standard [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/).
5. After installing, copy the EFI to your internal drive's EFI partition.

## 📝 Post-Install Notes

- [Any extra steps, e.g. USB mapping, audio layout-id, HiDPI]
- [Known quirks or workarounds]

---

## 🙏 Credits

- [Acidanthera](https://github.com/acidanthera) – OpenCore, Lilu, WhateverGreen, AppleALC, VirtualSMC
- [Dortania](https://dortania.github.io/) – OpenCore Install Guide
- [Other kext authors / people who helped]

## 📄 License

MIT License – see [LICENSE](LICENSE).
