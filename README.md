# Moinen's Media Optimizer (Local)

[![Foundry VTT v13-v14](https://img.shields.io/badge/Foundry_VTT-v13--v14-f06a2f)](https://foundryvtt.com)
[![Latest release](https://img.shields.io/github/v/release/Hexnen/local-media-optimizer?label=release)](https://github.com/Hexnen/local-media-optimizer/releases/latest)

Smaller files for Foundry VTT without any extra program. Everything you upload is converted in your browser before it
is stored: images to WebP, audio to Ogg (Opus), video to WebM. A bulk tool converts the folders you already have and can
point your scenes, actors and journals at the new files.

![The Optimize folder dialog opened from the file picker](docs/images/optimize-folder.webp)
<sub>Left: the file picker with the new **Optimize folder** button. Right: the options for the current folder.</sub>

## Features

| | |
|---|---|
| **On upload** | Files uploaded in Foundry's file picker are converted before they reach the server |
| **Images** | PNG, JPG, BMP, AVIF (and oversized WebP) to WebP, with quality and a largest side; never enlarged |
| **Audio** | MP3, WAV, FLAC, M4A, AAC to Ogg (Opus) at the bitrate you choose |
| **Video** | MP4, M4V, MOV, MKV to WebM (VP9/VP8 + Opus) with a largest height |
| **Safe** | Keeps the original when the result is not smaller; never overwrites a different file (`map-1.webp`) |
| **Optimize folder** | Converts a whole folder (and subfolders), keeps the originals, can update references in the world |
| **Module profiles** | Other modules can register their own limits for their folders |

GIF, SVG and animated PNG are left alone, and so are files that are already WebP, Ogg or WebM.

## Optimize folder

![The report after optimizing a folder](docs/images/report.webp)
<sub>The report lists each converted file with its size before and after.</sub>

After the conversion the module counts the references to the converted files and asks before it changes anything.
Scenes, actors, items, journals, playlists, tables, macros and cards are updated; compendiums, chat and settings are
not. Folders inside `modules/` and `systems/` are never touched. Back up your world before you let it rewrite references.

## Settings

![The module settings](docs/images/settings.webp)
<sub>What to convert, quality and size limits, and which uploads to leave alone.</sub>

**Only optimize uploads made in Foundry's file picker window** is on by default: some modules build a file path from
the original file name and would not find the converted file. Turn it off to convert every upload, or list folders
under **Never optimize uploads into these folders**.

## Installation

In Foundry: **Add-on Modules → Install Module**, paste this manifest URL and click **Install**:

```
https://github.com/Hexnen/local-media-optimizer/releases/latest/download/module.json
```

Then enable **Moinen's Media Optimizer (Local)** in your world.

**Requirements**

- Foundry VTT **v13** or **v14**.
- A Chromium-based browser for the conversion (the Foundry desktop app, Chrome or Edge): it uses WebCodecs.
- Video conversion runs on your CPU or GPU in real time and can take a while.

## Getting started

1. Enable the module. Uploads are optimized from now on with the default settings (WebP quality and size, Opus audio).
2. Upload an image in any file picker. A notice shows the size before and after.
3. To convert existing files: open a file picker on a folder and click **Optimize folder**, then **Start**.
4. Check the report, then confirm the reference update if you want the world to use the new files.

Re-encoding audio or video that is already lossy loses a little quality a second time; **Optimize folder** always keeps
the originals.

## For module developers

`game.modules.get("local-media-optimizer")?.api` can optimize an image `Blob` for you, register a profile with your own
limits for your folder, or be told to skip an upload (`skipOptimize: true`) or not to encode an already optimized one
(`optimized: true`). Signatures and examples: [docs/REFERENCE.md](docs/REFERENCE.md#api-for-other-modules).

## Credits

Conversion uses [mediabunny](https://mediabunny.dev) (MPL-2.0), bundled in `vendor/` (see `vendor/VENDOR.md`).
The module itself is MIT licensed, see [LICENSE](LICENSE). Made by Hexnen. Bugs and ideas:
[issues](https://github.com/Hexnen/local-media-optimizer/issues).
