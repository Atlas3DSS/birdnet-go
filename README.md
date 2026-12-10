# BirdNET-Go

## What We Cannot Say

- `certifies_zero_unknowns: false`.
- **Unmodified, stale fork of upstream `tphakala/birdnet-go`:** `Atlas3DSS/birdnet-go` was forked from `tphakala/birdnet-go` on 2026-09-10 at upstream commit `266f33786108836da8af7cc9cdf6d689d5994a57` (authored 2026-09-09 by Tomi P. Hakala) and is **898 commits behind** `tphakala/birdnet-go:main` (`0df23bf206609ce264e41a2ede191b7d830cbeff` as of 2026-12-09). Apart from this Atlas Epistemic Header in `README.md`, this fork carries **0 custom code, model, build, or configuration changes** relative to `266f33786108836da8af7cc9cdf6d689d5994a57`. None of the software, models, assets, or upstream documentation in this repository are Atlas original work.
- **No Atlas verification, build, or reproduction:** Atlas has executed **0 GitHub Actions runs**, published **0 releases**, and performed no build, test suite execution (`go test`, `frontend` Vitest/Playwright, `cmd/benchmark`, `cmd/perch-benchmark`), hardware test, or security audit on this fork. All upstream feature, accuracy, latency, 24/7 uptime, and Raspberry Pi 4 / Linux / Windows / macOS compatibility statements below are unverified by Atlas.
- **No post-2026-09-09 security or bug fixes:** Upstream `SECURITY.md` states that only the latest release receives security fixes. This fork snapshot omits all 898 upstream commits merged between 2026-09-09 and 2026-12-09.
- **Hardware, runtime, and network boundaries:** This README does not bound CPU/RAM/thermal ceilings on Raspberry Pi or single-board computers, ultrasonic microphone requirements (up to 256 kHz for BattyBirdNET), or classifier false-positive/false-negative rates across acoustic environments. Although the upstream summary writes "Local-only by default", `PRIVACY.md` documents default read-only external network calls to YR.no (weather) and Wikimedia Commons / AviCommons (bird images).
- **Upstream pointers remain active:** The preserved `install.sh` snippet, release links, badges, wiki links, and `git clone` URL below point to `tphakala/birdnet-go`, not `Atlas3DSS/birdnet-go`.

## What We Can Falsify

| Statement | Binary Kill Condition | Status |
|---|---|---|
| All non-`README.md` files on `Atlas3DSS/birdnet-go:main` match upstream `tphakala/birdnet-go` commit `266f33786108836da8af7cc9cdf6d689d5994a57` with 0 fork releases and 0 fork CI runs. | `git diff 266f33786108836da8af7cc9cdf6d689d5994a57..HEAD -- ':!README.md'` is non-empty, or `Atlas3DSS/birdnet-go` publishes a release or runs a workflow. | **not yet falsified** (checked 2026-12-09: `ahead_by: 0`, `behind_by: 898`, 0 releases, 0 Actions runs) |
| Commit `266f33786108836da8af7cc9cdf6d689d5994a57` embeds BirdNET v2.4 model files in `internal/classifier/data/` and at least 40 species label files in `internal/classifier/data/labels/V2.4/`. | `internal/classifier/data/BirdNET_GLOBAL_6K_V2.4_Model_FP32.tflite` is missing or `internal/classifier/data/labels/V2.4/` contains fewer than 40 files. | **not yet falsified** (checked 2026-12-09: TFLite/ONNX v2.4 files present; 42 label files in `labels/V2.4/`) |
| Upstream README L173 comment (`task setup-dev # installs Go 1.25...`) matches the Go version installed by `Taskfile.yml` at `266f33786108836da8af7cc9cdf6d689d5994a57`. | `go.mod` specifies a Go version other than `1.25.x` while `Taskfile.yml` derives `GO_VERSION` from `go.mod`. | **falsified** (`go.mod` declares `go 1.27.0` and `Taskfile.yml` parses `GO_VERSION` from `go.mod`) |
| Upstream README L58 and L108 ("15 UI languages") match the frontend locale table at `266f33786108836da8af7cc9cdf6d689d5994a57`. | `frontend/src/lib/i18n/config.ts` exports a `LOCALES` count other than 15. | **falsified** (`config.ts` exports 16 `LOCALES`, adding `nb` / Norsk bokmål, matching 16 `.json.gz` files in `internal/speciesdict/data/`) |
| Upstream README L59 ("Local-only by default") implies zero default outbound network calls. | `PRIVACY.md` or default runtime code documents or performs outbound requests under default configuration. | **falsified** (`PRIVACY.md` documents default read-only calls to YR.no and Wikimedia Commons / AviCommons; `SENTRY_DSN` defaults to empty in `Taskfile.yml`) |
| Commit `266f33786108836da8af7cc9cdf6d689d5994a57` builds via `task`, passes `go test ./...` and `frontend` Vitest/Playwright suites, and classifies bundled fixtures (`soundscape.wav`, `tawnyowl.wav`) across target platforms. | Any build, test command in `Taskfile.yml` / `frontend/package.json`, or platform audio run exits non-zero or fails classification on bundled fixtures. | **untested** (0 Atlas builds, test runs, or hardware runs executed on this fork) |

## What We Cannot Falsify

The following are chosen human commitments, governance decisions, and licensing boundaries; they carry zero weight inside empirical or formal verdicts:

- **Fork retention and documentation scope:** Retaining a historical mirror of `tphakala/birdnet-go` at commit `266f33786108836da8af7cc9cdf6d689d5994a57` and prepending this Atlas Epistemic Header while preserving the upstream README verbatim below.
- **License commitment:** Upstream licensing under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** (`LICENSE`), non-commercial restriction on embedded eBird/Clements taxonomy data (eBird API Terms of Use), and upstream contributor terms (`CONTRIBUTING.md`).
- **Upstream product and privacy priorities:** Upstream choices favoring local-first self-hosted wildlife monitoring, volunteer-maintained hobby-project support limits (`PRIVACY.md`, `SECURITY.md`), opt-in telemetry policy, and upstream community channels (GitHub, Discord) operated by `tphakala/birdnet-go`.

---

> **Upstream README verbatim (`tphakala/birdnet-go` @ `266f33786108836da8af7cc9cdf6d689d5994a57`):** Everything below this line is the unmodified upstream documentation authored by Tomi P. Hakala and `tphakala/birdnet-go` contributors, preserved verbatim for attribution and reference.

<p align="center">
  <img src="doc/BirdNET-Go-logo.webp" />
</p>
<p align="center">
  <!-- Project Status -->
  <a href="https://github.com/tphakala/birdnet-go/releases">
    <img src="https://img.shields.io/github/v/release/tphakala/birdnet-go?include_prereleases&style=flat-square&color=blue">
  </a>
  <a href="https://creativecommons.org/licenses/by-nc-sa/4.0/">
    <img src="https://badgen.net/badge/License/CC-BY-NC-SA%204.0/green">
  </a>
  <img src="https://badgen.net/badge/OS/Linux%2C%20Windows%2C%20macOS/blue">

  <br>

  <!-- Code Quality -->
  <a href="https://golang.org">
    <img src="https://img.shields.io/badge/Built%20with-Go-teal?style=flat-square&logo=go">
  </a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/tphakala/birdnet-go">
    <img src="https://img.shields.io/ossf-scorecard/github.com/tphakala/birdnet-go?label=OpenSSF%20Scorecard&style=flat-square">
  </a>

  <br>

  <!-- Community -->
  <a href="https://github.com/tphakala/birdnet-go/network/members">
    <img src="https://img.shields.io/github/forks/tphakala/birdnet-go?style=flat-square&color=purple">
  <a href="https://github.com/tphakala/birdnet-go/graphs/contributors">
    <img src="https://img.shields.io/github/contributors/tphakala/birdnet-go?style=flat-square&color=orange">
  </a>
  </a>
  <a href="https://github.com/tphakala/birdnet-go/issues">
    <img src="https://img.shields.io/github/issues/tphakala/birdnet-go?style=flat-square&color=red">
  </a>
  <a href="https://discord.gg/gcSCFGUtsd">
    <img src="https://img.shields.io/discord/1416220486433767436?style=flat-square&logo=discord&color=5865F2&label=Discord">
  </a>

  <a href="https://coderabbit.ai">
    <img src="https://img.shields.io/coderabbit/prs/github/tphakala/birdnet-go?utm_source=oss&utm_medium=github&utm_campaign=tphakala%2Fbirdnet-go&labelColor=171717&color=FF570A&link=https%3A%2F%2Fcoderabbit.ai&label=CodeRabbit+Reviews">
  </a>
</p>

**Realtime soundscape analyser for birds, wildlife, and bats.**

Self-hosted, 24/7, local AI inference. BirdNET-Go ingests soundcard input or network audio streams, runs multi-model classification, and presents detections in a fast web UI. Runs on a Raspberry Pi.

## Highlights

- **Multi-model AI gallery**: install BirdNET v2.4, Google Perch v2, BattyBirdNET regional bat classifiers, and the BirdNET Geomodel v3.0 from inside the app, no rebuild needed.
- **Run multiple models in parallel** against separate audio sources and let cross-model agreement boost confidence on shared detections.
- **Live spectrogram streaming** and **detection heatmaps** rendered straight in the browser.
- **Alert rules engine** that routes detections to Discord, Slack, Telegram, ntfy, Pushover, Gotify, Matrix, webhooks, browser push, MQTT (with Home Assistant discovery), shell scripts, and BirdWeather.
- **Production-ready ops**: onboarding wizard, OIDC/SSO, TLS certificate management, hot-reload settings, system health page, database doctor, and one-click support dumps.
- **Installable as a PWA**, with 15 UI languages and species names in 40+ languages.
- **Local-only by default**. Optional Sentry telemetry is strictly opt-in.

## Quick install

Debian, Ubuntu, and Raspberry Pi OS:

```bash
curl -fsSL https://github.com/tphakala/birdnet-go/raw/main/install.sh -o install.sh
bash ./install.sh
```

Docker images are published for `linux/amd64` and `linux/arm64`. Pre-built binaries for Linux, Windows, and macOS ship with each [release](https://github.com/tphakala/birdnet-go/releases). See the [installation guide](https://github.com/tphakala/birdnet-go/wiki/installation), [hardware recommendations](https://github.com/tphakala/birdnet-go/wiki/hardware), and [security guide](https://github.com/tphakala/birdnet-go/wiki/security) for details.

## Web Dashboard

<img src="doc/BirdNET-Go-dashboard.webp" />

## Features

### Detection

- **BirdNET v2.4** (default, embedded, 6,500+ bird species)
- **Google Perch v2** via ONNX (14,795 species across birds, insects, amphibians, and mammals) with taxonomy-based species names
- **BattyBirdNET** bat classifiers, 11 regional models covering Africa, the Americas, East Asia, Europe, the Middle East, South Asia, Southeast Asia, and the USA (Linux + ultrasonic-capable device)
- **BirdNET Geomodel v3.0** for location-based range filtering (12,012 species)
- **Cross-model detection consensus**: agreement between models strengthens confidence and flags disagreements for review
- **Custom classifiers**: bring your own TFLite model and label set
- **Configurable false-positive filtering** for accurate results: Deep Detection (repeat-confirmation within a 15-second window), per-species dynamic thresholds, location-based range filter, privacy and dog-bark filters, and per-classifier bat false-positive levels ([guide](https://github.com/tphakala/birdnet-go/wiki/BirdNET-Go-Guide#deep-detection))
- Per-model and per-source confidence thresholds

### Audio inputs

- Soundcard capture and RTSP / RTSPS streams, including multiple sources in parallel with independent model assignment
- Sample rates up to 256 kHz for ultrasonic bat detection
- Audio liveness watchdog with tiered recovery for flaky streams
- Stream sample-rate probing and per-model recommendation banners in the UI
- Audio equalizer, per-source quiet hours, daylight filter, and extended capture mode
- Offline analysis of audio files

### Interface

- Svelte 5 + TypeScript single-page app
- Installable as a Progressive Web App (PWA)
- Onboarding wizard for first-run setup
- Live spectrogram visualization for active streams ([live audio streaming](https://github.com/tphakala/birdnet-go/wiki/BirdNET-Go-Guide#live-audio-streaming))
- Detection heatmaps with ONNX-accelerated rendering
- Customizable dashboard layout, color schemes, and a "Currently Hearing" card
- Multiselect and bulk actions on the detections list
- Browser terminal (xterm.js over WebSocket PTY) for in-app administration
- 15 UI languages: English, German, French, Spanish, Portuguese, Dutch, Polish, Italian, Czech, Slovak, Hungarian, Finnish, Swedish, Danish, Latvian
- Species names in 40+ languages

### Alerts and integrations

- Configurable alert rules engine with per-rule conditions, schedules, and delivery targets
- Multi-target delivery via [shoutrrr](https://github.com/nicholas-fedor/shoutrrr): Discord, Slack, Telegram, ntfy, Pushover, Gotify, Matrix, Bark, IFTTT, and more
- Webhooks with custom templates, shell-script hooks, and browser push notifications
- MQTT publishing with Home Assistant auto-discovery
- BirdWeather.com API integration
- Prometheus metrics endpoint
- Live spectrogram and realtime log output for OBS overlays on bird-feeder streams

### Storage and data

- SQLite (default) or MySQL with retry-aware write paths for contention
- Automatic backups with real-time status polling
- Format-aware audio clip export
- Embedded eBird/Clements taxonomy (2,374 genera, 254 families, 11,145 species) for fast offline lookups

### Operations

- System Health diagnostics page covering audio pipeline, models and inference, network, and the datastore
- Database doctor for diagnosis and schema repair
- Help & Support page with guided bug reporting and one-click support dumps
- OIDC / SSO with Google, GitHub, and generic providers, including RP-Initiated Logout
- TLS certificate management UI with transactional writes and backup/restore
- Hot-reload for settings, model installs, and per-source model assignments (no restart)
- Optional, opt-in Sentry telemetry with strict privacy filtering

### Platform

- Linux, Windows, and macOS
- Single static binary with the BirdNET TFLite model embedded
- Optional ONNX Runtime for Perch, BattyBirdNET, and BirdNET Geomodel v3.0 ([install guide](https://github.com/tphakala/birdnet-go/wiki/ONNX-Runtime-Installation))
- Multi-arch Docker images
- Runs comfortably on a Raspberry Pi 4 or equivalent 64-bit single-board computer

## Documentation

- [FAQ](https://github.com/tphakala/birdnet-go/wiki/FAQ) - common questions, issues, and workarounds
- [User guide](https://github.com/tphakala/birdnet-go/wiki/BirdNET-Go-Guide)
- [Installation](https://github.com/tphakala/birdnet-go/wiki/installation)
- [Hardware recommendations](https://github.com/tphakala/birdnet-go/wiki/hardware)
- [ONNX Runtime installation](https://github.com/tphakala/birdnet-go/wiki/ONNX-Runtime-Installation)
- [Detection pipeline](https://github.com/tphakala/birdnet-go/wiki/detection-pipeline)
- [Database Doctor](https://github.com/tphakala/birdnet-go/wiki/Database-Doctor)
- [Training a custom classifier](https://github.com/tphakala/birdnet-go/wiki/Training-a-Custom-Classifier)
- [Cloudflare Tunnel](https://github.com/tphakala/birdnet-go/wiki/cloudflare_tunnel_guide)
- [Security](https://github.com/tphakala/birdnet-go/wiki/security)
- [Telemetry and privacy](https://github.com/tphakala/birdnet-go/wiki/telemetry-privacy)
- [RTSP troubleshooting](https://github.com/tphakala/birdnet-go/wiki/rtsp-troubleshooting)

## Development setup

> See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guide.

```bash
git clone https://github.com/tphakala/birdnet-go.git
cd birdnet-go

# Install Task (if not already installed)
# Linux: sh -c "$(curl --location https://taskfile.dev/install.sh)" -- -d -b /usr/local/bin
# macOS: brew install go-task

task setup-dev    # installs Go 1.25, Node LTS, build tools, linters, Playwright
task              # build
task dev_server   # hot-reload dev server (or: air realtime)
```

## Community

Join the [Discord server](https://discord.gg/gcSCFGUtsd) for support, discussions, and updates.

## Related projects

### Core and extensions

- [BirdNET-Analyzer](https://github.com/birdnet-team/BirdNET-Analyzer): upstream BirdNET project
- [BirdNET-Go Classifiers](https://github.com/tphakala/birdnet-go-classifiers): enhanced BirdNET classifiers with additional species
- [BattyBirdNET-Analyzer](https://github.com/rdz-oss/BattyBirdNET-Analyzer): bat classifier models, installable via the in-app gallery

### Companion tools

- [birda](https://github.com/tphakala/birda): fast CLI for offline bird species detection on existing audio files, using BirdNET and Perch AI models
- [birda-gui](https://github.com/tphakala/birda-gui): desktop GUI for birda (Electron + Svelte 5) for audio analysis, detection browsing, and species visualization

### System integration

- [Cockpit BirdNET-Go](https://github.com/tphakala/cockpit-birdnet-go): web-based system management plugin using the Cockpit framework

### Migration tools

- [BirdNET-Pi2Go](https://github.com/tphakala/birdnet-pi2go): database converter for migrating from BirdNET-Pi (deprecated, not compatible with the current BirdNET-Go database schema; a native import is planned)

### Hardware solutions

- [BirdNET-Go ESP32 RTSP Microphone](https://github.com/Sukecz/birdnetgo-esp32-rtsp-mic): ESP32-based RTSP streaming microphone
- [ESP32 Audio Streamer](https://github.com/jpmurray/esp32-audio-streamer): alternative ESP32 RTSP streaming solution
- [M5Stack Atom Echo RTSP Mic](https://github.com/stedrow/birdnetgo-m5stack-atom-echo-rtsp-mic): RTSP audio server for M5Stack Atom Echo, no soldering required
- [M5Stack AtomS3 Lite PDM Mic](https://github.com/matthew73210/birdnetgo-m5stack-AtomS3-Lite-PDM-rtsp-mic): RTSP audio server with MEMS PDM microphone

### Mobile apps

- [Perch](https://github.com/arunrajiah/perch): open-source Android/iOS companion app. Connects to BirdNET-Go via the BirdWeather API. Live detection feed, audio playback, species browser, 14-day chart, and notifications for favourite species. MIT licensed.

## Contributing

Contributions are welcome.

For setup, workflow, and quality gates, see [CONTRIBUTING.md](CONTRIBUTING.md):

- [TL;DR quick start](CONTRIBUTING.md#tldr---quick-start-for-experienced-developers): 5-minute setup
- [Development workflow](CONTRIBUTING.md#development-workflow): hot reload, git hooks, testing
- [License and privacy](CONTRIBUTING.md#license-and-legal): CC BY-NC-SA 4.0, privacy by design

All contributions must follow privacy-by-design principles, the automated code-quality gates, and the CC BY-NC-SA 4.0 license terms.

## Data sources

### Taxonomy data

BirdNET-Go embeds taxonomy data derived from the eBird/Clements Checklist:

- **Source**: [eBird API v2](https://api.ebird.org/v2/ref/taxonomy/ebird)
- **Copyright**: (c) Cornell Lab of Ornithology
- **License**: used under eBird API Terms of Use for non-commercial purposes
- **Attribution**: taxonomy data powered by [eBird.org](https://ebird.org)
- **Coverage**: 2,374 genera, 254 families, 11,145 species

For more information, see the [eBird Taxonomy](https://ebird.org/science/use-ebird-data/the-ebird-taxonomy).

## License

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International.

## Authors and acknowledgements

Created and maintained by Tomi P. Hakala.

A growing list of community contributors keeps the project moving forward. The current list lives on the [GitHub contributors page](https://github.com/tphakala/birdnet-go/graphs/contributors).

The BirdNET AI model is by the K. Lisa Yang Center for Conservation Bioacoustics at the Cornell Lab of Ornithology in collaboration with Chemnitz University of Technology (Stefan Kahl, Connor Wood, Maximilian Eibl, Holger Klinck).

Google Perch v2 ONNX conversion by [Justin Chuby](https://huggingface.co/justinchuby/BirdNET-onnx). BattyBirdNET bat classifier models by [R.D. Zinck](https://github.com/rdz-oss/BattyBirdNET-Analyzer). BirdNET label translations by Patrick Levin for the BirdNET-Pi project by Patrick McGuire.
