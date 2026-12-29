# Pigment420

[![Control page](https://img.shields.io/badge/Web%20Console-open-brightgreen?logo=googlechrome&logoColor=white)](https://<YOUR_USERNAME>.github.io/Pigment420/)
![Firmware](https://img.shields.io/badge/Firmware-420--0.2-blue)
![Tag](https://img.shields.io/badge/Hanshow-Polaris%20Pro%20420%20QN-lightgrey)
![SoC](https://img.shields.io/badge/Telink-TLSR8359%20%2F%20825x-orange)
![Display](https://img.shields.io/badge/Display-4.20%22%20400x300%20BWRY-lightgrey)
![NFC](https://img.shields.io/badge/NFC-ST25DV-informational)
![WebBluetooth](https://img.shields.io/badge/Web%20Bluetooth-Chrome%20%2F%20Edge-4285F4?logo=googlechrome&logoColor=white)
![Flash](https://img.shields.io/badge/First%20flash-programmer%20wire%20required-red)
![License](https://img.shields.io/badge/License-MIT-green)

Custom firmware and a zero-dependency Web Bluetooth PWA console that turns a **Hanshow Polaris Pro 420 QN** (`HSEL3_04_20M_32`) 4.20″ electronic shelf label into a standalone **4-colour e-paper photo frame and art gallery placard**.

<img width="1280" height="640" alt="pigment420" src="https://github.com/user-attachments/assets/33155c5a-5bf4-4c81-895f-ecfc5656baf2" />

Control page (HTTPS / Web Bluetooth): **<https://steanlab.github.io/pigment420/>** *(Chrome or Edge on Android and desktop)*.

> **Port origin:** Pigment420 is ported from [**steanlab/badge437**](https://github.com/steanlab/badge437) (originally built for the 4.37″ `480×176` Hanshow Nebular Pro 437Q-N on TLSR8258), adapted to the 4.20″ Polaris Pro 420 QN (`JD79668` OTP panel, 1 MiB flash, `ST25DV` NFC) and redesigned around photo-frame and gallery exhibition workflows.

Unofficial project: not affiliated with Hanshow, Telink, Fitipower, or STMicroelectronics. **Flashing replaces the stock ESL firmware and requires a Telink SWS wire programmer for the initial install. Use at your own risk, no warranty.**

---

## Read this first: two stages

A stock retail tag cannot be flashed over Bluetooth out of the box. Installation happens in two stages:

| Stage | How | When |
|---|---|---|
| **1. Initial installation** | **Telink SWS wire programmer** (RP2040 bridge + backup of the original 1 MiB flash first). | Once per tag. Without a wire programmer, the tag stays on stock firmware. |
| **2. Daily use & updates** | **Over Bluetooth directly from the web console**: upload photos, design gallery placards, manage slideshows, configure settings, and apply **OTA firmware updates** wirelessly. | All subsequent use (no wires needed). |

---

## What changed compared to `badge437`

### Hardware & Flash architecture
* **Different panel (`4.20″ 400×300` vs `4.37″ 480×176`):** Uses the Fitipower `JD79668`-family 4-colour BWRY controller (`AN0420A300-400BJ668CA-L04`, `30,000 B` @ 2 bpp) with its **internal factory OTP LUT** (single-pass refresh in ~20 s; no external `0x78000` waveform block). *Note: unlike `badge437` 0.9d+, this OTP panel operates in pure 4 colours (Black, White, Yellow, Red) without the 8-colour dual-pass mode.*
* **1 MiB internal flash layout:** Expanded from 24 to **up to 32 image slots** (`180` sectors of 4 KiB, `0x44000..0xF7FFF`), dual OTA images (`0x00000` / `0x20000`) with trial journal & rollback (`0xF8000`/`0xF9000`), while factory calibration and stock NV regions (`0xFB000..0xFFFFF`) remain strictly write-protected.
* **External SPI NOR sleep:** Put into `0xB9` Deep Power-Down at boot (`PA2/PA3/PA4/PD6`).
* **NFC-only wake (`ST25DV`):** Uses `ST25DV` (`PC0/PC1/PC4/PC6`) for phone tap wake-up and NDEF status/links; no reed switch (`PC5` kept floating) and no FM11 driver branch.

### Firmware improvements (`420-0.2`)
* **Standalone battery-first design (`PG-XXXX`):** Removed the always-on OpenDisplay server mode (`od.c`, `OD-` prefix, `CMD_AUTOSLEEP`) to maximize battery life on the primary lithium cell. The web console still recognizes legacy `OD-` tags for seamless OTA upgrades.
* **On-tag slide titles & thumbnails (`0x51`):** Each slot stores an optional UTF-8 title (up to 31 bytes) and a `32×24` 2-bpp preview inside its 256-byte flash header page. Connecting from any new phone or PC restores slide names and thumbnails automatically without redrawing the screen.
* **True skip-redraw across deep sleep:** Drawn-state hash is persisted in the flash settings log (`0x42000`/`0x43000`) instead of volatile retention RAM—tapping NFC or waking with a single active slide skips redundant 20-second refreshes.
* **Zero-timer sleep when static:** With slideshow disabled and NFC wake enabled, the tag sleeps solely on `PM_WAKEUP_PAD` (zero periodic timer wake-ups per day). Silent 120 s slideshow check-ins skip BLE and I2C initialization.
* **Extended slideshow intervals:** Increased maximum timer interval from 18 hours to **7 days (`10,080` min)**, supporting clean 24-hour daily updates.
* **Gallery-friendly controls:** Quiet LED mode (`Off` / `Errors only` / `All`) via `4F 04`, toggleable NFC tap wake (`4F 0A`), and **NDEF write-protect (`4F 0B`)** so custom links/audio-guide URLs or vCards stored on the ST25DV are never overwritten.
* **High-contrast paper boot splash:** Light background showing `PIGMENT420`, `FW: VER 0.2` in the top-right corner, and the tag's `BLE: PG-XXXX` address.

### Web Console (`index.html`) redesign
* **Clutter-free user UI:** Battery voltage/status, panel temperature, and firmware version are shown as header status pills; raw terminal logs, panel orientation, and hex commands are tucked under *Developer tools & log*.
* **Quick slide browsing (`← Previous` / `Next →`):** Step backward or forward across stored slots while connected.
* **Built-in Placard & Badge Designer:** Create gallery wall labels, name badges, or status cards directly in the browser (4 themes, multiline text, optional QR/image overlay) without an external image editor.
* **Portrait (`300×400`) & 180° rotation:** Compose upright vertical frames natively with automatic pixel rotation during upload.
* **CIE Lab dithering & palette modes:** Perceptual colour matching calibrated to BWRY pigments (avoids yellow skin casts), selectable palettes (`4 colours`, `B/W + Red`, `B/W + Yellow`, `B/W only` for crisp text/QR), and a *realistic paper view* preview toggle.

---

## Hardware Summary

| Component | Details |
|---|---|
| **Device** | Hanshow Polaris Pro 420 QN (`HSEL3_04_20M_32`) |
| **SoC** | Telink `TLSR8359` / `TLSR825x` (64 KiB SRAM, 32 KiB retention) |
| **Flash** | 1 MiB internal SPI flash |
| **Panel** | 4.20″ `400 × 300` BWRY (`JD79668`, internal OTP LUT) |
| **NFC** | `ST25DV` (`0xA6`/`0xAE` on `PC0/PC1/PC4/PC6`) |
| **LED** | RGB active-low (`R=PB4`, `G=PD3`, `B=PA7` shared with `SWS`) |
| **Battery** | `CF332267` 1050 mAh 3.0 V primary lithium cell (**do not charge**) |

---

## Features at a Glance

* **Storage:** Up to 32 frames with lossless LZ / LZ+line-XOR compression, titles, and thumbnails stored in flash.
* **Slideshow:** 1 min to 7 days interval, sequential or random order, optional periodic anti-ghosting panel clean (`white` or `black + white`), and manual NFC tap stepping.
* **OTA Updates:** Dual-bank (`A`/`B`) Bluetooth upload with CRC-32 verification, watchdog-guarded trial boot, and automatic rollback after 3 failed starts.
* **PWA Installable:** Works offline once cached (`pwa/manifest.webmanifest`).

---

## Safety Notes

* **Non-rechargeable cell:** The `CF332267` lithium cell inside the tag is primary (3.0 V) and must **never** be recharged.
* **BLE security:** There is no Bluetooth pairing/PIN authentication during the open wake window (default 60 s after NFC tap, 120 s on power-up). Keep windows short or disable NFC wake (`4F 0A 00`) for tags placed in public spaces/galleries.
* **Keep your backup:** Always make and verify a full 1 MiB flash dump before the first wire flash—factory radio trim and panel/board config reside in `0xFD000..0xFFFFF`.

---

## Public vs. Private Contents

This public repository hosts the **Web Bluetooth control console (`index.html`, `pwa/`)** and documentation. Proprietary Telink BLE SDK blobs and per-tag factory flash dumps are not included.

## Credits

* Upstream architecture & Web Bluetooth foundation: [`steanlab/badge437`](https://github.com/steanlab/badge437)
* Polaris Pro 420 QN pinout & JD79668 OTP sequence findings: `Zbee420`
