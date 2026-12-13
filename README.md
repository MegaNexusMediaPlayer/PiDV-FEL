<div align="center">

# PiDV-FEL

### Full Dolby Vision on the Raspberry Pi 5

**Profile 5 · Profile 7 FEL / MEL · Profile 8.1 · Profile 8.4 — smooth, also with the player menu open**

[![Release](https://img.shields.io/github/v/release/MegaNexusMediaPlayer/PiDV-FEL?label=release&color=7b5cff)](../../releases/latest)
![Raspberry Pi 5](https://img.shields.io/badge/Raspberry%20Pi-5-c51a4a)
![LibreELEC 13](https://img.shields.io/badge/LibreELEC-13-2ea44f)
![Kodi 22](https://img.shields.io/badge/Kodi-22-17b2e7)
![License GPL-2.0](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)

</div>

---

## What is PiDV-FEL?

PiDV-FEL turns a **Raspberry Pi 5** into a Dolby Vision player. It is **LibreELEC 13 with Kodi**, ready to
write to an SD card.

The Pi 5 has no Dolby Vision chip, so the Pi's **graphics processor (GPU) builds every Dolby Vision picture**
and sends it to the TV the way a Dolby Vision player does. The TV sees real Dolby Vision and does the rest.

PiDV-FEL is based on Bryan Hoban's [libreelec-rpi-dv](https://github.com/dangerouslaser/libreelec-rpi-dv)
and adds the fixes we found while making [MegaNexus](https://github.com/MegaNexusMediaPlayer) smooth on the Pi.
They work with every add-on and every skin.

## What's new in 1.0.1

- **Dolby Vision for add-ons.** Kodi now tells add-ons the playing film's Dolby Vision and HDR data and lets them
  change PiDV-FEL's Dolby Vision settings live. [MegaNexus](https://github.com/MegaNexusMediaPlayer/MegaNexus) uses it
  for **Studio** on the phone: live scene brightness, the colourist's trims, the reshaping curves, the mastering display,
  the GPU's time per picture — and the Dolby Vision settings changed from the phone while the film plays.
- **Ten playback fixes from the CB1 build** (backports of Kodi fixes): subtitles kept on screen when the picture is
  refreshed, audio and video kept running over embedded subtitles, passthrough audio that starts late or drops a
  packet, faster ISO scans, streams renumbered correctly, the screensaver dismissed after resume.

## Download and install

| | |
|---|---|
| **1. Download** | the `.img.gz` from **[Releases](../../releases/latest)** |
| **2. Write** | it to an SD card or USB drive with **Raspberry Pi Imager** → *Choose OS* → *Use custom* |
| **3. Start** | the Pi 5 with the TV switched on |

**Already on LibreELEC?** Copy the `.tar` to the `Update` network share (`/storage/.update/`) and restart.

**Updates come by themselves:** *LibreELEC → Updates* offers every new PiDV-FEL release.

## How smooth is it?

Pictures shown out of 48 (4K, 24 frames a second), measured on a Raspberry Pi 5 with this image:

| Dolby Vision | Watching | Player menu open | Moving through the menu |
|---|:---:|:---:|:---:|
| **Profile 8 / 8.1** (streaming, discs) | ✅ 48 | ✅ 48 | ✅ 48 |
| **Profile 5** (streaming) | ✅ 48 | ✅ 48 | ✅ 48 |
| **Profile 8, wide film** (3832 × 1600) | ✅ 48 | ✅ 48 | ✅ 47–48 |
| **Profile 7 FEL** (UHD Blu-ray) | ✅ 48 | 🟡 42 | 🔴 ~24 |

**Films always play every picture.** Only Profile 7 FEL with the menu open is too much for the Pi 5's GPU.

## What works and what doesn't

**✅ Works**

- Dolby Vision **Profile 5, 7 (FEL and MEL), 8.1 and 8.4**, in 4K and 1080p, sent to the TV as real Dolby Vision
- **Subtitles and the player menu over Dolby Vision**, in their own colours
- **HDR10**, and HDR10 at 4K as 12-bit
- **FreeSync / VRR** on displays that support it: the screen follows the film's frame rate without blanking
- **3D**: Blu-ray 3D (MVC), side-by-side and top-and-bottom
- **Overclocking** from the settings, with a stability test that keeps only settings that pass
- **Player information** panel: the stream, its Dolby Vision data, what the GPU does with it and the signal sent
- **Dolby Vision for add-ons**: the film's Dolby Vision and HDR data, and the Dolby Vision settings changed live
  (JSON-RPC `Player.GetDolbyVision` / `Player.SetDolbyVision`, `Player.Process(video.sidedata)`)
- **Automatic updates** from this repository

**❌ Doesn't work (yet)**

- **Profile 7 FEL with the player menu open** — the Pi 5's GPU is at its limit (the picture stays correct, it only plays slower while the menu is used)
- **Dual-track Profile 7** (base and enhancement layer in two tracks) — single-track only
- The sharper enhancement-layer upscalers (bicubic, Lanczos, Annex B) are too slow for 4K FEL — the default (bilinear) is used
- **H.264 MVC 3D** can crash Kodi in some files
- HDMI 2.1 VRR without FreeSync
- The kernel is a Linux 7.4 release candidate

## How it is made

```
 video file ──► Pi 5 hardware decoder ──► GPU (Vulkan engine) ──────────────► HDMI ──► TV
                 (HEVC pictures)           rebuilds the Dolby Vision picture    Dolby Vision
                                           from the layers and the metadata     "tunnel"
                                           and mixes in subtitles and menus
```

- **The engine** (`pi-dv-engine`) runs on the Pi 5's GPU through Vulkan. It rebuilds each picture from the
  base layer, the enhancement layer (FEL) and the Dolby Vision metadata, exactly as a Dolby Vision player
  does, and packs it with its metadata into the HDMI signal. The TV does the final picture mapping.
- **Kodi** decodes the video, hands each picture to the engine, and draws subtitles and menus into the
  Dolby Vision picture.
- **The Linux kernel** tells the TV that Dolby Vision is coming.
- **LibreELEC** puts it all together into one small system that starts straight into Kodi.

## What PiDV-FEL fixes

| Problem | Fixed in PiDV-FEL | Patch |
|---|---|---|
| The film **stuttered when the player menu was used**, if it was started from an add-on — Kodi kept working through closed add-on windows on every picture | Closed windows are skipped: 23–37 → **48** pictures | `kodi/0065` |
| **Subtitle lines** came late or were missing | Every line on time | `kodi/0066` |
| **Wide films** (e.g. 3832 × 1600) played in HDR10 | Now in Dolby Vision, centred | `kodi/0061`, `engine 0002` |
| **Streaming Dolby Vision** (Profile 5 / 8.1 WEB-DL) played **black** | Plays | `engine 0001` |
| **Slower and slower playback**, add-ons failing after a long film (a file-handle leak) | No leak | `kodi/0060` |
| The **first video in a window** was black | Fixed | `kodi/0056` |
| The menu over the picture redrawn more often than needed | Drawn when it changes, smoothly while the remote is used | `kodi/0062`, `0063`, `0064` |
| Menu edges over 4K Dolby Vision looked rough | Smooth edges | `engine 0002` |
| A seek in Profile 7 FEL could freeze playback | Fixed | `kodi/0057`, `0058` |
| Add-ons could not read the film's **Dolby Vision data** or change its settings | They can, live | `kodi/0067`, `0078` |
| Subtitles lost on refresh, late or dropped **passthrough audio**, slow ISO scans, screensaver after resume | Fixed (from CB1) | `kodi/0068`–`0077` |
| The image didn't build any more (gettext, libunwind, strace, nano) | Builds | `packages/` |

Every patch explains the problem, the cause and the measurement:
`projects/RPi/devices/RPi5/patches/kodi/` and `packages/multimedia/pi-dv-engine/patches/`.

## What we included from other projects

| From | What |
|---|---|
| **[libreelec-rpi-dv](https://github.com/dangerouslaser/libreelec-rpi-dv)** 0.5.0-beta.7 | The whole base: the Dolby Vision engine, the kernel's Dolby Vision support, Kodi's Dolby Vision player, VRR, 3D, overclocking, the Player information panel, updates |
| **Pull request #3** to libreelec-rpi-dv (harrybirdnz) | The Profile 7 FEL seek freeze, the start-up present after a seek, the file-handle leak |
| **Dom Cobley's** Raspberry Pi work | H.264 MVC decoding and stereoscopic 3D in Kodi and FFmpeg |
| **yblod's** Vulkan Dolby Vision engine | The reference the Pi engine matches bit for bit, and its subtitle and menu blending |
| The **x86 Dolby Vision build** | Its CM v4.0 settings (adding newer metadata, removing L2 trims) |
| The **CB1** build (CroqueMr) | Its colour filter set, one of the two filter choices, and ten playback fixes (backports of Kodi fixes) |
| **LibreELEC**, **Kodi**, **Mesa** (v3dv), **Raspberry Pi** Linux | The system, the player, the Vulkan driver and the kernel |

## Build it yourself

```
PROJECT=RPi DEVICE=RPi5 ARCH=aarch64 make image
```

The image is written to `target/`. See [docs/UPSTREAM-README.md](docs/UPSTREAM-README.md) for every change in
detail.

## Contributors

| | |
|---|---|
| **Bryan Hoban** ([dangerouslaser](https://github.com/dangerouslaser)) | The Dolby Vision engine, the kernel and Kodi support, VRR, 3D, overclocking — the project PiDV-FEL is built on |
| **[harrybirdnz](https://github.com/harrybirdnz)** | Profile 7 FEL seek freeze, start-up and leak fixes |
| **Dom Cobley** | H.264 MVC and 3D for the Raspberry Pi |
| **yblod** | The reference Vulkan Dolby Vision engine |
| **CroqueMr** (LibreELEC x CB1) | The colour filter set and the playback fixes PiDV-FEL took from CB1 |
| **[MegaNexusMediaPlayer](https://github.com/MegaNexusMediaPlayer)** | PiDV-FEL: the smoothness, subtitle, wide-film, streaming and build fixes, testing on a Pi 5 |
| **LibreELEC**, **Team Kodi**, **Mesa**, **Raspberry Pi** | The system, the player, the driver and the kernel everything runs on |

Thank you all.

## License

GPL-2.0-or-later, as LibreELEC. Each upstream project keeps its own copyright and license.
