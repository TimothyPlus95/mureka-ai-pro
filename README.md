<h1 align="center">Mureka AI Pro - AI Song and Instrumental Generator on Windows 10/11</h1>

<p align="center"><i>Mureka AI Pro turns text prompts into finished songs and instrumental tracks on Windows desktop, with lyric drafting, style selection, and stem export. This page documents requirements, configuration paths, CLI flags, shortcut reference, and known fixes for producers, video editors, and content teams running the desktop build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-7c3aed?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Mureka AI Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://timothyplus95.github.io/mureka-ai-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Mureka AI Pro is a Windows desktop client for prompt-driven music generation. The application sends structured generation requests to Mureka's hosted models and writes returned audio, stems, and metadata to a local render library.

### What It Does

Accepts a text prompt plus optional lyrics, genre tags, tempo hint, and duration, then produces a stereo mix or a separated stem set. Outputs land in a versioned render library with per-take metadata (prompt, seed, engine, timestamps) so takes can be compared and re-exported.

### Who It Is For

Video editors needing royalty-cleared background beds, indie artists prototyping hooks and arrangements, podcast producers generating intros, and game teams producing placeholder loops. The CLI surface targets pipelines that batch-generate cues from a prompt list.

### What Ships in the Build

The installer bundles the desktop UI, the `mureka-cli` helper binary, the local render library manager, a stem export module (WAV/MP3/FLAC), and the FFmpeg sidecar used for format conversion and loudness normalization.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 4 cores, SSE4.2 | 8 cores or better |
| RAM | 8 GB | 16 GB |
| GPU / display | 1280x720, DirectX 11 | 1920x1080, discrete GPU for preview scrubbing |
| Storage | 2 GB app + 500 MB per render hour | SSD with 20 GB+ for the render library |
| Network | 10 Mbps sustained upload | 25 Mbps+ for stem and batch generation |

## Key Features

* **Prompt-to-Song Generation** , renders a full vocal song from a text prompt with optional user-supplied lyrics and section tags.
* **Instrumental Mode** , produces backing tracks without vocals for narration, video beds, and loop libraries.
* **Stem Export** , splits a completed take into vocals, drums, bass, and other stems as separate WAV files.
* **Lyric Editor** , supports `[verse]`, `[chorus]`, and `[bridge]` section markers that steer song structure.
* **Seed Locking** , pins a seed value so a prompt can be re-rolled with only one parameter changed.
* **Batch Queue** , reads a prompt list file and generates sequentially with per-job output naming.
* **Loudness Normalization** , applies a target LUFS value on export through the bundled FFmpeg sidecar.
* **Render History** , stores every take with prompt, engine, seed, and timestamp for A/B comparison.

## Configuration

| Path | Purpose |
| --- | --- |
| `%LOCALAPPDATA%\MurekaAIPro\config.toml` | Primary user configuration: engine, defaults, export format, cache limits. |
| `%APPDATA%\MurekaAIPro\library.db` | Render library index: takes, seeds, prompts, file references. |
| `%LOCALAPPDATA%\MurekaAIPro\cache\` | Decoded preview audio and waveform peaks; safe to clear. |
| `%LOCALAPPDATA%\MurekaAIPro\logs\` | Rolling application and CLI logs, one file per session. |
| `%PROGRAMDATA%\MurekaAIPro\models\` | Shared style presets and engine profile manifests. |
| `%USERPROFILE%\Music\MurekaAIPro\` | Default export destination for finished mixes and stems. |

| Setting | Default | Notes |
| --- | --- | --- |
| `engine.default` | `mureka-v3` | Options: `mureka-v3`, `mureka-lite`, `mureka-stems`. |
| `export.format` | `wav` | One of `wav`, `mp3`, `flac`. |
| `export.loudness_lufs` | `-14` | Target integrated loudness on export. |
| `generation.seed_lock` | `false` | When true, reuses the last seed for new takes. |
| `updates.channel` | `stable` | Switch to `beta` for pre-release engine profiles. |
| `app.autostart` | `false` | Launches minimized to the system tray on login. |
| `logging.level` | `info` | `debug`, `info`, `warn`, `error`. |

## Engine Comparison

| Engine | Typical render time (60 s track) | Stem separation | Memory peak | Best for |
| --- | --- | --- | --- | --- |
| `mureka-v3` | 40 to 70 s | Yes | 1.4 GB | Final vocal songs and release-grade mixes |
| `mureka-lite` | 12 to 20 s | No | 600 MB | Drafts, hooks, and fast iteration |
| `mureka-stems` | 25 to 45 s | Native 4-stem output | 1.1 GB | Video beds and remix source material |
| `mureka-instrumental` | 30 to 50 s | Yes (no vocal model) | 900 MB | Narration backing and game loops |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Generate from current prompt | `Ctrl+Enter` |
| New take (keep prompt, new seed) | `Ctrl+Shift+Enter` |
| Save current take to library | `Ctrl+S` |
| Export current take | `Ctrl+E` |
| Toggle instrumental mode | `Ctrl+I` |
| Open lyric editor | `Ctrl+L` |
| Jump to render history | `Ctrl+H` |
| Copy prompt of selected take | `Ctrl+Shift+C` |
| Cancel active generation | `Esc` |
| Show or hide main window | `Ctrl+Alt+M` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--prompt` | string | Text prompt for a single generation run. |
| `--lyrics` | file path | Loads a lyric file with section markers. |
| `--engine` | name | Overrides `engine.default` for this run. |
| `--duration` | seconds | Target track length; clamps to engine limits. |
| `--seed` | integer | Pins the seed for reproducible takes. |
| `--stems` | none | Emits separated stems alongside the mix. |
| `--format` | `wav` \| `mp3` \| `flac` | Sets export container. |
| `--batch` | file path | Runs a prompt list with one job per line. |
| `--out` | folder path | Overrides the default export directory. |

```
mureka-cli --prompt "warm lo-fi beat, 82 bpm, vinyl crackle" --engine mureka-lite --duration 90 --format mp3 --out "%USERPROFILE%\Music\MurekaAIPro"
```

| Exit Code | Meaning |
| --- | --- |
| `0` | Generation and export completed. |
| `2` | Invalid argument or unreadable prompt file. |
| `3` | Authentication or quota failure. |
| `4` | Engine timeout during generation. |
| `5` | Export write failure (path or permissions). |

## Troubleshooting

### Generation stalls at "Queued" with no progress

The request reaches the client but the engine slot is not assigned, usually after a network blip or a `beta` channel mismatch.

1. Check `%LOCALAPPDATA%\MurekaAIPro\logs\` for the last `engine:` line to confirm slot state.
2. Cancel with `Esc`, then confirm `engine.default` in `config.toml` matches an installed profile in `%PROGRAMDATA%\MurekaAIPro\models\`.
3. Switch `updates.channel` to `stable`, restart the app, and retry with `mureka-lite` to isolate the engine.
4. If the CLI path works but the UI does not, clear `%LOCALAPPDATA%\MurekaAIPro\cache\` and relaunch.

### Exported WAV is silent or truncated

The file exists but contains silence or cuts early, typically an interrupted download or a full output disk.

1. Compare the take duration in render history against the requested `--duration` value.
2. Verify free space on the `--out` drive; stem exports need roughly 4x the mix size.
3. Re-export from history with `Ctrl+E` rather than regenerating, to rule out the download step.
4. If re-export fails at the same point, run with `logging.level = debug` and inspect the FFmpeg sidecar line.

### Stem export produces mismatched track lengths

Stems end at different samples than the mix, usually after switching `export.format` mid-project.

1. Confirm `--stems` was used with the same `--engine` as the original mix.
2. Re-run the job with `--seed` locked to the original take so alignment is preserved.
3. Export as `wav` for stem work; `mp3` padding can add per-track offset.
4. If lengths still differ, delete the take's cache entry and re-export from history.

### CLI returns exit code 3 in a scheduled task

Authentication fails only under Task Scheduler, because credentials are stored per interactive user.

1. Run `mureka-cli --prompt "test" --duration 10` manually in the same user context to confirm the session.
2. Set the scheduled task to run as the signed-in user, not `SYSTEM`.
3. Avoid `--batch` under `SYSTEM`; the credential store is not readable there.
4. Recheck the quota line in the log if exit code 3 persists after a manual success.

## FAQ

### Can I regenerate one section of a song without losing the rest?

Yes. Open the take in the lyric editor, tag the region with a section marker, and regenerate with `Ctrl+Shift+Enter` while seed lock is on. The untouched sections are preserved and only the marked region is re-rendered.

### Do generated stems keep the same tempo as the mix?

They do when the stems come from the same take. Stem sets are rendered from the mix's session data, so tempo, key, and bar alignment match unless you re-export after changing `generation.seed_lock` or the engine.

### Where do batch jobs write their outputs when `--out` is omitted?

Batch jobs fall back to `%USERPROFILE%\Music\MurekaAIPro\`, one subfolder per job named from the prompt's first line. Use `--out` to redirect and keep batch output isolated from manual takes.

## Notes

Mureka AI Pro is a commercial product of Mureka. Windows, DirectX, and Task Scheduler are trademarks of Microsoft Corporation. FFmpeg is used under its respective license. Engine names, defaults, and flag behavior may change between releases; confirm against the installed build's release notes.