# PKOS — Glossary of Abbreviations & Acronyms

A living reference of every abbreviation used across the PKOS project so far — from the four original design drafts through Phase 7 and the ongoing post-audit work. I'll keep this updated as new terms come up, so it should stay current without you needing to ask again.

| Term | Stands For | Notes |
|---|---|---|
| ACME | Automated Certificate Management Environment | The protocol Let's Encrypt (and Caddy) use to issue TLS certificates automatically. Turned off in the Phase 3 Caddyfile — Caddy now serves a cert issued by Tailscale instead. |
| ADR | Architecture Decision Record | A short document capturing *why* a technical decision was made, not just what was decided. |
| AI | Artificial Intelligence | |
| AMD | Advanced Micro Devices | Manufacturer of the current CPU (FX-8350). |
| API | Application Programming Interface | |
| BE | Business Edition | Portainer's paid tier — free for up to 3 nodes, but proprietary and license-key-gated, unlike CE. |
| cAdvisor | Container Advisor | Google's tool for per-container resource-usage monitoring; part of the Phase 6 monitoring stack. |
| CalDAV / CardDAV | Calendar/Contacts Distributed Authoring and Versioning | The protocol Radicale (Phase 5's calendar option) speaks, and what the MCP calendar bridge connects over. |
| CDI | Container Device Interface | The modern mechanism Docker/NVIDIA use to inject GPU access into containers — came up while root-causing why the GPU monitoring exporter couldn't see `nvidia-smi` (Phase 6). |
| CE | Community Edition | Portainer's fully open-source tier (zlib license) — the one used here, given the FOSS preference. |
| CPU | Central Processing Unit | The FX-8350's own domain, and — more recently — the *other* place `qwen3:14b`'s layers end up when they don't fit in VRAM; `ollama ps` showing a live `29%/71% CPU/GPU` split was the direct, confirming evidence behind the context-window root-cause finding (Section 10.5). |
| CSRF | Cross-Site Request Forgery | The attack Portainer's `TRUSTED_ORIGINS` setting defends against — its absence is what broke logout through the Caddy reverse-proxy route until fixed (Phase 7). |
| DCGM | Data Center GPU Manager | NVIDIA's own GPU-monitoring stack — passed over in Phase 6 in favor of an `nvidia-smi`-based exporter, since DCGM's consumer-GPU support is spottier than on datacenter cards like the ones it's built for. |
| DDoS | Distributed Denial-of-Service | An attack that floods a service with traffic; listed as a Cloudflare Tunnel benefit in the original drafts — no longer relevant now that the plan uses Tailscale-only, kept here for historical context. |
| DNS | Domain Name System | |
| DOCX | (Microsoft Word document format) | One of the document types the knowledge ingestion pipeline should support. |
| DR | Disaster Recovery | As in "Backup & DR." |
| GB | Gigabyte | Used for RAM and VRAM sizing. |
| GGUF | GPT-Generated Unified Format | The quantized model file format Ollama/llama.cpp use — relevant when importing newer Hermes releases that aren't in the default Ollama library. |
| GPU | Graphics Processing Unit | |
| GRUB | GRand Unified Bootloader | Debian's default bootloader — kept simple by keeping `/boot` outside LVM on the system disk (Section 4.3). |
| HTML | HyperText Markup Language | |
| HTTP / HTTPS | HyperText Transfer Protocol (Secure) | |
| ICS | (the `.ics` iCalendar file format) | The actual file format Radicale stores each calendar event as on disk — not a true acronym, but included since it came up repeatedly while debugging the calendar/free-busy tools (Phase 5). |
| IP | Internet Protocol | As in "IP address." |
| ISO 8601 | International Organization for Standardization, standard #8601 | The date/time format every custom MCP tool in this project uses (`2026-09-02T00:00:00-05:00`) — central to the whole relative-date debugging saga (`dateresolver-minimal.py`, the `qwen3:14b` wrong-year hallucinations, Phase 5 Section 3.5). |
| JSON | JavaScript Object Notation | The format every MCP tool's request/response bodies use — `mcpo`'s auto-generated API, and every `config.json`/rights-file troubleshooting session in this project, speaks this. |
| KV cache | Key-Value cache | The in-memory structure an LLM builds while processing context — the direct reason a larger context window costs more memory, and why fixing `qwen3:14b`'s 4,096-token ceiling by raising it would have worsened CPU spillover rather than just costing disk space (Section 10.5). |
| LAN | Local Area Network | |
| LTS | Long-Term Support | Applies to Debian 13 ("Trixie," the host OS) and separately to Portainer's own release channel — the two aren't related, but the term recurred for both; Portainer's LTS lagging a needed CSRF fix (version `2.39.5` vs. the `2.41` it landed in) was the real cause of a genuine logout bug, fixed by upgrading to the current LTS release (`2.45.0`), not by switching off the LTS channel (Phase 7). |
| LVM, LV, VG | Logical Volume Manager, Logical Volume, Volume Group | What the system disk (`sdb`) is built on as of Section 4.3, after a plain-partition layout there caused a real `/var`-fills-up incident. `/data` was LVM from the start; the system disk wasn't, until it became the fix for that incident. |
| MCP | Model Context Protocol | How the AI connects to tools — filesystem, git, calendar, SSH, etc. |
| MFA | Multi-Factor Authentication | Enforced on all Authentik accounts — found effectively optional during the Phase 7 audit (a stage setting defaulted to "Continue" rather than "Force configure") and fixed. |
| MIT (license) | Massachusetts Institute of Technology | A permissive open-source software license, named after the institute — not itself something built by MIT. Hermes Agent ships under it. |
| NVML | NVIDIA Management Library | What device-detection tools (`nvidia-container-cli`, device nodes) rely on — confirmed healthy throughout the Phase 1 GPU saga even while the *separate* CUDA compute library (`libcuda1`) was the actual missing piece. |
| NVRM | NVIDIA Resource Manager | The kernel-level component that logs the `GPU ... is already bound to nouveau` conflict message when Debian's open-source driver claims the GPU first. |
| OAuth / OAuth2 | Open Authorization | The framework OIDC is built on top of. |
| OCR | Optical Character Recognition | For extracting text from scanned documents. |
| OIDC | OpenID Connect | The identity layer on top of OAuth2 that Authentik uses to authenticate Open WebUI, and — since Phase 3's later work — Wiki.js too. Portainer and Grafana are believed OIDC-capable but not yet federated (Section 10.5). |
| OOM | Out Of Memory | What swap (Section 4.3) is sized as a safety net against, not as primary memory extension — 32GB RAM is the real capacity. |
| PCIe | Peripheral Component Interconnect Express | The physical/electrical slot standard for GPUs — became directly relevant while checking whether the existing motherboard could support a second GPU (Section 10.5); confirmed it has two genuine full-bandwidth x16 slots. |
| PDF | Portable Document Format | |
| PEP | Python Enhancement Proposal | Specifically PEP 723 — the inline-script-dependency format (`# /// script ... ///`) every custom MCP tool in this project uses (`filesystem-minimal.py`, `freebusy-minimal.py`, `dateresolver-minimal.py`, `calendarurls-minimal.py`), letting `uv` install each tool's exact dependencies on the fly without a separate requirements file. |
| PID | Process ID | As in `pid: host` on the Phase 6 node-exporter service, so it can see host-level processes rather than just its own container's. |
| PKOS | Personal Knowledge Operating System | The project's current, working name — a real naming decision for what it ships under as v1.0 is deliberately deferred until closer to that milestone (Section 10.6). |
| PSU | Power Supply Unit | Checked directly (wattage headroom, age, connector availability) as part of the second-GPU feasibility research — favorable so far (Section 10.5). |
| PUID / PGID | Process User ID / Process Group ID | Env vars used by Hermes Agent's container (and common across many self-hosted images) to remap its internal user to your host user, so bind-mounted files stay editable without `sudo`. |
| Q4 | 4-bit quantization | A model-weight compression level (e.g., "Hermes 3 8B at Q4"), not a fiscal quarter — worth flagging since the shorthand is identical. |
| RAG | Retrieval-Augmented Generation | Grounding chat answers in retrieved documents via the vector store. |
| RAM | Random Access Memory | |
| RBAC | Role-Based Access Control | |
| RTO | Recovery Time Objective | How long a restore is allowed to take before it's considered a failure; used in the backup drill acceptance criteria. |
| SHAP | Self-Hosted AI Platform | The project's original name, before it was renamed PKOS. |
| SLI | Scalable Link Interface | NVIDIA's multi-GPU rendering technology — the existing motherboard markets support for it, but it's a gaming/rendering feature, irrelevant to how Ollama actually splits an LLM across multiple GPUs (Section 10.5). |
| SQL | Structured Query Language | Relevant via PostgreSQL. |
| SSD | Solid-State Drive | |
| SSH | Secure Shell | |
| SSO | Single Sign-On | Genuinely achieved for Open WebUI and Wiki.js; Portainer and Grafana still pending (Section 10.5); Radicale and Syncthing are permanent structural exceptions, neither having any OIDC/account system to federate at all. |
| TB | Terabyte | Used for the 3TB local storage spec. |
| TDP | Thermal Design Power | A component's rated power draw — used to estimate real system load (CPU + existing GPU) when checking PSU headroom for a second GPU (Section 10.5). |
| TLS | Transport Layer Security | The encryption HTTPS relies on. |
| TS_ (prefix) | Tailscale | Environment-variable prefix used by the official Tailscale Docker image (e.g., `TS_AUTHKEY`, `TS_STATE_DIR`). |
| TSDB | Time Series Database | What Prometheus stores its own metrics in internally — confirmed initializing cleanly in its own startup log (Phase 6). |
| TXT | Plain text (file format) | |
| UID | Unique Identifier | As used for individual calendar events (each real event on a calendar has its own UID) — a genuine, server-issued UID appearing in a tool's response was one of the concrete signals used to confirm the calendar tools were creating real events, not fabricating results (Phase 5). |
| URI / URL | Uniform Resource Identifier / Locator | As in "Redirect URI." |
| UTC | Coordinated Universal Time | The "Z" suffix in an ISO 8601 timestamp means this specifically — came up constantly while sorting out whether a tool's date parameters meant UTC or local (`America/Chicago`) time, most notably in `dateresolver-minimal.py`'s design (Phase 5 Section 3.5). |
| VLAN | Virtual Local Area Network | |
| VPN | Virtual Private Network | |
| VRAM | Video RAM | GPU memory — the figure that caps which model sizes actually fit, and — via Ollama's automatic VRAM-tier context sizing — also caps usable context length regardless of a model's real architectural capability (the root cause of a real `qwen3:14b` reliability issue, Section 10.5). |
| WebDAV | Web Distributed Authoring and Versioning | The base protocol CalDAV/CardDAV extend specifically for calendars/contacts — came up directly while debugging Radicale's rights model (the distinction between reading a collection's *properties/listing* versus its *contents* is a WebDAV-level concept, not CalDAV-specific). |
| YAML | YAML Ain't Markup Language | The format Docker Compose files are written in. |

---

*Last updated 2026-09-02, after a full pass adding several genuine small gaps (CPU, ISO 8601, JSON, PEP, UTC) found on close review — the file was otherwise already current through this morning's second-GPU hardware feasibility research.*
