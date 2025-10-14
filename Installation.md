Battman now provides **ONLY** TrollStore App and Jailbroken App. All other methods are unsupported and will not resulting a successful installation. This is caused by Battman's implementation where it heavily depending on iOS/macOS private APIs.
> If you really desired to sideload it with some sort of certificates or profiles, please make sure your Developer Provisioning Profile allows you to sign app with [Battman's entitlements](https://github.com/Torrekie/Battman/blob/master/Battman.entitlements). (How could it possible?)

### TrollStore (iOS 14 ~ 17.0)
If you don't have TrollStore on your device, follow guides at https://ios.cfw.guide/installing-trollstore/

1. Download latest `Battman.tipa` from our [Releases](https://github.com/Torrekie/Battman/releases/latest) page.
<img width="578" height="178" alt="image" src="https://github.com/user-attachments/assets/a74fc548-7221-49ba-a89b-c58cd4b7a458" />

2. Long hold the downloaded `Battman.tipa`, tap "Share", and choose "TrollStore"
<img width="448" height="956" alt="image" src="https://github.com/user-attachments/assets/de91a083-0e89-4802-a8ef-23b754ec3815" />

3. Press "Install" in opened TrollStore window.

### Jailbroken Install (rooted, iOS 12 ~ 14)

1. Open your package manager (Cydia, Sileo, Zebra, etc.) and install `libintl8` from your bootstrap source (Elucubratus or Procursus)
2. Download latest `com.torrekie.battman_<version>_iphoneos-arm.deb` from our [Releases](https://github.com/Torrekie/Battman/releases/latest) page. Where `<version>` is the version number of Battman, please make sure you are downloading the one with `iphoneos-arm` but not `iphoneos-arm64`.
3. Long hold the downloaded deb package, tap "Share", and choose your package manager (or Filza) to proceed installation. (or any method you preferred to install debs)

### Jailbroken Installl (rootless, iOS 15+)

1. Open your package manager (Cydia, Sileo, Zebra, etc.) and install `libintl8` from your bootstrap source (Elucubratus or Procursus)
2. Download latest `com.torrekie.battman_<version>_iphoneos-arm64.deb` from our [Releases](https://github.com/Torrekie/Battman/releases/latest) page. Where `<version>` is the version number of Battman, please make sure you are downloading the one with `iphoneos-arm64` but not `iphoneos-arm`.
3. Long hold the downloaded deb package, tap "Share", and choose your package manager (or Filza) to proceed installation. (or any method you preferred to install debs)