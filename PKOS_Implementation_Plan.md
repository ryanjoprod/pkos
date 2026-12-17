# PKOS — Personal Knowledge Operating System
## Comprehensive Implementation Plan (v2.69)

*Synthesized from: `initial_build_out.md`, `stage1_design_document.md`, `pkos_starter.md`, `pkos_starter_2.md`*
*Version history lives in `PKOS_Change_Log.md`.*

---

## 0. How This Document Reconciles the Four Drafts

Read together, the four source documents tell a story of scope growing with each pass:

| Draft | Framing |
|---|---|
| `initial_build_out.md` | A self-hosted AI chatbot with memory and document search — 5 phases |
| `stage1_design_document.md` | A 75–150 page enterprise architecture doc — 15 chapters, 5 volumes |
| `pkos_starter.md` | Renamed "PKOS," adds a Knowledge Service, Personal Data Layer, ADRs |
| `pkos_starter_2.md` | Adds an AI Gateway, workspaces, per-user quotas — then admits the full repo can't actually be produced in one sitting |

That last admission is worth taking seriously. Each draft added real, useful ideas — but also added abstraction (Knowledge Service, AI Gateway, workspaces, RBAC, ADRs) sized for a team maintaining a multi-tenant product, not one person running a homelab on an FX-8350 and a GTX 1080. This plan keeps the good ideas from all four, but makes two changes:

1. **It sequences by dependency and payoff, not by document structure.** You get a working, chatting, GPU-accelerated assistant in Phase 2, not Phase 5.
2. **It substitutes "build vs. use" decisions where they matter.** Open WebUI (the frontend all four drafts already chose) turns out to already ship RAG, OIDC/OAuth login, RBAC, a Functions/Pipes plugin system, and native MCP/OpenAPI tool-server support. That covers most of what the "Knowledge Service" and "AI Gateway" concepts were reaching for. Custom versions of those are pushed to a *later, optional* phase — build them only if the built-in versions actually fall short in practice.

Everything else — the phase-by-phase structure, the storage layout, the security posture, the backup rules — is a direct merge of what all four drafts agreed on.

---

## 1. Executive Summary

**PKOS** — *"Your knowledge. Your AI. Your infrastructure."*

A self-hosted, multi-user AI platform that runs local LLM inference (Ollama), gives it long-term memory (PostgreSQL + Qdrant), grounds it in personal knowledge (Obsidian, Wiki.js, documents), and exposes it securely from outside the home (Caddy + Authentik + Tailscale) — built in Docker, in layers, so any one piece can be upgraded or replaced without a rebuild.

One interaction surface sits on top of that: **Open WebUI** for web-based chat, RAG, and document upload. A second surface — Hermes Agent, for autonomous tool-using tasks reachable from messaging apps — was attempted (Phase 2b) and removed after hitting a real hardware ceiling; see Section 6 and the Phase 2b deliverable for the full account.

**Non-goals for v1:** multi-tenant SaaS-grade isolation, a custom-built AI orchestration layer, a dedicated microservice for document indexing, and per-workspace quotas. These are documented in the roadmap (Section 11) and are worth revisiting only once the core system has been in daily use for a few weeks.

---

## 2. Current State & Hardware Reality Check

| Component | Spec | Implication |
|---|---|---|
| CPU | AMD FX-8350 (Piledriver, 2012-era, 8 threads) | Fine for I/O-bound container workloads; will bottleneck on CPU-side embedding generation, OCR, or running many services concurrently. Keep non-essential services off until the core loop is solid. |
| GPU | NVIDIA GTX 1080, 8GB VRAM | Comfortably runs 8B-class quantized models. Does **not** fit newer flagship models discussed below. |
| RAM | 32GB | Plenty for Postgres + Qdrant + Ollama + Open WebUI + a modest knowledge stack running simultaneously. |
| Storage | 3TB local | Sufficient for models, vault, wiki, and document corpus; plan off-box backup separately (Section 9). |

**A model-choice note worth flagging explicitly:** the original drafts specified "Hermes 3" as the primary model. That's still a solid, current choice — Nous Research's Hermes 3 family (3B/8B/70B/405B) remains directly installable via `ollama pull hermes3:8b`, and the 8B variant fits the GTX 1080 at Q4 quantization (roughly 5GB VRAM, leaving headroom for an embedding model). Since that draft was written, Nous Research has released Hermes 4 and Hermes 4.3 — but those ship at 35B–36B parameters, need on the order of 22GB VRAM at Q4, aren't in the default Ollama library (they require importing a community GGUF via a Modelfile), and won't run on this hardware without a GPU upgrade. **Recommendation: stay on Hermes 3 8B (or Qwen 3 8B as a close alternative) until/unless the GPU is upgraded.**

**On Hermes Agent — attempted in Phase 2b, removed after a real hardware ceiling, not a config mistake.** It's a separate Nous Research project from the Hermes LLM family above (an autonomous agent framework, not a model) — that distinction stayed relevant throughout the whole investigation. It requires a model with tool-calling, an explicit thinking/reasoning mode, *and* a genuine ≥64K context window, simultaneously, in whatever it's pointed at. Nothing that fits comfortably in 8GB VRAM cleared all three at once — the closest candidate (a community DeepSeek-R1 tool-calling variant) technically passed every check but proved unreliable at actually invoking tools rather than guessing at answers. This isn't a Hermes-Agent-specific quirk either: OpenClaw, a comparable and far more widely-used project, states the identical ~64K floor for local models and recommends 24GB+ GPUs — this whole category of framework appears to assume more VRAM than this hardware tier provides. Full investigation, every model tried, and the exact failure modes are in the Phase 2b deliverable, kept as a reference rather than deleted, specifically so this doesn't get re-attempted from scratch without knowing it already hit a wall.

**Hardware upgrade priority (unchanged from the original draft, still sound):** GPU → CPU → RAM. Candidates when the time comes: RTX 3060 12GB, RTX 4070 12GB, RTX 4080, RTX 4090 — a 24GB+ card is the threshold that opens up the larger Hermes releases, similar-sized models generally, and the local agentic frameworks that hit a wall here (Section 6, Phase 2b).

---

## 3. Final Architecture

```text
                              Internet
                                 │
                             Tailscale
                                 │
                     Caddy (reverse proxy, TLS via Tailscale certs)
                                 │
                        Authentik (OIDC / SSO / MFA)
                                 │
                 ┌───────────────┴───────────────┐
                 │                               │
            Open WebUI                       Wiki.js
   (chat · RAG · RBAC · Functions/MCP)     (shared docs)
                 │
     ┌───────────┼───────────────┬───────────────┐
     │           │               │               │
  Ollama    PostgreSQL        Qdrant        MCP Servers
 (Hermes 3)  (chat + app     (vectors /     (filesystem, git,
              metadata)       RAG)           calendar, ssh…)
                 │
          Obsidian Vault · PDFs · Books · Manuals
        (watched folders → ingested into Open WebUI
         Knowledge collections; see Section 6, Phase 4)
```

Everything below the Caddy line lives on an internal Docker network with **no direct internet exposure**. With Tailscale as the only remote-access path, that's closer to "no internet exposure at all" — there's no public hostname for anything, including Wiki.js; see Section 10 for that trade-off.

**Not pictured above: Portainer.** It doesn't sit inside the request-serving flow the diagram shows — it's a management plane that sits *outside* it, with Docker-socket access to every container on the host, diagram included. Deployed in Phase 1, ahead of everything else, specifically so it's available from day one to watch each subsequent phase come up. See Section 8 for why that socket access deserves the same scrutiny as anything else with root-equivalent reach.

---

## 4. Repository & Directory Layout

### 4.1 Git repository (config/docs — versioned)

```text
pkos/
├── README.md
├── ROADMAP.md
├── docs/
│   ├── 01-architecture.md
│   ├── 02-security.md
│   ├── 03-operations.md
│   └── 04-backup-and-dr.md
├── compose/
│   ├── .env              # real secrets — see the note below on why it lives here, not the repo root
│   ├── .env.example      # committed — variable names only, no real values
│   ├── ai.yml
│   ├── infrastructure.yml
│   ├── knowledge.yml
│   ├── monitoring.yml
│   ├── portainer.yml
│   └── knowledge-watcher/    # NOT at the repo root — knowledge.yml's `build: ./knowledge-watcher`
│       ├── Dockerfile        # resolves relative to Compose's project directory (compose/,
│       └── watcher.py        # per every -f command in this plan), same lesson as the .env location
├── scripts/
│   ├── backup.sh
│   └── restore.sh
└── mcp/
    └── (per-server config)
```

**`.env` lives in `compose/`, not the repo root — this matters more than it sounds like it should.** Docker Compose auto-discovers `.env` relative to the directory of the *first* `-f` file, not your current working directory — so with every command in this plan shaped like `docker compose -f compose/ai.yml ...`, that's `compose/`, not `pkos/`. Putting it at the repo root instead works by accident sometimes (if you happen to `cd` into `compose/` first, or maintain a symlink) and breaks in ways that are genuinely confusing to debug otherwise — including that `--env-file` does not reliably override this when the compose file is in a subfolder, a known Compose limitation rather than something fixable with more flags. Every command in this plan assumes `.env` is at `compose/.env`; if you keep a symlink at the repo root for convenience, `compose/.env` is still the authoritative copy.

This is intentionally four docs, not fifteen chapters across five volumes — it should describe what's actually running, and grow only when something new is actually built.

### 4.2 Runtime data (bind mounts, not versioned)

```text
/data/
├── docker/              # Docker Engine's data-root — see note below
├── containerd/          # containerd's root — separate from Docker's, its own config file
├── AI/
│   ├── ollama/
│   ├── openwebui/
│   ├── postgres/
│   ├── qdrant/
│   └── hermes-agent/   # retained for reference only — Phase 2b removed, see Section 6
├── Knowledge/
│   ├── Obsidian/
│   ├── Wiki/
│   │   └── db/
│   ├── PDFs/
│   ├── Books/
│   ├── Manuals/
│   └── Research/
├── Storage/
│   ├── Documents/
│   ├── Projects/
│   ├── Media/
│   ├── Archive/
│   ├── Family/
│   └── Personal/
└── Infra/
    ├── caddy/
    ├── authentik/
    ├── portainer/
    ├── syncthing/
    ├── mcpo/
    ├── radicale/          # optional — only if the calendar MCP bridge is deployed
    ├── prometheus/
    ├── grafana/
    └── restic-repo/
```

Bind mounts over anonymous volumes throughout — matches the original rationale: easy backups, easy migration, human-readable layout.

**`docker/` and `containerd/` are not bind-mount targets you populate by hand** — unlike everything else in this tree, don't `mkdir` their internal structure yourself. Create the two empty top-level directories, then point Docker and containerd's own configs at them, and let each daemon build out its internals on first start:

```bash
sudo mkdir -p /data/docker /data/containerd
```

`/etc/docker/daemon.json` (add `data-root` alongside the existing `nvidia` runtime block from the Container Toolkit setup — don't replace the file):
```json
{
    "data-root": "/data/docker",
    "runtimes": { "nvidia": { "path": "nvidia-container-runtime", "runtimeArgs": [] } }
}
```

`/etc/containerd/config.toml`:
```bash
sudo sed -i 's|^root = .*|root = "/data/containerd"|' /etc/containerd/config.toml
```

**This relocation is mandatory, done immediately after installing Docker in Phase 1 — not an optional tweak, and not something to do after something breaks.** Docker's default `data-root` (`/var/lib/docker`) is where every pulled image layer lives, and Ollama's image alone (CUDA/ROCm/Vulkan libraries bundled in) runs several GB — more than enough to fill a modestly-sized `/var` on its own before the rest of the stack's images even get pulled. That's exactly what happened building this out the first time, and it cascaded into a full system-disk repartition to fix properly. Doing the relocation first avoids the whole failure mode rather than recovering from it.

### 4.3 System disk layout (`sdb`) — separate from `/data`

The `/data` pool (Section 4.2) lives entirely on `sda`/`sdc`/`sdd` as one LVM volume group spanning all three disks. The system disk (`sdb` — Debian itself, Docker Engine, the NVIDIA driver) is a **separate LVM volume group**, sized with real headroom so it never needs the kind of emergency resize this plan went through once already:

| Logical Volume | Mountpoint | Size | Notes |
|---|---|---|---|
| *(plain partition, not LVM)* | `/boot` | 1GB | Kept outside LVM — simpler GRUB, no dependency on LVM-boot support |
| `root` | `/` | 20GB | Base Debian + Docker Engine + NVIDIA driver/kernel modules + build tools/headers |
| `swap` | swap | 16GB | Safety net against OOM spikes on 32GB RAM, not primary memory extension |
| `tmp` | `/tmp` | 8GB | Sat at 0% used throughout Phase 1 in practice; this is pure headroom |
| `var` | `/var` | 60GB | Real margin, not bare minimum — the one that actually caused a failure. See the `data-root` relocation above, which means this size matters far less than it used to; treat this as a second layer of safety, not the primary fix |
| `home` | `/home` | 115GB | Actual personal files live on `/data/Storage/*`; this is mostly unused headroom |
| *(unallocated in the VG)* | — | ~20GB | Deliberately left free — any LV above can grow later with a single `lvextend` + `resize2fs`, no shrinking anything else first, ever |

Only `sdb` gets touched during Debian's install/partitioning step — `sda`, `sdc`, `sdd` (the `/data` pool) must be left completely alone.

---

## 5. Service Inventory

| Service | Role | Introduced |
|---|---|---|
| Portainer CE | Container management UI, reachable from your laptop | Phase 1 |
| Ollama | Local inference engine (Hermes 3 8B) | Phase 2 |
| Open WebUI | Chat UI, RAG, RBAC, Functions/MCP client | Phase 2 |
| PostgreSQL | App + conversation metadata | Phase 2 |
| Qdrant | Vector store for RAG | Phase 2 |
| Authentik | SSO / OIDC / MFA | Phase 3 |
| Caddy | Reverse proxy, automatic HTTPS | Phase 3 |
| Tailscale | Remote access without port-forwarding — no public hostname | Phase 3 |
| Obsidian vault | Personal notes, synced via Syncthing (FOSS, not paid Obsidian Sync) | Phase 4 |
| Wiki.js | Shared household/organizational docs (pinned to stable `:2`, not the still-beta `:3`) | Phase 4 |
| knowledge-watcher | Custom folder-watcher pushing new files into Open WebUI's Knowledge collections | Phase 4 |
| mcpo | MCP-to-OpenAPI bridge — lets Open WebUI use stdio-based MCP servers | Phase 5 |
| MCP servers (filesystem, git; calendar via Radicale optional; SSH reconsidered, not deployed by default) | Tool calling | Phase 5 |
| Prometheus / Grafana / node-exporter / cAdvisor / nvidia-gpu-exporter | Monitoring | Phase 6 |
| Restic | Backups, nightly local + weekly off-box | Phase 6 |
| *(optional, later)* Home Assistant, Paperless-ngx, Immich | Expansion | Roadmap |

---

## 6. Phased Implementation Plan

Each phase has a concrete acceptance test — don't move on until it passes.

### Phase 0 — Decisions & Repo Setup
- Adopt the name/scope above; commit to the "use Open WebUI's built-ins first" decision
- Initialize the git repo with the structure in Section 4.1
- Write a one-page README and ROADMAP so future-you has context
- **Acceptance:** repo skeleton committed; you can explain the plan to someone else in under 2 minutes

### Phase 1 — Foundation
- Install Debian 13 ("Trixie") — partition `sdb` as its own LVM volume group per Section 4.3 (`root`, `swap`, `tmp`, `var`, `home`, plus unallocated headroom). Leave `sda`/`sdc`/`sdd` (the `/data` pool) completely untouched during partitioning.
- Enable the `contrib` and `non-free-firmware` components in `/etc/apt/sources.list` — Debian's one extra step versus Ubuntu, which now folds NVIDIA packages into its main repo
- Install Docker Engine + Compose plugin (Docker's official Debian apt repo)
- **Relocate Docker's `data-root` and containerd's `root` to `/data/docker` and `/data/containerd` right now, before pulling any image** — see Section 4.2 for the two config edits and why this step is mandatory rather than optional
- Create the rest of the `/data` directory tree from Section 4.2 — ahead of Portainer, so its bind mount has somewhere to land
- Deploy Portainer CE (`compose/portainer.yml`) — gives you a container-management UI reachable from your laptop for everything else built from here on; see the Phase 1 deliverable for the compose file and why CE rather than Business Edition
- Install the NVIDIA driver (`apt install nvidia-driver`) and NVIDIA Container Toolkit
- Validate GPU passthrough: `docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi` should show the GTX 1080 — the test container being Ubuntu-based while the host is Debian is fine; that's exactly what containerizing everything buys you
- **Acceptance:** Portainer's web UI loads from your laptop and shows the host's Docker environment; `nvidia-smi` succeeds inside a container; empty AI-stack compose file starts cleanly; `docker info | grep -i "docker root dir"` confirms it's pointing at `/data/docker`, not `/var/lib/docker`

> **If your GPU is Pascal-generation (GTX 10-series, compute capability 6.x) on Debian 13 — read this before assuming the step above just works.** This combination hit four distinct, real problems during an actual build, each with a non-obvious fix. None of this applies to Turing/Ampere/Ada-and-later cards — don't apply it blindly to a different GPU generation.
> 1. **Debian 13's own packaged driver (550) is below what Ollama requires (570+) for compute 5.0-6.2 cards** — and simply upgrading within Trixie's own repo makes it worse, not better: Trixie's repo has since moved to the 590+ branch, which drops Pascal/Maxwell/Volta support entirely. The fix: add NVIDIA's own apt repo (the Debian 12-labeled one works fine on Debian 13) via `cuda-keyring`, then install **`nvidia-driver-pinning-580`** before installing the driver itself — this pins the entire driver package family consistently to the 580 branch (new enough for Ollama, old enough to keep Pascal support), avoiding the dependency-conflict mess that comes from pinning individual package names by hand.
> 2. **`nouveau` (Debian's built-in open-source driver) can claim the GPU at boot before `nvidia` gets the chance** — surfaces as `NVRM: GPU ... is already bound to nouveau` on the console, and `nvml error: driver not loaded` from containers even though the proprietary driver is correctly installed. Fix: blacklist it (`/etc/modprobe.d/blacklist-nouveau.conf`, `blacklist nouveau` + `options nouveau modeset=0`), then `update-initramfs -u` and reboot — the blacklist alone doesn't take effect without rebuilding the initramfs, since `nouveau` loads very early in boot.
> 3. **`nvidia-smi` may report as installed while shipping no actual binary** — it's a "transitional dummy package" in this driver branch on this repo (confirmed via `dpkg -L nvidia-smi` showing no file paths at all). Not a real problem — don't chase it. Use `nvidia-container-cli info` or a containerized `nvidia-smi` test instead to confirm driver health.
> 4. **`libcuda1` — the actual CUDA Driver API library — isn't pulled in by `nvidia-driver` or `nvidia-driver-libs` in this packaging**, only OpenGL/GLX/EGL/GLES libraries are. This is the one that actually matters: NVML-based tools (`nvidia-container-cli`, device nodes) will all report healthy with this missing, while Ollama silently falls back to CPU with no error at all — no "driver too old" message, nothing, just a silent gap between `"discovering available GPUs..."` and registering CPU as the only compute backend. Install it explicitly (`apt install libcuda1`), then **recreate the Ollama container** (`--force-recreate`, not `restart`) — the container toolkit mounts driver libraries in at container-start time, so a library that didn't exist on the host when the container was last created won't appear until it's recreated.
>
> Confirm the fix actually worked with `docker compose exec ollama ollama ps` after sending a real chat message — `PROCESSOR` should read `100% GPU`. This is the only fully conclusive check; container logs and host-level driver tools can all look clean while Ollama itself is still silently running on CPU.

### Phase 2 — Core AI Stack
- Deploy Ollama, Postgres, Qdrant, Open WebUI (compose file in Section 7)
- `docker compose -f compose/ai.yml exec ollama ollama pull hermes3:8b` — note the `docker compose exec`; the `ollama` CLI only exists inside the container, not on the host, since nothing installs Ollama natively here
- Open WebUI is already pointed at Ollama, Postgres (instead of default SQLite), and Qdrant (as its RAG vector store) via the `OLLAMA_BASE_URL`, `DATABASE_URL`, `VECTOR_DB`, and `QDRANT_URI` env vars already in `compose/ai.yml` — nothing to configure by hand here. The one real action item: confirm `POSTGRES_PASSWORD` and `WEBUI_SECRET_KEY` are actually set in `compose/.env` (`grep -E "POSTGRES_PASSWORD|WEBUI_SECRET_KEY" compose/.env`), since Compose substitutes silently rather than erroring if either is blank
- **Acceptance:** a chat message gets a GPU-accelerated response; uploading a test PDF and asking a question about it returns a correct, grounded answer (confirms the RAG path through Qdrant works end to end)

### Phase 2b — Hermes Agent — ❌ **Attempted, then removed**

Deployed successfully, but Hermes Agent hard-requires a model with genuine tool-calling, an explicit thinking/reasoning mode, and a real ≥64K context window all at once. Nothing that fits in 8GB VRAM cleared all three: Qwen3 8B's real native context caps at 40,960 regardless of configuration; Llama 3.1 8B has no thinking-mode concept at all; a community DeepSeek-R1 tool-calling variant technically passed every check but proved unreliable at actually invoking tools rather than generating plausible-sounding guesses (confirmed directly — asked it the system time, got an answer 36 hours off, with no visible tool call in the transcript). OpenClaw, a comparable and far more widely-adopted project, states the same ~64K floor and recommends 24GB+ GPUs — this appears to be a hardware-tier issue for this whole category of framework, not something specific to Hermes Agent or fixable through more configuration.

Removed from the running stack. Config and model data left in place at `/data/AI/hermes-agent` in case the GPU upgrade path (Section 11) makes this worth revisiting later. Full model-by-model investigation is preserved in the Phase 2b deliverable file rather than deleted, specifically so this doesn't get re-attempted from scratch without knowing it already hit a wall.

### Phase 3 — Identity & Access
- Deploy Authentik; create an OIDC application for Open WebUI
- Wire Open WebUI's OAuth/OIDC env vars to Authentik (verify exact variable names against current Open WebUI docs — they've shifted between releases)
- Create groups: Admin / Family / Guest / Research
- Deploy Caddy — TLS now comes from a Tailscale-issued cert rather than Let's Encrypt (see the Phase 3 deliverable for why)
- Deploy Tailscale as a sidecar; Caddy shares its network namespace. The whole stack becomes reachable only from devices enrolled in your tailnet — no public hostname, no dependency on a third-party edge network staying up
- Enforce MFA on all Authentik accounts
- **Acceptance:** SSO login works end to end; the stack is reachable over HTTPS from a device that's outside the LAN but enrolled in the tailnet (and *not* reachable from a device that isn't); `curl` from outside the Docker network to Ollama/Postgres/Qdrant ports fails (confirms they're not exposed) — ✅ **verified against a real deployment**; see the Phase 3 deliverable (now v3) for the six real issues this surfaced and how each was resolved

### Phase 4 — Knowledge Layer
- Stand up the Obsidian vault at `/data/Knowledge/Obsidian` (sync via Syncthing, not paid Obsidian Sync)
- Deploy Wiki.js
- **Knowledge Service, scoped down for v1:** rather than building a separate microservice, use Open WebUI's native Knowledge collections + a simple folder-watcher script (`watchdog` in Python, living at `compose/knowledge-watcher/` — not the repo root) that pushes new/changed files from `/data/Knowledge/PDFs` etc. into the right collection via Open WebUI's API. Build the fuller custom Knowledge Service (Section 11) only if this genuinely becomes limiting.
- **Acceptance:** a PDF dropped into `/data/Knowledge/PDFs` produces a clean `[ok]` log line from the watcher; a chat message that explicitly tags the collection (`#PKOS Documents ...`) and uses a model already confirmed reliable for tool-calling returns a correct, grounded answer; a Wiki.js page survives a full container recreate; a note edited on either the server or a paired device syncs bidirectionally via Syncthing — ✅ **all four verified against a real deployment**; see the Phase 4 deliverable (v2) for the real issues this surfaced, including the `#`-tagging requirement itself (not optional the way the original acceptance criteria implied), a currently-broken Windows Syncthing client wrapper, and a one-click folder-type mistake that silently breaks bidirectional sync

### Phase 5 — Automation & MCP — ✅ **Complete, verified end-to-end against a real deployment — filesystem, git, and calendar, individually and combined**
- Add MCP servers for filesystem (read-only, scoped to specific directories), git, calendar, and SSH
- Connect them through Open WebUI's native MCP/OpenAPI tool-server support
- Test a real tool call end to end (e.g., "list files in Projects," "show me tomorrow's calendar") from Open WebUI
- Home Assistant integration only if/when you actually want voice or smart-home control from chat
- **Acceptance:** a chat prompt triggers a genuine tool call and returns correct results; a deliberate out-of-scope request (e.g., write access outside the allowed directory) is correctly refused by the tool's own permissions, not just by convention — ✅ **fully met and verified**: `llama3.1:8b`, asked to list a directory, correctly invoked the real `list_directory` tool, received a genuine result, and reported it accurately; a wrong-path guess on an earlier attempt was correctly refused by the tool's own path-scoping and relayed honestly rather than fabricated. See the Phase 5 deliverable's status banner for the complete two-root-cause diagnosis (an Ollama tool-count ceiling, plus Open WebUI's native tools adding to that same count) and the fixes for both.

### Phase 6 — Operations: Monitoring & Backups — 🟢 **Monitoring complete and verified; backups explicitly deferred**
- Prometheus + Grafana + cAdvisor + node-exporter + an NVIDIA GPU exporter for temp/utilization
- **Backups deferred by explicit decision, not oversight** — the restic/rclone design (Postgres dumps, Qdrant snapshot, Obsidian vault, Wiki.js data, the git repo itself, MCP configs, excluding Ollama's re-downloadable model blobs) is fully written out in the Phase 6 deliverable, ready to deploy whenever this gets revisited. Until then, everything in `/data` outside what Syncthing already mirrors exists in exactly one place — a known, accepted risk, not an unnoticed gap.
- **Acceptance (monitoring only, for now):** Grafana shows live data on the imported dashboards — GPU temp/utilization, container CPU/memory, node disk usage. Backup acceptance criteria (7 clean nightly runs, a successful restore drill) apply once that work is picked back up.

### Phase 7 — Hardening & Documentation Pass — ✅ **Complete, audited 2026-08-29**
- Confirm nothing but Caddy (via the Tailscale sidecar) is reachable at all, and only from devices enrolled in the tailnet — ✅ confirmed; one real gap found and fixed (Portainer was genuinely LAN-exposed) and one leftover container found and removed (`hermes-agent`, still running despite being documented as removed)
- Rotate any default secrets; move secrets into `.env` (not committed) or a secrets manager if you want more rigor — ✅ audited, all genuinely strong and unique; no rotation needed this cycle
- Fill in `docs/01-architecture.md` through `04-backup-and-dr.md` to describe what's actually deployed — not the aspirational version — ✅ done, see the Phase 7 deliverable
- **Acceptance:** docs match reality; a fresh pair of eyes (or future you, in six months) could rebuild this from the repo alone — ✅ met. The most significant single finding of this pass: Authentik's MFA enforcement was silently optional (a stage configuration defaulting to "Continue" rather than "Force configure"), fixed and verified via a real enrollment.

---

## 7. Phase 1–2 Docker Compose Starter

```yaml
# compose/ai.yml
services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    ports:
      - "127.0.0.1:11434:11434"   # localhost only — reached via the docker network, never the WAN
    volumes:
      - /data/AI/ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all          # was `1`, which hid the second GPU from Ollama (fixed v2.55)
              capabilities: [gpu]
    healthcheck:
      test: ["CMD", "ollama", "list"]   # not curl — the official image doesn't bundle curl/wget,
      interval: 30s                     # a known long-standing gap; `ollama` itself is guaranteed
      timeout: 10s                      # present since it's the container's own entrypoint
      retries: 3
    networks: [pkos-ai]

  postgres:
    image: postgres:16
    container_name: postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: pkos
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD}"
      POSTGRES_DB: openwebui
    volumes:
      - /data/AI/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pkos"]
      interval: 15s
      timeout: 5s
      retries: 5
    networks: [pkos-ai]

  qdrant:
    image: qdrant/qdrant:latest
    container_name: qdrant
    restart: unless-stopped
    volumes:
      - /data/AI/qdrant:/qdrant/storage
    networks: [pkos-ai]

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    depends_on: [ollama, postgres, qdrant]
    environment:
      OLLAMA_BASE_URL: "http://ollama:11434"
      DATABASE_URL: "postgresql://pkos:${POSTGRES_PASSWORD}@postgres:5432/openwebui"
      VECTOR_DB: "qdrant"
      QDRANT_URI: "http://qdrant:6333"
      WEBUI_SECRET_KEY: "${WEBUI_SECRET_KEY}"
      # OIDC vars below are added in Phase 3 once Authentik exists —
      # confirm exact variable names against current Open WebUI docs first
      # OAUTH_CLIENT_ID: "${AUTHENTIK_CLIENT_ID}"
      # OAUTH_CLIENT_SECRET: "${AUTHENTIK_CLIENT_SECRET}"
      # OPENID_PROVIDER_URL: "https://auth.yourdomain.tld/application/o/pkos/.well-known/openid-configuration"
    volumes:
      - /data/AI/openwebui:/app/backend/data
    ports:
      - "127.0.0.1:8080:8080"
    networks: [pkos-ai]

networks:
  pkos-ai:
    driver: bridge
```

---

## 8. Security Notes

- Ollama, Postgres, and Qdrant bind to `127.0.0.1` only — never reachable from outside the host, let alone the internet
- Caddy and the Tailscale sidecar are the *only* internet-facing pieces — and even they're only reachable from devices already enrolled in the tailnet, not the open internet
- MFA required on every Authentik account
- Default to read-only bind mounts for `/data/Storage/*`; grant write access only where a specific workflow needs it
- Secrets live in `.env` (git-ignored), not hardcoded in compose files
- **Portainer's Docker-socket access is root-equivalent, not optional** — this is the entire point of the tool, not a toggle. Its own login is the actual security boundary for the whole host until it's routed through Tailscale. It's deliberately bound to the LAN in Phase 1 (so it's reachable from a laptop before Tailscale exists) — once Phase 3 is live, move it behind Caddy/Tailscale like everything else and stop publishing it on the LAN directly

---

## 9. Backup Strategy

| Included | Excluded |
|---|---|
| Postgres dump, Qdrant snapshot, Obsidian vault, Wiki.js data, git repo, MCP configs, `.env` (encrypted) | Ollama model blobs (re-downloadable) |

Nightly local backup via Restic → weekly off-box copy → quarterly restore drill.

---

## 10. Risks & Calibration Notes

- **Scope crept steadily across the four drafts** — from "chatbot" to "operating system" to an explicit admission in the last draft that a full enterprise-style repo can't be produced in one sitting. Treat Phases 0–5 as the real near-term commitment; treat Phase 6–7 and the roadmap below as revisit-later, not must-have-day-one.
- **CPU is the quiet bottleneck.** The FX-8350 will show its age under CPU-side embedding generation, OCR, or many simultaneous containers. Bring up monitoring and the knowledge stack gradually rather than all at once, and watch load before adding the next service.
- **8GB VRAM is a hard ceiling for now.** It's enough for Hermes 3 8B or similarly-sized models (Qwen 3 8B, Gemma), not for the newer 35B+ Hermes releases. Don't plan around a model upgrade path that assumes new Hermes releases without a GPU upgrade first.
- **Avoid rebuilding what Open WebUI already ships.** Native RAG, OAuth/OIDC, RBAC, and MCP/OpenAPI tool-server support cover most of what the "Knowledge Service" and "AI Gateway" concepts in the later drafts were reaching for. Build custom versions only where the built-in ones are demonstrably insufficient.
- **Local agentic frameworks (Hermes Agent, and per its own docs, OpenClaw too) assume more VRAM than 8GB provides.** This wasn't obvious from either project's marketing — it only surfaced through direct testing, several models deep. Worth remembering as a general pattern before adopting the *next* agent-shaped tool into this stack, not just specific to the one that got removed: check the model requirements (tool-calling + context window + any special mode) against this card's real 8GB before investing setup time, not after.
- **Cloudflare Tunnel was dropped in favor of Tailscale-only**, on the reasonable grounds that a Cloudflare outage shouldn't be able to take the whole stack down. Worth naming the trade-off plainly: there's now no public hostname for anything — every device that needs access, including a houseguest who just wants to check Wiki.js, needs the Tailscale client installed and enrolled in the tailnet first. Also worth knowing Tailscale isn't immune to outages either, though its architecture is more forgiving of them: already-connected devices generally keep talking to each other directly (or via Tailscale's relay network) during a control-plane hiccup, since it's new-connection setup that depends on Tailscale's coordination servers — a meaningfully different failure mode than a tunnel where every request round-trips through a vendor's edge.
- **Portainer is now the second thing in this plan with elevated/root-equivalent access** (alongside Authentik's admin console) — the pattern each time is the same: default it closed/LAN-only, name the exposure explicitly, and route it through Tailscale/Caddy rather than leaving it on a wide-open port once the option exists.
- **Docker's embedded DNS resolver has gone stale twice now** — once during a Phase 2b model pull, once during Phase 4's Syncthing pairing — both times surfacing as a `server misbehaving` error on whatever the affected container was trying to reach externally. Docker only snapshots the host's real upstream nameservers when its own daemon starts; if that snapshot goes empty or stale, *any* container can lose all external DNS resolution while internal docker-network names keep working fine, which makes it look specific to whatever you're debugging when it isn't. Worth checking `docker exec <container> cat /etc/resolv.conf` for `NO EXTERNAL NAMESERVERS DEFINED` as a first move on *any* future "container can't reach the internet" symptom, not just the two it's already caused — `sudo systemctl restart docker` (which restarts every container on the host, not just the affected one) is the fix once confirmed.
- **The MCP ecosystem isn't uniformly mature.** Filesystem and git have official, well-documented reference servers. Calendar and SSH don't — they're small, individually-maintained community projects with no canonical option. Phase 5 builds out calendar anyway (Radicale + a community CalDAV bridge, flagged as more experimental) but pushes back on SSH specifically, since remote command execution via a single-maintainer package is a meaningfully bigger risk than the other two, especially with an LLM deciding what to send.

---

## 10.5. Outstanding Work Required for Completion

Distinct from Section 11 below — these aren't "nice to have if the system earns it," they're real, decided requirements the project isn't considered done without, discovered after the original seven phases were built and audited.

- **A purpose-built "free/busy" MCP tool for the calendar system — ✅ built and verified 2026-08-31.** Confirmed via direct research (2026-08-30): the CalDAV standard defines a genuine, narrower `read-free-busy` privilege distinct from full read access, but Radicale — the calendar server this project uses — deliberately doesn't implement it. Built as `freebusy-minimal.py`, a small custom MCP tool exposing one operation (`check_availability`) that reports only per-person busy/free time blocks — never event titles, locations, or descriptions — using a new, narrowly-scoped `freebusy-reader` Radicale identity with read-only access to `user1`'s and `user2`'s private calendars specifically, no access to `family/calendar` at all (redundant with `assistant`'s existing access there). Fully verified at the protocol level: a real test event's busy block was correctly returned with no event details anywhere in the output. See Phase 5's Calendar section for the full, real multi-bug debugging chain this took to get working.
- **New, related gap found while testing the free/busy tool through real chat (2026-08-31) — ✅ resolved 2026-09-01.** Open WebUI's own native `calculate_timestamp` tool can only calculate dates in the *past*, no equivalent for the future — confirmed as the real root cause via `qwen3:14b`'s own correct reasoning trace. Fixed by extracting the relative-date logic already proven in `freebusy-minimal.py` into its own small, standalone, reusable tool (`dateresolver-minimal.py`), which the model calls first and feeds the result into whatever actually needs the dates. Fully verified at both the protocol level and through real chat — see Phase 5 Section 3.5.
- **A second, separate structural gap found while re-verifying combined tool usage (2026-09-01) — ✅ resolved same session.** `calendar`'s own `list_calendars` function reliably returns empty for the `assistant` identity, even though `assistant` has full working access to `family/calendar` — confirmed as a structural CalDAV limitation (standard discovery only finds calendars a principal *owns*, never ones reached only via cross-principal grant), the same limitation already worked around while building `freebusy-minimal.py`. Fixed with a third small tool, `calendarurls-minimal.py`, a static lookup with an explicit instruction steering the model away from the broken discovery path. Verified through real chat — see Phase 5 Section 3.5.
- **`qwen3:14b` stall/partial-answer issue — ✅ root cause confirmed 2026-09-02, fix deliberately deferred.** Extensive diagnostic work ruled out Open WebUI, Ollama's own error/warning logs (even with full `OLLAMA_DEBUG_LOG_REQUESTS` verbosity enabled), and a "lost in the middle" long-context theory — the real, confirmed cause is Ollama's automatic VRAM-tier context sizing giving this 8GB card a hard 4,096-token runtime limit (`ollama ps` confirmed `CONTEXT: 4096` live, plus real CPU spillover at `29%/71% CPU/GPU`), regardless of `qwen3:14b`'s true 40,960-token capability. Real combined tool-calling exchanges have exceeded 20,000 tokens, silently evicting earlier context once past the limit. A context-window override would fix this but make the model slower still (bigger KV cache, more CPU spillover) — deliberately not applied; see Section 11's updated GPU-upgrade item for the real fix being pursued instead (a second GPU, not a context-size workaround).
- **A significant, demonstrated model-reliability finding, not a bug — an operational fact worth remembering.** `llama3.1:8b` has been directly caught, multiple times, fabricating complete, plausible-looking tool results with full confidence (fictional directories reported in place of a real result it had actually received; invented calendar URLs). `qwen3:14b` was never caught fabricating a result across the same tests. **For anything where result accuracy matters, not just tool selection, `qwen3:14b` is the more trustworthy choice.** See Phase 5 Section 3.5.
- **Where files uploaded through Open WebUI's own chat interface land — ✅ verified 2026-08-30, confirmed safe, no action needed.** A real test file uploaded through chat was located directly on the host at `/data/AI/openwebui/uploads/<uuid>_pkos-storage-test.txt`, correctly under the existing `/data/AI/openwebui:/app/backend/data` bind mount. Genuine, monitored, persistent storage — not the container's own ephemeral filesystem. No disk-growth risk; this item is closed, distinct from the filesystem MCP tool's separate, already-confirmed scoping (Phase 5).
- **Recurring stale Docker embedded DNS — ✅ fully resolved 2026-09-04, permanent, not interim.** After 6+ occurrences across this project, researched the actual root cause properly. First applied a fix (`/etc/docker/daemon.json` `dns` override, real, directly-reachable server) targeting the standard Debian cause — `systemd-resolved`'s `127.0.0.53` stub being unreachable from inside a container's network namespace. **Before treating that as merely "interim," checked this host's actual real DNS architecture directly rather than assume it matched the standard case — and it doesn't.** `systemd-resolved` isn't running on this host at all; it uses `dhcpcd`, and `/etc/resolv.conf` already points directly at a real, ordinarily-routable address (the LAN router), not any namespace-specific loopback stub. **The entire class of fix that would have been "more architecturally correct" elsewhere (`DNSStubListenerExtra`, making a stub listener reachable from containers) genuinely doesn't apply here — there's no stub-reachability problem on this host's actual architecture to fix.** Given that, the explicit `daemon.json` override to a deliberately-chosen provider (Quad9 — chosen specifically to avoid Cloudflare, a service this project has consistently avoided, accepting the honest trade-off of no DNS fallback as the cost) isn't a workaround awaiting a better permanent fix — it's genuinely the right, final answer for this specific host. Verified with a real, previously-failing hostname (`relays.syncthing.net`) resolving cleanly. Closed, not pending.
- **Genuine per-role SSO group mapping for Wiki.js — flagged 2026-09-04, not yet started.** Currently every SSO login lands in one fixed `Members` group regardless of the person's actual Authentik role — basic SSO works (verified for both `user1` and `user2`), but Wiki.js permissions don't yet automatically reflect who someone really is. Originally deferred in Phase 3 specifically until basic SSO was proven working — which it now is, for real, with two real accounts. Needs Authentik's **Application Entitlements** feature paired with Wiki.js's own "Map Groups"/"Groups Claim" toggle (present in the strategy form, currently left off). Not yet scoped in detail beyond this.
- **Auto sign-in for the admin when clicking through from the dashboard to individual services — flagged 2026-09-11, not yet started, real complexity worth capturing now rather than treating as one simple fix.** User's example was Portainer specifically. Genuinely splits into two different categories needing different solutions: **Open WebUI and Wiki.js** are already SSO'd through Authentik, so this may already substantially work (or not) depending on session behavior — not yet actually checked. **Portainer and Grafana are the two services deliberately *not* SSO'd** (Section 10.5 above, "One login for the whole system") — specifically to preserve an independent local-credential fallback in case Authentik itself ever has an issue, given both are admin-only anyway. Making these auto-sign-in via SSO would mean directly reversing that earlier, deliberate trade-off, not a small dashboard tweak. A different mechanism (a token-based "magic link" style auto-login, if Portainer supports one) might achieve the same convenience without that reversal — not yet researched whether such a thing exists for either service.
- **Models can't read saved transcripts to summarize them — ✅ resolved 2026-09-16, with a much broader scope than originally planned.** `filesystem-minimal.py` was scoped to only `/data/Storage/Projects` and `/data/Storage/Documents`; the original plan was a narrow fix (read-only access to just the `Transcripts` folder). **User's actual request, once raised directly, was broader and more principled: read-only access to everything on the system except what's already been explicitly granted full access to** — deliberately confirmed in scope (`/data/Storage` and the full Obsidian vault, explicitly excluding `/data/Infra` and anything outside `/data`, given `/data/Infra` holds real, live plaintext credentials — `mcpo`'s own config among them — that a model should never be able to simply read out).
  **Real technique used, worth remembering: Docker's bind-mount layering resolves overlapping mounts by specificity automatically.** Mounted the entire `/data/Storage` tree read-only as the new default, while the existing, more specific `Projects` mount (still read-write, completely unchanged) correctly takes precedence for just its own subtree — no code-level read/write distinction needed in the tool itself, since (as directly confirmed by reading the tool's own source) `filesystem-minimal.py` has no such concept internally; every operation checks against one flat allowed-directories list, and read-only enforcement has only ever come from the Docker mount flag. Same pattern applied to the vault: a new, separate read-only mount (`/vault-ro`) added alongside the existing read-write one, which `transcribe`/`youtube`/`extractaudio` still need untouched. The now-redundant standalone `Documents:ro` mount was removed, since it's automatically covered by the broader default.
  **Fully, decisively verified — not just configured:** a real transcript was successfully read back through the tool, and a genuine write attempt outside `Projects` was confirmed blocked with an actual OS-level `Read-only file system` error, not just assumed from the config.
- **A dashboard/homepage linking to every service's real URL — ✅ built and verified 2026-09-04.** Researched current FOSS options properly (Homepage, Homarr, Dashy, Heimdall, Glance) across multiple independent, current sources rather than picking from memory — chose **Homepage** (`gethomepage.dev`): YAML/config-as-code matching this project's established pattern throughout, and no competing built-in login system to clash with the already-unified Authentik identity model (Homarr, the main alternative, ships its own separate auth). Deployed as `compose/homepage.yml`, joining the combined `-f` chain (unlike `portainer.yml`'s deliberately standalone pattern). Real, confirmed widgets built for the two services with genuine native integrations (verified via Homepage's own docs, not guessed) — **Grafana** (admin credentials) and **Authentik** (a real, newly-generated API token, stored in `.env` as `HOMEPAGE_AUTHENTIK_TOKEN`, kept out of the YAML config via Homepage's own `{{HOMEPAGE_VAR_*}}` substitution) — both confirmed showing genuine live data, not placeholder/error states. The other five services (Open WebUI, Wiki.js, Syncthing, Radicale, Portainer) use plain links — no confirmed native widget support existed for these without guessing at unverified schemas. Docker socket mounted read-only, by deliberate agreement, for potential future container-stats widgets (not yet enabled). **One real, corrected mistake along the way, worth remembering**: momentarily misremembered Syncthing as having no Caddy route at all — it's genuinely had one since Phase 4 (`:8446`); caught by checking the real, current Caddyfile before acting, avoiding what would have been a duplicate/conflicting route. Live at `https://pkos.<your-tailnet>.ts.net:8451`.
- **Open WebUI's MCP tool server integrations are tied to one personal account, not shared — ✅ resolved 2026-09-04.** Every tool registered throughout this project lives inside each user's own personal account settings (`settings.ui.toolServers`), not anywhere system-wide — confirmed User2's brand-new account had zero tools available via direct API check. Researched properly before choosing a fix: Open WebUI does have a genuine admin-level "Global Tool Servers" mechanism (Settings → Admin → Integrations), but confirmed via its own official docs that global tools are hidden by default and require manually toggling each one on *per chat*, every time — real, ongoing friction for daily use, not a one-time cost. Given it's a two-person household, decided the better trade-off was the alternative: manually re-registering the same tools under User2's own account, matching the admin's exact seamless experience rather than accepting recurring per-chat toggling. Done and verified directly via the API — User2's account now correctly shows `filesystem`, `calendar`, `freebusy`, `dateresolver`, `calendarurls`, each with the correct URL. `git` deliberately excluded — a real, deliberate scoping decision (she doesn't need project/development access), not an oversight.
- **"One login for the whole system" — real scope decided 2026-09-02, no longer includes Portainer/Grafana.** Open WebUI and Wiki.js are genuinely SSO'd through Authentik (Phase 3 Section 8). **Portainer and Grafana deliberately will not be federated** — decided these are admin-only tools, with no need for `user1` or `user2` to ever access either, so the entire premise of SSO (letting *other* users in without a separate credential) doesn't apply; the admin's existing local credentials for both are sufficient as-is. Radicale and Syncthing remain permanent, structural exceptions regardless — neither has an OIDC/account system to federate at all. **Realistic, final picture: two of six services unified via SSO (Open WebUI, Wiki.js) — the two that actually need multi-user access; the other four are either admin-only by design or structurally incapable of federation.** Closed, not pending.

- **Activepieces "Runs" tab shows no history — ✅ resolved 2026-09-24, turned out not to be a bug at all.** The confirmed pattern: in-editor "Retest Step" clicks (used throughout the original build and testing) don't get logged as real runs — only genuine executions through the deployed, published form do. Confirmed directly: the two real failed attempts from the 755MB upload session showed up correctly, and a fresh test submitted through the actual published form URL appeared cleanly in Runs within seconds. Working as intended; nothing to fix.
- **Large video uploads (700MB+) fail — ✅ fixed and verified end-to-end (v2.56): Garage S3 backend plus async transcription jobs; the 755MB file produced a full transcript.** Original diagnosis follows: The original `413` guess was confirmed correct and fixed (`AP_MAX_FILE_SIZE_MB` raised generously to `5000`) — but retesting the same 755MB file then surfaced a second, genuinely different, deeper problem: a real PostgreSQL error, `"invalid memory alloc request size 1583491677"`. **Traced directly in Activepieces' own source code** (the same technique that cracked the earlier worker-authentication mystery): by default, uploaded file content is stored as a value inside Postgres itself (`AppSystemProp.FILE_STORAGE_LOCATION`, defaulting to `DB`), and Postgres has a hard, architectural ~1GB limit on any single memory allocation — not something fixable via `AP_MAX_FILE_SIZE_MB` or any simple config change. **The real, confirmed fix: switch file storage to S3-compatible object storage instead of the database** — found the exact required variables directly in source (`AP_FILE_STORAGE_LOCATION=S3`, `AP_S3_BUCKET`, `AP_S3_ACCESS_KEY_ID`, `AP_S3_SECRET_ACCESS_KEY`, `AP_S3_REGION`, `AP_S3_ENDPOINT`; confirmed the "AP_" prefix is added automatically to all `AppSystemProp` values in code, not just convention). Given this project's self-hosted-first approach, real AWS S3 was ruled out in favor of **MinIO**, a genuinely FOSS, self-hostable S3-compatible server — not yet built, since this is a real new service (container, bucket, credentials) rather than a quick config change. **Deliberately deferred to a future session, after the Runs-tab investigation below.** In the meantime, uploads under roughly the file size that pushes Postgres past its 1GB single-allocation ceiling continue to work fine — smaller files are not affected.
- **Combined video-transcription form (link or file) — built and verified 2026-10-17 (v2.64; tile swapped and old flow disabled, v2.66).** One Activepieces form with an optional 'YouTube link' and an optional 'Video file'; a Router sends a link to `youtube_to_transcript` and everything else down the original upload path. Long-video link run (20+ minutes) verified successful 2026-10-17 (v2.65). Remaining: delete the disabled old flow after a few days of clean use, and add visible progress feedback (the tool's `check_youtube_transcript_status` can feed the queued upload-form progress-feedback item below). Known limits: a blank submission errors in the Code step, and if both inputs are filled only the link is processed.
- **Real, worthwhile UX gap: the upload form gives no visual feedback on pipeline progress — flagged 2026-09-23; Stage 1 (instant acknowledgment via Wait for Response and Respond on UI) built and verified 2026-10-17 (v2.67); Stage 2 (completion notification via a tool-to-webhook-to-Telegram design, see v2.68) designed and parked, not started.** Right now, a person submitting a video has no way to know whether it's downloading, extracting audio, transcribing, or finished, from the same page they uploaded on. The Web Form trigger's own config panel mentions a **"Wait for Response"** option paired with a **"Respond on UI"** flow action, specifically for sending information back to the submitter — worth investigating first as the likely, intended mechanism for this, before considering anything more custom.
- **One-call YouTube-to-transcript tool for Open WebUI — flagged 2026-10-11; built and deployed 2026-10-13 (v2.58), ✅ verified end-to-end 2026-10-17 (v2.62); model does not auto-poll the status tool, Native function-calling mode untested.** Goal: a user pastes a YouTube link into chat and a single tool call produces the transcript in `/data/Knowledge/Obsidian/Transcripts/`, with no manual chaining of `youtube` then `transcribe`. Design points to settle when it is picked up: (1) **use the async job pattern from v2.56** (return a `job_id` immediately, check with a status tool), because a single synchronous call longer than 5 minutes dies on the hardcoded undici headers timeout; (2) whether it is a new tool or a rescope of the existing `youtube` tool, which was already planned to keep the video, extract audio, transcribe, then delete the audio; (3) whether to try `yt-dlp` auto-captions first, which is much faster when available, and fall back to Whisper only when they are missing; (4) the model must return the saved-file confirmation rather than summarizing, per the standing transcript lesson; (5) rename the tool/description to reflect `yt-dlp`'s 1,700+ supported sites, which is already queued separately.

---

## 10.6. Path to v1.0

A real milestone worth naming plainly, not just an ever-growing task list. As of 2026-09-02, the single biggest remaining push toward calling this a genuine v1.0 — bigger than any individual item above — is **actually onboarding the real second household member as a genuine, working user across every relevant system, on her real device, confirmed end-to-end rather than assumed correct from admin-only testing.**

**Important scope clarification (2026-09-02): this is not symmetric onboarding of two people.** The admin identity throughout this whole project *is* `user1` — one person, already with real, working access to Authentik SSO, Open WebUI, Wiki.js, Portainer, and Grafana. The separate `user1` credential inside Radicale specifically is a narrow, purpose-scoped thing for calendar access, not a distinct household identity needing its own onboarding. **`user2` is the actual, real onboarding target** — the only person who genuinely needs a first-time setup pass across the system.

**Concrete checklist for `user2`'s onboarding — items 1 and 2 done 2026-09-03, both needed real, unplanned work:**
1. **✅ Authentik account — done.** Created as an Internal User, assigned to `Family`. MFA enrollment worked as expected. (Separately, unrelated to User2: the admin's own MFA device got swapped mid-session after an account lockout from removing the old device before confirming the new one — recovered via Authentik's `ak create_recovery_key` CLI tool, then re-enrolled properly in the safe order this time: add new device, verify it works, *then* delete the old one. Not a User2-onboarding item, just real admin-account maintenance that happened alongside it.)
2. **✅ Open WebUI — done, but genuinely needed real work, not just "automatic via SSO" as originally assumed.** Three separate, real problems found and fixed in sequence:
   - **A stale local account collision.** User2's email already had an unlinked, never-used local Open WebUI account from early testing (`oauth: null`, created but never logged into). Her first real SSO login correctly refused to silently merge onto it. Fixed by deleting the old account via the API (`DELETE /api/v1/users/{id}`) and having her retry — created a proper, SSO-linked account.
   - **No models or tools visible after login.** Root-caused precisely: every configured model (`qwen3:14b`, `llama3.1:8b`, `hermes3:8b`) had `"access_grants": []`, confirmed via Open WebUI's own official docs to mean *private to the creator*, not open to everyone — non-admin accounts genuinely see nothing by default. (Tool server integrations turned out to be a separate, still-open gap — see Section 11's dashboard/tools item.) Fixed with `BYPASS_MODEL_ACCESS_CONTROL=true`, a real Open WebUI setting for exactly this — appropriate for a small trusted household rather than per-model grants needing repeating for every future model.
   - **The fix didn't take effect on the first attempt — a real recurrence of this project's known Docker-staleness pattern, in a new form.** `docker compose up -d --force-recreate` reported success but silently did nothing; the container's creation timestamp proved it was over a week old, never actually recreated, despite `--force-recreate` being specifically designed to bypass any "nothing changed" skip logic. Fixed with `sudo systemctl restart docker`, then the recreate worked correctly. **New standing preference recorded from this: proactively restart the Docker daemon whenever staleness is even plausible, rather than trying simpler fixes first** — this exact silent-no-op behavior wasted real time before landing on the right fix.
   - **While in there: real model cleanup, at the user's request.** Removed five unused Ollama models (`deepseek-r1-tools:8b-64k`, `MFDoom/deepseek-r1-tool-calling:8b-llama-distill-q4_K_M`, `llama3.1:8b-64k`, `qwen3:8b-64k`, `qwen3:8b`) — freeing roughly 25GB — down to just the three actually in use. Confirmed clean on both sides: `ollama list` and Open WebUI's own model list agree, no orphaned entries.
   - **Fully verified end-to-end**, not just configured: User2 logged in fresh, saw all three real models, confirmed working from her own account.
3. **✅ Wiki.js — done, verified with her real login.** SSO worked correctly on the first real attempt this time — no account-collision or access-control surprises like Open WebUI had. One real usability wrinkle found and deliberately left as-is: Wiki.js has a "Bypass Login Screen" setting to skip straight to the SSO provider, but it doesn't reliably work while local username/password login is also enabled (a genuine, documented community-reported limitation, not a config mistake) — and removing local auth entirely would mean losing the one independent fallback login for Wiki.js if Authentik itself ever has an outage. Decided the tradeoff isn't worth it for one extra click; left both auth methods enabled, provider-selection screen intact.
4. **✅ Calendar — done, genuinely verified two-way, real devices.** One real gap found and fixed along the way: User2's private calendar collection had never actually been created (only her credential and the shared-calendar symlink existed) — Thunderbird correctly found nothing until it was created the same way as User1's own (Radicale web interface, `personal` collection). Once created, Thunderbird correctly picked up both her private calendar and the shared one automatically. Final test: a real event created on the shared calendar from her Thunderbird was confirmed visible from User1's side too — genuine two-way sharing proven, not just each side independently loading correctly.
5. **Obsidian/Syncthing — real need confirmed, deliberately deferred.** Asked directly: User2 does want access, just not set up yet. Not a stalled item, a genuine "later" — worth revisiting, not treated as done or abandoned.
6. **Open question, asked, no further items surfaced yet** — nothing beyond items 1-5 identified so far; stays open for whenever something new comes up rather than being formally closed.

**A significant, unplanned discovery made while testing device access, genuinely more important than any single checklist item — the whole tailnet was silently broken for any device other than the server itself.** While getting User2 set up on Tailscale (necessary for her to reach any of items 1-5 from her own devices at all), found that *multiple* devices — including a phone added fresh that same session — couldn't connect to the tailnet at all. Root-caused precisely, not guessed: the `tailscale` container's own log showed continuous `netstack: could not connect to local backend server at 127.0.0.1:80: connection refused` errors — confirmed via direct research to be a well-known, widely-reported Tailscale symptom across many deployment types, with a real, independently-confirmed community fix: restarting the Tailscale container/daemon. Applied via the standing Docker-daemon-restart preference (recreating `tailscale` and, per the established rule, `caddy` alongside it since they share a network namespace) — fully resolved, confirmed by the previously-failing phone connecting successfully immediately after, and a second, separate device connecting afterward too. **Real, standing implication for the future: this project's recurring Docker-staleness pattern isn't limited to DNS resolution (its most common prior form) — it can also silently break Tailscale's own connectivity for every device except the server itself, with no obvious symptom pointing at Docker as the cause. Worth being the first thing checked if any device — not just server-side services — seems unable to reach the tailnet.**

**What's blocking v1.0, grouped honestly by what's actually needed:**
- **The multi-user/multi-device onboarding push itself** — the real center of gravity, confirmed 2026-09-02 as the immediate next priority.
- **The Whisper/Piper local speech-to-text/text-to-speech workflow — both sides genuinely working and verified as of 2026-09-08.** Researched both properly before building anything: `whisper.cpp` chosen over `faster-whisper` specifically for this host's CPU-only constraint (confirmed via multiple current sources as the right tool for CPU-primary deployments, not just a fallback — `faster-whisper` is optimized for exploiting real GPU headroom, which this host doesn't have available given `qwen3:14b`'s existing VRAM pressure, Section 10.5 above); Piper chosen for TTS, with a real licensing detail surfaced and understood rather than missed — the original MIT-licensed project was archived in October 2025, active development now lives at the GPL-3.0 `OHF-Voice/piper1-gpl` fork (maintained by the Open Home Foundation, genuinely active), which has essentially no practical impact for pure self-hosted use.
  **The official prebuilt image genuinely doesn't work on this hardware — a real, confirmed upstream issue, not a mistake in this deployment.** `ghcr.io/ggml-org/whisper.cpp:main` (the current correct image name — the project renamed from the older `ggerganov/whisper.cpp`) crash-looped immediately with exit code 132 (`SIGILL`, illegal instruction). Root-caused precisely, not guessed: the prebuilt image assumes CPU instruction sets (AVX2, sometimes AVX512) that this host's AMD FX-8350 — a 2012-era CPU — doesn't support. Confirmed via a real, matching open issue directly in `whisper.cpp`'s own GitHub repository, titled exactly this problem, with another user hitting the identical exit code on the identical image.
  **Real fix: built a custom image from source**, compiling with `-DWHISPER_NO_AVX2=ON` (keeping base AVX enabled, since the FX-8350 does support that) — a genuinely bigger step than the "pull a prebuilt image" plan started with, done deliberately with the user's informed go-ahead given the scope change. New `compose/whisper-build/Dockerfile`, referenced via `build:` in `compose/whisper.yml`, matching `knowledge-watcher`'s established local-build pattern (worth remembering: `build:` paths resolve relative to the *compose file's own location*, not the project root — an early build attempt failed until `whisper-build/` was moved into `compose/` to match). Two further rounds of real, sequential missing-shared-library errors after the SIGILL was fixed (`libwhisper.so.1`, then `libggml.so.0` and several related `libggml-*`/`libparakeet` libraries) — resolved properly by inspecting the actual build stage directly (`find /build/build -name "*.so*"`) rather than guessing library names, and copying everything in one wildcard pass plus setting `LD_LIBRARY_PATH` accordingly, rather than fixing one missing library at a time.
  **Fully verified working, not just clean logs**: real model load confirmed (`ggml-base.en.bin`), and a direct HTTP request to the running server returned its genuine built-in web interface, confirming the real, documented `/inference` endpoint (multipart file upload) that the eventual MCP tool wrapper will call.
  **Piper side (2026-09-08): a real decision point surfaced during research, worth remembering** — the originally-planned wrapper (`kamilkrawiec/piper-openai-tts`) was set aside in favor of **`openedai-speech`** (`ghcr.io/matatonic/openedai-speech-min`, the CPU-only/Piper-only minimal variant, confirmed genuine and directly from the project's own repo files), specifically because it has official, documented native integration with Open WebUI's own built-in audio settings — letting TTS work directly in the chat interface, not just via a custom tool. Given the Whisper saga, proactively checked for the same kind of CPU-compatibility risk beforehand; found real precedent of Piper hitting this exact failure class elsewhere (ARM hardware, not a perfect match to our x86_64 situation) but decided to just try it directly rather than over-research a non-certain risk — and unlike Whisper, **this prebuilt image genuinely worked on this CPU with no rebuild needed.** The only real issue was a request-format one, not hardware: the wrapper mimics OpenAI's own voice-naming convention (`alloy`, `echo`, `fable`, etc.) internally mapped via a `voice_to_speaker.yaml` file to real Piper models — an initial test using a raw model filename as the `voice` parameter failed with a clear `KeyError`, resolved by inspecting that mapping file directly rather than guessing at valid names. Fully verified: a real request returned genuine `HTTP 200` with a real ~20KB audio payload.
  **Whisper-side MCP tool wrapper built and deployed 2026-09-09, fully verified end-to-end 2026-09-10, with one real gap found and fixed along the way.** `transcribe-minimal.py`, same established `*-minimal.py` pattern as every other tool in this project. Real design decision made for "how audio reaches it": a new, dedicated drop-zone directory (`/data/Storage/Audio`, mounted read-only into `mcpo`), matching `filesystem-minimal.py`'s existing scoped-directory convention rather than inventing a new access pattern. Connected cleanly in `mcpo`'s startup log alongside all six existing tools.
  **The real test (a genuine ~30-second video file) surfaced a real gap, not a mistake in the tool itself: `whisper-server` rejects raw `.mp4` uploads directly** — confirmed by isolating the cause properly rather than guessing, using an identical empty-file test and a full-parameter-set retry to rule out a request-formatting issue first, then proving the theory decisively by manually converting the same file to WAV and succeeding. `ffmpeg` being bundled in `whisper.cpp`'s own image doesn't mean `whisper-server` uses it for automatic format conversion on upload — that bundling serves a different, internal purpose.
  **Real design decision made deliberately, not defaulted to: this belonged in `mcpo` directly, not n8n** — reasoned through explicitly (n8n doesn't exist yet, would add real new dependency and licensing-unknowns for a simple synchronous step, and is architecturally the wrong shape of tool for this — a workflow engine for multi-step automations, not a synchronous conversion step one existing tool needs mid-request). Fixed by building a custom `mcpo` image (`compose/mcpo-build/Dockerfile`, based on `ghcr.io/open-webui/mcpo:main` with `ffmpeg` added — base OS confirmed as Debian 12 directly rather than assumed, avoiding a wrong-package-manager mistake), matching the exact same "extend a third-party image via a small custom Dockerfile" pattern already proven for Whisper itself. `transcribe-minimal.py` updated to shell out to `ffmpeg` internally, converting any input format to 16kHz mono WAV before forwarding to `whisper-server` — transparent to the caller, no manual pre-conversion ever needed again.
  **Fully, conclusively verified the transcription pipeline itself worked**: the real original `.mp4` file, unmodified, produced a complete, accurate transcript through the tool with no manual intervention. **But a second, genuinely separate problem surfaced next: every model tested (`llama3.1:8b`, `qwen3:14b`, `hermes3:8b`) consistently summarized the verbatim transcript in its final chat response rather than relaying it as given, even with an explicit "return verbatim, do not summarize" instruction added directly to the tool's own description** — confirmed the instruction genuinely reached every model correctly (checked the live `openapi.json` directly), ruling out a caching/deployment explanation; this was a real, consistent behavioral tendency across three different models, not a config bug. **Real, structural fix, not another wording attempt: the tool now saves the full transcript as a real `.txt` file alongside the source audio and returns only a short confirmation (filename, word count) instead of the transcript text itself** — sidesteps the relay problem entirely rather than hoping a stronger instruction fixes it, and happens to set up naturally for the already-planned video-transcript-to-Obsidian pipeline below. Fully verified: real file confirmed on disk, and `llama3.1:8b` correctly reported the save confirmation without attempting to reproduce the content.
  **Two further, real, separate findings from this same test round:** `hermes3:8b` failed on its first attempt not because of a tool or infrastructure problem, but because it output a raw, literal JSON-looking string describing a tool call as plain chat text rather than genuinely invoking the tool through real function-calling — a distinct reliability gap from anything seen before, consistent with this project's ongoing pattern of `hermes3:8b`/`llama3.1:8b` being less reliable at tool use than `qwen3:14b`. Separately, a natural follow-up question ("how can I view the transcript") predictably failed, since `filesystem-minimal.py` has never been scoped to `/data/Storage/Audio` — **deliberately left unfixed, not an oversight**: transcripts are meant to end up in the Obsidian vault once that pipeline is built (see Section 11's video-transcript-to-Obsidian item), so adding general filesystem read access to `Audio` now would build toward the wrong long-term destination for these files.
  **Real, easy future option worth remembering: switching to a multilingual model later needs no infrastructure change at all** — just re-running the same one-line download script naming a multilingual model (e.g. plain `base` instead of `base.en`) instead of the English-only variant. Deliberately started English-only given no indication anywhere in this project of a real multilingual need yet.
  **Piper fully wired into Open WebUI's native audio settings (2026-09-08)** — set as the OpenAI-compatible TTS engine (Settings → Admin → Audio), worked correctly on the first attempt with no changes needed once the server-side voice-naming issue above was resolved. **Real end-to-end verification (the native "read aloud" chat feature) confirmed working 2026-09-10** — sounded good on real playback.
- **Hardware-bound items, not fixable through more software work alone:** backups (blocked on a target machine), the `qwen3:14b` context/speed ceiling (blocked on the second-GPU investigation, itself progressing well — see Section 11).
- **✅ Resolved 2026-09-23: the reliable, non-technical video-upload requirement, originally flagged 2026-09-11 as a genuine gate before extending User2 full access.** A long, multi-session investigation and build — full detail in Section 11's Activepieces item — landed on a real, working, fully-verified pipeline (a plain web form → automatic transcription, zero AI/model involvement in the critical path). No longer a blocker.

*(Portainer/Grafana SSO no longer appears here — decided 2026-09-02 to be out of scope entirely, not just deprioritized; see Section 10.5.)*

**A real naming decision, deliberately deferred until closer to done:** "PKOS" has been this project's working name throughout — descriptive (Personal Knowledge Operating System), but not necessarily the name it ships under. A real brainstorm for an actual project name is planned before finalizing v1.0, not after.

---

## 11. Deferred Roadmap (build only if the core system earns it)

- **Automatic system updates — flagged 2026-09-23, not yet scoped.** A way to keep the whole stack current (Docker images, and possibly the host OS itself) without manual intervention. Genuinely open on scope and mechanism — what actually gets auto-updated, how much stays gated behind manual review versus fully automatic, and which tool (Watchtower and similar are the obvious starting candidates, not yet researched or decided) fits this project's own risk tolerance for a personal, family-relied-on system. Deliberately left unscoped rather than guessed at; real design work for a future session.
- Dedicated Knowledge Service microservice (OCR, versioning, fine-grained ACLs) — if Open WebUI's built-in collections and RBAC prove limiting
- Revisiting Hermes Agent (or a comparable local agentic framework) once a GPU upgrade removes the tool-calling/context/thinking-mode ceiling that forced its removal — full details in the Phase 2b deliverable
  - **Status correction, 2026-10-17:** the `hermes-agent` service definition still exists in `compose/ai.yml` (it was found restart-looping), now parked behind the `hermes` compose profile so it never starts by default; data at `/data/AI/hermes-agent` untouched. Revisiting it means `--profile hermes` and likely a config review, not a from-scratch rebuild, contrary to the earlier note. See v2.62.
- Per-person/per-project workspaces
- Paperless-ngx, Immich, deeper Home Assistant integration
- **Obsidian → Wiki.js page creation** (added 2026-08-30) — some automated way to publish notes authored in Obsidian as real Wiki.js pages. No existing mechanism for this today; the two systems are currently completely separate (Obsidian synced privately via Syncthing, Wiki.js its own thing with its own content). Not yet designed — would need to decide on triggering (manual vs. automatic on file change), conflict handling if a page is edited in both places, and formatting/frontmatter translation between Obsidian's Markdown conventions and Wiki.js's.
- **Video → transcript → Obsidian import pipeline — ✅ fully complete and verified end-to-end 2026-09-14, including YouTube auto-ingestion.** `transcribe_audio` writes the full transcript directly into the Obsidian vault's `Transcripts/` folder as a real `.md` note with source/date frontmatter — its genuine intended home. **`download_youtube_audio` (new tool, `youtube-minimal.py`) completes the pipeline** — takes a YouTube URL, downloads just the audio via `yt-dlp` (confirmed current, actively maintained, genuinely FOSS), and drops it straight into the same `/data/Storage/Audio` drop-zone `transcribe_audio` already reads from, so the two tools chain together into one real, working pipeline: a raw YouTube link becomes a finished, readable vault note with no manual steps beyond two tool calls.
  **Two real, distinct bugs found and fixed while testing with actual long-form content, not the short clip used for the original build:**
  1. **`yt-dlp`'s own real-time download progress bar was corrupting the MCP protocol stream** — it writes directly to `stdout`, the same channel MCP's JSON-RPC messages use, causing a parse failure that made the tool call appear to hang even though the download itself succeeded underneath. `"quiet"` and `"no_warnings"` alone did not suppress this; the fix needed the separate, distinct `"noprogress"` flag specifically for the progress bar. Confirmed via mcpo's own error log showing raw `[download] 0.0%...` text where a JSON message was expected — diagnosed precisely, not guessed.
  2. **The transcription tool's own `httpx` timeout (300 seconds) was too short for genuinely long content** — an ~87-minute test video exceeded it, causing the tool's own client to disconnect from `whisper-server` mid-transcription (confirmed directly in `whisper-server`'s own log: `"client disconnected, aborted processing"`, with the real processing-duration figure logged right alongside it) even though `whisper-server` itself was still legitimately working, not failing. Fixed by raising the timeout to a generous 3 hours, comfortably covering realistic content lengths (podcasts, long interviews) without needing to revisit this again for the next longer video.
  **Fully verified working after both fixes**: a real, substantial (~87-minute) YouTube video, downloaded and transcribed with zero manual intervention, produced a correctly-formatted, properly-sized vault note.
  Open WebUI's own Knowledge/RAG collections were mentioned as a possible additional destination in the original idea but never pursued — vault-only was judged sufficient.
  
- **Local speech-to-text (Whisper) / text-to-speech (Piper) — ⬆️ promoted 2026-09-02, no longer purely deferred.** Second priority, directly behind multi-user onboarding — see Section 10.6 for the full current scope and reasoning, including the real GPU-memory-pressure consideration this host now has that didn't exist when this was first listed.
- Vision and image generation
- Multi-agent workflows
- **Workflow automation for the video-upload gap (originally scoped as n8n, switched to Activepieces mid-decision — see below) — promoted 2026-09-14 from vague idea to a real, concretely-motivated near-term build, build now genuinely underway.** Original motivation (2026-09-04) still stands: this host can't run true agentic workflows given the same hardware constraints that forced Hermes Agent's removal, but many useful automations don't need a full agent, just reliable workflow logic connecting what's already built. **Now has a real, specific, blocking use case driving it — full account below, since the investigation that led here is itself worth remembering.**
  **The investigation: whether video files could be uploaded directly through Open WebUI's chat box, as a genuine requirement before extending full access to User2.** Confirmed `yt-dlp` (already deployed for YouTube ingestion) is genuinely a 1,700+ site generic downloader, not YouTube-specific — the existing tool likely already works for other sites' URLs with no code changes needed, not yet renamed to reflect this. But direct chat-box upload turned out to be a different, harder problem. Ruled out **"Open Terminal"** for two real reasons, not one: it's a vastly bigger, more powerful feature than needed (full OS/shell access for the AI — comparable to or exceeding the Hermes Agent terminal-backend risk already declined earlier in this project), and a real, currently-open GitHub issue on Open WebUI's own repository confirms chat-uploaded files don't actually reach the terminal filesystem reliably even when connected, regardless of the risk trade-off.
  **A better-fitting mechanism was found and tested directly, not just theorized: Open WebUI's `__files__` special parameter, injected into a tool call when a file is attached.** Built a throwaway diagnostic tool (`debugfiles-minimal.py`, safe to delete) and tested with two different real models. Both failed, in two different, real ways — `qwen3:14b` sent an incomplete payload (missing the `url` field needed to actually fetch content); `llama3.1:8b` sent a complete payload in the wrong shape (a JSON-encoded string instead of a real array, causing a real `422` validation error) and then, asked to explain its own error, confidently fabricated an unrelated explanation about the file's markdown formatting — a clean example of the confident-fabrication pattern already well-documented elsewhere in this project.
  **Traced the root cause one level deeper before concluding anything: is this fixable via Open WebUI's "Native Mode," which the `__files__` documentation implied was more automatic?** No — confirmed directly that Native Mode "relies on the model's built-in function-calling support," the same fundamental dependency already shown to be unreliable. Found independent, decisive confirmation this isn't specific to our own tools: a real, currently-open Open WebUI bug report shows their own first-party built-in tools failing the identical way in Native Mode.
  **Honest conclusion: there is currently no reliable, model-independent way to get an uploaded chat file into a custom pipeline in Open WebUI, through any path investigated.** This isn't a gap in how our tools were built — it's a genuine, current platform limitation.
  **n8n's Form Trigger node is the real, verified fix — because it removes the model from the critical path entirely, rather than trying to make an unreliable path more reliable.** Confirmed as a genuine, well-established feature: a plain web form (including file upload fields) that starts a workflow directly on submission — no LLM involved anywhere in that step. User2 would use an ordinary, familiar upload form; a deterministic n8n workflow would save the file to `/data/Storage/Audio` and call the existing, already-proven `transcribe_audio` endpoint directly — reusing the whole pipeline already built, with n8n supplying only the missing reliable-trigger piece.
  **Real pivot at build time, before deploying anything (2026-09-14): checked n8n's license properly rather than assume it was fine.** Confirmed n8n's core is "fair-code" (Sustainable Use License) — legally fine for this project's personal use, but a genuine departure from the fully open-source licenses used everywhere else here. Researched real FOSS alternatives on their actual merits: ruled out Huginn and Automatisch on confirmed maintenance staleness, Node-RED and Windmill as poor fits for a simple upload-form use case. **Landed on Activepieces (MIT)** — confirmed via multiple sources as the direct, actively-maintained, like-for-like FOSS replacement, with the same form-trigger/HTTP-action capability needed. Real secrets handled the established way (admin credentials added directly to `.env`, encryption key freshly generated via `openssl`, nothing hardcoded).
  **Before building the Activepieces compose file itself, a deliberate architectural pause (2026-09-16): the user wanted the underlying pipeline properly rescoped first**, given a genuinely bigger vision — keeping the actual downloaded video (not just its audio), with the eventual Activepieces workflow sequencing the real steps deterministically rather than trusting a model to chain multiple tool calls correctly. **Verified this whole approach was sound before writing any code, at the user's explicit request**: confirmed directly, from multiple current sources, that Activepieces has a genuine, purpose-built "Custom API Call"/HTTP piece for calling any external REST API deterministically, with real field-mapping between steps — meaning our existing and rescoped Python tools can stay exactly as they are, reachable through `mcpo`'s ordinary endpoints, with Activepieces only providing the reliable sequencing.
  **Pipeline actually rescoped and rebuilt, fully tested end-to-end**: `download_youtube_audio` renamed and rescoped to `download_youtube_video` (requests `bestvideo+bestaudio` instead of audio-only, merges via `ffmpeg` into a real `.mp4`); a genuinely new, standalone `extract_audio` tool built deliberately separate from the download step (reusable for any video source, not just YouTube) to pull just the audio track out afterward. New `/data/Storage/Videos` directory added, kept deliberately separate from `/data/Storage/Audio` at the user's request, since Audio may have uses beyond transcription. Confirmed working as a real three-step chain: a test video → downloaded whole → audio extracted → transcribed → saved to the vault, each step verified independently before chaining, matching this project's established testing discipline. Real cleanup done alongside this: two video files misplaced in `Audio` under the old, audio-only scheme moved to `Videos`; test artifacts cleared.
  **✅ Deployment fully resolved across three sessions (2026-09-16 through 2026-09-19)** — real infrastructure stood up, a genuine, non-obvious root cause found and fixed, and a real, connected worker confirmed in the platform's own admin UI. Started with Activepieces' simplified single-container mode, confirmed via a real, working example (`AP_QUEUE_MODE=MEMORY`, `AP_DB_TYPE=SQLITE3`) — but hit a real, persistent `AP_WORKER_TOKEN` requirement not mentioned in that example, then a `AP_JWT_SECRET` requirement, both real secrets generated and added correctly. Even after both, the worker consistently failed with a genuine "Authentication error" on its Socket.IO connection to the app — confirmed via a real, current Activepieces GitHub PR that this is a properly-signed JWT handshake, not a simple static-token comparison.
  **Root cause fully identified via Activepieces' own current official documentation, describing this exact symptom by name** (*"the Workers page stays empty"*): the app and worker need genuinely different `AP_FRONTEND_URL` values — the worker needs to reach the app via an internal address, not the same public URL the app itself uses, since a single, shared environment (as the simplified single-container mode requires) cannot give two processes different values for the same variable. **This directly explains why the simplified mode could never have worked for us at all**, motivating a full migration to the standard, separate-service architecture: real Postgres (`pgvector/pgvector`, matching Activepieces' own actual image choice), real Redis, and `app`/`worker` as genuinely separate services, each with its own environment block. Caddy's route also had to be corrected along the way — a real, simple port mismatch (`8080` vs the container's actual `80`) left over from the earlier single-container attempt, causing a `502` after the backend was otherwise healthy.
  **Despite implementing the documented fix precisely, the worker still isn't appearing in the platform's own Workers page — confirmed via the real admin UI, not assumed.** Given no real data existed yet, evaluated a clean rebuild directly against Activepieces' actual, current reference `docker-compose.yml` (fetched directly from their repository, not reconstructed from fragments) — revealing two real, concrete differences worth trying: their current file pins a meaningfully newer version (`0.90.4` vs. our `0.86.3`), and, notably, **does not include the worker `AP_FRONTEND_URL` override at all** — directly contradicting the separate docs page that told us to add it manually, suggesting the underlying bug this fix addressed may have since been resolved upstream, making the manual override obsolete or even actively counterproductive in current versions.
  **✅ Fully, genuinely resolved 2026-09-19 — real root cause found, not another workaround.** The version bump alone wasn't enough: removing the worker's `AP_FRONTEND_URL` override outright broke the worker (it's genuinely required — the compose file simply relies on `env_file: .env` sharing one value across both services, which our per-service `environment:` blocks don't do automatically), and restoring it returned the exact same "Authentication error" as before, now confirmed present identically across two major versions, two deployment architectures, and every documented fix tried.
  **Also worth recording honestly: a real mistake was made and corrected mid-session.** `AP_ENCRYPTION_KEY` was regenerated at 64 characters based on a docs page that turned out to be wrong for this version — the app's own live validation error stated the actual requirement plainly (32 characters), confirming the original value had been correct all along. Real lesson: when a live error message directly contradicts external documentation, trust the running code.
  **The real, final root cause was found only by obtaining the actual source code and reading the authentication path directly, after extensive properly-researched dead ends (GitHub blocks automated directory browsing, and raw protocol testing via `curl` couldn't reach far enough into the handshake to reveal it).** Traced precisely: the app's Socket.IO middleware (`server.ts`) calls `websocketService.verifyPrincipal()`, which calls `accessTokenManager.verifyPrincipal()`, which treats the incoming `token` as a **JWT and cryptographically verifies it against `AP_JWT_SECRET`** — deliberately swallowing the real failure reason into a generic "Authentication error" in all cases. The worker (`main.ts`) sends `AP_WORKER_TOKEN`'s raw value directly as that token, with no signing step of its own. **`AP_WORKER_TOKEN` was never meant to be an arbitrary secret — it must be a genuine, properly-signed JWT** (specific payload `{id, type: 'WORKER'}`, algorithm `HS256`, issuer `activepieces`, key ID `1`, signed with `AP_JWT_SECRET`) — confirmed by a dedicated CLI command shipped in Activepieces' own source (`generate-worker-token.ts`) built for exactly this purpose. A random hex string, however long or securely generated, could never have worked — not a mismatch between app and worker (they matched perfectly throughout), but an invalid *format* on both sides identically. Regenerated correctly (a real JWT, properly signed with the project's actual `AP_JWT_SECRET`, via a local script replicating the official generator's exact logic) — **fully verified working**: clean connection log (`"Connected to API server via Socket.IO"` → settings loaded → poll loops started), and independently confirmed in the platform's own admin UI — a real machine, "online," live CPU/RAM/disk metrics, fresh heartbeat.
  **✅ The actual workflow is fully built and verified end-to-end 2026-09-23 — this entire saga is genuinely, completely done.** Built as a real, four-step Activepieces flow: a **Web Form trigger** (file-upload field) → a **Code step** (fetches the uploaded file from Activepieces' own file-storage API and writes it to `/data/Storage/Videos` via Node's built-in `fetch` and `fs`, confirmed working with no extra dependencies needed) → an **HTTP Request to `extract_audio`** → an **HTTP Request to `transcribe_audio`**, both reaching `mcpo` directly over the internal Docker network (`http://mcpo:8000/...`) rather than round-tripping through Caddy, authenticated with the existing `MCPO_API_KEY` via each step's built-in Bearer Token auth.
  **Two real, genuine bugs found and fixed during this build, both with direct evidence, not guesses:**
  1. **File uploads over ~a few MB failed with a real `413 Payload Too Large`** — traced to Fastify's default request body size limit; fixed with the documented `AP_MAX_FILE_SIZE_MB` variable, set generously on both `app` and `worker`.
  2. **The Code step's file input read as a mysteriously empty string, even though the trigger itself demonstrably captured a real, valid file URL** (verified directly by checking the trigger's own raw output) — turned out to be a stale UI binding from earlier testing, not a deeper bug; deleting and cleanly re-adding the input mapping resolved it immediately.
  **Fully, independently verified**: a real video uploaded through the plain web form — with zero AI or model involvement anywhere in the critical path, the entire original point of this build — produced a genuine transcript, confirmed directly on the server's own filesystem, not just trusted from the UI.
  **This also fully resolves the original, specific requirement that motivated this entire investigation** (Section 10.6, flagged 2026-09-11): a reliable, non-technical way for User2 to get a video transcribed without needing command-line access or a hosted URL. That requirement is now genuinely met.
- **GPU upgrade — ✅ DONE as of v2.55: second GPU (GTX 970) installed and working, `count: all` fix applied, PSU make/model question moot (see v2.55). Historical record follows.** Real, concrete motivation confirmed 2026-09-01/09-02, not just a general "more power" wish. Feasibility check genuinely underway, 2026-09-02: motherboard, power, and physical clearance all confirmed favorable.** Root-caused a genuine `qwen3:14b` reliability problem (partial-answer dropping, and one full stall) directly to this hardware's 8GB VRAM ceiling: Ollama automatically selects context window size by VRAM tier, and 8GB falls in the *lowest* bracket — a hard **4,096 token** runtime limit, confirmed live via `ollama ps` (`CONTEXT: 4096`), regardless of `qwen3:14b`'s real architectural capability of 40,960. Real combined tool-calling conversations in this project have exceeded 20,000 tokens — once past 4,096, older context is silently evicted, which fully explains both the dropped file-listing answer and the earlier hard stall. `ollama ps` also confirmed real CPU spillover happening live (`29%/71% CPU/GPU`), not just inferred from speed alone. **Deliberately decided not to fix via a context-window override for now** — a larger context needs a bigger KV cache, which would push more of the model onto CPU and make an already-slow model slower still, trading one problem for another rather than solving it. **Real decision made instead: pursue a second GPU** (dual-GPU alongside the existing GTX 1080, not a single-card replacement) — solving the VRAM ceiling without worsening CPU spillover, a genuinely different hardware question from the single-card upgrade path (RTX 3060/4070/4090) originally scoped elsewhere in this deliverable.

  **Feasibility confirmed favorable across every practical dimension checked so far:**
  - **Motherboard (Gigabyte GA-990FXA-UD5) — confirmed directly from Gigabyte's own official specs, not assumed.** Two genuine, full-bandwidth PCIe 2.0 x16 slots (`PCIEX16_1`, `PCIEX16_2`), explicitly Gigabyte's own recommended pairing for a two-card setup, no bandwidth sharing between them. (The board's marketed "3-way CrossFire/SLI" support is a gaming/rendering feature, worth noting as irrelevant here — Ollama splits model layers across GPUs as independent compute devices via its own mechanism, needing neither SLI nor CrossFire.)
  - **Power — favorable, with one real caveat resolved.** Existing system draw estimated around ~400W under real sustained peak load (FX-8350 125W + GTX 1080 180W + board/RAM/drives), against a 750W PSU — roughly 350W of headroom, comfortable for most reasonable second-card choices (150-220W range: a GTX-1080-class card, or a modern RTX 3060 12GB/4060 Ti 16GB). Initial concern about PSU age/degradation (the platform itself is AM3+-era, over a decade old) resolved: the PSU itself is only a few years old and has seen light real-world use, since the machine has sat powered off most of the last ~5 years — low degradation risk. **Exact PSU make/model still needed** (to confirm real connector counts/types on the cable set), not yet tracked down.
  - **Physical case clearance — confirmed directly, not just estimated.** This exact case has previously held two GPUs simultaneously with no clearance issues, per direct first-hand experience.

  **Only remaining open item: the PSU's exact make/model**, needed to confirm actual available power-connector types/counts before finalizing a specific card choice. Otherwise, nothing found so far blocks this plan.
- **Local coding model — researched 2026-10-14 in a separate chat, recommendation recorded, NOT yet verified or installed ("verify, then adopt").** Question asked: is there a model that fits this project's established parameters (FOSS, Ollama, native tool calling, no CPU spill, usable context on the 1080 + 970 setup) and can handle coding? **Best candidate: `qwen2.5-coder:7b`.** Why: its Q4 build is about 5 GB, the same tier as `hermes3:8b`, which already runs fully on the 1080 alone at 14k context and ~37 tok/s; its KV cache per token is estimated to be cheaper than Hermes's (~57 KiB vs 128 KiB, derived from the Qwen2.5-7B architecture, an estimate not a measurement), so a `qwen25-coder-16k`-style Modelfile variant like the existing ones should stay single-GPU; the Qwen2.5-Coder models emit standard JSON tool-call payloads, fitting the Open WebUI/mcpo setup (reported loop bugs are about how the Cline client sends tools, not the model). **Rejected or deferred alternatives:** `qwen2.5-coder:14b` (~9 GB; would split across both GPUs at ~15 tok/s and spill to CPU at 12k context, like `qwen3:14b`; only viable as a short-context accuracy-first variant); Qwen3-Coder (smallest is the 30B-A3B at ~19 GB Q4_K_M, far past the ~10.8 GiB usable budget); Devstral Small 2 24B (only works at aggressive 3-bit quantization on a 12 GB card, slow on a split setup); `qwen3.5:9b` (6.6 GB, one roundup's pick for 8 GB agent work) and Gemma 4 (reported tool-call issues) are plausible but unchecked for license or Pascal-era behavior, to be tried only if the 7B disappoints. **Two checks still required before adoption:** (1) `docker exec ollama ollama show qwen2.5-coder:7b` to confirm the license (believed Apache 2.0 for the 7B and 14B, unverified) and a `tools` capability, the same check run on `qwen3:14b`; (2) create the Modelfile variant and run `ollama ps` to confirm 100% GPU on the 1080 alone at the chosen context. **Calibrated expectations:** models in this size range suit writing and fixing single scripts such as the PEP 723 mcpo tools; Cline's own docs say most models under 30B struggle with its agent workflow, so repo-wide agentic coding should not be expected from this hardware. `qwen3:14b` (already in the stack, tools and thinking) remains the more reliable fallback for harder problems.
- **Local image generation — researched 2026-10-14 in a separate chat, recommendation recorded, NOT yet verified or built ("research done, verify before building").** Question asked: is there a model that can generate images of all types from prompts and fits the project's requirements. **Answer: no single model does every image type well, but SDXL and FLUX.1 [schnell], run through ComfyUI, are the best fit.** Diffusion models do not run in Ollama, so this needs its own container. **Licensing against the FOSS-first rule (as reported by that chat's research, not independently verified here):** ComfyUI is GPL-3.0 and can run fully offline; FLUX.1 [schnell] is Apache 2.0; SDXL is open-weight under Stability's own license rather than a classic FOSS license (no revenue cap); Stable Diffusion 3.5 is free only under $1M annual revenue, so it fits the project's values less well; FLUX.2 [dev] is non-commercial and needs ~24 GB, so it is out. **Fit:** an SDXL checkpoint is ~6.5 GB and single 1024x1024 images fit on the 8 GB GTX 1080; FLUX fits only quantized (GGUF Q4/Q5) and is marginal on 8 GB. **GPU constraint, the important one:** Pascal (1080) and Maxwell (970) need PyTorch built on CUDA 12.6; CUDA 12.8, 12.9 and 13.x builds do not support them (a related ComfyUI issue on a GTX 1080 Ti with a cu129 build was cited), so images built on CUDA 13 must be avoided. **Time limit:** PyTorch 2.14 is reported as the last release with prebuilt CUDA 12.x wheels; 2.15 and later would need building from source. **Plan:** pin the image tag and the ComfyUI version and do not auto-update (this deliberately conflicts with the queued automatic-updates item, which must exempt this container). A candidate image is YanWenKun's cu126 tag (Python 3.12, PyTorch 2.9.1), unverified on this hardware. **Open WebUI integration:** use its ComfyUI engine, which needs a workflow exported in API format; Open WebUI's docs also note that fetching images from a ComfyUI instance on a private address was previously blocked by SSRF protection, so test that early. **Still to verify before building:** (1) the host driver's CUDA ceiling (the 580 branch), noting `nvidia-smi` is a dummy package on this host, so it needs another route, such as Ollama's log lines or a test container; (2) that the cu126 image actually runs on the 1080; (3) whether the 970 (~4 GB) can contribute at all. **Build notes:** a new compose file following the full `-f` chain rule, plus a Caddy backend entry in the `tailscale` service definition (`monitoring.yml`) and a Homepage tile. **Resource contention, flagged here as an inference to test rather than a finding:** SDXL's ~6.5 GB would compete for the same 1080 VRAM that `hermes3-14k` and Whisper use (the 14k variant alone filled roughly 6 GiB of the 1080's ~7.4 GiB), so image generation and the single-card Ollama variants probably cannot be loaded at the same time without Ollama unloading its model first.
- **Internet search for Open WebUI (so topics can pull outside references as well as local sources) — ✅ built and working 2026-12-17 (v2.69); researched 2026-10-15 in a separate chat. Left on the per-chat toggle, not on by default.** Question asked: how to set the project up to query the internet as well as local sources. **Recommended approach:** Open WebUI already has built-in web search, so no new component is needed beyond a search backend; the FOSS and privacy-aligned choice is a self-hosted **SearXNG** metasearch engine, so queries go out from this host instead of through a paid API tied to an account. Local sources stay the default and the internet is added only when a topic needs it. **Steps as researched:** (1) run SearXNG as a new container on the same Docker network as `open-webui`, internal only, with no Caddy or Tailscale changes; (2) in SearXNG's `settings.yml`, add `json` to `search.formats`, because without it Open WebUI gets 403 errors; (3) on `open-webui` set `ENABLE_WEB_SEARCH: True`, `WEB_SEARCH_ENGINE: "searxng"` and `SEARXNG_QUERY_URL: "http://searxng:8080/search?q=<query>"`; (4) test with a curl to the `/search?q=...&format=json` endpoint from inside the `open-webui` container; (5) enable it in Admin → Settings → Web Search, then toggle it per chat from the Integrations button. **Alternatives considered:** hosted search APIs (Kagi, Mojeek, You.com, Firecrawl, Staan) plug into the same `WEB_SEARCH_ENGINE` setting but are commercial and break the FOSS-first rule; a search MCP tool served through mcpo would fit the existing PEP 723 `uv run` pattern and lets the model call search as a tool instead of through the built-in pipeline, but is more work, so only worth it if built-in search proves too limiting. **Still to verify before building (the source chat could not see the real files):** which compose file should hold SearXNG (a new `compose/search.yml` or an existing file such as `knowledge.yml`; either way it must follow the full `-f` chain rule); which network `open-webui` sits on; and whether environment variables override values already saved in the admin panel. On that last point, the plan's own earlier experience with Open WebUI persisting settings in its database suggests env vars may only seed initial values, so confirm against the docs before relying on it. **Two considerations added here, as inferences to test rather than findings:** search results injected into a chat add context tokens, and the working limits are 12k-14k on the single-card models and only 8k on `qwen3-8k`, so result count and snippet size may need tuning to avoid evicting the conversation; and the queued per-user access question applies, since this setting is admin-level while the per-chat toggle is what User2 would see. **Build result (2026-12-17, v2.69):** the three open questions are answered. (1) `open-webui` is on the `pkos-ai` network, so SearXNG joined it internal-only. (2) The Open WebUI web-search variables are persistent settings: the env var only seeds the value and the admin Web Search panel wins once saved, unless `ENABLE_PERSISTENT_CONFIG` is `False`. (3) SearXNG lives in `compose/search.yml`, image pinned to `searxng/searxng:2026.12.16-8394d4f5b`; the Open WebUI variables are in `compose/ai.yml`, and the search query URL had to be set in both `compose/ai.yml` and the admin panel. The SearXNG `settings.yml` needs `json` in `search.formats`; the query URL is `http://searxng:8080/search?q=<query>`. Search stays opt-in per chat (the per-model *Default Features* and global *Always* options exist but are unused). Open WebUI recommends 16,384+ tokens of context for web content, so prefer `hermes3-14k` over `qwen3-8k` for search. See the Change Log, v2.69.
- A public hostname for one specific service only (e.g. Wiki.js), if sharing something outside the tailnet turns out to matter later — worth scoping narrowly to that one service rather than reintroducing a tunnel in front of the whole stack

---

## 12. Suggested Next Step

Phases 1 through 3 are built and verified against a real deployment, not just planned. Phase 2b (Hermes Agent) was attempted and removed — see Section 6 and the Phase 2b deliverable for the full account. Phase 4 (Knowledge Layer) is the next one that hasn't been started.
