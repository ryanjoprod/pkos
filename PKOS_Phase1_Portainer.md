# PKOS — Phase 1 Deliverable: Portainer

## Why Community Edition, not Business Edition

Worth flagging up front, since it's not obvious from Portainer's own marketing: **Portainer Business Edition is free for up to 3 nodes**, which is the option Portainer itself steers most people toward — but it's still proprietary software that requires a license key and phones home to Portainer's licensing infrastructure, even on the free tier. **Portainer Community Edition (CE)** is the one that's actually open source (zlib license), with no license key and no dependency on their licensing servers at all.

Given your standing preference for free-and-open-source over commercial options, CE is the right call here — and functionally you're not giving up anything that matters for a single-operator homelab. What BE adds over CE is RBAC across teams, external auth (LDAP/OAuth/SSO), audit logs, and GitOps — all things that matter when multiple people with different permission levels are managing the same environment. For one person managing their own server, CE's three built-in roles (Administrator, Standard User, Read-Only) are already more than enough.

---

## 1. `compose/portainer.yml`

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /data/Infra/portainer:/data
    ports:
      - "9443:9443"   # HTTPS web UI — bound to all interfaces so it's reachable
                       # from your laptop over the LAN right now (see Security below)
      # Port 8000 (Edge Agent tunnel) deliberately omitted — that's only for
      # managing remote/disconnected nodes via Portainer's Edge Compute feature,
      # which doesn't apply here; Portainer is running on the same box it manages
```

This is a standalone compose file with no dependency on `ai.yml` or `infrastructure.yml` — it only needs Docker itself, which is why it fits in Phase 1 rather than waiting for anything else to exist. Bring it up on its own:

```bash
docker compose -f compose/portainer.yml up -d
```

---

## 2. First boot

Portainer's setup wizard has a short window (a few minutes) to set the initial admin username/password after first start — if you miss it, restart the container to get a fresh window. From your laptop, on the same network as the server:

```
https://<server-lan-ip>:9443
```

You'll hit a self-signed-certificate warning in the browser the first time — that's expected; Portainer doesn't have a real certificate here yet. It'll auto-detect and connect to the local Docker environment via the socket mount, no additional setup needed to start seeing every container on the host.

---

## 3. Security notes

This is the bluntest privilege level in the whole stack so far, worth being direct about: **mounting `/var/run/docker.sock` gives Portainer — and therefore anyone who can log into it — root-equivalent control of the entire host.** Docker socket access is a well-known escape hatch to root; there's no way to give Portainer partial/scoped access to "just manage containers" without that access. This isn't a Portainer-specific flaw, it's inherent to how any Docker management UI has to work.

Practical implications for how this is deployed:

- It's bound to the LAN (`9443:9443`, not `127.0.0.1:9443:9443`) specifically so it's reachable from your laptop *right now*, before Tailscale/Caddy exist. That's a deliberate, temporary trade-off for a trusted home network, not an oversight.
- Once Phase 3 is built, the plan is to route this through Caddy/Tailscale like Authentik and Hermes Agent's dashboard, and stop publishing `9443` on the LAN directly — happy to do that whenever you're ready, it's a small addition to the existing Caddyfile.
- Use a genuinely strong, unique password for the Portainer admin account in the meantime — it is, right now, the only thing standing between anyone on your home network and full control of the server.

---

## 4. Verify

- `https://<server-lan-ip>:9443` loads from your laptop and shows the Docker environment (currently empty, or just Portainer itself)
- Confirm it survives a reboot: `docker compose -f compose/portainer.yml down && docker compose -f compose/portainer.yml up -d` — the admin account and settings persist (they're in the `/data/Infra/portainer` bind mount, not the container)
