# Mi Notebook 14 (2020) – Hackintosh (macOS Sequoia 15)

OpenCore EFI for the **Xiaomi Mi Notebook 14 (2020) – Intel Core i5-10210U – Model 147 EFI**, running **macOS Sequoia 15**.

> ## ⚠️ Read this first
>
> - **This EFI is not maintained.** I don't plan to update it.
> - **It is not a proper EFI build.** It's a personal project made for my own laptop. Expect rough edges.
> - **Shared as-is.** It works on my machine and may not work on yours.
> - **Check out this repo for a proper Hackintosh build for this laptop:**
>   👉 **[itsabhishekolkha/Mi-notebook-14-Hackintosh](https://github.com/itsabhishekolkha/Mi-notebook-14-Hackintosh)**
> - Use at your own risk. Always back up your data and your current EFI before testing.

---

## 💻 Hardware

| Component         | Details                                                        |
|-------------------|----------------------------------------------------------------|
| Model             | Xiaomi Mi Notebook 14 (2020)                                   |
| CPU               | Intel Core i5-10210U (Comet Lake) – **no CPU spoofing required** |
| iGPU              | Intel UHD Graphics 620                                         |
| dGPU              | None                                                           |
| RAM               | 8 GB DDR4                                                      |
| Storage           | 256 GB SATA M.2 SSD                                            |
| Wi-Fi / Bluetooth | Stock card (unchanged)                                         |
| Trackpad          | ELAN2304 (I2C)                                                 |
| Keyboard          | PS/2                                                           |
| Display           | 14" 1920x1080                                                  |

## ⚙️ Software

| Item     | Version                |
|----------|------------------------|
| macOS    | Sequoia 15.8.3         |
| OpenCore | 1.0.8 (DEBUG build)    |
| SMBIOS   | MacBookPro16,3         |

---

## ✅ What Works

- [x] Intel UHD 620 graphics acceleration
- [x] Brightness control
- [x] Audio (internal speakers + headphone jack)
- [x] Trackpad
- [x] Keyboard
- [x] Wi-Fi
- [x] Bluetooth
- [x] Webcam *(should work – not tested)*

## ❌ Not Working

- [ ] **Internal microphone** – it uses Intel SST, which macOS doesn't support

> Anything not listed above is untested. This laptop has no fingerprint reader.

---

## 🔧 BIOS Settings

| Setting     | Value    |
|-------------|----------|
| Secure Boot | Disabled |

---

## 🚀 Installation

1. Download this repository (or just the `EFI` folder).
2. **Generate your own SMBIOS** (Serial, MLB, SmUUID, ROM) for `MacBookPro16,3` using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and put the values in `config.plist` under `PlatformInfo → Generic`.
3. **Check your serial number** on Apple's [Check Coverage](https://checkcoverage.apple.com) page. It should come back as invalid / not found. If it shows a real Mac with a purchase date, generate a new one. Never use a serial that belongs to a real device.
4. Copy the `EFI` folder to the EFI partition of your USB installer.
5. Boot from the USB and follow the [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/).
6. After installing, copy the EFI to your internal drive's EFI partition.

---

## 🙏 Special thanks to

- [Acidanthera](https://github.com/acidanthera) – [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), [Lilu](https://github.com/acidanthera/Lilu), [WhateverGreen](https://github.com/acidanthera/WhateverGreen), [AppleALC](https://github.com/acidanthera/AppleALC), [VirtualSMC](https://github.com/acidanthera/VirtualSMC) (SMCProcessor, SMCBatteryManager, SMCLightSensor), [VoodooPS2](https://github.com/acidanthera/VoodooPS2), [RestrictEvents](https://github.com/acidanthera/RestrictEvents), [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys), [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) – [itlwm / AirportItlwm](https://github.com/OpenIntelWireless/itlwm), [IntelBluetoothFirmware / IntelBTPatcher](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) – VoodooI2C and VoodooI2CHID (I2C trackpad)
- [1Revenger1](https://github.com/1Revenger1/ECEnabler) – ECEnabler
- [USBToolBox](https://github.com/USBToolBox) – USBToolBox and UTBMap (USB mapping)
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) – OpenCore Install Guide
- [CorpNewt](https://github.com/corpnewt/GenSMBIOS) – GenSMBIOS
- [itsabhishekolkha](https://github.com/itsabhishekolkha/Mi-notebook-14-Hackintosh) – the proper Mi Notebook 14 build
- Authors of any other kexts or drivers included in the `EFI` folder

## 📄 License

MIT License – see [LICENSE](LICENSE). Third-party kexts and drivers keep their own licenses.
