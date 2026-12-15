# PKOS — Phase 7 Deliverable: Hardening & Documentation Pass

Less "deploy something new," more "audit what's actually there and write it down accurately." This phase is the one most tempted to skip — resist that; it's the difference between a system you can hand off to future-you in six months and one you can't.

---

## 1. Security audit checklist — completed 2026-08-29

Genuine audit against the live system, not the original plan. Two corrections to the checklist itself before results: **Hermes Agent no longer exists** (confirmed permanently removed this session — a leftover, still-running container from an earlier cleanup attempt was found and properly stopped/removed; every item below referencing it has been dropped, not just checked), and **backups are explicitly deferred** (Phase 6 decision), so that category is marked not-applicable this cycle rather than checked or failed.

**Network exposure**
- [x] `docker ps` audit — found and fixed two real issues: an orphaned `hermes-agent` container still running despite being documented as removed (stopped and removed cleanly, no leftover volumes), and Portainer genuinely exposed on `0.0.0.0:9443` (never actually managed by the combined compose chain — its own standalone `compose/portainer.yml` had an unqualified port mapping). Portainer's fixed to `127.0.0.1`-only and now routed through Caddy at `:8450`.
- [x] Only Caddy (via the Tailscale sidecar) reachable from outside the Docker network — confirmed; everything else is either bare/unpublished (container-to-container only) or explicitly `127.0.0.1`-bound
- [x] From a device *not* on the tailnet: confirmed `https://pkos.<your-tailnet>.ts.net` doesn't resolve or connect at all

**Secrets**
- [x] Every secret lives in `.env` — confirmed via length check (all genuine secrets 30+ characters, consistent with `openssl rand`-generated values; short ones are legitimate non-secret config like usernames/flags, not weak passwords). **`.gitignore` check doesn't apply** — there is no git repository at all for `~/pkos`; the only git-tracked directory anywhere in this build is `/data/Storage/Projects`, used solely for testing the git MCP server.
- [x] No default/example passwords survived — checked directly; nothing found. One real, related finding in a different spot: Wiki.js's built-in Guest group had read access to pages/assets/comments, meaning anyone on the tailnet could read wiki content without logging in. Tightened to zero permissions; verified anonymous access now correctly prompts for login.
- [x] Confirmed unique across services — hashed and compared every `.env` value; no two secrets match

**Elevated-access surfaces**
- [x] Portainer — Docker-socket access now routed through Tailscale/Caddy, no longer LAN-direct
- [x] **Authentik MFA — found effectively optional, fixed to genuinely mandatory.** The `default-authentication-mfa-validation` stage was bound to the login flow, but its "Not configured action" was set to `Continue` — meaning any account without MFA already configured simply passed through the stage unprompted. Changed to `Force the user to configure an authenticator`, with TOTP (and optionally WebAuthn) as the enrollment options. Verified end to end: logged out and back in on the admin account (which had no MFA configured), and was correctly forced through TOTP enrollment before being let in.

**Access control boundaries**
- [x] MCP filesystem server — confirmed still scoped to exactly `/data/Storage/Projects` and `/data/Storage/Documents`, unchanged since Phase 5
- [x] Authentik groups — checked membership directly. `authentik Admins` (Authentik's own built-in super-admin group, distinct from and more sensitive than the app-level `Admin` group) has exactly one member, the real admin account, nothing stale. Custom groups `Admin` (1 member, the same account), `Family`, `Guest`, `Research` (all empty) — clean, accurate, ready for real onboarding rather than carrying anything left from testing.

**Backups — not applicable this cycle.** Deferred by explicit decision in Phase 6; this category's acceptance criteria (restore drill, off-box copy currency) apply once that work is picked back up, not now.

---

## 2. Secret rotation

If anything on the list above turns out stale or default, rotate it now:

```bash
# Generate a new secret in the same style as the originals
openssl rand -base64 60 | tr -d '\n'
```

Update `.env`, then recreate just the affected service (not the whole stack): `docker compose -f compose/ai.yml -f compose/infrastructure.yml up -d --force-recreate <service>`.

---

## 3. Documentation — `docs/`, filled in for real

**`docs/01-architecture.md`**
```markdown
# PKOS Architecture

See PKOS_Implementation_Plan.md Section 3 for the full diagram. Summary as of 2026-08-29:

- Inference: Ollama, three models used situationally — hermes3:8b (reliable baseline),
  qwen3:14b (noticeably better reasoning/tool selection, slower under CPU spillover),
  llama3.1:8b (fast, solid tool selection). No single "primary" model; picked per task.
- Interaction surface: Open WebUI (web chat/RAG/tool-calling). Hermes Agent (messaging-app
  agent) was built in Phase 2b and permanently removed — hardware couldn't support it
  alongside everything else. No compose file, no running container; if this is ever
  revisited it's a from-scratch rebuild, not a restart.
- Memory: PostgreSQL (chat/app metadata), Qdrant (vectors)
- Identity: Authentik (OIDC). MFA is genuinely mandatory as of this pass — TOTP/WebAuthn
  enforced via a "force configure" stage binding, not just available.
- Access: Caddy + Tailscale, no public hostname. Structural detail worth knowing before
  touching networking: Caddy has no Docker networks of its own — it runs under
  network_mode: service:tailscale, sharing Tailscale's network namespace entirely. Any
  new backend Caddy needs to reach must be added to tailscale's own service definition
  in compose/infrastructure.yml, not Caddy's (Compose doesn't allow both network_mode
  and a networks: list on one service). A plain `restart` won't pick up a new network
  attachment — only a recreate (`up -d`) does.
- Knowledge: Obsidian (synced via Syncthing to other devices — note the sync protocol
  ports (22000, 21027) aren't published to the host at all, only the WebUI is; sync
  relies on outbound connections/discovery rather than direct inbound LAN reachability),
  Wiki.js (login now required for all access — the built-in Guest group's read
  permissions were found open and deliberately closed), a folder-watcher
  (knowledge-watcher) into Open WebUI's Knowledge collections.
- Automation: mcpo bridging three MCP servers, all confirmed working individually and
  in combination through real, verified-fresh chat requests:
    - filesystem: a custom 8-operation server (filesystem-minimal.py), not the official
      14-operation reference implementation — trimmed specifically to stay under a
      real, empirically-found combined-request ceiling (see Phase 5).
    - git: 12 operations, official reference server, scoped to /data/Storage/Projects.
      Needs a safe.directory git config exception (ownership mismatch between the
      container's root user and the host-created repo).
    - calendar: Radicale (self-hosted CalDAV) + caldav-mcp, 10 operations (its README
      undercounts — 5 documented, 5 undocumented VTODO operations also present).
- Ops: Prometheus + Grafana + node-exporter + cAdvisor, all live and verified with real
  dashboards (IDs 1860, 16310). Two known, deliberately accepted gaps: cAdvisor's
  per-container disk-usage stats don't work (this host's Storage Driver reports
  "overlayfs", not the "overlay2" cAdvisor expects); the GPU exporter doesn't work
  at all (nvidia-smi was never installed on the host — only an empty "transitional
  dummy" placeholder package, no working replacement in any currently-trusted repo).
  Portainer routed through Caddy at :8450 (was briefly LAN-exposed — see security log).
  Backups: NOT implemented. Explicitly deferred by decision, not an oversight — see
  docs/04-backup-and-dr.md.

Last verified against the running system: 2026-08-29
```

**`docs/02-security.md`** — the full Section 1 checklist above, verbatim, dated 2026-08-29. Re-run this whole checklist (adjusted for whatever's changed) at a regular cadence — every few months, or before any significant onboarding of new users — rather than treating this one pass as permanent.

**`docs/03-operations.md`**
```markdown
# Operations

## Routine
- Check Grafana dashboards (https://pkos.<your-tailnet>.ts.net:8449) weekly for anything
  trending wrong — disk, container restarts, node load. GPU panels will stay empty
  until the exporter gap is resolved; that's expected, not a new problem.
- Backups don't exist yet (deferred) — there is currently no "check the backup timer"
  routine to run. If this changes, add it here.

## Adding a user
1. Authentik (https://pkos.<your-tailnet>.ts.net:8443) → Directory → Users → Create,
   assign to the appropriate group (Admin/Family/Guest/Research).
2. They'll be forced through MFA enrollment (TOTP/WebAuthn) on first login — this is
   mandatory now, not optional; don't disable it to smooth onboarding.
3. Confirm they land in the intended group, not accidentally in `authentik Admins`
   (Authentik's own built-in super-admin group — distinct from, and more sensitive
   than, the app-level "Admin" group).

## Updating a service
`docker compose -f compose/ai.yml -f compose/infrastructure.yml -f compose/knowledge.yml -f compose/monitoring.yml pull <service> && docker compose ... up -d <service>`
— one service at a time, not a blanket pull across the whole stack, so a bad release
is easy to isolate and roll back.

**Two real compose-file gotchas worth knowing:**
- Any command touching `tailscale` or `caddy` needs `monitoring.yml` in the `-f` chain
  now too, even for something that looks unrelated to monitoring — they're network-
  linked to `pkos-monitoring`, whose definition lives only in that file.
- `compose/portainer.yml` is a separate, standalone compose file, never part of the
  combined chain above. Running it alone will always warn about every other container
  being an "orphan" — that's expected. **Never add `--remove-orphans` to a standalone
  `portainer.yml` command** — it would stop and remove the entire rest of the stack.

## Adding a model
`docker exec ollama ollama pull <model>` — check Section 2 of the master plan first
for whether it fits in 8GB VRAM.
```

**`docs/04-backup-and-dr.md`**
```markdown
# Backup & Disaster Recovery

**Status: NOT IMPLEMENTED. Deferred by explicit decision (Phase 6), not an oversight.**

As of 2026-08-29, everything in /data outside what Syncthing already mirrors elsewhere
(the Obsidian vault) exists in exactly one place. A hardware failure, accidental
deletion, or corruption anywhere else — Wiki.js content, Open WebUI's chat history and
Knowledge collections, Authentik's user/group/MFA configuration, Radicale's calendars,
the whole ~/pkos compose/config tree — currently has no recovery path. This is a known,
accepted risk, made deliberately.

The full restic-based design (Postgres dumps, Qdrant snapshot, Obsidian vault, Wiki.js
data, the git repo, MCP configs, excluding Ollama's re-downloadable model blobs;
weekly off-box copy; a restore-drill procedure) is written out in full in the Phase 6
deliverable's Section 2, ready to deploy whenever this is picked back up. Nothing about
the deferral requires redesigning anything — it's a matter of executing already-written
steps.

Last actual restore test: none — not applicable until backups exist.
```

---

## 4. Acceptance

- Every box in Section 1's checklist is checked (or explicitly marked not-applicable, for backups), with today's date — ✅ done, 2026-08-29
- All four `docs/` files describe the system as it actually exists, confirmed by walking through them against the live deployment rather than against memory or the original plan — ✅ done; multiple real discrepancies were found and corrected in the process (Hermes Agent still running, Portainer exposed, MFA effectively optional, Wiki.js Guest access open), not just documented as-assumed
- Handoff test: could someone else — or you, in six months, having forgotten all of this — rebuild this from these docs alone? The architecture doc now includes the non-obvious structural facts (Caddy's shared network namespace, the two-compose-file split for Portainer, the empirical tool-count lesson from Phase 5) that would otherwise only exist in this conversation history — genuinely improves the odds of a clean handoff.

---

## 5. Portainer — real functionality verified (2026-08-31/09-01), a genuine logout bug found and fixed

Login through the new Caddy route (`:8450`, from Section 1's fix) was confirmed working, but logout consistently failed. Real root cause, confirmed directly from Portainer's own container log: its built-in CSRF protection validates the request's `Origin`/`Referer` header against a `trusted_origins` list that's empty by default — since Portainer's reached through Caddy at a different external address (`pkos.<your-tailnet>.ts.net:8450`) than its own internal container hostname (`portainer:9443`), every state-changing request (logout specifically; login/browsing aren't affected) was being rejected as coming from an untrusted origin.

**Real, multi-step fix, worth recording precisely given how much trial and error it took:**
1. Portainer's `TRUSTED_ORIGINS` environment variable is the correct, officially-supported mechanism for exactly this reverse-proxy scenario — confirmed via Portainer's own current documentation.
2. **The installed version mattered more than the format.** The running image was `2.39.5 LTS` — genuinely too old to support a port in `TRUSTED_ORIGINS` at all, a confirmed bug (Kozea/Portainer GitHub issue history) not fixed until version `2.41`, as part of a larger internal CSRF-handling migration. Every format tried against `2.39.5` — with scheme, without scheme, with or without the port — failed identically with `invalid url for trusted origin`, and the first two attempts actually crash-looped the container entirely (`FTL` fatal-level errors, not just warnings).
3. **Real fix: upgraded to the current LTS release (`2.45.0`)** via a plain `docker compose pull` + recreate against the existing floating `:lts` tag — no tag change needed. A full backup of Portainer's own data (`/data/Infra/portainer`) was taken first as a precaution, on top of Portainer's own automatic internal pre-migration backup (confirmed in its own startup log: `Backing up database | from=/data/portainer.db to=/data/backups/portainer.db.bak`). The upgrade itself was clean — Portainer stepped through every intermediate schema migration in order (`2.40.0 → 2.43.0 → 2.44.0 → 2.45.0`) with no errors.
4. With the version gap closed, `TRUSTED_ORIGINS: "https://pkos.<your-tailnet>.ts.net:8450"` (full scheme + host + port, matching the exact value shown in Portainer's own earlier CSRF rejection log) was added and worked correctly on the first attempt.

**Fully verified end-to-end**, not just via clean logs: logged in via a genuinely fresh incognito session, and successfully logged out — the actual action that was broken, confirmed working, not inferred from an absence of errors.

**A real, separate lesson from the two crash-loops along the way, worth remembering:** after any Portainer container recreate, a hard browser refresh is not sufficient to get a clean session — a genuine cookie clear or incognito/private window is needed, or you'll see confusing login failures that look server-side but are actually stale client-side session state.

---

## 6. Cert renewal — confirmed genuinely non-functional since installation, now fixed (2026-08-31/09-01)

`crontab -l` for the operating user showed nothing — but the job was actually designed as a system-wide `/etc/cron.d/` entry (root-owned), not a personal crontab, and checking there found a real, correctly-permissioned file dated `2026-08-01`. Looked like a solid, already-completed item — until its actual content was read directly.

**Two real, distinct bugs found in the installed file, either one alone sufficient to make it completely non-functional:**
1. **The `<your-tailnet>` template placeholder from the original deliverable draft was never actually replaced with a real value.** The installed command was requesting a certificate for the literal, nonsensical hostname `pkos.<your-tailnet>.ts.net` — this would have failed from the very first time it ever ran, a month before this was checked, not a recent regression.
2. **The `-f` chain only included `ai.yml` and `infrastructure.yml`**, missing `monitoring.yml` — stale relative to the network-linkage discovery from the Phase 6/7 monitoring work (any command touching `tailscale` or `caddy`, which this one does on both counts, now needs `monitoring.yml` included or it fails with an undefined-network error).

**Fixed and fully verified**, not just corrected on paper: rewrote the file with the real tailnet hostname (`pkos.<your-tailnet>.ts.net`) and the complete, current `-f` chain (`ai.yml`, `infrastructure.yml`, `knowledge.yml`, `monitoring.yml`), then manually ran the actual `tailscale cert` command right away rather than waiting up to a month for the schedule to fire — confirmed success (`Public cert unchanged`, `Private key unchanged` — the correct, healthy response when nothing's actually due for reissue yet, not an error).

A genuinely good example of why this whole verification pass mattered: a file that looked completely legitimate — correct permissions, correct location, plausible content at a glance — had actually never worked once since it was created.
