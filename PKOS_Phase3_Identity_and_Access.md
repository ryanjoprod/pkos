# PKOS — Phase 3 Deliverable: Identity & Access (v3 — Tailscale only, fully verified end-to-end)

Covers the Phase 3 acceptance criteria from the master plan: Authentik (SSO/OIDC/MFA), Caddy (reverse proxy), and now **Tailscale** for remote access — Cloudflare Tunnel has been dropped from this deliverable at your request, for reliability reasons (a Cloudflare outage shouldn't be able to take the whole stack down).

Every step in this document has now actually been run against a real deployment, not just planned — six distinct issues surfaced along the way (a port collision with Portainer, a required Tailscale ACL tag declaration, HTTPS Certificates being opt-in, Caddy needing recreation rather than restart whenever Tailscale's container changes, a Docker-DNS gap that broke Open WebUI's OIDC backend calls specifically, and Authentik's binding system denying even superuser accounts without explicit group membership) — all folded into the steps below rather than left as separate war stories. The cert-renewal script in Section 6 (added 2026-12-14) was test-run successfully on 2026-12-15, and cert-expiry alerting to the phone was added the same day (see Section 6 and the Phase 6 deliverable, Section 1.1).

**What actually changes vs. the Cloudflare version:** Cloudflare Tunnel gave you a real public DNS name with free subdomain routing (`ai.yourdomain.tld`, `auth.yourdomain.tld`, etc.), so Caddy could do simple host-based routing. Tailscale gives this node exactly **one** hostname on your tailnet (e.g. `pkos.<tailnet-name>.ts.net`), not free subdomains. Rather than fight that with DNS tricks or subpath rewriting (which risks breaking apps like Open WebUI or Authentik that assume they're deployed at the domain root), this version routes by **port** instead of subdomain — same single Tailscale sidecar, same single cert, same Caddy-as-router shape, just one hostname with a few different ports.

---

## 1. `compose/infrastructure.yml`

```yaml
services:
  authentik-postgresql:
    image: docker.io/library/postgres:16-alpine
    container_name: authentik-postgresql
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -d $${POSTGRES_DB} -U $${POSTGRES_USER}"]
      start_period: 20s
      interval: 30s
      retries: 5
      timeout: 5s
    volumes:
      - /data/Infra/authentik/postgres:/var/lib/postgresql/data
    environment:
      POSTGRES_PASSWORD: "${AUTHENTIK_PG_PASS}"
      POSTGRES_USER: authentik
      POSTGRES_DB: authentik
    networks: [pkos-infra]

  authentik-redis:
    image: docker.io/library/redis:alpine
    container_name: authentik-redis
    restart: unless-stopped
    command: --save 60 1 --loglevel warning
    healthcheck:
      test: ["CMD-SHELL", "redis-cli ping | grep PONG"]
      start_period: 20s
      interval: 30s
      retries: 5
      timeout: 3s
    volumes:
      - /data/Infra/authentik/redis:/data
    networks: [pkos-infra]

  authentik-server:
    # Check https://docs.goauthentik.io for the current stable tag before deploying
    image: ghcr.io/goauthentik/server:2026.5
    container_name: authentik-server
    restart: unless-stopped
    command: server
    environment:
      AUTHENTIK_SECRET_KEY: "${AUTHENTIK_SECRET_KEY}"
      AUTHENTIK_REDIS__HOST: authentik-redis
      AUTHENTIK_POSTGRESQL__HOST: authentik-postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__NAME: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: "${AUTHENTIK_PG_PASS}"
      AUTHENTIK_ERROR_REPORTING__ENABLED: "false"
    volumes:
      - /data/Infra/authentik/media:/media
      - /data/Infra/authentik/templates:/templates
    depends_on:
      authentik-postgresql: { condition: service_healthy }
      authentik-redis: { condition: service_healthy }
    ports:
      - "127.0.0.1:9000:9000"   # localhost only — Caddy reaches it over the docker network
      - "127.0.0.1:9444:9443"   # not 9443 — that's already taken by Portainer (Phase 1)
    networks: [pkos-infra]

  authentik-worker:
    image: ghcr.io/goauthentik/server:2026.5
    container_name: authentik-worker
    restart: unless-stopped
    command: worker
    user: root
    environment:
      AUTHENTIK_SECRET_KEY: "${AUTHENTIK_SECRET_KEY}"
      AUTHENTIK_REDIS__HOST: authentik-redis
      AUTHENTIK_POSTGRESQL__HOST: authentik-postgresql
      AUTHENTIK_POSTGRESQL__USER: authentik
      AUTHENTIK_POSTGRESQL__NAME: authentik
      AUTHENTIK_POSTGRESQL__PASSWORD: "${AUTHENTIK_PG_PASS}"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /data/Infra/authentik/media:/media
      - /data/Infra/authentik/certs:/certs
      - /data/Infra/authentik/templates:/templates
    depends_on:
      authentik-postgresql: { condition: service_healthy }
      authentik-redis: { condition: service_healthy }
    networks: [pkos-infra]

  tailscale:
    image: tailscale/tailscale:latest
    container_name: tailscale
    hostname: pkos
    restart: unless-stopped
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_EXTRA_ARGS=--advertise-tags=tag:pkos
    volumes:
      - /data/Infra/tailscale/state:/var/lib/tailscale
      - /data/Infra/tailscale/certs:/certs
      - /dev/net/tun:/dev/net/tun
    cap_add: [net_admin, net_raw]
    networks:
      pkos-infra:
      pkos-ai:
        aliases:
          - pkos.<your-tailnet>.ts.net   # ← replace with your actual tailnet DNS name.
            # Without this, Open WebUI's *backend* (not your browser) can't resolve
            # the tailnet hostname at all — it's on pkos-ai, never the tailnet itself
            # — and OIDC login fails with "Internal Server Error" / a DNS resolution
            # error in its logs. This alias makes Docker's own embedded DNS resolve
            # that exact hostname to this container (whose netns Caddy shares) for
            # anything else on pkos-ai, so Open WebUI's backend and your actual
            # browser both reach Authentik through the identical hostname — which
            # matters because Authentik generates every URL in its OIDC discovery
            # document based on whatever hostname was used to reach it, not a fixed
            # external URL. Fetch it two different ways and you get two different,
            # mutually-unreachable sets of URLs; this alias keeps it to just the one.

  caddy:
    image: caddy:2-alpine
    container_name: caddy
    restart: unless-stopped
    network_mode: service:tailscale   # shares Tailscale's network + DNS resolution —
                                       # no `networks:` key here; Compose doesn't allow
                                       # combining network_mode with networks
    depends_on: [tailscale]
    volumes:
      - /data/Infra/caddy/Caddyfile:/etc/caddy/Caddyfile:ro
      - /data/Infra/caddy/data:/data
      - /data/Infra/caddy/config:/config
      - /data/Infra/tailscale/certs:/certs:ro   # reads the cert tailscale issued

networks:
  pkos-infra:
    driver: bridge
  pkos-ai:
    driver: bridge   # same name/driver as in compose/ai.yml — Compose merges them
                      # into one network when both files are loaded together
```

Bring the whole stack up as one merged project:

```bash
docker compose -f compose/ai.yml -f compose/infrastructure.yml up -d
```

---

## 2. `configs/Caddyfile`

One hostname, routed by port rather than subdomain — replace `<tailnet-name>` with your tailnet's actual DNS name, found at Network → DNS in the Tailscale admin console (not the tailnet's display name under Settings → General — those are two different things; see the note on this earlier in the conversation if that's confusing):

```caddyfile
{
    auto_https off
}

https://pkos.<tailnet-name>.ts.net {
    tls /certs/pkos.crt /certs/pkos.key
    reverse_proxy open-webui:8080
}

https://pkos.<tailnet-name>.ts.net:8443 {
    tls /certs/pkos.crt /certs/pkos.key
    reverse_proxy authentik-server:9000
}

https://pkos.<tailnet-name>.ts.net:8444 {
    tls /certs/pkos.crt /certs/pkos.key
    reverse_proxy wikijs:3000
}

https://pkos.<tailnet-name>.ts.net:8446 {
    tls /certs/pkos.crt /certs/pkos.key
    reverse_proxy syncthing:8384
}
```

`auto_https off` stays for the same reason as before — Caddy isn't doing its own ACME challenge here, it's just serving a cert that Tailscale already issued.

**Port `:8445` was briefly Hermes Agent's dashboard route, then removed** — Phase 2b itself was removed after extensive testing showed no model fitting this project's 8GB VRAM budget could satisfy Hermes Agent's combined tool-calling/thinking-mode/64K-context requirements. See the Phase 2b deliverable for the full investigation. That port is deliberately left unused rather than reassigned, so a future GPU upgrade re-adding Hermes Agent doesn't collide with whatever came after — `:8444` and `:8446` (Phase 4's Wiki.js and Syncthing) were assigned around it, not over it.

---

## 3. `compose/.env` additions

Same file Phase 2's `POSTGRES_PASSWORD` and `WEBUI_SECRET_KEY` already live in — append to it, don't create a new one at the repo root (Compose resolves `.env` relative to the compose file's own directory, not wherever you happen to run the command from — see Section 4.1 in the master plan if that sounds unfamiliar).

```bash
# --- Authentik ---
# Generate with: openssl rand -base64 36 | tr -d '\n'
AUTHENTIK_PG_PASS=

# Generate with: openssl rand -base64 60 | tr -d '\n'
AUTHENTIK_SECRET_KEY=

# --- Tailscale ---
# REQUIRED FIRST, before generating the key below: tags must be pre-declared
# in the tailnet's own ACL policy before any device can use them — this
# is not optional or something the compose file can work around. In the
# admin console → Access Controls, merge this into the existing policy
# JSON (don't replace the whole file):
#   "tagOwners": {
#       "tag:pkos": ["autogroup:admin"],
#   },
# Save that first. Only then generate the key below — Tailscale admin
# console → Settings → Keys → Generate auth key.
# A reusable, tagged key (tag:pkos) is worth it here so a container
# restart doesn't require manual re-auth.
TS_AUTHKEY=

# --- Open WebUI OIDC (add these to compose/ai.yml's open-webui service
#     once Authentik is up and the provider/application below are created) ---
WEBUI_URL=https://pkos.<tailnet-name>.ts.net
ENABLE_OAUTH_SIGNUP=true
OAUTH_CLIENT_ID=
OAUTH_CLIENT_SECRET=
OAUTH_PROVIDER_NAME=authentik
OPENID_PROVIDER_URL=https://pkos.<tailnet-name>.ts.net:8443/application/o/<app-slug>/.well-known/openid-configuration
OPENID_REDIRECT_URI=https://pkos.<tailnet-name>.ts.net/oauth/oidc/callback
```

---

## 4. Setup Walkthrough

1. **Define the `tag:pkos` ACL tag first** (Access Controls in the admin console — see the comment above the `TS_AUTHKEY` line in Section 3), *then* generate a Tailscale auth key and the `openssl` secrets. Fill in `.env`. Skipping the ACL step is the single most likely thing to trip this up — it fails with `requested tags [tag:pkos] are invalid or not permitted`, repeatedly, until the tag is declared tailnet-side.
2. **Bring up the stack:** `docker compose -f compose/ai.yml -f compose/infrastructure.yml up -d`
3. **Confirm Tailscale joined the tailnet:** `docker compose logs tailscale` should show a successful login, and `pkos` should appear in the Machines list in the Tailscale admin console.
4. **Enable HTTPS Certificates for the tailnet — required, and off by default.** Admin console → **Network → DNS** → confirm MagicDNS is on → find **HTTPS Certificates** → **Enable HTTPS**. Skipping this gets you `500 Internal Server Error: your Tailscale account does not support getting TLS certs` on the next step, not a hint that this was needed first. Worth actually reading the disclosure before accepting it: enabling this publishes your tailnet's machine names and DNS name to a public Certificate Transparency ledger — `pkos.<tailnet-name>.ts.net` existing becomes publicly visible information, though the tailnet itself and anything running on it stays private.
5. **Issue the TLS cert:**
   ```bash
   docker compose -f compose/ai.yml -f compose/infrastructure.yml exec tailscale tailscale cert \
     --cert-file=/certs/pkos.crt --key-file=/certs/pkos.key \
     pkos.<tailnet-name>.ts.net
   docker compose -f compose/ai.yml -f compose/infrastructure.yml up -d --force-recreate caddy
   ```
   Note `--force-recreate`, not `restart` — Caddy shares Tailscale's network namespace (`network_mode: service:tailscale`), and **any time the `tailscale` container itself gets recreated for any reason** (this step, a troubleshooting restart, anything), Caddy needs the same treatment right after, or it's left pointing at a network namespace that no longer exists and fails to start entirely. Worth remembering as a standing rule for this stack, not just a one-time instruction.
6. **Complete Authentik's first-run wizard** at `https://pkos.<tailnet-name>.ts.net:8443` — reachable directly now from any device on your tailnet, no SSH tunnel step needed (that was a Cloudflare-version-only workaround).
7. **Create groups:** Directory → Groups → add `Admin`, `Family`, `Guest`, `Research`.
8. **Create the application** — Applications → Applications → **New Application** (this opens a combined wizard; older Authentik guides describe creating a Provider and Application as two separate steps under separate menus, but current versions do both together in one flow):
   - App step: name it, note the **Slug** — goes into `OPENID_PROVIDER_URL` below
   - Provider step: choose **OAuth2/OpenID Connect**, set the Redirect URI to `https://pkos.<tailnet-name>.ts.net/oauth/oidc/callback`
   - On 2026.5 specifically, the Redirect URI field has a **type** selector that earlier guides won't mention — choose **Authorization** for this one
   - Submit. If the **Client ID**/**Client Secret** aren't shown directly, they're on the auto-created provider's detail page: Applications → Providers → click into it
9. **Set Policy/Group/User Bindings on the application** — this is what actually decides who can log in, separate from creating it. Applications → Applications → click into the app → **Policy / Group / User Bindings** tab → **Create or bind...** → bind whichever of the groups from step 7 should have access (Admin and Family are the obvious candidates; Guest/Research is a real policy call, not something to default on). Two things worth knowing here:
   - **2026.5 has a system-level setting controlling what happens with *no* bindings at all** — it can default to "accessible to any authenticated user." Don't rely on that; bind the specific groups you actually want.
   - **Superuser status does not bypass this.** `akadmin` (or whichever account did Authentik's initial setup) needs to be an explicit member of a bound group like any other user, or it gets a "Permission denied — Policy binding 'None' returned result 'False'" screen despite being a full Authentik administrator. Add it via Directory → Groups → the group → members, or Directory → Users → the user → Groups.
10. **Enforce MFA** — Flows & Stages → Stages → `default-authentication-mfa-validation`. Its mere presence in the flow doesn't mean MFA is enforced: check **"Not configured action"** specifically. It defaults to **Skip** (users without an enrolled device just log in without ever being prompted) — set it to **Configure** and select a **Configuration stages** value (create a TOTP/WebAuthn enrollment stage first if none exists yet) so users are actually walked through setup on first login rather than passed through silently.
11. **Fill in the Open WebUI OIDC variables** in `compose/.env`, add them to `compose/ai.yml`'s `open-webui` service, restart just that service:
    `docker compose -f compose/ai.yml -f compose/infrastructure.yml up -d open-webui`
12. **Install the Tailscale client on every device that needs access** (phone, laptop, whatever) and log into the same tailnet. That's the entire remote-access setup now — no tunnel dashboard, no public DNS record to manage.

---

## 5. Verify (Phase 3 acceptance criteria)

- Before testing the actual login, confirm Open WebUI's *backend* can reach the OIDC discovery endpoint at all — this is what the network alias above fixes, and it's worth confirming directly rather than only finding out via a failed browser login:
  ```bash
  docker run --rm --network container:$(docker compose -f compose/ai.yml ps -q open-webui) \
    curlimages/curl:latest -s https://pkos.<tailnet-name>.ts.net:8443/application/o/<app-slug>/.well-known/openid-configuration
  ```
  Every URL in the returned JSON (`issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, etc.) should use the same `pkos.<tailnet-name>.ts.net:8443` hostname your browser uses — not `authentik-server:9000` or anything else internal-only.
- From a device with the Tailscale client installed and connected to your tailnet, visit `https://pkos.<tailnet-name>.ts.net`, confirm the cert is valid (no browser warning), click **"Continue with authentik"**, and confirm SSO login succeeds.
- From a device that is *not* on your tailnet, confirm the hostname doesn't resolve/connect at all.
- From outside the Docker network, confirm Ollama/Postgres/Qdrant are still unreachable — unaffected by this change, since they were only ever bound to `127.0.0.1`.
- Log in as a non-admin test account and confirm MFA is actually being prompted.

---

## 6. Cert renewal

Tailscale-issued certs expire periodically and need reissuing — this is easy to forget since nothing breaks loudly until it does (it did: see Section 9).

This replaces the earlier monthly one-line cron job, which left out `compose/monitoring.yml` (required for any command touching `tailscale` or `caddy`). **Status: test-run successfully (printed `OK`) on 2026-12-15.**

`/usr/local/sbin/pkos-cert-renew.sh` (set `REPO` to the real project path; `chmod 755`):

```bash
#!/bin/bash
set -euo pipefail
REPO=/path/to/pkos
CERT=/data/Infra/tailscale/certs/pkos.crt
cd "$REPO"
F="-f compose/ai.yml -f compose/infrastructure.yml -f compose/monitoring.yml"

docker compose $F exec -T tailscale tailscale cert --min-validity=720h \
  --cert-file=/certs/pkos.crt --key-file=/certs/pkos.key pkos.<your-tailnet>.ts.net
docker compose $F restart caddy

# fail if less than 21 days remain
openssl x509 -checkend 1814400 -noout -in "$CERT"
```

`/etc/cron.d/pkos-cert-renew` (weekly, Mondays 03:00):

```
0 3 * * 1 root /usr/local/sbin/pkos-cert-renew.sh >> /var/log/pkos-cert-renew.log 2>&1
```

Test it by hand: `sudo /usr/local/sbin/pkos-cert-renew.sh && echo OK`

**Alerting (added 2026-12-15):** the script itself only logs failures to `/var/log/pkos-cert-renew.log`. A separate monitoring chain now watches the certificate Caddy is actually serving and sends a push notification to the phone if fewer than 14 days remain (or if the probe itself fails). Because renewal runs weekly and starts at 30 days remaining, an alert means renewal has been failing for about two weeks. The full setup (Blackbox Exporter probe, Prometheus job, Grafana alert rules, self-hosted ntfy server on `:8453`, F-Droid ntfy app) is documented in the **Phase 6 deliverable, Section 1.1** — it is not repeated here.

---

## 7. The trade-off, named plainly

Dropping Cloudflare Tunnel means there's no public hostname for anything anymore — a houseguest who just wants to glance at Wiki.js needs the Tailscale client and a spot on your tailnet first, not just a link. That's a reasonable trade for the reliability concern that prompted it. Worth knowing Tailscale isn't immune to outages either, but its failure mode is gentler: already-connected devices generally keep reaching each other even during a control-plane hiccup, since it's *new* connection setup that leans on Tailscale's coordination servers — not the ongoing traffic of an existing session, the way every request through a tunnel depends on the tunnel provider's edge staying up. If a narrowly-scoped public hostname for just one service (Wiki.js, say) becomes worth it later, that's noted as an optional roadmap item in the master plan rather than something this deliverable builds now.

---

## 8. Extending SSO to Wiki.js — real federation, second application (2026-08-29)

Open WebUI has been OIDC-federated through Authentik since this deliverable's original build. Wiki.js was not — it ran on its own, completely separate local account system the entire time, discovered only when directly checking its login screen while planning multi-user onboarding. Federating it was worth doing properly rather than leaving two different credentials to manage per person.

**Two real, non-obvious problems found and fixed along the way:**

1. **Wiki.js's own "Site URL" setting (Administration → General) was still set to a placeholder domain from initial setup never corrected to the real tailnet address.** This matters more than it looks: Wiki.js derives its own OIDC callback URL *from* this setting, so the callback URL we were about to register with Authentik would have been wrong, pointing at a domain this system was never actually reachable at. Fixed by correcting Site URL to `https://pkos.<your-tailnet>.ts.net:8444` before generating the real callback URL to register.

2. **After a technically-successful OAuth handshake (Authentik authenticated correctly, redirected back with a valid response), Wiki.js still rejected the login with "You are not authorized to login."** This is a distinct, later failure than a broken connection — Wiki.js's own authorization step, not authentication. Root cause, confirmed against a real, matching community guide: Wiki.js requires **"Allow self-registration"** to be explicitly enabled on the strategy, plus an **"Assign to group"** default, before it will create a local account for a first-time SSO identity at all. Neither is dangerous here specifically, since Authentik itself is still the real gatekeeper on who can authenticate in the first place — this only controls what happens *after* a legitimate Authentik login succeeds.

**Setup process, in the order that actually works (Wiki.js's callback URL must exist before Authentik's provider can be created with it):**
1. Wiki.js → Administration → Authentication → Add Strategy → "Generic OpenID Connect / OAuth2." Don't fill in fields yet — note the generated Callback URL / Redirect URI from the Configuration Reference section first.
2. Authentik → Applications → New Application → Provider type OAuth2/OpenID Connect → Redirect URI = the exact callback URL from step 1, type **Strict** → Sub Mode: **Based on username**. Submit.
3. Client Secret isn't always shown on the creation wizard's summary — if missing, it's still there: Applications → Providers → click into the provider itself, not the wizard.
4. Get the three real endpoint URLs (Authorization/Token/Userinfo) plus the Issuer value from that same provider detail page — don't guess the URL pattern.
5. Back in Wiki.js: fill in Client ID, Client Secret, the three endpoint URLs, Issuer. Leave "Skip User Profile" off. Leave Map Groups/Logout URL/ACR Values alone for a first pass.
6. **Registration section** (a separate part of the same strategy form): enable **Allow self-registration**, set **Assign to group** to a real, deliberately-created Wiki.js group — not the built-in `Guests` (permissions were intentionally emptied during the Phase 7 audit) and not `Administrators` (too broad a default for new logins). A dedicated group (e.g. `Members`) with sensible baseline permissions was created for this.
7. Test end to end: log out completely, log back in via the new SSO option, confirm landing inside Wiki.js authenticated as the real Authentik identity — verified working, including a real permission check (comment creation succeeded; page creation didn't, correctly attributable to the new group's permission set, not a setup failure).

**Genuine per-role group mapping (Wiki.js group assignment varying by the person's actual Authentik group, not one fixed default for everyone) is not yet built** — that needs Authentik's **Application Entitlements** feature paired with Wiki.js's own "Map Groups"/"Groups Claim" toggle (seen, left off, in the strategy form). Real, additional setup, deliberately deferred until basic SSO was proven working first.

**A real, separate bug found and fixed while testing the `Members` group (2026-08-30): Wiki.js has two distinct, independent permission layers, not one.** The general Permissions tab's `write:pages` checkbox was already correctly enabled, yet page creation still failed for a `Members`-group SSO test account. The actual cause was on a completely separate **Page Rules** tab on the same group's settings — a path-scoped rule system that can override or gate the general permissions, and its own `write:pages` grant had never been enabled there. Fixed by checking `write:pages` on the Page Rules tab specifically; verified with a real page creation as a `Members`-group user afterward, not just by inspecting the settings. **Worth remembering for any future Wiki.js group/permission work: always check both the Permissions tab and the Page Rules tab — a permission granted on one doesn't imply it's granted on the other.**

**Scope note — "one login for the whole system" is partially achieved, not complete.** Open WebUI and Wiki.js now share a single Authentik identity with mandatory MFA. Radicale (calendar) and Syncthing remain on entirely separate access mechanisms — Radicale uses its own `htpasswd` credential system (see Phase 5's Calendar section for the real, current multi-user setup there), and Syncthing uses device pairing, not accounts, at all. Neither is federated through Authentik, and neither easily could be without significant additional work outside either service's built-in capabilities.

---

## 9. Troubleshooting: expired cert, "Internal Server Error" on SSO login (2026-12-14)

**Symptom:** logging in to Open WebUI through Authentik returned "Internal Server Error." The TLS cert had expired.

**Diagnose:**

```bash
docker logs --since 5m open-webui 2>&1 | grep -iE -A3 "oauth|oidc|error|ssl|certificate"
docker exec open-webui sh -c 'curl -sS -i "$OPENID_PROVIDER_URL" | head -20'
sudo openssl x509 -enddate -noout -in /data/Infra/tailscale/certs/pkos.crt
```

**Renew by hand (from the repo root):**

```bash
F="-f compose/ai.yml -f compose/infrastructure.yml -f compose/monitoring.yml"
docker compose $F exec tailscale tailscale cert --cert-file=/certs/pkos.crt --key-file=/certs/pkos.key pkos.<your-tailnet>.ts.net
docker compose $F restart caddy
```

**Errors seen while renewing:**

- `acme: order ... status: invalid`. The authorization detail was `NXDOMAIN looking up TXT for _acme-challenge...`.
- `CreateOrder: 403 ... authorizations for these identifiers not valid`. The Tailscale log showed `SetDNS` completing after about 32s, then the failure one second later.

A later attempt succeeded. The likely cause was the DNS challenge record not yet being visible to Let's Encrypt, but this was not proven.

**If it happens again:**

- Don't retry repeatedly; Let's Encrypt temporarily blocks a name after several failures.
- Get the reason: `curl -s` the order URL from the error, then its `authorizations` URL, and read `detail`.
- Check `docker logs tailscale` for `SetDNS`, then wait a few hours before one more attempt.
- If `tailscale` is recreated, recreate Caddy too (`up -d --force-recreate caddy`).
- If the phone alert ("cert expiring" or "cert probe failing") is what told you, see Section 6 and the Phase 6 deliverable, Section 1.1. Check `/var/log/pkos-cert-renew.log` for why the weekly renewal failed.
