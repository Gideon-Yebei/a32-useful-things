# SM-A325F Custom `up_param` (DYB2 — BIT C / 12)

Custom `up_param_seamless_sm-a325f_dyb2.bin` for **Samsung Galaxy A32 4G (`SM-A325F` / `SM-A325F/DS`)** extracted from Android 13 One UI 5.1 firmware **`A325FXXSCDYB2` (BIT C / 12)**.

## Files in This Folder

* `up_param_seamless_sm-a325f_dyb2.bin` — Ready-to-flash custom `ustar` archive (~2.4 MB, well under the 4.0 MB partition limit).
* `up_param_extracted_dyb2.zip` — All 25 extracted `.jpg` bootloader images used to build `up_param_seamless_sm-a325f_dyb2.bin` so you can inspect or customize them yourself.

## What Was Modified

This build removes the unlocked-bootloader warning screens and creates a seamless **3-stage boot transition** with no zoom or position jump between frames:

1. **`letter.jpg`** (`1080x2400`, `components 3`) — `SAMSUNG` wordmark only (stock).
2. **`svb_orange.jpg`** & **`warning_svb.jpg`** (`1080x2400`, `components 3`) — Exact uncropped `1080x2400` copy of `logo.jpg` with the *"Powered by android"* footer masked out.
3. **`logo.jpg`** (`1080x2400`, `components 3`) — Full `SAMSUNG Galaxy` + `Secured by Knox` + *"Powered by android"* footer (stock).

* **`booting_warning.jpg`** (`936x438`, `components 3`) — Replaced with solid black (`baseline` JPEG) to hide the overlay warning text.
* **`warning.jpg`** and all other images (`download.jpg`, `lpm.jpg`, `SUD_*.jpg`, etc.) — Left untouched so Download Mode and charging screens remain readable.

---

## How to Flash (Bypass `SECURE CHECK FAIL`)

> **Important:** On `SM-A325F` Android 13 / `BIT C` bootloaders, flashing a modified `up_param_seamless_sm-a325f_dyb2.bin` through Download Mode (`Odin3`/`Odin4`) triggers **`SECURE CHECK FAIL : up_param`** because repacking strips Samsung's signature. Flash it directly via **`dd` from TWRP or an ADB root shell** instead.
> **Partition Warning:** Always target **`/dev/block/by-name/up_param`**. Never write to `/dev/block/by-name/param`.

### 1. Back Up Your Stock `up_param` Partition

```bash
adb shell dd if=/dev/block/by-name/up_param of=/tmp/up_param_stock_backup.bin
adb pull /tmp/up_param_stock_backup.bin ./
```

Verify `up_param_stock_backup.bin` is `4194304` bytes (4.0 MB).

### 2. Push and Flash `up_param_seamless_sm-a325f_dyb2.bin`

```bash
adb push up_param_seamless_sm-a325f_dyb2.bin /tmp/up_param_seamless_sm-a325f_dyb2.bin
adb shell dd if=/tmp/up_param_seamless_sm-a325f_dyb2.bin of=/dev/block/by-name/up_param
adb shell sync
adb reboot
```

Confirm `dd` completes with no errors and prints the bytes copied before rebooting.

### 3. Revert to Stock (If Needed)

```bash
adb push up_param_stock_backup.bin /tmp/up_param_stock_backup.bin
adb shell dd if=/tmp/up_param_stock_backup.bin of=/dev/block/by-name/up_param
adb shell sync
adb reboot
```

---

## How to Rebuild or Customize `up_param_seamless_sm-a325f_dyb2.bin`

### 1. Extract from Stock `BL` Firmware (or Unzip `up_param_extracted_dyb2.zip`)

```bash
mkdir -p up_param_work/extracted && cd up_param_work

# Extract and decompress from your BL_...tar.md5
tar -xf /path/to/BL_A325FXXSCDYB2_*.tar.md5 up_param_seamless_sm-a325f_dyb2.bin.lz4
lz4 -d up_param_seamless_sm-a325f_dyb2.bin.lz4 up_param_seamless_sm-a325f_dyb2.bin

# Unpack into extracted/ and make writable
cd extracted
tar -xvf ../up_param_seamless_sm-a325f_dyb2.bin
chmod +w *.jpg
```

### 2. Edit Warning Images (Match `logo.jpg` Dimensions & Channels)

Using ImageMagick (`magick`), keep every replacement a non-progressive **baseline JPEG** (`-interlace none`) and force **`-type TrueColor -colorspace sRGB`** so ImageMagick does not downgrade black/white images to 1-component grayscale.

Using the full uncropped `1080x2400` frame for `svb_orange.jpg` and `warning_svb.jpg` (instead of resizing to `936x1800` / `1080x1893`) keeps the **SAMSUNG Galaxy** logo at the exact same pixel scale and position as `logo.jpg`—so the transition appears seamless and only *"Powered by android"* shows up on the final frame.

```bash
# Mask out "Powered by android" (bottom 500px of 1080x2400) as 3-channel RGB baseline JPEG
magick logo.jpg -fill black -draw "rectangle 0,1900 1080,2400" -type TrueColor -colorspace sRGB -interlace none logo_no_android.jpg

# Match full 1080x2400 dimensions & 3 components for the two full-screen warnings
cp logo_no_android.jpg svb_orange.jpg
cp logo_no_android.jpg warning_svb.jpg

# Keep booting_warning.jpg solid black, forced to 3-channel RGB baseline JPEG
magick -size 936x438 xc:black -type TrueColor -colorspace sRGB -interlace none booting_warning.jpg

# Remove temporary file before repacking
rm -f logo_no_android.jpg
```

Verify with `file logo.jpg booting_warning.jpg svb_orange.jpg warning_svb.jpg` that all four report `baseline, precision 8, ... components 3`, with `svb_orange.jpg` and `warning_svb.jpg` at `1080x2400`.

### 3. Repack in `ustar` Format

```bash
tar --format=ustar -cvf ../up_param_custom.bin *.jpg
cd ..
cp up_param_custom.bin up_param_seamless_sm-a325f_dyb2.bin
```

Check with `tar -tvf up_param_seamless_sm-a325f_dyb2.bin` that only flat `.jpg` filenames are inside (no `./` prefix or temp files) and that total size stays below 4.0 MB.
