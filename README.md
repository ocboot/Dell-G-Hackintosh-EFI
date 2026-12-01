# Dell G — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-6-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Dell G** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Dell G15 5510** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-G-Hackintosh-EFI/releases/download/latest/Dell-G15-5510-EFI.7z) · [Details](https://ocboot.com/dell-g15-5510-efi/) |
| **Dell G3 3500 G5 5500** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-G-Hackintosh-EFI/releases/download/latest/Dell-G3-3500-G5-5500-EFI.7z) · [Details](https://ocboot.com/dell-g3-3500-g5-5500-efi/) |
| **Dell G3 3579 3779** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-G-Hackintosh-EFI/releases/download/latest/Dell-G3-3579-3779-EFI.7z) · [Details](https://ocboot.com/dell-g3-3579-3779-efi/) |
| **Dell G3 3590** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-G-Hackintosh-EFI/releases/download/latest/Dell-G3-3590-EFI.7z) · [Details](https://ocboot.com/dell-g3-3590-efi/) |
| **Dell G5 5587 - G7 7588 - Vostro 7580** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-G-Hackintosh-EFI/releases/download/latest/Dell-G5-5587-G7-7588-Vostro-7580-EFI.7z) · [Details](https://ocboot.com/dell-g5-5587-g7-7588-vostro-7580-efi/) |
| **Dell G5 5590 - G7 7590 - G7 7790** | - | - | macOS | [Download 7z](https://github.com/ocboot/Dell-G-Hackintosh-EFI/releases/download/latest/Dell-G5-5590-G7-7590-G7-7790-EFI.7z) · [Details](https://ocboot.com/dell-g5-5590-g7-7590-g7-7790-efi/) |

## Model Notes & BIOS Settings

### Dell G15 5510

10th Gen H-series CPU; theoretically also compatible with G5 5500 or G3 3500.

Dell G15 5510 with i7-10870H — the dGPU is very powerful, though unfortunately unusable in Hackintosh.

External display ports are wired directly to the dGPU and therefore cannot be used.

### Dell G3 3500 G5 5500

G5 5500 10th Gen H-series laptop Hackintosh. Simple installation; in BIOS, disable Secure Boot and change SATA mode to AHCI.

### Dell G3 3579 3779

BIOS:

2nd main section, 2nd sub-item: set SATA to AHCI.

5th main section: uncheck Secure Boot to disable Secure Boot.

Last main section: set all three sub-items to Off or uncheck them all.

Currently working: iGPU, audio, Ethernet, Wi-Fi, Bluetooth, all USB ports (Type-C does not support hot-plug, mainly because it is a Thunderbolt port), trackpad, battery — roughly 85% complete.

May have a shutdown issue where the system stays powered on, likely caused by Thunderbolt and various wake options in BIOS. Disabling all Wake-on-LAN / wake features is recommended; not every unit experiences this issue.

### Dell G3 3590

Most units should come with an Intel Wireless-AC 9560 wireless card, which can be driven.

### Dell G5 5587 - G7 7588 - Vostro 7580

Theoretically compatible with all G7 7588 models with 8th Gen CPUs (i7-8750H, i7-8300H). G5 5587 and Dell Vostro 7580 have essentially the same motherboard and hardware, so they are compatible as well.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Dell-G-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
