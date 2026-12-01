# Lenovo Yangtian Laptop Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-8-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Yangtian Laptop Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Yangtian B490** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-B490-EFI.7z) · [Details](https://ocboot.com/lenovo-b490-efi/) |
| **Lenovo Yangtian M490** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-M490-EFI.7z) · [Details](https://ocboot.com/lenovo-m490-efi/) |
| **Lenovo Yangtian S340-15IIL** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-S340-15IIL-EFI.7z) · [Details](https://ocboot.com/lenovo-s340-15iil-efi/) |
| **Lenovo Yangtian V110 15IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-V110-15IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-v110-15ikb-efi/) |
| **Lenovo Yangtian V14 IIL** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-V14-IIL-EFI.7z) · [Details](https://ocboot.com/lenovo-v14-iil-efi/) |
| **Lenovo Yangtian V310-14ISK** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-V310-14ISK-EFI.7z) · [Details](https://ocboot.com/lenovo-v310-14isk-efi/) |
| **Lenovo Yangtian V330-14IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-V330-14IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-v330-14ikb-efi/) |
| **Lenovo Yangtian V730-15IKB** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases/download/latest/Lenovo-Yangtian-V730-15IKB-EFI.7z) · [Details](https://ocboot.com/lenovo-v730-15ikb-efi/) |

## Model Notes & BIOS Settings

### Lenovo Yangtian B490

Wi-Fi and Bluetooth do not work (Broadcom BCM4313 is unsupported).

This model may become sluggish when rebooting back into macOS; shut down completely and cold-boot into macOS to fix.

Battery percentage

Trackpad

Wi-Fi and Bluetooth do not work.

### Lenovo Yangtian M490

Lenovo Yangtian M490 (3rd Gen Ivy Bridge, i3-3110M + HM77) Hackintosh running Catalina 10.15.7.

USB port mapping is already configured; 3rd Gen platforms top out at Catalina—anything newer is neither suitable nor recommended.

Neither Wi-Fi nor Bluetooth is supported.

USB port mapping is already done.

3rd Gen supports Catalina; newer versions are neither suitable nor recommended.

### Lenovo Yangtian S340-15IIL

Same as Yangtian S340-15IIL, Wei6-15IIL, and IdeaPad S340-15IIL.

### Lenovo Yangtian V110 15IKB

7th Gen CPU running Ventura 13; supports Sonoma 14.

### Lenovo Yangtian V330-14IKB

Only 4GB RAM + 1TB HDD out of the box—"e-waste" specs—yet Ventura 13.2.1 still installed fine.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Yangtian-Laptop-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
