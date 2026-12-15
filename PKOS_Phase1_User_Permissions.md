Let me verify the specific UIDs a few of these containers actually run as — Postgres and Grafana I know cold, but I want to check Qdrant and Authentik before giving you numbers that turn out wrong on first boot.This one actually depends on which container touches which directory — bind mounts don't respect container boundaries the way you might expect. A process running as UID 1000 *inside* a container needs the host directory to actually be owned by UID 1000; Docker doesn't remap anything for you. So the right permissions vary by service, and I checked the ones I wasn't already certain about rather than assume they're all the same.

Here's what each one actually needs, and how confident I am in each:

**Confirmed, safe to run as-is:**

```bash
# Postgres (used 3x: main AI stack, Wiki.js's db, Authentik's db) — official
# image's postgres user is UID/GID 999, a very stable, long-standing convention
sudo chown -R 999:999 /data/AI/postgres
sudo chown -R 999:999 /data/Knowledge/Wiki/db
sudo chown -R 999:999 /data/Infra/authentik/  # ← careful, see below, this one's split

# Qdrant runs as its own "qdrant" user, UID 1000 — confirmed against Qdrant's
# own docs, not assumed
sudo chown -R 1000:1000 /data/AI/qdrant

# Authentik's server/worker containers run as UID 1000 internally — this
# specifically trips people up on GitHub issues when it's left as root,
# so don't skip it:
sudo chown -R 1000:1000 /data/Infra/authentik/media
sudo chown -R 1000:1000 /data/Infra/authentik/certs
sudo chown -R 1000:1000 /data/Infra/authentik/templates
# (its postgres data dir, if you split it out separately, stays 999:999 as above)

# Grafana's well-documented convention: UID/GID 472
sudo chown -R 472:472 /data/Infra/grafana

# Hermes Agent and Syncthing both read PUID/PGID from .env — as long as
# that's set (we already default it to 1000 for Hermes Agent), just match it:
sudo chown -R 1000:1000 /data/AI/hermes-agent
sudo chown -R 1000:1000 /data/Infra/syncthing
```

**Directories you manage directly** (drop files in yourself, or sync via Syncthing) — own these as your own account, not any container's UID:

```bash
sudo chown -R $(id -u):$(id -g) /data/Knowledge/Obsidian
sudo chown -R $(id -u):$(id -g) /data/Knowledge/PDFs
sudo chown -R $(id -u):$(id -g) /data/Knowledge/Books
sudo chown -R $(id -u):$(id -g) /data/Knowledge/Manuals
sudo chown -R $(id -u):$(id -g) /data/Knowledge/Research
sudo chown -R $(id -u):$(id -g) /data/Storage
```

If your host user happens to be UID 1000 (the typical first-user default on a fresh Debian install — check with `id -u`), this conveniently lines up with Qdrant, Authentik, Hermes Agent, and Syncthing's own UIDs, so there's less divergence in practice than the list above might suggest.

**Left as root, deliberately** — these containers run as root by default and don't benefit from remapping:

```bash
# Ollama, Caddy, and Portainer all run as root internally — leave these
# root:root (this is also just root:root by default once mkdir -p creates them)
```

**Honestly uncertain — verify rather than trust a number from me:** Prometheus's official image commonly runs as UID 65534 ("nobody"), but I'd confirm that against `docker logs` on first boot rather than treat it as settled the way Postgres/Qdrant/Authentik/Grafana are above. Same goes for mcpo and Radicale — I don't have a confirmed default UID for either. The practical move for anything in this bucket: bring the container up, and if it exits immediately or logs a permission error, `docker logs <name>` will tell you exactly which UID it wanted — then `sudo chown -R <uid>:<gid> /data/path/to/that/one`.