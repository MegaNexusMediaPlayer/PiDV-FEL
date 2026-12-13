# PiDV-FEL

**Full Dolby Vision on the Raspberry Pi 5** — Profile 5, 7 FEL / MEL, 8.1 and 8.4 — smooth, also with the player menu open.

PiDV-FEL is LibreELEC 13 with Kodi for the Raspberry Pi 5. The Pi's GPU builds the Dolby Vision picture and the TV shows it as real Dolby Vision. Made for [MegaNexus](https://github.com/MegaNexusMediaPlayer), works with any add-on and skin.

## Download and install

1. Download the `.img.gz` from [Releases](../../releases/latest).
2. Write it to an SD card or USB drive with **Raspberry Pi Imager** → *Choose OS* → *Use custom*.
3. Boot the Pi 5 with the TV on.

Already on LibreELEC? Copy the `.tar` to the `Update` share (`/storage/.update/`) and reboot.

**Updates** come by themselves: LibreELEC → *Updates* offers each new PiDV-FEL release.

## How smooth is it

Pictures shown of 48 (4K, 24 fps), measured on a Raspberry Pi 5:

| Dolby Vision | Film | Player menu open | Moving through the menu |
|---|---|---|---|
| Profile 8 / 8.1 | 48 | 48 | 48 |
| Profile 5 | 48 | 48 | 48 |
| Profile 7 FEL | 48 | 42 | ~24 |

Profile 7 FEL is the heaviest: with the menu open the Pi 5's GPU is at its limit. Films themselves always play every picture.

## What PiDV-FEL fixes

- **No stutter with the player menu** when a film is started from an add-on (Kodi kept working through closed add-on windows on every picture).
- **Subtitles** — every line on time, none skipped.
- **Wide films** (e.g. 3832 × 1600) now in Dolby Vision instead of HDR10.
- **Streaming Dolby Vision** (Profile 5 / 8.1 WEB-DL) that played black now plays.
- **No black first video**, **no slow-down after long playback** (a file handle leak).
- Smoother player menu and smoother menu edges over the picture.

Every change, with the reason and the measurement, is in its patch: `projects/RPi/devices/RPi5/patches/kodi/0056–0066` and `packages/multimedia/pi-dv-engine/patches/`.

## Build it yourself

```
PROJECT=RPi DEVICE=RPi5 ARCH=aarch64 make image
```

## Credits

PiDV-FEL is built on the work of **Bryan Hoban** ([dangerouslaser/libreelec-rpi-dv](https://github.com/dangerouslaser/libreelec-rpi-dv)) — the Vulkan Dolby Vision engine, the kernel and the Kodi Dolby Vision support — on **LibreELEC** and **Kodi**, and includes fixes by **harrybirdnz**. Thank you. The original project's full description is in [docs/UPSTREAM-README.md](docs/UPSTREAM-README.md).

License: GPL-2.0-or-later, as LibreELEC.
