# IndustrialDVS

A minimalist, two-deck Mixxx skin designed for Raspberry Pi touchscreen DVS setups.

## Overview

IndustrialDVS is designed for DJs who use physical turntables and an external mixer. The touchscreen focuses on track information, scrolling waveforms, and library navigation rather than duplicating physical mixer controls.

### Features

- Two scrolling waveforms with beat markers and playheads
- Blue accent for Deck A and green accent for Deck B
- Minimal track library with expandable full-screen view
- Dedicated A/B buttons for loading the selected track
- No on-screen mixer, EQ, jog wheels, or transport controls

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

## Project status

Early development version. The core two-deck layout, waveforms, browser, and track-loading buttons have been tested on Raspberry Pi 5.

## Credits and licence

IndustrialDVS is derived from the **LateNight** Mixxx skin.

Original LateNight authors: **owilliams, ronso0**.

Original skin licence: **Creative Commons Attribution–ShareAlike 3.0 Unported (CC BY-SA 3.0)**.

IndustrialDVS retains this licence and attribution. See [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).