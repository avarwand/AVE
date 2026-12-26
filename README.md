<div align="center">

Avarwand

# Video Editor

[![WinGet Package](https://img.shields.io/winget/v/Avarwand.AVE?style=for-the-badge&logo=windows&logoColor=white&label=WINGET&labelColor=1F1F1F&color=0078D4)](https://winstall.app/apps/Avarwand.AVE)

</div>

A **modern GUI tool** for **editing, converting and combining videos and audio**, from quick everyday jobs to a full multi-track timeline, with precision, speed, and safety.

> _No command line | No risk | Full control_

---

## Features

- **Combine Video & Audio**: multi-track timeline for videos, pictures and audio, with keyframes, freeze frames and frame-accurate playback
- **Cut Video**: trim and join segments on a visual timeline
- **Hardcode Subtitles**: burn SRT, SUB, ASS, SSA, SBV or VTT subtitles permanently into a video
- **Audio Manager**: extract audio from videos, convert audio files (MIDI included) and separate songs into vocals and music with AI, one file or a whole batch
- **Speed Change**: from 0.25× to 4× for videos and audio files, with or without keeping the original pitch
- **Rotate / Flip**: 90°, 180° or 270°, horizontally or vertically
- **Audio Amplifier**: raise the volume (up to ×200) without distortion, and remove noise with a professional noise remover
- **Video Compression**: shrink a video to an exact target file size
- **Add Watermark**: image watermark with size, position and opacity
- **Video Converter**: convert between video formats with precise quality control
- **Multi-Feature Render**: watermark, subtitles, rotation, speed and conversion in ONE render
- **Templates**: save and reuse your subtitle styles, watermarks and conversion settings
- **Fast**: all CPU cores, GPU decoding and hardware encoding (NVIDIA, Intel, AMD), and the window never freezes
- **Safe by design**: originals are never modified, and everything is processed locally on your computer, AI included
- **Clean dark-mode interface**, no technical knowledge required

---

## Highlights

### Combine Video & Audio
- Any number of video, picture and audio tracks, with **waveforms**, **mute / solo** and frame-by-frame sync
- **Keyframes** for position, scale, opacity and volume
- **Freeze frames**, cuts, and precise **Move** buttons (1 s, 1 frame, 10 ms)
- **Rule of thirds** guideline on the monitor, and adjustable monitor quality
- **Keyboard shortcuts**, with a searchable list in the **Help** window
- **Projects**: save your work and continue later

### Audio Manager
- **Extract audio** from videos, or **convert** audio and **MIDI** files
- **Separate** a song into **vocals** and **music** (for example for karaoke) with built-in AI models
- **Batch processing**: add many files at once; files that can't be processed are marked in red with the reason
- **Fast** or **Best** quality mode

### Audio Amplifier: Volume Control & Noise Removal
- Raise or normalise the loudness, up to **×200**
- **Noise profile**: select a part with only noise on the waveform, and AVE removes exactly that noise
- **AI speech denoise** and **AI voice isolation** for the cleanest voices
- **Listen before you export**: play the original or the cleaned sound, zoom and click on the waveform

### More
- **Search field** on the main menu (Ctrl + F) to find any feature quickly
- **Missing files** in a project are detected, with the choice to ignore, replace or remove them
- **Log file** that records every job, for easy troubleshooting
- **Update check**, by hand or automatically at startup
- AI models are **included** and work **offline**; newer models are downloaded automatically when available

---

## Supported Formats

| | Formats |
|---|---|
| **Video input** | MP4, M4V, MKV, AVI, MOV, WebM, TS, M2TS, MTS, FLV, WMV, MPEG, MPG, 3GP, MXF, VOB, OGV |
| **Audio input** | MP3, WAV, W64, AAC, FLAC, OGG, M4A, WMA, OPUS, AIFF, AC3, MKA |
| **MIDI input** | MID, MIDI, KAR, RMI |
| **Picture input** | PNG, JPEG, BMP, WebP, AVIF, HEIC, TIFF, TGA, GIF, JXL, PSD, EXR, DDS, ICO and more |
| **Subtitles** | SRT, SUB, ASS, SSA, SBV, VTT |
| **Video output** | MP4 (H.264 / H.265 / AV1), MKV, MOV, TS, AVI, WebM |
| **Audio output** | MP3, WAV, AAC, FLAC, ALAC, OGG, AIFF |

---

## Installation

The easiest way to install AVE is with WinGet:

```powershell
winget install Avarwand.AVE
```

Alternatively, download a release from the [GitHub Releases](https://github.com/avarwand/AVE/releases) page.

---

## How to Use

1. After download, unzip it (run the installer for the installer version)
2. **Choose a feature** from the main menu, or find it with the search field
3. **Import** your files by click or drag & drop
4. Choose your **settings** and the **output path**
5. Click **Start**, or **Export** in Combine Video & Audio
6. **Done!**

---

## System Requirements

- **Windows 10 / Windows 11** (64-bit)
- **FFmpeg** (free). If FFmpeg is missing, AVE installs it for you with one click.
- The AI features (vocal / music separation, AI voice isolation) and MIDI conversion are included and need no extra installation.

---

## License

AVE is **freeware**, released under a custom End User License Agreement (EULA) by **Avarwand**.

You may use and share AVE free of charge, subject to the terms of the included [LICENSE.md](LICENSE.md).

AVE is provided **"as is"**, without warranty of any kind.

### Third-party components

AVE uses free third-party components, each under its own license: FFmpeg, FluidSynth with the GeneralUser GS SoundFont (MIDI), ONNX Runtime with the MDX-Net vocal and instrumental models (AI separation), and RNNoise (AI speech denoise).

---

## Code Statistics

Initial Release: April 2026 <br>
Latest Update: December 2026 (v1.7.7.28)

![Code lines Progression and Complexity Progression](docs/statistics_Codelines_Complexity.svg)

---

## Contributing

AVE is primarily maintained by Avarwand.
Suggestions, bug reports, and improvement ideas are welcome. Pull requests are currently not accepted.

---

## About

**Developed by Avarwand Software**

📧 [avarwand@yahoo.com](mailto:avarwand@yahoo.com)  
🌐 [github.com/avarwand](https://github.com/avarwand/)

© 2026 Avarwand. All rights reserved.