# Build: Samsung Galaxy S25 Ultra (S25 Ultra)

> This document is a **build/flash plan scaffold**. Android/LineageOS cannot be built for a device using only “S25 Ultra” + serial—what’s required is the **device codename / model (SM-xxxx)** and the **correct ROM branch (e.g., LineageOS 23.2 / Android 15)**.

## 1) What you must collect from the phone (device identification)
Run on the phone (or via ADB):

```sh
adb shell getprop ro.product.model
adb shell getprop ro.product.device
adb shell getprop ro.product.name
adb shell getprop ro.build.fingerprint
adb shell getprop ro.product.manufacturer
```

Record results here:
- model:
- device (codename):
- name:
- manufacturer:
- build fingerprint:

## 2) Confirm the build target (ROM branch)
Choose one:
- **LineageOS X.Y** (document what X.Y and whether it’s lineage-XX.XX)
- **AOSP build** (document tag/branch)

## 3) Repo basics (LineageOS)
From this repo’s `README.mkdn`, the typical source init/sync is:

```sh
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
repo sync
```

> Then, you must add the **S25 Ultra device tree**, **vendor tree**, and **kernel** tree for your specific codename/SoC.

## 4) Bring-up inputs you need for a successful build
You (or this repo) must have:
- `device/<vendor>/<codename>/` (device tree)
- `vendor/<vendor>/<codename>/` (vendor blobs + BoardConfig / proprietary integration)
- `kernel/<vendor>/<kernel>` (kernel source) OR a supported prebuilts flow
- `common device overlays/config` as required

## 5) Typical build commands (after trees are present)
Once the device trees exist and you’ve run `source build/envsetup.sh`:

```sh
lunch <product_name>-userdebug
mka -j$(nproc) bacon
```

Expected artifacts:
- `out/target/product/<product_name>/boot.img` (and/or `vendor_boot.img`)
- `system.img`, `product.img` (layout varies by Android version)
- `super.img` (if required)

## 6) Flashing (high-level)
Flashing method depends on device partitioning and bootloader state:
- OEM unlock / flashing prerequisites
- A/B or dynamic partitions
- Whether `fastbootd` is required

## 7) “Build outputs for AI-native ROM”
You generally want these built as part of ROM output:
- CPU/GPU/NNAPI stack configuration
- Power/performance HAL defaults
- Optional: bundled AI app/service (if you implement one)

## 8) Next actions in this repo
Once you provide the device properties (Section 1) and your chosen ROM branch (Section 2):
- Update this doc with the correct `lunch` target/product name
- Add a “what trees to include” section specific to your codename

