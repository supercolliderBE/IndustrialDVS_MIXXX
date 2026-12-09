# IndustrialDVS

A minimalist, two-deck Mixxx skin designed for Raspberry Pi touchscreen DVS setups.

## Overview

IndustrialDVS is designed for DJs who use physical turntables and an external mixer. The touchscreen focuses on track information, scrolling waveforms, and library navigation rather than duplicating physical mixer controls.

### Features

- Two scrolling waveforms in the deck's own colour (Deck A blue, Deck B green), with beat markers and playheads
- A slim info bar above each waveform: deck, title, artist, key, BPM and remaining time
- Minimal track library (title, artist, key) with a fixed-width sidebar
- Large A/B load buttons in the deck colours, plus library-expand and fullscreen buttons, with a gap against mis-taps
- Saturated colours chosen to stay distinct on the Pi touchscreen
- No on-screen mixer, EQ, jog wheels, or transport controls

## Screenshots

| Before | After |
| --- | --- |
| ![Before](docs/screenshots/before.png) | ![After](docs/screenshots/after.png) |

## Target hardware

- Raspberry Pi 5
- Official Raspberry Pi 7-inch touchscreen (800 × 480)
- Mixxx 2.5

The skin is under active development. Other screen sizes and configurations have not yet been tested.

## Installation

Copy the `IndustrialDVS` folder into your Mixxx user skins directory.

On Raspberry Pi OS / Linux:

```text
~/.mixxx/skins/IndustrialDVS/
```

Restart Mixxx and select **IndustrialDVS** in **Preferences → Interface → Skin**.

**Note:** IndustrialDVS currently references resources from the LateNight skin. LateNight must be available in your Mixxx installation.

## Modern look

The modern look lives in `industrial_modern.qss`, loaded by the `SkinContainer` in `skin.xml`.
Remove that one `<Style src="skin:industrial_modern.qss"/>` line to get the original look back.
It uses the **Inter** font (`fonts-inter`). Without it, Qt falls back to the default sans-serif.

Recommended settings in `~/.mixxx/mixxx.cfg` (edit only while Mixxx is closed):

```text
[Library]
RowHeight 30

[Controls]
PositionDisplay 1
TimeFormat 1
```

### Raspberry Pi: run Mixxx natively on Wayland

Under `-platform xcb` (XWayland), Mixxx 2.5 draws the waveform signal with its centre on the widget's top edge.
Start it natively on Wayland instead, and stop the on-screen keyboard from popping up:

```sh
QT_IM_MODULE=none mixxx -platform wayland --full-screen
```

### Optional Mixxx patches (2.5.0)

The skin works with stock Mixxx 2.5. Two small patches for the Debian `mixxx 2.5.0+dfsg-3` source, in `mixxx-patches/`, add:

- **0006:** `[Skin],toggle_fullscreen` (plus `show_preferences`, `quit`), so the fullscreen button works by touch. It is backported from the ghztomash/mixxx fork. Without it the button is hidden.
- **0007:** `[Library] ShowAutoDJLibrary / ShowRecordingsLibrary / ShowAnalyzeLibrary 0` hides those sidebar items (the features keep working). Sidebar icons can be replaced via `~/.mixxx/library_icons/ic_library_<name>.svg`; matching line icons are in `library_icons/`.

## Project status

Early development version. The core two-deck layout, waveforms, browser, and track-loading buttons have been tested on Raspberry Pi 5.

## Credits and licence

IndustrialDVS is derived from the **LateNight** Mixxx skin.

Original LateNight authors: **owilliams, ronso0**.

Original skin licence: **Creative Commons Attribution–ShareAlike 3.0 Unported (CC BY-SA 3.0)**.

IndustrialDVS retains this licence and attribution. See [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).