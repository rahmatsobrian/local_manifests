# Local Manifests — Xiaomi Redmi 5 Plus (`vince`) for ArrowOS-HK 13.1 EXT

Repository ini berisi file manifest fokus (`vince_arrowhk.xml`) untuk membangun **ArrowOS-HK 13.1 EXT (Android 13, Pure AOSP base)** dengan **Linux Kernel 4.19** untuk **Xiaomi Redmi 5 Plus (`vince`)**.

## Komponen di `vince_arrowhk.xml`
- **Device Tree:** `rahmatsobrian/android_device_xiaomi_vince_arrowhk` (`arrow-13.1_ext`)
- **Camera Tree:** `Project-Nightcord/android_device_xiaomi_vince_camera` (`main`)
- **Common Tree:** `rahmatsobrian/android_device_xiaomi_mithorium-common_arrowhk` (`arrow-13.1_ext`)
- **Vendor Blobs:** `proprietary_vendor_xiaomi_vince`, `mithorium-common`, `mithorium-common-graphics`, `mithorium-common-4.19`
- **Kernel 4.19:** `imren0x/android_kernel_qcom_msm8953` + devicetree + `wlan_prima` + `xiaomi-titanium` + `audio-legacy`
- **Hardware HALs:** `hardware/mithorium/*` (audio, display, media)

> Catatan: Jika ingin memakai fork kernel sendiri (`rahmatsobrian/msm-4.19`), ubah entry `kernel/xiaomi/msm8953` di `vince_arrowhk.xml`.

## Cara Build
```bash
mkdir -p ~/arrow-ext && cd ~/arrow-ext
repo init -u https://github.com/ArrowOS-HK/android_manifest.git -b arrow-13.1_ext --git-lfs

mkdir -p .repo/local_manifests
curl -o .repo/local_manifests/vince_arrowhk.xml https://raw.githubusercontent.com/rahmatsobrian/local_manifests/main/vince_arrowhk.xml

repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags

source build/envsetup.sh
lunch arrow_vince-userdebug
mka bacon
```
