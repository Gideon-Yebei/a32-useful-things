# SM-A325F Patched `vbmeta` (DYB2 — BIT C / 12)

Patched `vbmeta.img` (Android Verified Boot 2.0) for **Samsung Galaxy A32 4G (`SM-A325F` / `SM-A325F/DS`)** extracted from Android 13 One UI 5.1 firmware **`A325FXXSCDYB2` (BIT C / 12)**.

## Files in This Folder

* `vbmeta_disabled_sm-a325f_dyb2.tar` — Ready-to-flash Odin archive containing the patched `vbmeta.img` (`8128` bytes, `ustar` format).

## What Was Modified

The AVB header `flags` field at offset `120–123` (32-bit big-endian integer) was patched by setting byte **`123` (`0x7B`)** from `0x00` to **`0x03`** (`0x01 | 0x02`):

* **`0x01` (Bit 0) — `AVB_VBMETA_IMAGE_FLAGS_HASHTREE_DISABLED`:** Disables dm-verity block-level hash checking on read-only partitions (`system`, `vendor`, `product`, etc.).
* **`0x02` (Bit 1) — `AVB_VBMETA_IMAGE_FLAGS_VERIFICATION_DISABLED`:** Disables cryptographic signature verification on chained partitions (`boot`, `recovery`, `dtbo`, etc.).

No other bytes were modified. This allows booting custom recoveries (e.g., TWRP), rooted `boot.img` images (Magisk/KernelSU), and modified system/vendor partitions without AVB blocking startup.

---

## How to Flash

> **Note:** Your bootloader must be unlocked before flashing a patched `vbmeta.img`.

### Option A: Flash via `odin4` (Download Mode)

```bash
odin4 -b vbmeta_disabled_sm-a325f_dyb2.tar
```

### Option B: Flash via `dd` (TWRP / Root Shell)

If Download Mode rejects the image with a signature error, flash the extracted `vbmeta.img` directly to the `vbmeta` partition:

```bash
tar -xf vbmeta_disabled_sm-a325f_dyb2.tar vbmeta.img
adb push vbmeta.img /tmp/vbmeta.img
adb shell dd if=/tmp/vbmeta.img of=/dev/block/by-name/vbmeta
adb shell sync
adb reboot
```

### Revert to Stock (If Needed)

Extract `vbmeta.img.lz4` from your stock `BL_A325FXXSCDYB2_*.tar.md5`, decompress it with `lz4 -d`, and flash it via `odin4` or `dd` to `/dev/block/by-name/vbmeta`.

---

## How to Rebuild `vbmeta_disabled_sm-a325f_dyb2.tar`

### 1. Extract and Decompress from Stock `BL` Firmware

```bash
mkdir -p vbmeta_work && cd vbmeta_work

tar -xf /path/to/BL_A325FXXSCDYB2_*.tar.md5 vbmeta.img.lz4
lz4 -d vbmeta.img.lz4 vbmeta_stock.img
```

Confirm `vbmeta_stock.img` decoded to `8128` bytes.

### 2. Patch AVB Flags Byte (`0x7B`) to `0x03`

```bash
cp vbmeta_stock.img vbmeta_disabled.img

python3 -c '
with open("vbmeta_disabled.img", "r+b") as f:
    f.seek(123)
    f.write(b"\x03")
'
```

### 3. Verify the Patch

```bash
# Confirm AVB0 magic header and flags value 00000003
python3 -c '
with open("vbmeta_disabled.img", "rb") as f:
    data = f.read(128)
print("Magic:", data[0:4], "Flags (bytes 120-123):", data[120:124].hex())
'

# Confirm only byte 124 (1-based; offset 123 / 0x7B) changed from 0 to 3
cmp -l vbmeta_stock.img vbmeta_disabled.img
```

### 4. Pack in `ustar` Format for Odin

```bash
cp vbmeta_disabled.img vbmeta.img
tar -H ustar -c vbmeta.img > vbmeta_disabled_sm-a325f_dyb2.tar
```

Check with `tar -tvf vbmeta_disabled_sm-a325f_dyb2.tar` that it contains **only** `vbmeta.img` (`8128` bytes, no `./` prefix).
