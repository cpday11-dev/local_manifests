# cpday11-dev Local Manifests

Multi-ROM local manifests for **Coolpad CPDAY11 (`MT6789`)**.

Each ROM port has its own XML manifest so multiple operating systems can coexist cleanly:
- `pixelos-17-qpr2.xml`: **PixelOS 17.2 (Android 17 QPR2)**

## Build Complete PixelOS 17.2 ROM From Scratch

```bash
# 1. Sync PixelOS 17 QPR2 + cpday11-dev local manifest
mkdir -p pixelos && cd pixelos
repo init -u https://github.com/PixelOS-AOSP/android_manifest.git -b seventeen-qpr2 --git-lfs
curl -fsSL --create-dirs -o .repo/local_manifests/pixelos-17-qpr2.xml \
  https://raw.githubusercontent.com/cpday11-dev/local_manifests/main/pixelos-17-qpr2.xml
repo sync -c --no-clone-bundle --no-tags -j$(nproc)

# 2. Apply required source patches
./device/coolpad/cpday11/patches/apply-patches.sh .

# 3. Export ccache and build complete signed A/B OTA package (all 14 partitions)
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
export CCACHE_DIR="$PWD/../.ccache"
source build/envsetup.sh
lunch custom_cpday11-cp4a-userdebug
m pixelos
```

## Rebuild Kernel From Source (Optional)
Coolpad CPDAY11 uses a pinned GKI `6.12` kernel (`KMI_GENERATION=6`) built via AOSP Kleaf/Bazel in a separate workspace (since Kleaf's top-level layout conflicts with the Android ROM tree). See [`cpday11-dev/kernel_manifest`](https://github.com/cpday11-dev/kernel_manifest) to rebuild `Image` and `system_dlkm/*.ko` from scratch and export them to `device/coolpad/cpday11-kernel`.

Full documentation: [`cpday11-dev/docs`](https://github.com/cpday11-dev/docs/blob/main/build.md).
