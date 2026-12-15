# PKOS — Phase 6 Deliverable: Operations (Monitoring & Backups)

> ## Status: Monitoring is the active build for this phase. Backups deferred to a future update — explicit decision, known accepted risk.
>
> This is a deliberate scope decision, not an oversight: until backups are actually implemented, a hardware failure, accidental deletion, or corruption anywhere in `/data` has no recovery path beyond whatever's re-downloadable (Ollama models) or already synced elsewhere (the Obsidian vault, via Syncthing to other devices). Everything else — Wiki.js content, Open WebUI's chat history and Knowledge collections, Authentik's user/group config, Radicale's calendars, the whole `~/pkos` compose/config tree — currently exists in exactly one place. The restic-based backup design below is fully written out and ready to deploy whenever this gets picked back up; nothing about deferring it requires redesigning anything later.

---

## 1. Monitoring stack — ✅ built, confirmed working end to end

> **Status: Prometheus, Grafana, node-exporter, and cAdvisor are all fully confirmed working, wired together, and reachable via Caddy. Two known, deliberately accepted gaps: cAdvisor's per-container disk/inode stats, and the GPU exporter entirely — see below for both. Cert-expiry alerting (Blackbox Exporter → Grafana → ntfy → phone) was added 2026-12-15 — see Section 1.1.**

One GPU-exporter decision worth explaining rather than just asserting: NVIDIA's own **DCGM Exporter** is the "official" choice, but DCGM targets datacenter/Tesla cards — consumer cards like the GTX 1080 have historically had spotty support through it. `utkuozdemir/nvidia_gpu_exporter` — built directly on the `nvidia-smi` binary instead of DCGM — is the one the self-hosting community actually uses for consumer hardware, and it's what's in the compose file below. **As deployed here, it doesn't actually work — see the GPU section below before assuming this is a copy-paste-and-go setup.**

```yaml
# compose/monitoring.yml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    volumes:
      - /data/Infra/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - /data/Infra/prometheus/data:/prometheus
    ports:
      - "127.0.0.1:9090:9090"
    networks: [pkos-monitoring, pkos-ai]

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    environment:
      GF_SECURITY_ADMIN_PASSWORD: "${GRAFANA_ADMIN_PASSWORD}"
      GF_SERVER_ROOT_URL: "https://pkos.<your-tailnet>.ts.net:8449"   # added 2026-12-15 so alert links (Source/Silence) point at the real address, not localhost:3000
    volumes:
      - /data/Infra/grafana:/var/lib/grafana
    ports:
      - "127.0.0.1:3001:3000"
    networks: [pkos-monitoring]

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    pid: host
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--path.rootfs=/rootfs'
    networks: [pkos-monitoring]

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    restart: unless-stopped
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /data/docker/:/var/lib/docker:ro
    networks: [pkos-monitoring]

  nvidia-gpu-exporter:
    image: utkuozdemir/nvidia_gpu_exporter:1.4.1
    container_name: nvidia-gpu-exporter
    restart: unless-stopped
    runtime: nvidia
    environment:
      NVIDIA_VISIBLE_DEVICES: "all"
      NVIDIA_DRIVER_CAPABILITIES: "utility"
    networks: [pkos-monitoring]

  # --- added 2026-12-15: cert-expiry alerting (see Section 1.1) ---
  blackbox-exporter:
    image: prom/blackbox-exporter:latest
    container_name: blackbox-exporter
    restart: unless-stopped
    command: ["--config.file=/config/blackbox.yml"]
    volumes:
      - /data/Infra/blackbox/blackbox.yml:/config/blackbox.yml:ro
    networks: [pkos-monitoring, pkos-ai]   # pkos-ai is where the tailnet hostname alias resolves

  ntfy:
    image: binwiederhier/ntfy
    container_name: ntfy
    restart: unless-stopped
    command: serve
    environment:
      NTFY_BASE_URL: https://pkos.<your-tailnet>.ts.net:8453
      NTFY_CACHE_FILE: /var/lib/ntfy/cache.db
      NTFY_AUTH_FILE: /var/lib/ntfy/auth.db
      NTFY_AUTH_DEFAULT_ACCESS: deny-all
      NTFY_BEHIND_PROXY: "true"
      NTFY_ENABLE_LOGIN: "true"
    volumes:
      - /data/Infra/ntfy:/var/lib/ntfy
    networks: [pkos-monitoring]

networks:
  pkos-monitoring:
    driver: bridge
```

**Critical, easy-to-miss prerequisite: `/data/Infra/prometheus/data` needs the right ownership before Prometheus will even start.** The official image runs internally as `nobody` (UID `65534`), not root:
```bash
sudo mkdir -p /data/Infra/prometheus/data /data/Infra/grafana
sudo chown -R 65534:65534 /data/Infra/prometheus/data
```
Without this, Prometheus crash-loops immediately with `open /prometheus/queries.active: permission denied`.

**cAdvisor's Docker mount must point at this host's real Docker root, not the default.** This deployment set `Docker Root Dir` to `/data/docker` back in Phase 1 — the compose block above already reflects the corrected mount (`/data/docker/:/var/lib/docker:ro`). Using the naive default (`/var/lib/docker/:/var/lib/docker:ro`) doesn't error, it just silently mounts an irrelevant/empty directory.

**Known, accepted gap #1 — cAdvisor's per-container disk/inode stats don't work, and can't be fixed by a mount change.** Even with the correct Docker root mounted, cAdvisor logs constant `failed to collect filesystem stats` errors. Root cause, confirmed via `docker info | grep "Storage Driver"`: this host reports `overlayfs`, not the standard `overlay2` that cAdvisor's filesystem-stat collection expects — a real, specific driver-naming mismatch, not a fixable configuration error. **CPU, memory, and network metrics per container are fully confirmed working** (verified directly via `/metrics` output, not just container status) — only the disk-usage panel is affected. Accepted as-is rather than changing the underlying storage driver, a change judged too invasive to make solely to quiet monitoring logs.

**Known, accepted gap #2 — the GPU exporter genuinely doesn't work on this host, and can't currently be fixed.** This took real digging to root-cause, worth recording precisely so it isn't re-chased:
1. The default `deploy.resources.reservations.devices` capability request doesn't expose `nvidia-smi`, even with `utility` explicitly listed — a documented, known gap in that specific request mechanism (multiple independent reports of the identical symptom).
2. Switching to the older, historically-reliable `runtime: nvidia` + `NVIDIA_VISIBLE_DEVICES`/`NVIDIA_DRIVER_CAPABILITIES` syntax (shown in the compose block above, and confirmed correct in principle) **still doesn't fix it** — confirmed via `docker exec ... find / -iname "*nvidia*"`, which showed dozens of real, correctly-injected NVIDIA libraries and device nodes, but no `nvidia-smi` binary anywhere.
3. The actual root cause: **`nvidia-smi` was never installed on the host at all.** `which nvidia-smi` / `nvidia-smi` directly on the host confirms `command not found`. `dpkg -l | grep nvidia-smi` shows it as a "Transitional dummy package" — an empty placeholder with no `Depends:` field pointing at a real replacement, and no working `nvidia-utils`-style package exists in any currently-configured repo (confirmed via `apt search`). No container-side fix is possible when the binary was never present on the host to inject in the first place.
4. Along the way, a genuine, unrelated **security finding**: this host has NVIDIA's own CUDA apt repository configured (`developer.download.nvidia.com`), and its signing key is currently being rejected — `apt update` reports it as unauthenticated, since it relies on SHA1 signatures Debian's security policy stopped accepting earlier this year. This repo was not used to fix anything here (everything installed came from Debian's own trusted repos), but it's sitting there unauthenticated and worth addressing on its own merits at some point — either re-adding a valid current signing key, or removing the repo entirely if it's not actually needed.

**Real GPU monitoring would need:** either finding/installing a genuinely correct `nvidia-utils` package matching the exact driver version (`580.173.02`) from a trusted source, or fixing the unauthenticated NVIDIA CUDA repo above and sourcing it from there once its signature is valid again. Not pursued further this session — deferred, matching the same practical judgment applied to cAdvisor's disk stats.

`/data/Infra/prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: node
    static_configs: [{ targets: ["node-exporter:9100"] }]
  - job_name: cadvisor
    static_configs: [{ targets: ["cadvisor:8080"] }]
  - job_name: nvidia-gpu
    static_configs: [{ targets: ["nvidia-gpu-exporter:9835"] }]
  # added 2026-12-15 — probes the cert Caddy actually serves (see Section 1.1)
  - job_name: cert-expiry
    metrics_path: /probe
    params: { module: [https_cert] }
    scrape_interval: 5m
    static_configs:
      - targets: ["https://pkos.<your-tailnet>.ts.net"]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox-exporter:9115
```

**Dashboards confirmed working, imported by ID** (Grafana → Dashboards → New → Import, select the Prometheus data source when prompted):
- **`1860` — Node Exporter Full.** The long-established standard; full host-level CPU/memory/disk/network.
- **`16310` — Docker and system monitoring.** A maintained cAdvisor + node-exporter combined dashboard using the same standard job names already in `prometheus.yml` above.

(Dashboard IDs on Grafana's public library can get renumbered/deprecated over time — both were verified current via direct search before using; worth re-confirming if either stops resolving on a future visit.)

**Reaching Grafana externally requires understanding one real, non-obvious structural fact about this deployment: `caddy` has no networks of its own.** Its compose service uses `network_mode: service:tailscale` — it shares Tailscale's network namespace entirely rather than having independent bridge-network attachments. This is *why* `docker inspect caddy` shows an empty `Networks` object even though Caddy successfully proxies to everything else — it isn't lying, it genuinely has none; it rides entirely on whatever networks `tailscale`'s own service is attached to. **Practical consequence: adding a new backend for Caddy to reach means adding the network to `tailscale`'s service definition in `compose/infrastructure.yml`, not Caddy's** (Compose doesn't allow a service to have both `network_mode` and its own `networks:` list). For monitoring, that meant adding `pkos-monitoring:` to `tailscale`'s existing `networks:` block, then recreating `tailscale` (which recreates `caddy` alongside it, since it depends on tailscale's namespace directly) — a plain `restart` does *not* pick up a new network attachment; only a recreate does.

Grafana's own Caddy route, added to `/data/Infra/caddy/Caddyfile`:
```caddyfile
https://pkos.<your-tailnet>.ts.net:8449 {
  tls /certs/pkos.crt /certs/pkos.key
  reverse_proxy grafana:3000
}
```

**A real, non-obvious debugging note worth keeping for future edits to `compose/infrastructure.yml`:** this file contains two separate, similarly-shaped blocks — a service's own `networks:` attachment list, and the file's top-level `networks:` *definitions* (with `driver: bridge` etc.) further down. A broad regex/`sed` edit intended for one can silently corrupt the other if its pattern isn't specific enough to distinguish them; this happened once while adding monitoring's network and needed a careful line-by-line diff to catch. Prefer viewing the exact target block first and using a precise, whole-content string replacement over a pattern-based edit on this file specifically.

---

## 1.1 Cert-expiry alerting — Blackbox Exporter → Grafana → ntfy → phone (added 2026-12-15)

**Why this exists:** the Tailscale TLS cert expired unnoticed on 2026-12-14 and broke Authentik login on Open WebUI (see the Phase 3 deliverable, Sections 6 and 9). The renewal cron job now exists, but it only logs failures. This chain makes an expiring cert — or a broken probe — send a push notification to the phone.

**How it works:** a Blackbox Exporter container probes `https://pkos.<your-tailnet>.ts.net` the same way a client would, so it checks the cert Caddy is *actually serving*, not just the file on disk. Prometheus scrapes the probe every 5 minutes (the `cert-expiry` job above). Grafana alert rules evaluate it and send to an ntfy server, which pushes to the phone.

**Probe module** — `/data/Infra/blackbox/blackbox.yml`:

```yaml
modules:
  https_cert:
    prober: http
    timeout: 10s
    http:
      method: GET
      tls_config:
        insecure_skip_verify: true   # probe only: lets it still report expiry once the cert HAS expired
```

`insecure_skip_verify` affects only this probe's own check. It does not change what Open WebUI or browsers trust.

**Network detail:** `blackbox-exporter` sits on both `pkos-monitoring` (so Prometheus reaches it) and `pkos-ai` (where the `pkos.<your-tailnet>.ts.net` alias on the `tailscale` service resolves — see the Phase 3 deliverable). Nothing here touches `tailscale` or `caddy`, so remote access is unaffected by changes to this stack.

**ntfy server** (self-hosted push notifications, FOSS):

- Service defined in `compose/monitoring.yml` above; data in `/data/Infra/ntfy`.
- `NTFY_AUTH_DEFAULT_ACCESS: deny-all` — nothing is open without an account. `NTFY_BEHIND_PROXY: "true"` is required behind Caddy, or all visitors are rate-limited as one.
- Caddy route on **`:8453`** (add to `/data/Infra/caddy/Caddyfile`, reload with `docker compose $F exec caddy caddy reload --config /etc/caddy/Caddyfile`):
  ```caddyfile
  https://pkos.<your-tailnet>.ts.net:8453 {
    tls /certs/pkos.crt /certs/pkos.key
    reverse_proxy ntfy:80
  }
  ```
- **Port note:** ntfy was originally planned for `:8450`, but **`:8450` is Portainer's route** (see the Phase 7 deliverable). Test requests to `:8450` returned Portainer's login page, which is how this was caught. Always check the live Caddyfile before assigning a port (`docker exec caddy grep -n "845" /etc/caddy/Caddyfile`). In use as of this writing: `8443` Authentik, `8444` Wiki.js, `8446` Syncthing, `8449` Grafana, `8450` Portainer, `8453` ntfy; `8451` and `8452` also appear in the Caddyfile (not documented here).
- Users (created with `docker exec -it ntfy ntfy user add ...`): `user1` (admin, used by the phone app) and `grafana` (write-only on topic `pkos-alerts`, with an access token created via `ntfy token add grafana`). **The token is a secret — keep it out of this document and out of Git.** If lost, create a new one.
- Topic: `pkos-alerts`.

**Phone (Nokia XR20, Android 12):** the **F-Droid build** of ntfy (it doesn't use Firebase, and its subscriptions always use instant delivery via a foreground service). Subscribe with "Use another server" = `https://pkos.<your-tailnet>.ts.net:8453`, topic `pkos-alerts`, log in as `user1`. The phone needs Tailscale connected to reach the server. Recommended: Tailscale always-on VPN, and battery-optimization exemptions for ntfy and Tailscale.

**Grafana contact point** (Alerting → Contact points):

- **Name:** `ntfy`; **Integration:** Webhook; **Method:** POST
- **URL:** `http://ntfy:80/pkos-alerts?template=grafana` (internal Docker address; the `?template=grafana` makes ntfy format Grafana's payload into readable text instead of raw JSON)
- **Authorization header:** scheme `Bearer`, credentials = the `grafana` token
- Set as the **default contact point** in Alerting → Notification policies.

**Alert rules** (folder `PKOS`, Prometheus data source, **No data state = Alerting** on both so a silent exporter doesn't look healthy):

| | Rule 1: `cert expiring` | Rule 2: `cert probe failing` |
|---|---|---|
| Query | `(probe_ssl_earliest_cert_expiry{job="cert-expiry"} - time()) / 86400` | `probe_success{job="cert-expiry"}` |
| Condition | is below `14` | is below `1` |
| Pending period | 1h | 10m |

**Why 14 days:** the weekly renewal job (Phase 3, Section 6) renews once under 30 days remain, so this only fires after roughly two weeks of failed renewals — a real problem, not noise. Rule 2 also covers Caddy being down or the probe itself breaking.

**Tested end to end on 2026-12-15:** the test notification from the contact point, Rule 1 (temporarily set to fire at 200 days), and Rule 2 (temporarily set to fire at "below 2") all reached the phone. At that time the live cert showed about 89.6 days remaining. All thresholds were returned to the values in the table above.

**If an alert fires for real:** follow the Phase 3 deliverable, Section 9 (check `docker logs tailscale`, renew manually, don't retry repeatedly).

---

## 2. Backups — DEFERRED, ready to deploy when revisited

Everything below is fully designed and was ready to implement, but is **not currently active** — see the status banner at the top of this document. Kept here in full so picking this back up later is a matter of running these steps, not redesigning them.

```bash
#!/usr/bin/env bash
# /usr/local/bin/pkos-backup.sh
set -euo pipefail

export RESTIC_REPOSITORY="/data/Infra/restic-repo"
export RESTIC_PASSWORD_FILE="/etc/pkos/restic-password"

LOG="/var/log/pkos-backup.log"
log() { echo "$(date -Iseconds) $*" | tee -a "$LOG"; }

log "Starting PKOS backup"

# Logical dumps rather than raw data files, so restores don't depend on
# matching Postgres binary versions
mkdir -p /tmp/pkos-backup/postgres
docker exec postgres pg_dump -U pkos openwebui > /tmp/pkos-backup/postgres/openwebui.sql
docker exec authentik-postgresql pg_dump -U authentik authentik > /tmp/pkos-backup/postgres/authentik.sql
docker exec wikijs-postgres pg_dump -U wikijs wiki > /tmp/pkos-backup/postgres/wiki.sql

# Qdrant: verify the current snapshot API shape against Qdrant's own docs
# before relying on this — this assumes a full-storage snapshot endpoint,
# but that's one of the details I'd want confirmed against a live instance
# rather than taken on faith.
curl -s -X POST http://localhost:6333/snapshots -o /tmp/pkos-backup/qdrant-snapshot-response.json

restic backup \
  /tmp/pkos-backup \
  /data/Knowledge/Obsidian \
  /data/Knowledge/Wiki \
  /data/Infra/authentik \
  /data/Infra/caddy \
  /data/AI/hermes-agent \
  ~/pkos \
  --tag nightly

restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

rm -rf /tmp/pkos-backup
log "Backup complete"
```

Notably absent from that list: `/data/AI/ollama`. Same reasoning as the original design draft — model weights are re-downloadable, and backing them up just burns disk and time for no benefit.

```ini
# /etc/systemd/system/pkos-backup.service
[Unit]
Description=PKOS nightly backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/pkos-backup.sh

# /etc/systemd/system/pkos-backup.timer
[Unit]
Description=Run PKOS backup nightly

[Timer]
OnCalendar=*-*-* 03:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pkos-backup.timer
```

**Off-box copy**, weekly, via `rclone` to whatever storage you've got (external drive, or a cloud remote configured with `rclone config`):

```bash
#!/usr/bin/env bash
# /usr/local/bin/pkos-offsite.sh
rclone sync /data/Infra/restic-repo remote:pkos-backups --log-file /var/log/pkos-offsite.log
```

Same systemd timer/service pattern, `OnCalendar=weekly`.

**Restore drill** — actually run this once, don't just plan to:

```bash
export RESTIC_REPOSITORY="/data/Infra/restic-repo"
export RESTIC_PASSWORD_FILE="/etc/pkos/restic-password"
restic restore latest --target /tmp/pkos-restore-test
ls -la /tmp/pkos-restore-test
```

---

## 3. Security notes

**Active (monitoring):**
- Grafana's admin password is a secret like everything else in `.env`; Prometheus stays localhost-bound (only Grafana needs to reach it, over the internal `pkos-monitoring` network) — Grafana itself is now routed through Caddy at `:8449`
- `/data/Infra/prometheus/data` must be owned by UID `65534` (`nobody`, matching the official image's internal user) — a plain `sudo mkdir` leaves it root-owned and Prometheus won't start
- ntfy runs with `deny-all` default access; the `grafana` user can only write to `pkos-alerts` and cannot read messages, so a leaked token can't expose message history. The token is a secret — never store it in documents or Git.
- Alert messages travel only over the tailnet and the internal Docker network. Using the F-Droid ntfy build avoids routing notifications through Google's push servers.

**Deferred (backups — not currently applicable, kept for when this is revisited):**
- `/etc/pkos/restic-password` should be root-readable only (`chmod 600`) — it's the key to every backup
- The backup script runs with enough privilege to `docker exec` into Postgres containers — keep it owned by root, not writable by any other account

---

## 4. Verify

**Active (monitoring):**
- Grafana (`https://pkos.<your-tailnet>.ts.net:8449`) shows live, real data on both imported dashboards (`1860`, `16310`) — node CPU/memory/disk/network, and per-container CPU/memory (not disk — see the known gap above). GPU panels will show no data until the exporter gap is resolved.
- Cert alerting: in Grafana → Explore, `probe_success{job="cert-expiry"}` returns `1`, and `probe_ssl_earliest_cert_expiry` is a Unix timestamp roughly 90 days out right after a renewal. Alerting → Alert rules shows both rules as Normal. The contact point's **Test** button delivers a notification to the phone.
- ntfy: `https://pkos.<your-tailnet>.ts.net:8453/v1/health` returns `healthy: true`.

**Deferred (backups — not currently applicable):**
- `pkos-backup.timer` shows a successful last run: `systemctl list-timers pkos-backup.timer` and `journalctl -u pkos-backup.service`
- Seven consecutive nightly log entries with no errors
- The restore drill above actually produces the expected files in `/tmp/pkos-restore-test`
