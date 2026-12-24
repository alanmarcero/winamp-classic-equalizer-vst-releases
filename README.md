# Winamp Classic Equalizer

Ten-band graphic equalizer modeled on Winamp's classic Equalizer window as a VST3 plugin, reproducing the classic 275 x 116 interface, spline curve graph, Windowshade mode, skin loading, `.eqf` presets, and both Winamp EQ engines.

[Download latest release](https://github.com/alanmarcero/winamp-classic-equalizer-vst-releases/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![Winamp Classic Equalizer VST3 editor](docs/screenshots/preview.png)

## Features

- Two selectable Winamp EQ engines: 4Front EQ10 (default 10-band resonator bank with built-in peak limiter) and Constant-Q EQ (`benskiQ` peaking biquads with optional peak limiter).
- Switch between Winamp frequency bands (`70 Hz` to `16 kHz`) and ISO standard frequency bands (`31 Hz` to `16 kHz`).
- Preamp and 10 band sliders following Winamp's 64-step -12 to +12 dB scale with 0 dB center snap, drag-across-bands sweep, and quick `+12 dB` / `0 dB` / `-12 dB` actions.
- 18 built-in Winamp presets plus custom user presets, `.eqf` / `Winamp.q1` preset file import, and single-preset `.eqf` export.
- Classic 275 x 116 interface with live spline response graph, Windowshade mode, custom `eqmain.bmp` Winamp skin loading, integer zoom from 1x to 5x, and Right/Alt-click parameter locking.
- DAW project state recall and automation for preamp, bands, EQ type, frequency layout, limiter, and ON/AUTO toggles.

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager-releases/releases/latest).

Manual install on Windows x64:

1. Download `WinampClassicEqualizer-VST3-Windows.zip` from the [latest release](https://github.com/alanmarcero/winamp-classic-equalizer-vst-releases/releases/latest).
2. Extract `Winamp Classic Equalizer.vst3` into `C:\Program Files\Common Files\VST3\`.
3. Rescan VST3 plugins in your DAW.

Standard VST3 folders if installing on other platforms:

| Platform | Format | Default folder |
| --- | --- | --- |
| Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| Linux | VST3 | `~/.vst3/` |

## Platform status

All plugins in this suite are in beta. Prebuilt release downloads currently ship Windows x64 VST3 binaries; macOS and Linux release builds are not kept up to date yet. Releases are unsigned, so Windows SmartScreen may ask for confirmation on first load. Features and UI layouts can change between releases.

Source code is available at [alanmarcero/winamp-classic-equalizer-vst](https://github.com/alanmarcero/winamp-classic-equalizer-vst).

## Provenance and private use notice

This plugin is an independent redevelopment of Winamp's classic equalizer using the Winamp source release as a behavioral reference; no Winamp code is redistributed. Intended for private use only. JUCE remains under its own license.
