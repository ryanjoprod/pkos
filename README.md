# PKOS — Personal Knowledge Operating System

## Overview

PKOS is a self-hosted, multi-user AI platform that runs entirely on a single homelab server. It serves local LLMs through Ollama and Open WebUI, gives them long-term memory with PostgreSQL and Qdrant, and grounds them in personal knowledge from an Obsidian vault (synced with Syncthing), Wiki.js, and a folder of documents. A family of small MCP tools (filesystem, git, calendar, and a Whisper/Piper speech pipeline with YouTube-to-transcript ingestion) lets the models act on that data. Everything runs in Docker, built in layers so any piece can be swapped out without a rebuild. Remote access is private-by-default: Tailscale and Caddy are the only way in, and Authentik provides single sign-on with mandatory MFA. The project is FOSS-first and privacy-aligned, and was built for modest, older hardware, so the docs record the real limits found along the way (VRAM ceilings, a CPU without AVX2, Pascal/Maxwell driver constraints) alongside the setup steps.

This repository holds the build documentation: the master plan (`PKOS_Implementation_Plan.md`), the version history (`PKOS_Change_Log.md`), one deliverable per phase (`PKOS_Phase*.md`), the second-GPU setup notes, and a glossary.

## Docker containers

Names in `code` are the `container_name` values used in the compose files.

### AI and inference

| Container | Role |
|---|---|
| `ollama` | Local LLM inference, using both GPUs |
| `open-webui` | Chat interface, RAG, and tool-calling front end |
| `postgres` | Open WebUI's database |
| `qdrant` | Vector store for RAG |
| `searxng` | Self-hosted metasearch backend for Open WebUI web search (internal only; opt-in per chat) |
| `mcpo` | Bridges MCP tool servers to Open WebUI (custom build: `ghcr.io/open-webui/mcpo:main` plus `ffmpeg`) |
| Whisper server | Speech-to-text (`whisper.cpp`, custom CPU build compiled without AVX2) |
| Piper TTS | Text-to-speech (`openedai-speech-min`, Piper-only variant) |

### Identity and access

| Container | Role |
|---|---|
| `authentik-server` | SSO / OIDC provider |
| `authentik-worker` | Authentik background worker |
| `authentik-postgresql` | Authentik database |
| `authentik-redis` | Authentik cache |
| `tailscale` | Private network access (sidecar) |
| `caddy` | Reverse proxy and HTTPS; shares Tailscale's network namespace |

### Knowledge and automation

| Container | Role |
|---|---|
| `wikijs` | Wiki (SSO through Authentik) |
| `wikijs-postgres` | Wiki.js database |
| `syncthing` | Obsidian vault sync |
| `knowledge-watcher` | Custom watcher that pushes new files into Open WebUI Knowledge collections |
| `radicale` | CalDAV calendar, used by the calendar MCP tool |
| Activepieces (app and worker) | Workflow automation for the video-upload and transcription pipeline |
| Garage | S3-compatible object storage for Activepieces file uploads |

### Monitoring and operations

| Container | Role |
|---|---|
| `prometheus` | Metrics collection |
| `grafana` | Dashboards and alerting |
| `node-exporter` | Host metrics |
| `cadvisor` | Per-container metrics (disk stats don't work on this host's storage driver) |
| `nvidia-gpu-exporter` | GPU metrics (known not to work as deployed; see Phase 6) |
| `blackbox-exporter` | Endpoint and TLS certificate expiry probes |
| `ntfy` | Self-hosted push notifications for Grafana alerts |
| Homepage | Dashboard linking every service |
| `portainer` | Container management (runs from its own standalone compose file) |

The stack is split across several compose files (`ai`, `infrastructure`, `knowledge`, `monitoring`, `homepage`, `whisper`, `piper`, `activepieces`, `garage`, `search`) that must always be chained together with `-f`. `portainer.yml` is deliberately standalone.

Not currently running: Hermes Agent (removed after hitting an 8GB-VRAM ceiling; the investigation is kept as a reference), and the researched-but-unbuilt ComfyUI addition.

## Tested on

A single home server (all containers run on this one host):

| Component | Spec |
|---|---|
| CPU | AMD FX-8350 (Piledriver, 2012; 8 threads; no AVX2) |
| Motherboard | Gigabyte GA-990FXA-UD5 (two full-bandwidth PCIe 2.0 x16 slots) |
| RAM | 32GB |
| GPU 0 | NVIDIA GTX 1080, 8GB VRAM (Pascal, compute capability 6.1) |
| GPU 1 | Gigabyte GTX 970 (`GV-N970G1-GAMING-4GD`), 4GB VRAM (Maxwell, compute capability 5.2) |
| Power supply | 750W |
| Storage | About 3TB `/data` pool (one LVM volume group across three disks), plus a separate LVM system disk |
| OS | Debian 13 ("Trixie"), 6.12 LTS kernel |
| GPU driver | NVIDIA 580 branch (580.173.02), pinned because it is the last branch supporting both Maxwell and Pascal |
| Container runtime | Docker Engine and Compose plugin, with the NVIDIA Container Toolkit; Docker data-root relocated to `/data/docker` |

Notes for similar hardware:

- Pascal GPUs on Debian 13 need the pinned 580 driver and an explicit `libcuda1` install, or Ollama silently falls back to CPU. See `PKOS_Phase1_NVidia.md` and the Phase 1 section of `PKOS_Implementation_Plan.md`.
- The FX-8350 lacks AVX2, so prebuilt `whisper.cpp` images crash with an illegal-instruction error. The stack builds it from source instead.
- 8GB of VRAM alone caps Ollama at a 4,096-token context by default. The second GPU and per-model context variants fix this; see `PKOS_Second_GPU_Setup.md`.
