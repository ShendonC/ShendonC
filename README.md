<img src="banner.svg" alt="ShendonC — media engineering, real-time WebRTC, generative-AI pipelines" width="100%">

Media engineer, computer science student, and creative technologist building
deterministic video pipelines, real-time WebRTC software, and generative-AI
production workflows.

I work on post-training evaluation and quality alignment for frontier
generative video models at **micro1 (remote)**, and produce/edit broadcast and
digital video at **Band (Grupo Bandeirantes)**. I started in hardware before
software — soldering boards, flashing firmware, and debugging the physical
layer first.

---

### Live Systems & Broadcast Production

| Work | Role & Scope | Engineering & Deliverables | Reference |
|---|---|---|---|
| **RunaCast** | Creator & Full-Stack Engineer | 1440p/60fps P2P WebRTC screen-sharing & watch-party platform. Cloudflare Pages/Workers + Durable Objects (WebSocket Hibernation at `0 GB-s`), Opus Stereo 192 kbps + Web Audio 200% GainNode, TypeScript/React + Electron IPC Discord/Vencord plugin (18 handlers, MiniPiP, hot-swap picker, SHA-256 auto-updater), Rust Windows WASAPI loopback audio helper, cross-platform installers. | [runacast.pages.dev](https://runacast.pages.dev) · [Architecture](https://github.com/ShendonC/runacast) |
| **Café com a Brisa** *(Band FM 96.1)* | Official Editor & End-to-End Post-Production Lead | Brand identity, custom vector logo, 8.4s Full HD broadcast openings, ProRes 4444 animated lower thirds, 3-camera studio editing with vertical split-screens, adaptive Rec.709 color grading, `-14 LUFS` mastering, and Python + FFmpeg + Whisper + ExtendScript automation. Delivered 5 full broadcast episodes (25–28 min) and 35+ vertical Reels. | [Full Episode](https://www.youtube.com/watch?v=RqbkGDTUceI) · [Pipeline Notes](https://github.com/ShendonC/broadcast-ai-pipeline-architecture) |
| **Quem Ama Não Esquece** *(Band)* | AI Video & Digital Content Producer | End-to-end generative-AI digital novela workflow: LLM scripting and breakdown, consistent character/scene synthesis, neural TTS, lip-sync, and multi-platform broadcast finishing. | [Trailer](https://youtu.be/c7-9kNF8siw) · [Full Episode](https://youtu.be/AMpjfD5m5Vs) |
| **Programmatic Media Channels** | Pipeline Architect | Autonomous end-to-end video pipelines (Python, FFmpeg `-14 LUFS`, Whisper word-level captions, 60fps HTML5/GSAP motion rendering) crossing 500k+ organic views in month 1. | [60fps Showreel](https://youtu.be/PkWnTRz1NCU) |

---


<p align="center">
  <img src="https://raw.githubusercontent.com/ShendonC/runacast/main/assets/runa_suite_crest.gif" alt="Runa Suite ecosystem crest" width="760">
</p>

### Open-Source Repositories

| Repository | Stack | What It Does |
|---|---|---|
| [ffmpeg-broadcast-mastering](https://github.com/ShendonC/ffmpeg-broadcast-mastering) | Python (stdlib), FFmpeg | Injection-safe `-filter_complex` compiler: surgical vocal DSP, dynamic sidechain BGM ducking, millisecond SFX cues, and two-pass linear EBU R128 (`-14.0 LUFS` / `-1.5 dBTP`). |
| [gsap-60fps-video-renderer](https://github.com/ShendonC/gsap-60fps-video-renderer) | Python, HTML5/GSAP, Playwright, FFmpeg | Virtual-time 60fps renderer (`window.__seekToFrame`) with cubic-bezier spring overshoot physics, isolated headless Chromium capture, and zero-copy raw RGBA FFmpeg piping (`libx264` / `ProRes 4444`). |
| [vlm-video-qa-critic](https://github.com/ShendonC/vlm-video-qa-critic) | Python (stdlib), JSON Schema | Closed-loop video QA validator for 9:16 and 4:5 mobile safe zones, facial occlusion clearance, caption line-wrap/reading-speed budgets, and post-VO outro tails (`>= 2.0s`). |
| [runacast](https://github.com/ShendonC/runacast) | Architecture, WebRTC, Cloudflare, Rust | System design, Durable Objects WebSocket Hibernation signaling specs, and Discord/Vencord plugin documentation for [runacast.pages.dev](https://runacast.pages.dev). |
| [broadcast-ai-pipeline-architecture](https://github.com/ShendonC/broadcast-ai-pipeline-architecture) | System Design, FFmpeg, Whisper | Architectural blueprints for multi-cam broadcast automation and generative-AI short drama production. |
| [video-ai-eval-rubrics](https://github.com/ShendonC/video-ai-eval-rubrics) | Evaluation Taxonomy, JSON Schema | Vendor-neutral evaluation rubrics for auditing temporal continuity, motion physics, lighting consistency, and prompt adherence in generative video models. |
| [chargegrid-ev-intelligence](https://github.com/ShendonC/chargegrid-ev-intelligence) | Python, Flask, SQLite, Modbus TCP, ESP32 | EV charging station orchestration platform with Dynamic Load Management, simulated Modbus TCP, ESP32 bridge, and 414 automated tests. |

---

### Hardware & Research

- **SlimeVR trackers from scratch** — soldered IMU modules, flashed firmware, and patched source-level tracking bugs directly in code.
- **Mechatronics foundation** — board-level electronics and remote-control hardware loops built from scratch.
- **Quantum machine learning** — undergraduate research on hybrid classical-quantum pipelines (ResNet feature extraction feeding variational quantum circuits in PennyLane, alongside Qiskit and QASM).

---

### Core Stack

