# PKOS — Phase 2b Deliverable: Hermes Agent

> ## ❌ Removed from the running stack — kept as a reference, not a how-to
>
> Hermes Agent deployed successfully following the steps below, but hard-requires a model with genuine tool-calling, an explicit thinking/reasoning mode, and a real ≥64K context window — simultaneously, in whatever it's pointed at. Nothing that fits in this project's 8GB VRAM budget cleared all three at once:
>
> | Model tried | Tool-calling | Thinking mode | Real ≥64K context |
> |---|---|---|---|
> | Hermes 3 8B (original pick) | ❌ not agentic — flagged directly by Hermes Agent itself | — | — |
> | Qwen3 8B | ✅ | ✅ (`/think`, `/no_think`) | ❌ real native cap is 40,960, confirmed via `ollama show` and llama.cpp's own docs — a Modelfile `num_ctx` override past that gets silently clamped back down, it's architectural, not configurable |
> | Llama 3.1 8B | ✅ ("state-of-the-art tool use" per its own Ollama listing) | ❌ no thinking-mode concept at all | ✅ genuine native 128K |
> | `MFDoom/deepseek-r1-tool-calling:8b-llama-distill` (community) | ⚠️ technically accepted by the API, but unreliable in practice — asked it the system time, got an answer 36 hours off with no visible tool call in the transcript | ✅ (`<think>` tokens) | ✅ genuine 131,072, inherited from its Llama 3.1 base |
>
> This isn't a Hermes-Agent-specific quirk: **OpenClaw**, a much more widely-adopted comparable project, documents the identical ~64K floor for local models and recommends 24GB+ GPUs for a usable local agent loop. This looks like a real hardware-tier requirement for this whole category of framework, not something fixable with more configuration.
>
> **Status:** removed from `compose/ai.yml`. Config and model data left in place at `/data/AI/hermes-agent`, untouched, in case a future GPU upgrade (see the master plan's roadmap) makes this worth revisiting. Everything below is preserved as-is — it's accurate for how this was actually deployed, and worth reading before re-attempting this rather than starting from scratch.

---

The `compose/ai.yml` addition for Hermes Agent, plus the setup steps that can't be expressed as compose env vars — those get configured interactively after first boot.

Grounded against `NousResearch/hermes-agent`'s own Dockerfile, docker-compose.yml, and provider-registry source (via its DeepWiki-indexed docs) rather than the generic blog posts that show up first in search — several of those are SEO content from competing hosted-agent products with an incentive to make self-hosting look harder than it is, and a couple even disagreed with each other on basic details like image tag and service shape.

---

## 1. The `compose/ai.yml` addition

```yaml
  hermes-agent:
    image: nousresearch/hermes-agent:latest
    container_name: hermes-agent
    restart: unless-stopped
    depends_on: [ollama]
    environment:
      PUID: "${PUID:-1000}"    # match your host user so /data/AI/hermes-agent stays editable without sudo
      PGID: "${PGID:-1000}"
      HERMES_DASHBOARD: "1"
      HERMES_DASHBOARD_HOST: "0.0.0.0"  # must bind to all interfaces inside the container for Docker's
                                         # port-publish and Caddy (same docker network) to reach it at all
      HERMES_DASHBOARD_PORT: "9119"
      # HERMES_DASHBOARD_INSECURE is deliberately left unset — that flag disables
      # the dashboard's own OAuth gate, and it should stay on underneath
      # Caddy/Tailscale (Phase 3), not instead of it
    volumes:
      - /data/AI/hermes-agent:/opt/data
      # Optional, NOT included by default — mounting the Docker socket enables
      # Hermes Agent's "docker" terminal backend (sandboxed command execution
      # in disposable containers instead of directly on the host). It's also
      # effectively root-equivalent host access. Only uncomment if that
      # trade-off is worth it to you (see Sections 8 and 10 in the master plan):
      # - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - "127.0.0.1:8642:8642"   # gateway API — localhost only, same pattern as Authentik in Phase 3
      - "127.0.0.1:9119:9119"   # dashboard — localhost only until Caddy/Tailscale route it publicly
    networks: [pkos-ai]         # same network as ollama — reachable at http://ollama:11434
```

Everything above is confirmed against the project's actual Dockerfile/compose source: the image name, the `EXPOSE 8642 9119` ports, `/opt/data` as the persistent-state volume, and the `PUID`/`PGID`/`HERMES_DASHBOARD*` environment variables all come directly from there, not from a tutorial's paraphrase of it.

---

## 2. What compose *can't* configure — the post-boot setup

Hermes Agent's model provider and messaging channels aren't compose env vars; they live in `config.yaml`/`.env` inside the `/opt/data` volume, seeded on first boot and normally set interactively. Bring the stack up, then:

```bash
docker compose -f compose/ai.yml up -d hermes-agent
```

**Point it at the local Ollama instance** (provider ID `custom` in Hermes Agent's own provider registry — this is the one built for exactly this: any OpenAI-compatible endpoint plus a base URL):

```bash
docker compose -f compose/ai.yml exec hermes-agent hermes auth add custom
#   base URL:  http://ollama:11434/v1
#   API key:   any non-empty placeholder — Ollama's OpenAI-compatible endpoint ignores it
#   model:     hermes3:8b
```

Confirm it registered:

```bash
docker compose -f compose/ai.yml exec hermes-agent hermes auth list
```

**Set up the Telegram channel and the allow-list** from the Phase 2b plan. The project's own docs didn't give me a pinned, current flag name for this part with the same confidence as the auth step above, so rather than hand you a plausible-but-unverified command:

```bash
docker compose -f compose/ai.yml exec hermes-agent hermes --help
```

— check the channels/gateway subcommand shown there against what you're seeing, since this is a fast-moving project and CLI surface has shifted between releases. Whatever it turns out to be, it needs the bot token and the allow-listed chat ID(s) from Phase 2b.

---

## 3. Security notes specific to this addition

- The Docker socket is **not** mounted by default — see the commented-out line above. That's the single biggest risk lever here; leave it commented out unless you've deliberately decided the sandboxed-terminal-backend trade-off is worth root-equivalent host access.
- **The dashboard's auth gate isn't optional — it's mandatory, and it will refuse to start rather than run without it.** Confirmed against an actual deployment: with `HERMES_DASHBOARD_HOST=0.0.0.0` (needed for Docker/Caddy to reach it at all) and no auth provider configured, Hermes Agent logs `Refusing to bind dashboard to 0.0.0.0 — the auth gate engages on non-loopback binds, but no auth providers are registered` and simply never starts the dashboard service — silently, with no error surfaced anywhere else, and no port to connect to. This is a stronger guarantee than the original note here implied (that `HERMES_DASHBOARD_INSECURE` unset just "keeps a second layer on"); in practice, an unconfigured auth provider blocks the dashboard from binding non-locally at all. Set up basic auth before expecting `:8445` (or wherever it's routed) to work:
  1. Check `/data/AI/hermes-agent/config.yaml` first — don't overwrite it blind, model-provider config from Section 2 lives in the same file
  2. Generate a password hash: `docker compose -f compose/ai.yml exec hermes-agent python -c "from plugins.dashboard_auth.basic import hash_password; print(hash_password('your-password'))"`
  3. Add to `config.yaml`, merging with existing content:
     ```yaml
     dashboard:
       basic_auth:
         username: admin
         password_hash: <hash from step 2>
     ```
  4. `docker compose -f compose/ai.yml up -d --force-recreate hermes-agent` — a plain restart won't pick up a config file change here, same as everywhere else in this stack
- Both ports are bound to `127.0.0.1` only, matching the pattern already used for Authentik in the Phase 3 deliverable. Its dashboard is now routed through Caddy/Tailscale at `:8445` — see the Phase 3 deliverable (v3) for the Caddyfile addition.

---

## 4. Verify (ties back to the Phase 2b acceptance criteria)

- `docker compose -f compose/ai.yml logs hermes-agent` shows the gateway come up clean
- A message sent through the configured channel from an allow-listed account gets a real response generated by the local `hermes3:8b` model (check `docker compose -f compose/ai.yml exec hermes-agent hermes auth list` shows the `custom` provider as active/healthy if you want to confirm which one actually answered)
- A message from a non-allow-listed account is refused
