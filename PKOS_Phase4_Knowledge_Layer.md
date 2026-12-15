# PKOS — Phase 4 Deliverable: Knowledge Layer (v2 — verified against a real deployment)

Obsidian sync, Wiki.js, and the "Knowledge Service" — which, per the master plan's decision to use Open WebUI's built-ins rather than a custom microservice, turns out to be a genuinely small piece of code once you know the actual API endpoints. Those are confirmed directly against Open WebUI's own published API reference, not inferred.

Every step below has now actually been run against a real deployment. Several real issues surfaced along the way and are folded into the steps directly rather than left as separate war stories: a directory-location mistake identical in shape to the Phase 2 `.env` lesson, silent Python output buffering that made a genuinely-working script look broken, a debounce gap that let the same file get processed multiple times concurrently, unhandled "failed" extraction status, the fact that populating a Knowledge collection and a chat actually *using* that collection during retrieval are two different things Open WebUI doesn't connect automatically — and, on the Syncthing side, a currently-broken Windows client wrapper, a stale Docker DNS snapshot (the second time this exact issue has surfaced in this build), and a one-click folder-type mistake that silently broke bidirectional sync for an extended stretch.

---

## 1. Obsidian vault — sync via Syncthing, not Obsidian Sync

Obsidian itself isn't a server; it's a desktop/mobile app reading a folder of Markdown files. The vault already lives at `/data/Knowledge/Obsidian` from Phase 1's directory layout. What it needs is a way to sync that folder to your other devices.

Obsidian's own answer is **Obsidian Sync** — a paid, official service. Given the standing preference here, **Syncthing** is the FOSS alternative: peer-to-peer, no third-party server involved at all (not even a self-hosted one — it syncs directly between your devices over your Tailscale network), and it's what most of the self-hosting community uses for exactly this.

```yaml
# compose/knowledge.yml
services:
  syncthing:
    image: syncthing/syncthing:latest
    container_name: syncthing
    restart: unless-stopped
    hostname: pkos-syncthing
    environment:
      - PUID=${PUID:-1000}
      - PGID=${PGID:-1000}
    volumes:
      - /data/Infra/syncthing:/var/syncthing
      - /data/Knowledge/Obsidian:/var/syncthing/Obsidian
    ports:
      - "127.0.0.1:8384:8384"   # web GUI — localhost only, route through Caddy/Tailscale like everything else
    networks: [pkos-knowledge, pkos-ai]   # pkos-ai is what actually makes it reachable from
                                           # Caddy — it only has presence on pkos-infra/pkos-ai
                                           # (via Tailscale's shared netns), not pkos-knowledge
```

First run: reach the GUI at `127.0.0.1:8384` initially (SSH tunnel), then permanently at `https://pkos.<tailnet-name>.ts.net:8446` once routed through Caddy — set a GUI password, then add the Obsidian vault as a shared folder and pair it with the Syncthing app on your other devices using the device ID it generates. No separate server-side "account" — devices trust each other directly.

**Real findings from pairing a Windows device, worth knowing before you hit them yourself:**

- **Don't use SyncTrayzor** (the Windows tray-icon wrapper most guides recommend) — as of this writing, both the original and its actively-maintained fork have a currently open, unresolved bug where Syncthing's own v2.x self-upgrade breaks a launch flag SyncTrayzor hard-codes, causing it to crash-loop on startup with `unknown flag -n`/`-a`. There's no clean one-line fix; the reliable path is running **official standalone Syncthing** directly (syncthing.net) — you lose the tray-icon convenience, not any real functionality. It still runs in the background and serves the same GUI at `127.0.0.1:8384`.
- **The stale-Docker-DNS issue from earlier in this build can recur, and did** — if any container suddenly can't reach an external hostname (discovery servers, relay servers, anything) with a `server misbehaving` error, check `docker exec <container> cat /etc/resolv.conf` for `NO EXTERNAL NAMESERVERS DEFINED` before assuming it's specific to whatever you're troubleshooting. `sudo systemctl restart docker` re-reads the host's real resolver. This has now happened twice in this build (first during a model pull in Phase 2b, now here) — worth checking this first on *any* future "container can't reach the internet" symptom, not just this one.
- **The single most costly mistake: selecting the wrong folder type when accepting a share offer.** Syncthing's accept dialog presents a Folder Type choice — **Send & Receive** is almost always what you want for something like an Obsidian vault. Accidentally selecting **Receive Encrypted** (easy to do without reading closely) silently breaks everything: local edits get flagged as "Unexpected Items" and can stall sync in *both* directions, not just outgoing, and — critically — **Receive Encrypted cannot be converted to Send & Receive afterward**; the folder type field is genuinely locked once set, since encrypted folders store data as opaque blobs, not a permissions flag. If you hit this, don't fight it — remove the folder relationship on both sides and redo the share, watching the Folder Type dropdown carefully this time.
- **If a folder accumulates enough bad state** (stuck pulls, phantom "unexpected items," errors referencing files that don't actually exist), a full remove-and-redo on both sides is more reliable than patching individual stuck files — rescanning reconciles *files*, not a corrupted transfer history.

---

## 2. Wiki.js

Wiki.js needs its own database. Following the same isolation pattern used for Authentik in Phase 3 — a dedicated Postgres instance rather than sharing Open WebUI's, so a problem with one doesn't touch the other:

```yaml
  wikijs-postgres:
    image: postgres:16-alpine
    container_name: wikijs-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: wiki
      POSTGRES_USER: wikijs
      POSTGRES_PASSWORD: "${WIKIJS_PG_PASSWORD}"
    volumes:
      - /data/Knowledge/wikijs-postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U wikijs -d wiki"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks: [pkos-knowledge]

  wikijs:
    image: ghcr.io/requarks/wiki:2
    container_name: wikijs
    restart: unless-stopped
    depends_on:
      wikijs-postgres: { condition: service_healthy }
    environment:
      DB_TYPE: postgres
      DB_HOST: wikijs-postgres
      DB_PORT: "5432"
      DB_USER: wikijs
      DB_PASS: "${WIKIJS_PG_PASSWORD}"
      DB_NAME: wiki
    ports:
      - "127.0.0.1:3000:3000"   # localhost only until routed through Caddy/Tailscale
    networks: [pkos-knowledge, pkos-ai]   # pkos-ai only needed if you want it reachable from the same Caddy instance as everything else
```

Deliberately pinned to `ghcr.io/requarks/wiki:2` — there's a `:3` tag floating around too, but it's still on Wiki.js's beta docs site as of this writing, not the stable release channel. First boot: visit port 3000 directly (SSH tunnel) or `https://pkos.<tailnet-name>.ts.net:8444` once routed through Caddy — Wiki.js runs you through its own setup wizard (admin email/password) rather than taking them as env vars in this version.

---

## 3. The Knowledge Service — a folder watcher, not a microservice

The master plan's bet was that Open WebUI's built-in Knowledge collections would cover this without a custom service. Confirmed against Open WebUI's own API docs *and* against real traffic captured during this deployment, the actual flow is three calls:

1. `POST /api/v1/files/` — upload a file, get back a `file_id`
2. Poll `GET /api/v1/files/{file_id}/process/status` — extraction/embedding runs in the background; linking a file before this completes returns a 400. Confirmed directly: this returns `{"status": "completed"}`, `{"status": "failed", "error": "..."}`, or presumably an in-progress state in between — the field name and both terminal values are real, not guessed.
3. `POST /api/v1/knowledge/{knowledge_id}/file/add` — body `{"file_id": "..."}`, links the processed file into a collection. **Open WebUI deduplicates by content hash** — linking a file whose exact content is already in the collection returns a 400 "Duplicate content detected," even under a different filename. This is correct, expected behavior, not a bug — if you see this while testing, it means the content already succeeded earlier under some other name, not that something's broken.

Create the knowledge collection once in the Open WebUI admin UI (Workspace → Knowledge → new collection), note its ID from `GET /api/v1/knowledge/`, generate an API key (Settings → Account → API Keys), and this script does the rest.

**Directory placement — this matters, and getting it wrong looks like it works right up until the build step:** this whole directory goes at `compose/knowledge-watcher/`, **not** the repo root. `compose/knowledge.yml`'s `build: ./knowledge-watcher` resolves relative to Compose's project directory, which is the directory of the *first* `-f` file in every command in this plan — `compose/`. This is the exact same class of mistake as the Phase 2 `.env`-location lesson, just recurring in a build-context path instead of an env-file path.

```bash
mkdir -p ~/pkos/compose/knowledge-watcher
cd ~/pkos/compose/knowledge-watcher
```

```python
# compose/knowledge-watcher/watcher.py
import os, time, threading, requests
from watchdog.observers import Observer
from watchdog.events import FileSystemEventHandler

OPEN_WEBUI_URL = os.environ["OPEN_WEBUI_URL"]        # e.g. http://open-webui:8080
API_KEY        = os.environ["OPEN_WEBUI_API_KEY"]
KNOWLEDGE_ID   = os.environ["KNOWLEDGE_ID"]
WATCH_DIRS     = os.environ.get("WATCH_DIRS", "/watch").split(":")

HEADERS = {"Authorization": f"Bearer {API_KEY}"}

_lock = threading.Lock()
_processing = set()   # paths currently in flight — held for the WHOLE duration, not
                       # just the first few seconds. A short debounce window alone
                       # isn't enough: real embedding on this hardware can take minutes,
                       # and a second filesystem event for the same file (cp reliably
                       # fires more than one) will sail past a short window and start
                       # a second, concurrent attempt on a file the first is still working on.

def upload_and_link(path):
    with _lock:
        if path in _processing:
            return
        _processing.add(path)
    try:
        with open(path, "rb") as f:
            r = requests.post(f"{OPEN_WEBUI_URL}/api/v1/files/", headers=HEADERS, files={"file": f})
        r.raise_for_status()
        file_id = r.json()["id"]

        # Confirmed field/values against real traffic: "completed" and "failed"
        # are both real terminal states — treat them differently, not identically.
        for _ in range(300):   # 10 min — large documents embedding on CPU genuinely take a while
            status = requests.get(f"{OPEN_WEBUI_URL}/api/v1/files/{file_id}/process/status", headers=HEADERS)
            if status.ok:
                s = status.json().get("status")
                if s == "completed":
                    break
                if s == "failed":
                    print(f"[error] {path}: extraction failed server-side — {status.json().get('error', 'no detail')}")
                    return
            time.sleep(2)
        else:
            print(f"[warn] {path} still processing after 10 min — linking anyway")

        link = requests.post(
            f"{OPEN_WEBUI_URL}/api/v1/knowledge/{KNOWLEDGE_ID}/file/add",
            headers={**HEADERS, "Content-Type": "application/json"},
            json={"file_id": file_id},
        )
        link.raise_for_status()
        print(f"[ok] {path} -> knowledge {KNOWLEDGE_ID}")
    except Exception as e:
        print(f"[error] {path}: {e}")
    finally:
        with _lock:
            _processing.discard(path)

class Handler(FileSystemEventHandler):
    def on_created(self, event):
        if not event.is_directory:
            upload_and_link(event.src_path)
    def on_modified(self, event):
        if not event.is_directory:
            upload_and_link(event.src_path)

if __name__ == "__main__":
    observer = Observer()
    handler = Handler()
    for d in WATCH_DIRS:
        observer.schedule(handler, d, recursive=True)
        print(f"watching {d}")
    observer.start()
    try:
        while True:
            time.sleep(5)
    except KeyboardInterrupt:
        observer.stop()
    observer.join()
```

```dockerfile
# compose/knowledge-watcher/Dockerfile
FROM python:3.12-slim
RUN pip install --no-cache-dir watchdog requests
COPY watcher.py /watcher.py
CMD ["python", "/watcher.py"]
```

```yaml
  knowledge-watcher:
    build: ./knowledge-watcher
    container_name: knowledge-watcher
    restart: unless-stopped
    environment:
      PYTHONUNBUFFERED: "1"   # confirmed necessary — without this, Python buffers
                               # stdout since it isn't attached to a real terminal,
                               # and `docker logs` shows nothing at all even though
                               # the script is running correctly. Cost real time to
                               # find, since it looked exactly like a crash.
      OPEN_WEBUI_URL: "http://open-webui:8080"
      OPEN_WEBUI_API_KEY: "${OPEN_WEBUI_API_KEY}"
      KNOWLEDGE_ID: "${KNOWLEDGE_ID}"
      WATCH_DIRS: "/watch/PDFs:/watch/Books:/watch/Manuals:/watch/Research"
    volumes:
      - /data/Knowledge/PDFs:/watch/PDFs:ro
      - /data/Knowledge/Books:/watch/Books:ro
      - /data/Knowledge/Manuals:/watch/Manuals:ro
      - /data/Knowledge/Research:/watch/Research:ro
    networks: [pkos-ai]   # needs to reach open-webui:8080

networks:
  pkos-knowledge:
    driver: bridge
  pkos-ai:
    driver: bridge
```

Note the `:ro` mounts — the watcher only ever needs to read these folders, never write to them.

**One known, unresolved quirk worth knowing about rather than chasing again:** a real PDF was observed getting extracted successfully on one upload attempt and failing with `"Invalid object in /Pages"` on others — same file, same content, inconsistent outcome. This looks like an upstream PDF-parsing edge case in Open WebUI's own extraction library, not anything in this script or compose setup. If a file seems stuck or contradictory, check `GET /api/v1/files/` directly for its real, current status and hash rather than trusting the watcher's own guess after a timeout.

---

## 4. Actually using a Knowledge collection in chat — this is not automatic

This is the single thing that cost the most time to figure out, and it's worth its own section rather than a footnote: **populating a Knowledge collection and a chat actually searching it are two separate things.** Open WebUI does not automatically search every collection for every message.

**Reference the collection explicitly**, by typing `#` in the chat input and selecting it from the picker:
> `#PKOS Documents What's the maintenance code for the west greenhouse irrigation valve?`

**Even with that, retrieval isn't guaranteed to fire.** Open WebUI's current default retrieval mode ("Native Function Calling") means the *model* has to actively choose to call a knowledge-search tool — tagging a collection only controls which ones are searchable *if* the model decides to look, it doesn't force a search. This connects directly to a finding from Phase 2b: `deepseek-r1-tools:8b-64k` — the model built specifically for tool-calling reliability during that investigation — was confirmed here, independently, to be unreliable at actually invoking tools rather than generating a plausible-sounding guess. The exact same model that gave a wrong answer to a system-time question with no visible tool call also gave a confident, fully hallucinated answer to a knowledge-base question with no visible search. **`hermes3:8b` was retested side-by-side and answered correctly with a citation** — this looks like a real, generalizable reliability gap in that specific model, not a one-off, and worth remembering for anything else in this stack that depends on a model choosing to call a tool.

---

## 5. `compose/.env` additions

Same file everything since Phase 2 has been going into — append, don't create a new one at the repo root (see the note in the master plan's Section 4.1 if that's unfamiliar; Compose resolves `.env` relative to the compose file's own directory, not wherever you happen to run the command from).

```bash
WIKIJS_PG_PASS=$(openssl rand -base64 24 | tr -d '\n')

cat >> compose/.env << EOF

# --- Phase 4: Wiki.js ---
WIKIJS_PG_PASSWORD=${WIKIJS_PG_PASS}

# --- Phase 4: Knowledge watcher (fill in after creating the collection + API key — Section 3) ---
OPEN_WEBUI_API_KEY=
KNOWLEDGE_ID=
EOF
```

`OPEN_WEBUI_API_KEY` and `KNOWLEDGE_ID` can't be generated ahead of time — they only exist once Open WebUI's own Knowledge collection and an API key have been created through its UI, which is why they're left blank here and filled in as part of the walkthrough rather than scripted.

---

## 6. Security notes

- The Open WebUI API key the watcher uses can upload and link files into one knowledge collection — scope it to what it needs, and treat it as a secret in `compose/.env` like everything else
- Wiki.js's Postgres is isolated from Open WebUI's, same reasoning as Authentik: a Wiki.js problem shouldn't be able to touch chat
- Syncthing's GUI is bound to localhost until routed through Caddy/Tailscale — same pattern as every other admin surface so far

---

## 7. Verify

- Both `wikijs-postgres` and `syncthing` show `(healthy)`, `wikijs` shows a clean `Up` (no container healthcheck defined on that image, so no `(healthy)` tag is expected)
- Dropping a new PDF into `/data/Knowledge/PDFs` produces a single `[ok] ... -> knowledge ...` log line from `knowledge-watcher` — check `PYTHONUNBUFFERED` is set if nothing appears in `docker logs` at all despite the container clearly running
- Asking Open WebUI a question **with the collection explicitly tagged via `#`**, using a model already confirmed reliable for tool-calling (`hermes3:8b`, not `deepseek-r1-tools`), returns a correct, grounded answer with a citation
- Editing a note in the Obsidian vault on your laptop shows up on the server's copy (and vice versa) within Syncthing's sync interval — confirmed bidirectionally with a real paired device, both directions tested with genuinely fresh content, not just a status label
- Wiki.js loads via its Caddy route, and a page created there persists across a `docker compose restart wikijs`

---

## 8. Syncthing found genuinely disconnected during a routine re-verification (2026-09-01) — real root cause, not a one-off

Months after the original Phase 4 confirmation above, a routine check found the two paired devices genuinely not talking to each other at all — the laptop's own Syncthing UI showed the server as `Disconnected`, last seen five days prior, with the "Up to Date" status label being stale leftover state from the last real connection rather than anything current. A fresh test file placed directly in the server's synced folder never arrived on the laptop, confirming this wasn't just a UI display issue.

**Real root cause, confirmed directly from the container's own log:** Docker's embedded DNS resolver (`127.0.0.11:53`) was failing to resolve external hostnames — specifically `relays.syncthing.net`, needed for Syncthing's relay/discovery mechanism, which this setup depends on entirely since (per the original notes above) its sync ports were never published to the host at all, only the WebUI. This is the same **stale Docker embedded DNS** issue documented multiple times elsewhere in this project (Phase 5's operational notes: "recurred 5+ times... first check: `sudo systemctl restart docker`") — not a new, unrelated problem.

**A real, plausible trigger identified, not just a random recurrence:** the operator shuts the host down nightly during this development period. Each restart is a fresh opportunity for Docker's embedded DNS to come up stale, and since Syncthing depends on external DNS lookups for connectivity (no direct inbound port), it's specifically vulnerable to this in a way that container-to-container traffic on this host generally isn't.

**Fixed and fully, bidirectionally re-verified**, not just restarted and assumed working: `sudo systemctl restart docker` resolved the DNS failures immediately (confirmed in the log — the repeated lookup errors stopped, followed by a genuine `Established secure connection` line naming the laptop by device ID). A real test file created on the server appeared correctly on the laptop; a second real test file created independently on the laptop appeared correctly on the server, with genuine synced content in both directions, not just filenames. Both test files removed afterward.

**This is very likely a recurring pattern, not a permanently-closed issue** — tracked as a near-term operational item in the master plan (Section 10.5) given the nightly-shutdown trigger is ongoing, not a one-time event. Worth remembering as the first thing to check if Syncthing (or anything else needing outbound internet access) seems stuck after any future host restart, rather than re-diagnosing from scratch.
