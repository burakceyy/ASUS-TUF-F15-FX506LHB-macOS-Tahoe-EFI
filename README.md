# ASUS TUF Gaming F15 (FX506LHB) - macOS Tahoe OpenCore EFI

[English](#english) | [Türkçe](#türkçe)

---

## English

### Overview
A tested and working OpenCore EFI configuration for the **ASUS TUF Gaming F15 (FX506LHB)** laptop upgraded with an **Intel Wi-Fi 6E AX210** card, running **macOS Tahoe (26.7.1)**.

> ⚠️ This EFI is built for my exact hardware. Read the whole README before using it, and always keep a backup of your current EFI.

### Screenshot
![About This Mac](Screenshots/about-this-mac.png)

### Hardware Specifications

| Component | Model / Details | Status |
| :--- | :--- | :--- |
| **Laptop Model** | ASUS TUF Gaming F15 (`FX506LHB`) | ✅ Supported |
| **CPU** | Intel Core i5-10300H (Comet Lake) | ✅ Working |
| **iGPU** | Intel UHD Graphics 630 | ✅ Working (Full QE/CI) |
| **dGPU** | NVIDIA GeForce GTX 1650 | ❌ Disabled (`-wegnoegpu`) |
| **RAM** | 16 GB DDR4 | ✅ Working |
| **Storage** | Crucial E100 1TB NVMe (`CT1000E100SSD8`) | ✅ Working |
| **Wi-Fi** | Intel Wi-Fi 6E AX210 (`AirportItlwm`) | ✅ Working |
| **Stock Wi-Fi & BT** | MediaTek MT7921 (`AirportMtkWlan` + `SimpleMtkBtFw`) | ⏳ Planned (Upcoming Release) |
| **Bluetooth** | Intel AX210 Bluetooth (`BlueToolFixup` + `IntelBluetoothFirmware`) | ⚠️ Partial / Limited |
| **Ethernet** | Realtek RTL8111 | ✅ Working |
| **Audio** | Realtek ALC256 (via `VoodooHDA`) | ✅ Working |
| **Touchpad** | I2C HID (`VoodooI2C` + `VoodooI2CHID`) | ✅ Working |
| **Webcam & Mic** | Built-in Camera & Microphone | ⚠️ Mic Works / Cam Slightly Dark |

### System & EFI Details
* **macOS Version:** macOS Tahoe (26.7.1)
* **OpenCore Version:** `0.9.8` (with updated kexts for Tahoe compatibility)
* **SMBIOS:** `MacBookPro16,2`
* **ACPI:** Pre-compiled monolithic SSDT (`MaLd0n.aml`) plus an `_OSI` → `XOSI` rename. This is a generic patch, not a custom SSDT set made for this exact laptop.
* **SIP:** Partially disabled (`csr-active-config` = `03080000`, i.e. `0x803`).
* **Secure Boot Model:** `Disabled`
* **Boot Args:** `-v watchdog=0 igfxonln=1 agdpmod=vit9696 -vi2c-force-polling -igfxblr -igfxblt -igfxbls -wegnoegpu itlwm_he=1 -btlfxbeta`

#### Boot args explained

| Argument | Purpose |
| :--- | :--- |
| `-v` | Verbose boot output |
| `watchdog=0` | Disables the macOS kernel watchdog (workaround against watchdog panics) |
| `igfxonln=1` | Forces the internal display to be treated as online |
| `agdpmod=vit9696` | Disables the AGDP board-id check; inherited from the base config and may be unnecessary with the dGPU disabled |
| `-vi2c-force-polling` | Runs VoodooI2C in polling mode (needed for a working trackpad) |
| `-igfxblr` `-igfxblt` `-igfxbls` | WhateverGreen backlight-related options |
| `-wegnoegpu` | Disables the NVIDIA dGPU |
| `itlwm_he=1` | Enables Wi-Fi 6 (HE) support in `AirportItlwm` |
| `-btlfxbeta` | Enables the `BlueToolFixup` beta behavior needed on Tahoe |

### Kexts Used

| Purpose | Kexts |
| :--- | :--- |
| Core | `Lilu`, `VirtualSMC` (+ `SMCProcessor`, `SMCBatteryManager`), `WhateverGreen`, `RestrictEvents`, `CpuTscSync`, `ECEnabler`, `NVMeFix`, `BrightnessKeys` |
| Input | `VoodooPS2Controller`, `VoodooI2C` (+ `VoodooGPIO`, `VoodooI2CServices`), `VoodooI2CHID`, `VoodooInput` |
| Network | `AirportItlwm`, `RealtekRTL8111` |
| Bluetooth | `BlueToolFixup`, `IntelBluetoothFirmware`, `IntelBTPatcher` |
| Audio | `VoodooHDA` (`AppleALC` is present but disabled) |
| USB | `USBToolBox`, `UTBMap` |

Exact kext versions are listed in each release's notes.

### Working & Non-Working Features

#### ✅ Working
* **Graphics & Display:** Intel UHD 630 full hardware acceleration, brightness control, and brightness shortcut keys.
* **Networking:** Wi-Fi via `AirportItlwm` (Intel AX210) and Gigabit Ethernet (`RealtekRTL8111`).
* **Input & Keyboard:** Trackpad with gestures (`-vi2c-force-polling`), keyboard backlighting, and function/shortcut keys.
* **Power & Battery:** Accurate battery indicator (`SMCBatteryManager`), CPU power management, and smooth **Sleep / Wake**.
* **Audio & USB:** Audio output via `VoodooHDA`, built-in microphone, and mapped USB ports (`USBToolBox` + `UTBMap`).

#### ⚠️ Partially Working
* **Bluetooth:** Basic functionality works via `BlueToolFixup` (`-btlfxbeta`), though some macOS continuity/handoff features may be unstable.
* **Webcam:** Works in apps, but the image appears slightly dark.

#### ❌ Not Working
* **NVIDIA GTX 1650:** Explicitly disabled via `-wegnoegpu` boot argument to prevent kernel panics and save battery.
* **HDMI Output:** Wired directly to the disabled NVIDIA dGPU, so external display output via HDMI is not supported.

### Recommended BIOS Settings
Before booting, configure the following settings in BIOS (`F2` at startup):
* **Fast Boot:** `Disabled`
* **Secure Boot:** `Disabled`
* **VT-d:** `Disabled`
* **SATA Mode:** `AHCI`

### Installation
This repository only provides the EFI folder. If you are new to Hackintosh, follow the [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) to create the installer and install macOS first, then use this EFI as a base.

### Post-Installation (Mandatory!)
1. **Generate Unique SMBIOS Serials:**
   * The `PlatformInfo > Generic` fields in `config.plist` are intentionally left empty/placeholder. **Do not** boot with someone else's serial, it will cause iMessage/FaceTime/iCloud conflicts.
   * Download [GenSMBIOS](https://github.com/corpnewt/gensmbios) and generate serial numbers for **`MacBookPro16,2`**.
   * Open `EFI/OC/config.plist` with [ProperTree](https://github.com/corpnewt/propertree) or OpenCore Configurator and fill in `PlatformInfo > Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`).
2. **Reset NVRAM** on first boot from the OpenCore boot picker.

### Roadmap / Upcoming Updates
* **Stock MediaTek MT7921 Wi-Fi & Bluetooth Support:** While this release is configured for the upgraded **Intel AX210** card, native macOS Tahoe drivers for the stock **MediaTek MT7921** card (such as [AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) and [SimpleMtkBtFw](https://github.com/laobamac/SimpleMtkBtFw)) are now available. Support for stock MT7921 hardware is planned for a future release.

### Disclaimer
This is a community project provided as-is, without any warranty. You are responsible for your own hardware and data. macOS is a trademark of Apple Inc.; make sure your use complies with Apple's license terms.

### License
The configuration files written for this repository are released under the MIT License. Third-party components (OpenCore, Acidanthera kexts, VoodooI2C, VoodooHDA, the `MaLd0n.aml` ACPI patch, etc.) remain under their own licenses.

### Credits
* [Acidanthera](https://github.com/acidanthera) for OpenCore and core kexts (`Lilu`, `VirtualSMC`, `WhateverGreen`, etc.).
* [OpenIntelWireless](https://github.com/OpenIntelWireless) for `AirportItlwm` and Intel Bluetooth kexts.
* [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) & VoodooHDA developers.
* Olarila (`MaLd0n`) for the monolithic ACPI patch.

---

## Türkçe

### Genel Bakış
**Intel Wi-Fi 6E AX210** kartına yükseltilmiş **ASUS TUF Gaming F15 (FX506LHB)** dizüstü bilgisayar için hazırlanmış, **macOS Tahoe (26.7.1)** üzerinde test edilmiş ve çalışan OpenCore EFI yapılandırmasıdır.

> ⚠️ Bu EFI birebir kendi donanımım için hazırlandı. Kullanmadan önce README'nin tamamını okuyun ve mevcut EFI'nizin yedeğini mutlaka alın.

### Ekran Görüntüsü
![Bu Mac Hakkında](Screenshots/about-this-mac.png)

### Donanım Özellikleri

| Bileşen | Model / Detay | Durum |
| :--- | :--- | :--- |
| **Laptop Modeli** | ASUS TUF Gaming F15 (`FX506LHB`) | ✅ Uyumlu |
| **İşlemci (CPU)** | Intel Core i5-10300H (Comet Lake) | ✅ Çalışıyor |
| **Dahili Grafik (iGPU)** | Intel UHD Graphics 630 | ✅ Çalışıyor (Tam QE/CI) |
| **Harici Grafik (dGPU)** | NVIDIA GeForce GTX 1650 | ❌ Devre Dışı (`-wegnoegpu`) |
| **RAM** | 16 GB DDR4 | ✅ Çalışıyor |
| **Depolama** | Crucial E100 1TB NVMe (`CT1000E100SSD8`) | ✅ Çalışıyor |
| **Wi-Fi** | Intel Wi-Fi 6E AX210 (`AirportItlwm`) | ✅ Çalışıyor |
| **Stok Wi-Fi & BT** | MediaTek MT7921 (`AirportMtkWlan` + `SimpleMtkBtFw`) | ⏳ Planlanıyor (Gelecek Sürüm) |
| **Bluetooth** | Intel AX210 Bluetooth (`BlueToolFixup` + `IntelBluetoothFirmware`) | ⚠️ Kısmen Çalışıyor |
| **Ethernet** | Realtek RTL8111 | ✅ Çalışıyor |
| **Ses** | Realtek ALC256 (`VoodooHDA` ile) | ✅ Çalışıyor |
| **Touchpad** | I2C HID (`VoodooI2C` + `VoodooI2CHID`) | ✅ Çalışıyor |
| **Kamera ve Mikrofon** | Dahili Kamera ve Mikrofon | ⚠️ Mikrofon Sorunsuz / Kamera Biraz Karanlık |

### Sistem ve EFI Detayları
* **macOS Sürümü:** macOS Tahoe (26.7.1)
* **OpenCore Sürümü:** `0.9.8` (Tahoe uyumlu güncel kext sürümleri ile)
* **SMBIOS:** `MacBookPro16,2`
* **ACPI:** Tek parça birleştirilmiş SSDT (`MaLd0n.aml`) ve `_OSI` → `XOSI` yeniden adlandırması. Bu jenerik bir yamadır, bu laptop için özel hazırlanmış bir SSDT seti değildir.
* **SIP:** Kısmen kapalı (`csr-active-config` = `03080000`, yani `0x803`).
* **Secure Boot Model:** `Disabled`
* **Boot Argümanları:** `-v watchdog=0 igfxonln=1 agdpmod=vit9696 -vi2c-force-polling -igfxblr -igfxblt -igfxbls -wegnoegpu itlwm_he=1 -btlfxbeta`

#### Boot argümanları açıklaması

| Argüman | Amaç |
| :--- | :--- |
| `-v` | Ayrıntılı (verbose) açılış çıktısı |
| `watchdog=0` | macOS kernel watchdog'unu kapatır (watchdog kaynaklı panic'lere karşı çözüm) |
| `igfxonln=1` | Dahili ekranın çevrimiçi sayılmasını zorlar |
| `agdpmod=vit9696` | AGDP board-id kontrolünü devre dışı bırakır; temel config'ten miras kalmıştır, dGPU kapalıyken gereksiz olabilir |
| `-vi2c-force-polling` | VoodooI2C'yi polling modunda çalıştırır (touchpad için gerekli) |
| `-igfxblr` `-igfxblt` `-igfxbls` | WhateverGreen'in parlaklık (backlight) ile ilgili seçenekleri |
| `-wegnoegpu` | NVIDIA dGPU'yu devre dışı bırakır |
| `itlwm_he=1` | `AirportItlwm` içinde Wi-Fi 6 (HE) desteğini açar |
| `-btlfxbeta` | Tahoe'da gereken `BlueToolFixup` beta davranışını açar |

### Kullanılan Kext'ler

| Amaç | Kext'ler |
| :--- | :--- |
| Temel | `Lilu`, `VirtualSMC` (+ `SMCProcessor`, `SMCBatteryManager`), `WhateverGreen`, `RestrictEvents`, `CpuTscSync`, `ECEnabler`, `NVMeFix`, `BrightnessKeys` |
| Giriş | `VoodooPS2Controller`, `VoodooI2C` (+ `VoodooGPIO`, `VoodooI2CServices`), `VoodooI2CHID`, `VoodooInput` |
| Ağ | `AirportItlwm`, `RealtekRTL8111` |
| Bluetooth | `BlueToolFixup`, `IntelBluetoothFirmware`, `IntelBTPatcher` |
| Ses | `VoodooHDA` (`AppleALC` mevcut ama devre dışı) |
| USB | `USBToolBox`, `UTBMap` |

Kext sürümleri her sürümün (release) notlarında belirtilir.

### Çalışan ve Çalışmayan Özellikler

#### ✅ Çalışanlar
* **Grafik ve Ekran:** Intel UHD 630 tam donanım hızlandırma, parlaklık ayarı ve parlaklık kısayol tuşları.
* **Ağ Bağlantısı:** `AirportItlwm` ile Wi-Fi (Intel AX210) ve kablolu Ethernet (`RealtekRTL8111`).
* **Giriş ve Klavye:** Çoklu dokunmatik touchpad hareketleri (`-vi2c-force-polling`), klavye arka aydınlatması ve kısayol tuşları.
* **Güç ve Pil:** Doğru pil göstergesi (`SMCBatteryManager`), işlemci güç yönetimi ve sorunsuz **Uyku / Uyanma (Sleep/Wake)**.
* **Ses ve USB:** `VoodooHDA` üzerinden ses çıkışı, dahili mikrofon ve haritalanmış USB portları (`USBToolBox` + `UTBMap`).

#### ⚠️ Kısmen Çalışanlar
* **Bluetooth:** `BlueToolFixup` (`-btlfxbeta`) ile temel bağlantılar çalışmaktadır ancak tüm özellikler tam kararlı değildir.
* **Kamera:** Çalışmaktadır ancak görüntü biraz karanlık görünmektedir.

#### ❌ Çalışmayanlar
* **NVIDIA GTX 1650:** Sistem kararlılığı ve pil tasarrufu için `-wegnoegpu` argümanı ile devre dışı bırakılmıştır.
* **HDMI Çıkışı:** Fiziksel olarak devre dışı bırakılan NVIDIA ekran kartına bağlı olduğu için HDMI üzerinden harici görüntü çıkışı çalışmamaktadır.

### Önerilen BIOS Ayarları
Kurulum öncesi BIOS (`F2` tuşu) üzerinden şu ayarların yapıldığından emin olun:
* **Fast Boot:** `Disabled`
* **Secure Boot:** `Disabled`
* **VT-d:** `Disabled`
* **SATA Mode:** `AHCI`

### Kurulum
Bu repo yalnızca EFI klasörünü sağlar. Hackintosh'a yeniyseniz önce [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) rehberini izleyerek kurulum medyasını hazırlayın ve macOS'u kurun, ardından bu EFI'yi temel olarak kullanın.

### Kurulum Sonrası Adımlar (Zorunlu!)
1. **Kendi SMBIOS Seri Numaralarınızı Üretin:**
   * `config.plist` içindeki `PlatformInfo > Generic` alanları bilerek boş/yer tutucu bırakılmıştır. Başkasının seri numarasıyla **açmayın**, iMessage/FaceTime/iCloud'da çakışmalara yol açar.
   * [GenSMBIOS](https://github.com/corpnewt/gensmbios) aracını indirin ve **`MacBookPro16,2`** modeli için yeni seri numaraları üretin.
   * `EFI/OC/config.plist` dosyasını [ProperTree](https://github.com/corpnewt/propertree) veya OpenCore Configurator ile açıp `PlatformInfo > Generic` altındaki `SystemSerialNumber`, `MLB`, `SystemUUID` ve `ROM` alanlarını kendi bilgilerinizle doldurun.
2. İlk açılışta OpenCore menüsünden mutlaka **Reset NVRAM** yapın.

### Yol Haritası / Gelecek Güncellemeler
* **Stok MediaTek MT7921 Wi-Fi ve Bluetooth Desteği:** Mevcut sürüm yükseltilmiş **Intel AX210** kartı için yapılandırılmış olsa da, cihazın fabrika çıkışlı **MediaTek MT7921** kartı için macOS Tahoe uyumlu yerel sürücüler ([AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) ve [SimpleMtkBtFw](https://github.com/laobamac/SimpleMtkBtFw)) yayınlanmıştır. Kart değiştirmeyen kullanıcılar için stok MT7921 desteği gelecek sürümlerde eklenecektir.

### Sorumluluk Reddi
Bu bir topluluk projesidir, herhangi bir garanti verilmeksizin olduğu gibi sunulur. Donanımınızdan ve verilerinizden siz sorumlusunuz. macOS, Apple Inc.'in ticari markasıdır; kullanımınızın Apple'ın lisans koşullarına uygun olduğundan emin olun.

### Lisans
Bu repo için yazılan yapılandırma dosyaları MIT Lisansı ile yayınlanmıştır. Üçüncü taraf bileşenler (OpenCore, Acidanthera kext'leri, VoodooI2C, VoodooHDA, `MaLd0n.aml` ACPI yaması vb.) kendi lisanslarına tabidir.

### Teşekkürler
* [Acidanthera](https://github.com/acidanthera): OpenCore ve temel kext'ler (`Lilu`, `VirtualSMC`, `WhateverGreen` vb.).
* [OpenIntelWireless](https://github.com/OpenIntelWireless): `AirportItlwm` ve Intel Bluetooth kext'leri.
* [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) ve VoodooHDA geliştiricileri.
* Olarila (`MaLd0n`): Tek parça ACPI yaması.
