<div align="center">

# Redmitu UI

**A fresh breath for old Android phones.**

*Android 5 (Lollipop) custom ROM with an iOS 7-inspired look, real customization, and apps that actually make sense for older devices.*

</div>

---

## What is Redmitu UI?

**Redmitu UI** is a custom Android ROM focused on reviving older devices with a clean, fresh, nostalgic-but-usable experience.

- **iOS 7 lookalike UI** — system styling, settings, and core app visuals inspired by iOS 7
- **Custom settings & apps** — tuned for the Redmitu UI experience
- **Redmitu Store** — an app store built around older-Android-compatible apps (replacements for modern apps that dropped old devices)
- **GApps included** — Google services bundled (Play Store / Play repo integration in Redmitu Store is planned/optional)
- **Customization & fun extras** — theming and tweaks without the bloat

> Redmitu UI is the successor to **RoccoOS** (which bundled OddMarket and Forkgram Classic). Redmitu UI keeps the spirit, but ships lean: no bundled third-party apps except GApps, with **Redmitu Store** as the main app source.

## Project status

Redmitu UI is an early/solo project. The manifest and device trees are being assembled — expect rough edges.

- **Base (manifest):** LineageOS 14.1 / Android 7.1.2 trees (`cm-14.1`) are currently in this manifest; the product vision targets an Android 5 (Lollipop) iOS-7-style experience. (Base may change as device bring-up settles.)
- **Target direction:** old devices first (e.g. Sony Xperia ZR / `dogo`, rhine platform)

## Getting started (source)

You'll need the standard Android/LineageOS build environment and `repo` tool. See [Source Control Tools](https://source.android.com/setup/develop).

Initialize the manifest:

```sh
repo init -u https://github.com/RedmituUI/android.git -b main --git-lfs
repo sync -c -j$(nproc --all)
```

Build (after device tree/vendor/kernel are ready):

```sh
source build/envsetup.sh
lunch redmituui_<device>-userdebug
mka bacon
```

> Replace `<device>` with your device codename (e.g. `dogo`).

## Device bring-up (WIP)

| Device | Codename | Status |
|---|---|---|
| Sony Xperia ZR | `dogo` | WIP (device/kernel/vendor scaffolding) |
| Sony Xperia Z / ZL (rhine) | `rhine-common` | Planned base |

## Repos

- Manifest: [RedmituUI/android](https://github.com/RedmituUI/android)
- Device (dogo): [RedmituUI/android_device_sony_dogo](https://github.com/RedmituUI/android_device_sony_dogo) *(WIP)*
- Device (rhine common): [RedmituUI/android_device_sony_rhine-common](https://github.com/RedmituUI/android_device_sony_rhine-common) *(planned)*
- Kernel: [RedmituUI/android_kernel_sony_msm8974](https://github.com/RedmituUI/android_kernel_sony_msm8974) *(WIP)*
- Vendor: [RedmituUI/proprietary_vendor_sony](https://github.com/RedmituUI/proprietary_vendor_sony) *(WIP, blobs not included)*

## Disclaimer

This is a solo hobby project. Not affiliated with Apple, Google, Sony, Xiaomi, BBK, or the LineageOS team. Android is a trademark of Google LLC; iOS is a trademark of Apple Inc. “iOS 7 lookalike” refers to visual inspiration only — no Apple assets/code are included. Flashing custom ROMs can brick devices; you are responsible for your device.
