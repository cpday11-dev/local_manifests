# cpday11-dev Local Manifests

One manifest XML per ROM port for **Coolpad CPDAY11** (`MT6789`).

## Available Manifests
- `pixelos-17-qpr2.xml` — PixelOS 17 QPR2 (`seventeen-qpr2`)

## Usage (PixelOS 17 QPR2)
```bash
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/cpday11-dev/local_manifests/main/pixelos-17-qpr2.xml \
  -o .repo/local_manifests/cpday11.xml
repo sync -c --no-clone-bundle --no-tags -j$(nproc)
./device/coolpad/cpday11/patches/apply-patches.sh .
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
export CCACHE_DIR=/path/to/.ccache
source build/envsetup.sh
lunch custom_cpday11-cp4a-userdebug
m systemimage systemextimage productimage initbootimage out/target/product/cpday11/ramdisk-recovery.img sepolicy.recovery recovery_sepolicy.cil
```
