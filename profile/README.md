# HC600S / SP-HC600S — LineageOS 18.1 port (unofficial)

<img width="382" alt="image" align=right src="https://github.com/user-attachments/assets/db697b7a-aabc-4832-b858-2ab433c6a235" />

> [!tip]
> Docs: https://www.sunpn.cn/static/upload/file/20240111/1704933243934164.pdf

Independent community project porting **LineageOS 18.1 (Android 11)** to
the **HC600S** 4.0-inch MT6762 industrial handheld (Sunpn / 讯鹏科技
catalogue name: **SP-HC600S**), keeping the stock vendor partition.

> Unofficial. Not an official LineageOS, Google, MediaTek, Sunpn or
> Xlioniote product; no endorsement is claimed. **No prebuilt ROM images
> are distributed** (OEM binaries are not redistributable and the stock
> kernel has no public source). Flashing can brick your device.

## What works today

Tested on one 2023 Android 11 unit, build `18.1-20261231-UNOFFICIAL-hc600s`
(`super_new6`), SELinux Enforcing:

| Area | Result |
|---|---|
| Boot, display, touch, physical keys | **Working** |
| Barcode scanner (NLS-N1) via `HCKeyboardHelper` broadcasts | **Working** (no on-screen text injection yet) |
| Wi-Fi (2.4/5 GHz), Bluetooth, audio, rear camera, accelerometer, vibrator | **Working** |
| NFC (NCI stack, `NfcNci`) | Service/HAL working; **physical card tap not verified** |
| SIM / RIL | SIM detected + LTE signal measured; calls/SMS/data/VoLTE **not verified** |
| GNSS | Starts; **outdoor fix not verified** |
| TF card | FAT32/vfat works; **exFAT not supported** (stock kernel limit) |
| **OTA / system updates** | **Not supported** — manual rebuild + reflash only |
| Lineage recovery fastbootd | Cannot see logical partitions; flash from **bootloader fastboot** |
| Slot `b` | Not bootable (slot `a` only) |

Full evidence and open items: [`hc600s-docs/TEST-MATRIX.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/TEST-MATRIX.md).
Naming sources, vendor evidence and verified specs (including the
battery-reading discrepancy): [`hc600s-docs/DEVICE-IDENTITY.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/DEVICE-IDENTITY.md).

## Repositories

| Repo | Contents |
|---|---|
| [`android_device_hc_hc600s`](https://github.com/hc600s-dev/android_device_hc_hc600s) | LineageOS 18.1 device tree (`device/hc/hc600s`), extraction helpers, no OEM binaries |
| [`hc600s-tools`](https://github.com/hc600s-dev/hc600s-tools) | `extract_super.py`, build/package scripts, scanner-key patch, `check-release.py`, `gpsprobe/` |
| [`hc600s-docs`](https://github.com/hc600s-dev/hc600s-docs) | Build/flash/test guides, identity + hardware evidence, Phase 1–6 analysis, kernel research |
| [Releases](https://github.com/hc600s-dev/android_device_hc_hc600s/releases/tag/v1.0.1) | Source archive `hc600s-v1.0.1-source.tar.gz` + `SHA256SUMS` (no binaries) |
| [123pan mirror](https://1644411.share.123pan.cn/123pan/7bLA-ljDa3) | Same open-source snapshot and docs (no binaries) |

## Build and flash (short form)

```bash
# 1. LineageOS 18.1 tree + device tree
mkdir -p ~/android/lineage && cd ~/android/lineage
repo init --depth=1 -u https://github.com/LineageOS/android.git -b lineage-18.1
repo sync -c --no-clone-bundle --no-tags -j"$(nproc)"
git clone https://github.com/hc600s-dev/android_device_hc_hc600s device/hc/hc600s
git clone https://github.com/hc600s-dev/hc600s-tools ~/hc600s-tools

# 2. Extract OEM files from YOUR OWN stock device / firmware
cd device/hc/hc600s
python3 extract-prebuilts.py --boot /path/to/stock/boot_a.img --dtbo /path/to/stock/dtbo_a.img
./extract-files.sh --from-stock-tree /path/to/extracted-stock-tree   # or --adb on stock

# 3. Patch, build, package super with your stock vendor_a
cd ~/android/lineage
git apply ~/hc600s-tools/patches/0001-hc600s-scan-keycodes-and-broadcast.patch
LINEAGE_DIR=~/android/lineage bash ~/hc600s-tools/build-lineage-wsl.sh
VENDOR_RAW=/path/to/stock/vendor_a.img bash ~/hc600s-tools/make-super-wsl.sh hc600s

# 4. Flash from BOOTLOADER fastboot (not fastbootd, not Lineage recovery)
fastboot flash vbmeta_a vbmeta_disabled.img          # flags 3, size 8388608
fastboot flash vbmeta_system_a vbmeta_disabled.img   # never vbmeta_vendor_a
fastboot flash boot_a boot_padded.img                # zeros to 33,554,432 bytes
fastboot flash super ~/hc600s-scan/hc600s_sparse.img # ~90 s
fastboot -w && fastboot reboot
```

Read [`BUILDING.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/BUILDING.md)
and [`FLASHING.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/FLASHING.md)
before flashing: keep your own full stock backup, never flash
`preloader`/`lk`/`tee`/`md1img`/`nvram`/`nvdata`/`persist`/`proinfo`/
`expdb`/`sec1`/`otp`/`frp`/`seccfg`, and note that rollback needs your
stock images and cannot re-lock the bootloader.

## Start here

- [`DEVICE-IDENTITY.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/DEVICE-IDENTITY.md) — HC600S vs SP-HC600S naming, vendor sources, verified specs
- [`TEST-MATRIX.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/TEST-MATRIX.md) — per-subsystem test results and open items
- [`BUILDING.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/BUILDING.md) — full build and packaging instructions
- [`FLASHING.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/FLASHING.md) — flashing, data wipe, rollback boundaries, red lines
- [`FAQ.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/FAQ.md) — no binaries, OTA, recovery, exFAT, kernel source
- [`LICENSE-SCOPE.md`](https://github.com/hc600s-dev/hc600s-docs/blob/main/LICENSE-SCOPE.md) — licence boundaries per path

## Licensing in one line

Original code is Apache-2.0; documentation is CC-BY-4.0; kernel config
files are GPL-2.0-only; stock-derived configuration is not licensed by
this project; no OEM binaries are distributed. See each repository's
`LICENSE`/`NOTICE`/`PROVENANCE.md` and `LICENSE-SCOPE.md`.

## Contributing / reporting

Please don't paste device serial numbers, IMEI, MAC addresses, Wi-Fi SSIDs,
IP addresses, full logs or backups in issues. Before committing, run
`python3 /path/to/hc600s-tools/check-release.py --kind <device|tools|docs> .`
(CI runs the same check).
