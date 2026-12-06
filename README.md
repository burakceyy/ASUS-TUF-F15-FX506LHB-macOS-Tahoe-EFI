# ASUS TUF Gaming F15 (FX506LHB) - macOS Tahoe OpenCore EFI

[English](#english) | [Türkçe](#türkçe)

---

## English

### Overview
OpenCore EFI configurations for the **ASUS TUF Gaming F15 (FX506LHB)** running **macOS Tahoe (26.7.1)**. Two variants are provided, depending on which Wi-Fi/Bluetooth card is installed in your laptop:

| Variant | Folder | Wi-Fi / Bluetooth card | Status |
| :--- | :--- | :--- | :--- |
| **AX210** | [`AX210/`](AX210) | Intel Wi-Fi 6E AX210 (upgraded card) | ✅ Tested and working |
| **MT7921** | [`MT7921/`](MT7921) | Stock MediaTek MT7921 | 🧪 Experimental |

> ⚠️ These EFIs are built for my exact hardware. Read this README fully before using them and always keep a backup of your current EFI.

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
| **Wi-Fi (AX210 variant)** | Intel Wi-Fi 6E AX210 (`AirportItlwm`) | ✅ Working |
| **Bluetooth (AX210 variant)** | Intel AX210 (`BlueToolFixup` + `IntelBluetoothFirmware` + `IntelBTPatcher`) | ⚠️ Partial / Limited |
| **Wi-Fi (MT7921 variant)** | MediaTek MT7921 (`AirportMtkWlan`) | 🧪 Experimental |
| **Bluetooth (MT7921 variant)** | MediaTek MT7921 (`AirportMtkBtFw` + `AirportMtkBtPatcher`) | 🧪 Experimental |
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

#### Boot args

Common to both variants:

```
-v watchdog=0 igfxonln=1 agdpmod=vit9696 -vi2c-force-polling -igfxblr -igfxblt -igfxbls -wegnoegpu
```

| Variant | Additional boot args |
| :--- | :--- |
| **AX210** | `itlwm_he=1 -btlfxbeta` |
| **MT7921** | `bt_pcie_srs=1 bt-transport-override=0` |

| Argument | Purpose |
| :--- | :--- |
| `-v` | Verbose boot output (kept on purpose so you can read the boot log) |
| `watchdog=0` | Disables the macOS kernel watchdog (workaround against watchdog panics) |
| `igfxonln=1` | Forces the internal display to be treated as online |
| `agdpmod=vit9696` | Disables the AGDP board-id check; inherited from the base config and may be unnecessary with the dGPU disabled |
| `-vi2c-force-polling` | Runs VoodooI2C in polling mode (needed for a working trackpad) |
| `-igfxblr` `-igfxblt` `-igfxbls` | WhateverGreen backlight-related options |
| `-wegnoegpu` | Disables the NVIDIA dGPU |
| `itlwm_he=1` | AX210 only: enables Wi-Fi 6 (HE) support in `AirportItlwm` |
| `-btlfxbeta` | AX210 only: enables the `BlueToolFixup` beta behavior needed on Tahoe |
| `bt_pcie_srs=1` `bt-transport-override=0` | MT7921 only: required by the `AirportMtkBt*` kexts for the full Bluetooth/Continuity discovery |

### Kexts Used

| Purpose | Kexts |
| :--- | :--- |
| Core | `Lilu`, `VirtualSMC` (+ `SMCProcessor`, `SMCBatteryManager`), `WhateverGreen`, `RestrictEvents`, `CpuTscSync`, `ECEnabler`, `NVMeFix`, `BrightnessKeys` |
| Input | `VoodooPS2Controller`, `VoodooI2C` (+ `VoodooGPIO`, `VoodooI2CServices`), `VoodooI2CHID`, `VoodooInput` |
| Ethernet | `RealtekRTL8111` |
| Audio | `VoodooHDA` (`AppleALC` is present but disabled) |
| USB | `USBToolBox`, `UTBMap` |
| **AX210 only** | `AirportItlwm`, `BlueToolFixup`, `IntelBluetoothFirmware`, `IntelBTPatcher` |
| **MT7921 only** | `AirportMtkWlan`, `AirportMtkBtFw`, `AirportMtkBtPatcher` |

Exact kext versions are listed in each release's notes.

### MT7921 Variant Notes (Experimental)

* **Kext order (Kernel → Add):** `Lilu` first, then `AirportMtkWlan`, `AirportMtkBtFw`, `AirportMtkBtPatcher` (firmware loader before the patcher).
* **`AirportMtkWlan`:** `MinKernel` = `25.0.0`, `MaxKernel` = `25.99.99` (Tahoe build only; the Sequoia build will not attach on Tahoe). `Kernel > Quirks > DisableIoMapper` must be `true` (already set).
* **`BlueToolFixup`** must **not** be loaded in this variant; its job is handled by `AirportMtkBtPatcher`.
* Do not load `AirportItlwm`, `IntelBluetoothFirmware`, `IntelBTPatcher` or any other Wi-Fi/Bluetooth driver for this card.
* Make sure no SSDT hides or disables the Wi-Fi device; the card must expose its native `0x14C3` vendor ID.
* The feature set (Wi-Fi 6/HE, AirDrop, Continuity) depends on the `AirportMtkWlan` release you use. Check its own README, and note that this EFI's MT7921 variant has not been fully verified yet.
* A boot failure with the Full Suite package on Tahoe has been reported upstream ([Arxusion/AirportMtkWlan#46](https://github.com/Arxusion/AirportMtkWlan/issues/46)). Keep a working EFI on a USB stick before trying.

### Working & Non-Working Features

#### ✅ Working
* **Graphics & Display:** Intel UHD 630 full hardware acceleration, brightness control, and brightness shortcut keys.
* **Networking:** Gigabit Ethernet (`RealtekRTL8111`) and Wi-Fi on the AX210 variant (`AirportItlwm`).
* **Input & Keyboard:** Trackpad with gestures (`-vi2c-force-polling`), keyboard backlighting, and function/shortcut keys.
* **Power & Battery:** Accurate battery indicator (`SMCBatteryManager`), CPU power management, and smooth **Sleep / Wake**.
* **Audio & USB:** Audio output via `VoodooHDA`, built-in microphone, and mapped USB ports (`USBToolBox` + `UTBMap`).

#### ⚠️ Partially Working
* **Bluetooth (AX210):** Basic functionality works, though some macOS continuity/handoff features may be unstable.
* **Webcam:** Works in apps, but the image appears slightly dark.

#### 🧪 Experimental
* **MT7921 Wi-Fi & Bluetooth:** Configured but not yet fully verified. Please report your results via Issues.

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
This repository only provides the EFI folders. If you are new to Hackintosh, follow the [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) to create the installer and install macOS first, then use the EFI variant that matches your card as a base.

### Post-Installation (Mandatory!)
1. **Generate Unique SMBIOS Serials:**
   * The `PlatformInfo > Generic` fields in `config.plist` are intentionally left empty. **Do not** boot with someone else's serial, it will cause iMessage/FaceTime/iCloud conflicts.
   * Download [GenSMBIOS](https://github.com/corpnewt/gensmbios) and generate serial numbers for **`MacBookPro16,2`**.
   * Open `EFI/OC/config.plist` with [ProperTree](https://github.com/corpnewt/propertree) or OpenCore Configurator and fill in `PlatformInfo > Generic` (`SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM`).
2. **Reset NVRAM** on first boot from the OpenCore boot picker.

### Disclaimer
This is a community project provided as-is, without any warranty. You are responsible for your own hardware and data. macOS is a trademark of Apple Inc.; make sure your use complies with Apple's license terms.

### License
The configuration files written for this repository are released under the MIT License. Third-party components (OpenCore, Acidanthera kexts, VoodooI2C, VoodooHDA, `AirportMtkWlan` and `AirportMtkBt*` (GPL), the `MaLd0n.aml` ACPI patch, etc.) remain under their own licenses. MediaTek firmware blobs embedded in the Bluetooth kexts have their own redistribution terms.

### Credits
* [Acidanthera](https://github.com/acidanthera) for OpenCore and core kexts (`Lilu`, `VirtualSMC`, `WhateverGreen`, etc.).
* [OpenIntelWireless](https://github.com/OpenIntelWireless) for `AirportItlwm` and Intel Bluetooth kexts.
* [Arxusion](https://github.com/Arxusion/AirportMtkWlan), [laobamac](https://github.com/laobamac/SimpleMtkBtFw) and contributors for the MediaTek MT7921 Wi-Fi/Bluetooth drivers.
* [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) & VoodooHDA developers.
* Olarila (`MaLd0n`) for the monolithic ACPI patch.

---

## Türkçe

### Genel Bakış
**macOS Tahoe (26.7.1)** çalıştıran **ASUS TUF Gaming F15 (FX506LHB)** için OpenCore EFI yapılandırmaları. Laptopunuzdaki Wi-Fi/Bluetooth kartına göre iki varyant sunulur:

| Varyant | Klasör | Wi-Fi / Bluetooth kartı | Durum |
| :--- | :--- | :--- | :--- |
| **AX210** | [`AX210/`](AX210) | Intel Wi-Fi 6E AX210 (yükseltilmiş kart) | ✅ Test edildi, çalışıyor |
| **MT7921** | [`MT7921/`](MT7921) | Stok MediaTek MT7921 | 🧪 Deneysel |

> ⚠️ Bu EFI'ler birebir kendi donanımım için hazırlandı. Kullanmadan önce README'nin tamamını okuyun ve mevcut EFI'nizin yedeğini mutlaka alın.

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
| **Wi-Fi (AX210 varyantı)** | Intel Wi-Fi 6E AX210 (`AirportItlwm`) | ✅ Çalışıyor |
| **Bluetooth (AX210 varyantı)** | Intel AX210 (`BlueToolFixup` + `IntelBluetoothFirmware` + `IntelBTPatcher`) | ⚠️ Kısmen Çalışıyor |
| **Wi-Fi (MT7921 varyantı)** | MediaTek MT7921 (`AirportMtkWlan`) | 🧪 Deneysel |
| **Bluetooth (MT7921 varyantı)** | MediaTek MT7921 (`AirportMtkBtFw` + `AirportMtkBtPatcher`) | 🧪 Deneysel |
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

#### Boot argümanları

İki varyant için ortak:

```
-v watchdog=0 igfxonln=1 agdpmod=vit9696 -vi2c-force-polling -igfxblr -igfxblt -igfxbls -wegnoegpu
```

| Varyant | Ek boot argümanları |
| :--- | :--- |
| **AX210** | `itlwm_he=1 -btlfxbeta` |
| **MT7921** | `bt_pcie_srs=1 bt-transport-override=0` |

| Argüman | Amaç |
| :--- | :--- |
| `-v` | Ayrıntılı (verbose) açılış çıktısı (açılış log'unu okuyabilmeniz için bilerek açık bırakıldı) |
| `watchdog=0` | macOS kernel watchdog'unu kapatır (watchdog kaynaklı panic'lere karşı çözüm) |
| `igfxonln=1` | Dahili ekranın çevrimiçi sayılmasını zorlar |
| `agdpmod=vit9696` | AGDP board-id kontrolünü devre dışı bırakır; temel config'ten miras kalmıştır, dGPU kapalıyken gereksiz olabilir |
| `-vi2c-force-polling` | VoodooI2C'yi polling modunda çalıştırır (touchpad için gerekli) |
| `-igfxblr` `-igfxblt` `-igfxbls` | WhateverGreen'in parlaklık (backlight) ile ilgili seçenekleri |
| `-wegnoegpu` | NVIDIA dGPU'yu devre dışı bırakır |
| `itlwm_he=1` | Yalnızca AX210: `AirportItlwm` içinde Wi-Fi 6 (HE) desteğini açar |
| `-btlfxbeta` | Yalnızca AX210: Tahoe'da gereken `BlueToolFixup` beta davranışını açar |
| `bt_pcie_srs=1` `bt-transport-override=0` | Yalnızca MT7921: `AirportMtkBt*` kext'lerinin tam Bluetooth/Continuity keşfi için gerektirdiği argümanlar |

### Kullanılan Kext'ler

| Amaç | Kext'ler |
| :--- | :--- |
| Temel | `Lilu`, `VirtualSMC` (+ `SMCProcessor`, `SMCBatteryManager`), `WhateverGreen`, `RestrictEvents`, `CpuTscSync`, `ECEnabler`, `NVMeFix`, `BrightnessKeys` |
| Giriş | `VoodooPS2Controller`, `VoodooI2C` (+ `VoodooGPIO`, `VoodooI2CServices`), `VoodooI2CHID`, `VoodooInput` |
| Ethernet | `RealtekRTL8111` |
| Ses | `VoodooHDA` (`AppleALC` mevcut ama devre dışı) |
| USB | `USBToolBox`, `UTBMap` |
| **Yalnızca AX210** | `AirportItlwm`, `BlueToolFixup`, `IntelBluetoothFirmware`, `IntelBTPatcher` |
| **Yalnızca MT7921** | `AirportMtkWlan`, `AirportMtkBtFw`, `AirportMtkBtPatcher` |

Kext sürümleri her sürümün (release) notlarında belirtilir.

### MT7921 Varyantı Notları (Deneysel)

* **Kext sırası (Kernel → Add):** Önce `Lilu`, ardından `AirportMtkWlan`, `AirportMtkBtFw`, `AirportMtkBtPatcher` (firmware yükleyici patcher'dan önce).
* **`AirportMtkWlan`:** `MinKernel` = `25.0.0`, `MaxKernel` = `25.99.99` (yalnızca Tahoe build'i; Sequoia build'i Tahoe'da çalışmaz). `Kernel > Quirks > DisableIoMapper` `true` olmalı (zaten ayarlı).
* Bu varyantta **`BlueToolFixup` yüklenmemelidir**; görevini `AirportMtkBtPatcher` üstlenir.
* Bu kart için `AirportItlwm`, `IntelBluetoothFirmware`, `IntelBTPatcher` veya başka bir Wi-Fi/Bluetooth sürücüsü yüklemeyin.
* Wi-Fi aygıtını gizleyen/devre dışı bırakan bir SSDT olmadığından emin olun; kart yerel `0x14C3` vendor ID'sini göstermelidir.
* Özellik seti (Wi-Fi 6/HE, AirDrop, Continuity) kullandığınız `AirportMtkWlan` sürümüne bağlıdır. Kendi README'sine bakın; bu EFI'nin MT7921 varyantının henüz tam olarak doğrulanmadığını unutmayın.
* Upstream'de Tahoe üzerinde Full Suite paketiyle bir açılış hatası bildirilmiştir ([Arxusion/AirportMtkWlan#46](https://github.com/Arxusion/AirportMtkWlan/issues/46)). Denemeden önce USB'de çalışan bir EFI bulundurun.

### Çalışan ve Çalışmayan Özellikler

#### ✅ Çalışanlar
* **Grafik ve Ekran:** Intel UHD 630 tam donanım hızlandırma, parlaklık ayarı ve parlaklık kısayol tuşları.
* **Ağ Bağlantısı:** Gigabit Ethernet (`RealtekRTL8111`) ve AX210 varyantında Wi-Fi (`AirportItlwm`).
* **Giriş ve Klavye:** Çoklu dokunmatik touchpad hareketleri (`-vi2c-force-polling`), klavye arka aydınlatması ve kısayol tuşları.
* **Güç ve Pil:** Doğru pil göstergesi (`SMCBatteryManager`), işlemci güç yönetimi ve sorunsuz **Uyku / Uyanma (Sleep/Wake)**.
* **Ses ve USB:** `VoodooHDA` üzerinden ses çıkışı, dahili mikrofon ve haritalanmış USB portları (`USBToolBox` + `UTBMap`).

#### ⚠️ Kısmen Çalışanlar
* **Bluetooth (AX210):** Temel bağlantılar çalışmaktadır ancak tüm özellikler tam kararlı değildir.
* **Kamera:** Çalışmaktadır ancak görüntü biraz karanlık görünmektedir.

#### 🧪 Deneysel
* **MT7921 Wi-Fi ve Bluetooth:** Yapılandırıldı ancak henüz tam olarak doğrulanmadı. Sonuçlarınızı Issues üzerinden paylaşabilirsiniz.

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
Bu repo yalnızca EFI klasörlerini sağlar. Hackintosh'a yeniyseniz önce [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) rehberini izleyerek kurulum medyasını hazırlayın ve macOS'u kurun, ardından kartınıza uygun EFI varyantını temel olarak kullanın.

### Kurulum Sonrası Adımlar (Zorunlu!)
1. **Kendi SMBIOS Seri Numaralarınızı Üretin:**
   * `config.plist` içindeki `PlatformInfo > Generic` alanları bilerek boş bırakılmıştır. Başkasının seri numarasıyla **açmayın**, iMessage/FaceTime/iCloud'da çakışmalara yol açar.
   * [GenSMBIOS](https://github.com/corpnewt/gensmbios) aracını indirin ve **`MacBookPro16,2`** modeli için yeni seri numaraları üretin.
   * `EFI/OC/config.plist` dosyasını [ProperTree](https://github.com/corpnewt/propertree) veya OpenCore Configurator ile açıp `PlatformInfo > Generic` altındaki `SystemSerialNumber`, `MLB`, `SystemUUID` ve `ROM` alanlarını kendi bilgilerinizle doldurun.
2. İlk açılışta OpenCore menüsünden mutlaka **Reset NVRAM** yapın.

### Sorumluluk Reddi
Bu bir topluluk projesidir, herhangi bir garanti verilmeksizin olduğu gibi sunulur. Donanımınızdan ve verilerinizden siz sorumlusunuz. macOS, Apple Inc.'in ticari markasıdır; kullanımınızın Apple'ın lisans koşullarına uygun olduğundan emin olun.

### Lisans
Bu repo için yazılan yapılandırma dosyaları MIT Lisansı ile yayınlanmıştır. Üçüncü taraf bileşenler (OpenCore, Acidanthera kext'leri, VoodooI2C, VoodooHDA, `AirportMtkWlan` ve `AirportMtkBt*` (GPL), `MaLd0n.aml` ACPI yaması vb.) kendi lisanslarına tabidir. Bluetooth kext'lerine gömülü MediaTek firmware dosyalarının kendi yeniden dağıtım koşulları vardır.

### Teşekkürler
* [Acidanthera](https://github.com/acidanthera): OpenCore ve temel kext'ler (`Lilu`, `VirtualSMC`, `WhateverGreen` vb.).
* [OpenIntelWireless](https://github.com/OpenIntelWireless): `AirportItlwm` ve Intel Bluetooth kext'leri.
* [Arxusion](https://github.com/Arxusion/AirportMtkWlan), [laobamac](https://github.com/laobamac/SimpleMtkBtFw) ve katkıda bulunanlar: MediaTek MT7921 Wi-Fi/Bluetooth sürücüleri.
* [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) ve VoodooHDA geliştiricileri.
* Olarila (`MaLd0n`): Tek parça ACPI yaması.
