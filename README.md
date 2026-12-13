<div align="center">

<img src="./static/assets/chopper-full-logo.png" width="220" alt="Chopper" />

# Chopper

**On-Device AI Clipping & Vertical Video Engine for Long-Form Streams and VODs**

Transform long YouTube videos, livestreams, and local recordings into ready-to-post `1080×1920` vertical shorts with automated facecam framing, acoustic & chat spike detection, word-level ASS karaoke captions, and `-14 LUFS` loudness mastering.

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB)
![FastAPI](https://img.shields.io/badge/backend-FastAPI-009688)
![OpenCV](https://img.shields.io/badge/vision-OpenCV_YuNet-5C3EE8)
![Whisper](https://img.shields.io/badge/ASR-Faster--Whisper-orange)
![FFmpeg](https://img.shields.io/badge/video-FFmpeg-green)
![License](https://img.shields.io/badge/license-MIT-blue)

[Overview](#overview) · [Architecture](#architecture) · [Framing & Audio Engine](#framing-and-audio-engine) · [Getting Started](#getting-started) · [Configuration](#configuration) · [API Reference](#api-reference) · [CLI Usage](#cli-usage)

</div>

---

## Overview

Editing multi-hour livestreams into vertical Shorts, Reels, or TikToks typically requires scrubbing waveforms by hand, dual-cropping facecam and gameplay tracks, transcribing dialogue, and syncing burned-in captions.

**Chopper** automates the end-to-end pipeline locally using FastAPI, `yt-dlp`, FFmpeg, OpenCV YuNet, and Faster-Whisper—with zero external cloud rendering or paid API keys:

* **Direct URL Ingestion & Local Uploads**: Resolves stream metadata and clipped preview/source segments via `yt-dlp`, or accepts drag-and-drop `.mp4`, `.mov`, `.webm`, and `.mkv` uploads up to `2 GB` (`MAX_UPLOAD_SIZE`).
* **Multi-Signal Highlight Discovery**: Combines audio RMS dB jump detection (`volume_jump_db`) and live-chat replay velocity surges (`chat_jump`) to isolate peak reactions, clutch rounds, and high-engagement windows.
* **Three Adaptive 9:16 Layouts (`auto | stack | crop | blur`)**: Automatically chooses split facecam+gameplay stacking, dynamic face tracking, or blurred background framing using OpenCV YuNet ONNX face detection and static overlay edge tracking.
* **Word-Level ASS Karaoke Subtitles**: Transcribes spoken audio on-device with `faster-whisper` (`tiny` scan / `base` captions) and generates timed ASS subtitle overlays with configurable colors, font sizes, and word grouping (`cap_words = 3`).
* **Broadcast Audio & Hardware-Accelerated Export**: Cross-correlation audio envelope syncing keeps segments frame-accurate, while FFmpeg normalizes exports to `-14 LUFS` with automatic encoder fallback (`h264_videotoolbox`, `h264_nvenc`, `h264_qsv`, `h264_amf`, or `libx264`).
* **Hardened FastAPI Backend**: Enforces SSRF validation (`validate_public_url`) blocking private/loopback/link-local IPs, strict path-traversal defense (`safe_resolve_video`), and FFmpeg filter escaping (`escape_ffmpeg_drawtext`).

---

## Architecture

```mermaid
flowchart LR
    IN["YouTube URL / Local VOD<br/>(yt-dlp or File Upload)"] --> API["FastAPI Orchestrator<br/>(SSRF & Path Guards)"]
    API --> SIG["Signal Discovery<br/>RMS dB Jumps + Chat Spikes"]
    API --> VIS["Facecam Tracker<br/>FFmpeg 2fps + OpenCV YuNet"]
    SIG --> ASR["Faster-Whisper ASR<br/>Word-Level Timestamps"]
    VIS --> FRM["9:16 Framing Engine<br/>stack · crop · blur"]
    ASR --> SUB["ASS Karaoke & Titlebar Renderer"]
    FRM --> ENC["FFmpeg 1080×1920 Composer<br/>GPU Probe + x264 Fallback"]
    SUB --> ENC
    ENC --> OUT[("-14 LUFS Vertical MP4<br/>exports/")]
```

### Execution pipeline

1. **Ingestion & Validation**: Validates incoming URLs against SSRF allowlists (`http`/`https`, public non-private IP checks) or saves sanitized uploads to `uploads/`, extracting stream metadata and a 45-second quick preview (`prev_<id>.mp4`).
2. **Facecam Localization (`sc/frame.py`)**: Samples frames via FFmpeg (`640px` wide at `2 FPS`), runs `face_yunet.onnx` face detection, and detects stationary overlay borders across sampled frames to lock exact facecam rectangles.
3. **Highlight Scoring (`sc/highlights.py`, `sc/listen.py`)**: Scans decoded `16 kHz` audio tracks for sudden energy spikes and optional YouTube live-chat replays to locate candidate start/end windows (`15–59s` default).
4. **Audio Envelope Sync (`sc/produce.py`)**: Aligns downloaded clip slices to master audio using `100 Hz` log-RMS sliding-window correlation before rendering.
5. **Subtitle & Titlecard Synthesis (`sc/subs.py`, `sc/titlecard.py`)**: Formats active word-highlighted ASS dialogue layers and crisp top headline cards anchored cleanly along the facecam split seam.
6. **1080p Vertical Mastering**: Composites video layers, burns headlines/subtitles, probes working hardware encoders when `--fast` is enabled, normalizes audio (`-14 LUFS`, `192k`), and serves final clips via `/media/exports/`.

---

## Framing and Audio Engine

Chopper inspects detected face dimensions (`big_face = 0.13` width threshold) to switch dynamically between three vertical aspect strategies:

| Layout Mode | Trigger Condition | Composition Behavior |
|---|---|---|
| **`stack`** | Small live face / webcam overlay | Places facecam panel on top (`cam_share`: `0.38` Web / `0.40` CLI) stacked directly above full-width gameplay |
| **`crop`** | Talking head / podcast (`face > 13%` width) | Centers and smoothly follows the active face inside a full `1080×1920` crop window |
| **`blur`** | No face or overlay detected | Centers the source `16:9` frame over a Gaussian-blurred full-bleed background |

### Web Studio Workflows

* **Quick Batch Generation (`/api/generate-batch-clips`)**: Paste a YouTube stream URL or upload a VOD, specify batch count (`1–12` clips) and clip duration (`5–180s`), and let Chopper auto-discover peaks and render ready-to-download vertical clips.
* **Manual Frame & Export Studio (`/api/export-clip`)**: Fine-tune `start`/`end` timestamps (`<= 300s`), override `cam_x` / `cam_y` / `cam_w` / `cam_h` percentages visually, toggle overlays (`wasted`, `streamer_tag`), and render custom cuts.
* **Non-Destructive Headline Re-render (`/api/update-clip-headline`)**: Update headline title overlays on existing exported clips without repeating highlight detection or transcription.

---

## Getting Started

### Prerequisites

* **Python `3.10+`**
* **FFmpeg & FFprobe** available on system `PATH`
* **Node.js or Deno** runtime on `PATH` (used by `yt-dlp` for YouTube signature extraction)

### Installation

```bash
git clone https://github.com/abhinavv-13/chopper.git
cd chopper
pip install -r requirements.txt
```

### Run the Web Studio

```bash
python server.py
```

Open your browser at:

```text
http://127.0.0.1:8000
```

---

## Configuration

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `MAX_UPLOAD_SIZE` | `2147483648` (`2 GB`) | Maximum accepted multipart video upload size in bytes |
| `PROCESS_TIMEOUT` | `600` (`10m`) | Server processing timeout limit in seconds |
| `ALLOWED_ORIGINS` | `http://localhost:8000,http://127.0.0.1:8000,https://chopper.video` | Comma-separated CORS allowlist |
| `STREAMCLIPS_HOME` | `~/StreamClips` | Directory storing CLI output, cached models (`face_yunet.onnx`), watchlist, and `settings.json` |

### `settings.json` Overrides (`$STREAMCLIPS_HOME/settings.json`)

Override any pipeline default in JSON (`sc/settings.py`):

```json
{
  "scan_model": "tiny",
  "caption_model": "base",
  "language": null,
  "clips": 3,
  "min_len": 15,
  "max_len": 59,
  "layout": "auto",
  "cam_share": 0.40,
  "cap_font": "Arial Black",
  "cap_size": 86,
  "cap_words": 3,
  "cap_active": "FFD400",
  "crf": 21,
  "x264_preset": "fast",
  "loudness": -14,
  "audio_kbps": 192
}
```

---

## API Reference

All HTTP endpoints served by [`server.py`](./server.py):

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Returns server status, `uptime_seconds`, and active upload/export limits. |
| `POST` | `/api/process-url` | SSRF-validates a public stream URL, fetches `yt-dlp` metadata, and extracts a 45s preview clip (`prev_<id>.mp4`). |
| `POST` | `/api/upload` | Streams multipart `.mp4`/`.mov`/`.webm`/`.mkv` file uploads to `uploads/` and returns probed resolution/duration metadata. |
| `POST` | `/api/detect-facecam` | Samples frames and returns detected `cam_x`, `cam_y`, `cam_w`, `cam_h` percentages and detection method (`how`). |
| `POST` | `/api/detect-highlights` | Analyzes audio volume spikes and returns ranked highlight markers (`PEAK REACTION`, `CLUTCH MOMENT`, `HYPED CHAT`, `FUNNY MOMENT`, `WINNING PLAY`). |
| `POST` | `/api/generate-batch-clips` | Runs automated batch discovery & vertical `1080×1920` rendering from a URL or uploaded file (`count: 1–12`, `duration: 5–180s`). |
| `POST` | `/api/export-clip` | Renders a custom manual slice (`start`, `end`, custom facecam box, optional `wasted` & `streamer_tag`) to `exports/`. |
| `POST` | `/api/update-clip-headline` | Re-overlays an updated `titlecard` onto an existing exported clip. |

Static and generated media routes: `/media/uploads`, `/media/exports`, `/assets`, and `/`.

---

## CLI Usage

Chopper also includes a full headless CLI entrypoint in [`sc/cli.py`](./sc/cli.py) with `find`, `clip`, and `doctor` subcommands:

```bash
# Check FFmpeg, FFprobe, yt-dlp, JS runtime, AI models, and agent CLI availability
python -m sc.cli doctor

# Discover top recent streams for a topic
python -m sc.cli find --topic "Valorant" --when today --count 8

# Clip directly from one or more URLs with GPU encoding & custom layout
python -m sc.cli clip "https://www.youtube.com/watch?v=..." --clips 3 --layout stack --fast --min 15 --max 59

# Discover streams for a topic and clip automatically in parallel
python -m sc.cli clip --find --topic "chess" --when week --parallel 2 --language en
```

Key CLI options (`clip`): `--clips`, `--focus`, `--brain` (`auto | claude | codex | gemini | opencode | agent`), `--model`, `--section` (`1:00:00-2:30:00`), `--new-only`, `--layout` (`auto | stack | crop | blur`), `--cam` (`x,y,w,h`), `--cookies` (browser session auth), `--fast` (hardware encoder probe), `--repick`, `--keep-audio`.

---

## Project Structure

```text
chopper/
├── server.py                        # FastAPI server, SSRF/path guards, media endpoints & static mounts
├── requirements.txt                 # Python dependencies (FastAPI, Faster-Whisper, OpenCV, yt-dlp)
├── sc/                              # Core AI discovery, framing & FFmpeg rendering engine
│   ├── __init__.py
│   ├── brains.py                    # Agent/LLM moment-picker CLI orchestration
│   ├── cli.py                       # CLI entrypoint (`find`, `clip`, `doctor`)
│   ├── common.py                    # FFmpeg/ffprobe wrappers, audio decode & path utilities
│   ├── discover.py                  # Topic stream search & watchlist discovery
│   ├── frame.py                     # YuNet facecam localization & 9:16 layout engine
│   ├── highlights.py                # Multi-signal highlight scoring & moment selection
│   ├── listen.py                    # Whisper ASR & RMS acoustic spike detection
│   ├── media.py                     # Targeted range downloads via yt-dlp
│   ├── pipeline.py                  # End-to-end stream clipping coordinator
│   ├── produce.py                   # Audio envelope sync, GPU probe & clip encoding
│   ├── settings.py                  # Centralized defaults & settings.json loader
│   ├── subs.py                      # ASS animated karaoke subtitle generator
│   └── titlecard.py                 # Styled headline titlebar PNG overlay renderer
├── static/                          # Web Studio SPA & interactive GSAP/ScrollTrigger assets
│   ├── assets/                      # Chopper mascot artwork, loader media & showcase preview
│   ├── index.html                   # Interactive Chopper Web Studio UI
│   ├── chopper-loader.js            # Interactive Chopper HUD & progress controller
│   ├── sonner.css                   # Toast notifications
│   ├── gsap.min.js / ScrollTrigger.min.js / lucide.min.js
│   ├── 404.html / privacy.html / terms.html
├── uploads/                         # Ephemeral uploaded & preview media directory
├── exports/                         # Rendered 1080p vertical MP4 outputs
├── .gitignore
├── LICENSE
└── README.md
```

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `ffmpeg` or `ffprobe` missing | Install FFmpeg and add its `bin` folder to system `PATH` (`winget install Gyan.FFmpeg` on Windows or `brew install ffmpeg` on macOS). |
| YouTube URL fails metadata extraction | Ensure Node.js or Deno is installed on `PATH` for `yt-dlp`; for age-restricted streams in CLI mode pass `--cookies chrome`. |
| URL rejected (`400` private/internal IP) | `validate_public_url()` blocks loopback/private network destinations (`localhost`, `127.0.0.1`, LAN ranges) to prevent SSRF. Use public HTTP/HTTPS links or upload local files. |
| Facecam not locked in `stack` mode | Obscured or low-contrast webcams fall back cleanly to `blur` or face tracking, or set manual coordinates via `/api/export-clip` / CLI `--cam x,y,w,h`. |
| Hardware encoding falls back to CPU | `--fast` tests `h264_videotoolbox`, `h264_nvenc`, `h264_qsv`, and `h264_amf` at runtime and uses `libx264` automatically when none are available. |
| Port `8000` already in use | Stop the conflicting service or launch manually via `uvicorn server:app --port 8080`. |

---

## Author

**Abhinav** ([@abhinavv-13](https://github.com/abhinavv-13))

## License

MIT. See [LICENSE](LICENSE).
