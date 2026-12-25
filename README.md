# TWRP device tree for Moto G Power 2025 (`vegas`)

TWRP (vendor_boot recovery) for **Motorola Moto G Power 2025** (codename `vegas`, XT2515-1 / retus), MediaTek **MT6835** (Dimensity 6300).

This fork is based on the `Vegas` branch work from [crabcakes97/moto_G_Play_2026_TWRP](https://github.com/crabcakes97/moto_G_Play_2026_TWRP), which itself is based on the Moto G 5G 2025 (`kansas`) TWRP tree.

## Device

| | |
| ---: | :--- |
| Codename | `vegas` |
| Model | Moto G Power 2025 (XT2515-1) |
| SoC | MediaTek MT6835 |
| GPU | Mali-G57 MC2 |
| Display | 1080 x 2388 |
| Android | 16 (stock tested: `W1VES36H.10-12-9-24`) |
| Boot image | v4 / `vendor_boot` recovery, A/B |
| Encryption | FBEv2 (Trustonic keymint/gatekeeper) |

## Status

Working (tested on slot B):

- [x] ADB
- [x] Display
- [x] Touchscreen (NovaTek / ILITEK panel variants)
- [x] /data decryption (FBE, pattern/PIN)
- [x] Fastbootd
- [x] MTP
- [x] Sideload
- [x] USB
- [x] Vibrator
- [ ] Flashlight
- [ ] Backup/restore fully validated
- [ ] All reboot paths fully validated

Notes:

- This device does **not** support `fastboot boot`. Test by flashing.
- TWRP is built as `vendor_boot`. Enter it with **recovery mode** (`fastboot reboot recovery`), not normal boot.
- Normal boot on a slot with TWRP `vendor_boot` + stock `init_boot`/boot will not boot Android.

## Build

```sh
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
repo sync -j$(nproc --all)

# put this tree at:
# <twrp-source>/device/motorola/vegas

source build/envsetup.sh
lunch twrp_vegas-eng
mka vendorbootimage -j$(nproc --all)
```

Output:

```text
out/target/product/vegas/vendor_boot.img
```

## Safe test flash (slot B)

Keep slot A stock/rooted. Flash only `vendor_boot_b`:

```sh
fastboot flash vendor_boot_b vendor_boot.img
fastboot --set-active=b
fastboot reboot recovery
```

To return to Android on slot A:

```sh
fastboot --set-active=a
fastboot reboot
```

Restore stock B vendor_boot if needed:

```sh
fastboot flash vendor_boot_b /path/to/stock/vendor_boot.img
```

Do not flash older-ARB images. Do not touch `super`, `userdata`, `preloader`, `lk`, `gpt`, or slot A partitions.

## Credits

- [crabcakes97/moto_G_Play_2026_TWRP](https://github.com/crabcakes97/moto_G_Play_2026_TWRP) (Vegas/nevada/kansas family work)
- [evoxdl/android_device_motorola_kansas_twrp](https://github.com/evoxdl/android_device_motorola_kansas_twrp) (kansas base)
- [@Dip184](https://github.com/Dip184) (decryption guide)
- [@koaaN](https://github.com/koaaN) (SPL sync script)
- [@perilouspike](https://github.com/perilouspike) (base tree)
- TeamWin Recovery Project
