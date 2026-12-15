# PKOS — Phase 5 Deliverable: Automation & MCP

> ## ✅ Status: fully closed — confirmed working end to end through the real chat UI
>
> After three long debugging sessions, both root causes are confirmed, fixed, and verified with a genuine, real tool call producing an accurate result. This wasn't one bug — it was two, stacked on top of each other, and both had to be found before anything worked:
>
> **Root cause 1 — Ollama silently fails to expose tools to the model once the `tools` array crosses somewhere between 8 and 14 entries**, independent of model family (confirmed on `hermes3:8b`, `qwen3:14b`, and `llama3.1:8b` alike) and independent of registration path. Confirmed via raw `tcpdump` capture on Ollama's own port — the only technique that actually settled it, after logs and UI observation had pointed at several plausible-but-wrong causes (an Open WebUI frontend bug, a `/api/config` 404, a Qwen-specific template defect). **Fix:** a custom 8-operation MCP filesystem server (`filesystem-minimal.py`, Section 2) replacing the official 14-operation reference implementation.
>
> **Root cause 2, found only after fixing the first — Open WebUI's own native built-in tools (Memory, Notes, Calendar, Automations, Knowledge, Channels) are injected into every request automatically under Native/Agentic mode, and add roughly 30 more entries on top of whatever external tools are enabled.** Trimming filesystem to 8 wasn't sufficient on its own — the *combined* total (8 filesystem + ~31 native) was still well over the real ceiling. **Fix:** disabling the unneeded native tool categories instance-wide — Admin Panel → Settings → Admin → System → General → Features → **Memories, Notes, Calendar, Automations, User Status** off (Knowledge tools left on, since RAG/document search stayed genuinely useful and the reduced total still worked). **One theory that turned out wrong, worth recording so it isn't re-tried:** switching a model to Legacy/`"default"` function-calling mode does *not* reduce native-tool injection — confirmed directly, the full ~39-tool list was still present with Legacy mode on. Only the Admin Panel feature toggles actually remove tools from the request.
>
> **Confirmed working, real example:** `llama3.1:8b`, asked to list `/data/Storage/Projects`, correctly called `tool_list_directory_post`, received a real result (`[DIR] .git`, genuinely the only thing there), and reported it accurately — including correctly asking for clarification on an earlier attempt where it guessed a wrong default path, rather than fabricating an answer. That graceful correction is itself a good sign, not just the successful call.
>
> **Practical note for future models/scope changes:** the real, current tool budget on this hardware is roughly **8 external tools with the native categories above disabled**. Adding a new MCP server (calendar/Radicale, SSH, anything else) means either disabling more native categories to make room, or accepting some external tools may need to stay unregistered/toggled off unless actually in use for that specific task.
>
> **Correction from a follow-up session, worth being direct about: the "payload size/complexity" theory above was a reasonable hypothesis at the time, but rigorous testing the next morning disproved it.** The exact real request Open WebUI sends — captured via raw packet capture, reconstructed byte-for-byte with `tshark` (not approximated, not simplified), and replayed directly to Ollama with streaming preserved exactly as real chat uses it — worked correctly and reliably, every time it was tested. Same for the request that had "failed" the night before, replayed exactly as sent. That rules out the request itself, and rules out size/complexity as a real ceiling, at least up to the roughly 40-tool combined totals tested here.
>
> **The actual explanation, confirmed by finding it directly: contaminated conversation history.** One of the previous session's "failures" was traced to a chat that wasn't actually fresh — it contained an entirely unrelated prior exchange (a vocabulary-study request) that had gotten mixed into what was assumed to be an isolated test. Once tests were re-run with chat state *explicitly verified empty* (`GET /api/v1/chats/{id}`, checking `len(history.messages) == 0`) before sending anything, both calendar alone and **filesystem + calendar combined** (roughly 28 tools total) succeeded cleanly, repeatedly, across multiple independent attempts. "New chat" in the UI is not sufficient evidence of a clean test on its own — verify it directly.
>
> **Practical implication:** the tool budget concern from the paragraph above was likely more conservative than necessary. Filesystem and calendar can be enabled together in the same chat without issue, based on everything reproduced here. The real operational lesson from this whole investigation is less about a specific number and more about **always verifying genuinely fresh, uncontaminated chat state before treating any tool-calling test as clean** — a huge fraction of the confusing, seemingly-random failures across this entire phase trace back to that one unverified assumption, not to Ollama, Open WebUI, or the tools themselves.
>
> **Git closed out the phase with one final, genuinely separate issue** — nothing to do with tool count, payload size, or chat contamination. The recurring stale-Docker-DNS problem (Section 10 of the master plan) caused git's package fetch to fail on one mcpo restart; mcpo correctly logged the failure at the time but kept serving a valid-looking, empty `200 OK` schema at `/git/openapi.json` afterward, making the failure invisible to anything checking status codes rather than actual content. A `--force-recreate` once DNS recovered fixed it. Separately, git also needed a `safe.directory` exception (Section 2) to work around a real ownership mismatch between the container's root user and the host-owned repository. Filesystem, git, and calendar are now all individually confirmed working through real, verified-fresh chat requests, with genuine tool calls and accurate results.

Along the way this took: fixing default group permissions (`workspace.models`/`tools`/`knowledge`/`prompts` were all `false`, even for the admin account — Admin Panel → Users → Groups → Default Permissions), creating model entries in Open WebUI's table via direct API call for models that had never been saved through its (broken) UI, and — the specific technical snag in building the fix itself — the MCP Python SDK shipped a breaking v2 that removed the decorator-based `@server.list_tools()`/`@server.call_tool()` API entirely; pinning to `mcp>=1.0,<2.0` in the script's inline dependencies and importing from `mcp.server.lowlevel` (not `mcp.server`) resolved it.

The filesystem and git MCP servers here are the genuinely standardized part of this ecosystem — official reference implementations, well documented. Calendar and SSH are not, and this deliverable is honest about that rather than presenting a fabricated "official" option for either.

---

## 1. How Open WebUI actually talks to MCP servers

Worth confirming before building anything, since it changes the shape of this phase: Open WebUI added **native MCP support** (Streamable HTTP/SSE) in v0.6.31 — but that only covers MCP servers that speak HTTP. Most community MCP servers, including the official filesystem and git reference implementations, use **stdio** (they're meant to be spawned as a local subprocess, the way Claude Desktop does it), which Open WebUI can't talk to directly.

The bridge is **mcpo** — an MCP-to-OpenAPI proxy built by the Open WebUI team itself, open source. It spawns each configured stdio MCP server as a subprocess and exposes it as a normal HTTP/OpenAPI endpoint, which Open WebUI then adds as an "OpenAPI Tool Server" rather than an "MCP" connection. Its Docker image bundles both Node.js and Python/uv, so it can run either kind of reference server without extra setup.

---

## 2. `compose/knowledge.yml` addition — mcpo

```yaml
  mcpo:
    image: ghcr.io/open-webui/mcpo:main
    container_name: mcpo
    restart: unless-stopped
    command: ["mcpo", "--config", "/app/config/config.json", "--api-key", "${MCPO_API_KEY}"]
    volumes:
      - /data/Infra/mcpo/config.json:/app/config/config.json:ro
      - /data/Infra/mcpo/filesystem-minimal.py:/app/config/filesystem-minimal.py:ro
      - /data/Infra/mcpo/gitconfig:/root/.gitconfig:ro
      - /data/Storage/Projects:/data/Storage/Projects
      - /data/Storage/Documents:/data/Storage/Documents:ro
    ports:
      - "127.0.0.1:8000:8000"   # localhost only; Open WebUI reaches it over the docker network
    networks: [pkos-ai]
```

**The git server needs one more piece of setup: a `safe.directory` exception.** Git refuses to operate on a repository owned by a different user than whoever's running the command (a real security feature, not a bug) — and since `mcpo`'s git subprocess runs as root inside its container while `/data/Storage/Projects` was `git init`'d as your own host user, that ownership mismatch trips it every time, producing a "detected dubious ownership" error that a model will (correctly) report rather than fabricate around.

```bash
cat > /data/Infra/mcpo/gitconfig << 'EOF'
[safe]
    directory = /data/Storage/Projects
EOF
```
Mounted read-only to `/root/.gitconfig` above (confirm the container's git actually runs as root/`HOME=/root` before assuming this path is right — nothing in this setup configures a different user, so it should be, but worth checking if it doesn't take effect).

`/data/Infra/mcpo/config.json`:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "uv",
      "args": ["run", "/app/config/filesystem-minimal.py", "/data/Storage/Projects", "/data/Storage/Documents"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/data/Storage/Projects"]
    }
  }
}
```

**Why a custom script instead of the official `@modelcontextprotocol/server-filesystem` package:** that reference implementation exposes 14 operations, and 14 is above the tool-count ceiling this whole phase turned out to be built around (see the status banner). `filesystem-minimal.py` below reimplements exactly the 8 operations confirmed to work reliably — same tool names and parameter shapes as the original, so nothing else in this setup needed to change.

`/data/Infra/mcpo/filesystem-minimal.py` — a self-contained `uv` script (PEP 723 inline dependencies, no separate `requirements.txt` needed):

```python
#!/usr/bin/env python3
# /// script
# requires-python = ">=3.11"
# dependencies = ["mcp>=1.0,<2.0"]
# ///
"""Minimal filesystem MCP server — exactly 8 operations, scoped to allowed dirs."""
import sys, os, shutil, fnmatch, difflib, asyncio
from mcp.server.lowlevel import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

ALLOWED_DIRS = [os.path.abspath(p) for p in sys.argv[1:]]

def check_path(path: str) -> str:
    resolved = os.path.abspath(path)
    if not any(resolved == d or resolved.startswith(d + os.sep) for d in ALLOWED_DIRS):
        raise ValueError(f"Path {path} is outside allowed directories: {ALLOWED_DIRS}")
    return resolved

server = Server("filesystem-minimal")

@server.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(name="list_directory", description="Get a detailed listing of all files and directories in a specified path.",
             inputSchema={"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]}),
        Tool(name="read_text_file", description="Read the complete contents of a file from the file system as text.",
             inputSchema={"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]}),
        Tool(name="write_file", description="Create a new file or completely overwrite an existing file with new content.",
             inputSchema={"type": "object", "properties": {"path": {"type": "string"}, "content": {"type": "string"}}, "required": ["path", "content"]}),
        Tool(name="search_files", description="Recursively search for files and directories matching a glob pattern.",
             inputSchema={"type": "object", "properties": {"path": {"type": "string"}, "pattern": {"type": "string"}}, "required": ["path", "pattern"]}),
        Tool(name="get_file_info", description="Retrieve detailed metadata about a file or directory.",
             inputSchema={"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]}),
        Tool(name="create_directory", description="Create a new directory or ensure a directory exists.",
             inputSchema={"type": "object", "properties": {"path": {"type": "string"}}, "required": ["path"]}),
        Tool(name="edit_file", description="Make line-based edits to a text file. Each edit replaces exact text with new text. Returns a unified diff.",
             inputSchema={"type": "object", "properties": {
                 "path": {"type": "string"},
                 "edits": {"type": "array", "items": {"type": "object", "properties": {
                     "oldText": {"type": "string"}, "newText": {"type": "string"}}, "required": ["oldText", "newText"]}},
                 "dryRun": {"type": "boolean"}
             }, "required": ["path", "edits"]}),
        Tool(name="move_file", description="Move or rename a file or directory.",
             inputSchema={"type": "object", "properties": {"source": {"type": "string"}, "destination": {"type": "string"}}, "required": ["source", "destination"]}),
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    try:
        if name == "list_directory":
            path = check_path(arguments["path"])
            entries = sorted(os.listdir(path))
            lines = [f"{'[DIR]' if os.path.isdir(os.path.join(path, e)) else '[FILE]'} {e}" for e in entries]
            return [TextContent(type="text", text="\n".join(lines) if lines else "(empty directory)")]

        elif name == "read_text_file":
            path = check_path(arguments["path"])
            with open(path, "r", encoding="utf-8", errors="replace") as f:
                return [TextContent(type="text", text=f.read())]

        elif name == "write_file":
            path = check_path(arguments["path"])
            with open(path, "w", encoding="utf-8") as f:
                f.write(arguments["content"])
            return [TextContent(type="text", text=f"Wrote {len(arguments['content'])} bytes to {path}")]

        elif name == "search_files":
            path = check_path(arguments["path"])
            pattern = arguments["pattern"]
            matches = []
            for root, dirs, files in os.walk(path):
                for item in dirs + files:
                    if fnmatch.fnmatch(item, pattern):
                        matches.append(os.path.join(root, item))
            return [TextContent(type="text", text="\n".join(matches) if matches else "No matches found")]

        elif name == "get_file_info":
            path = check_path(arguments["path"])
            st = os.stat(path)
            return [TextContent(type="text", text=(
                f"path: {path}\nsize: {st.st_size}\nis_directory: {os.path.isdir(path)}\n"
                f"modified: {st.st_mtime}\npermissions: {oct(st.st_mode)[-3:]}"))]

        elif name == "create_directory":
            path = check_path(arguments["path"])
            os.makedirs(path, exist_ok=True)
            return [TextContent(type="text", text=f"Directory ensured: {path}")]

        elif name == "edit_file":
            path = check_path(arguments["path"])
            with open(path, "r", encoding="utf-8") as f:
                original = f.read()
            content = original
            for edit in arguments["edits"]:
                if edit["oldText"] not in content:
                    return [TextContent(type="text", text=f"Error: text not found: {edit['oldText'][:50]}...")]
                content = content.replace(edit["oldText"], edit["newText"], 1)
            if not arguments.get("dryRun", False):
                with open(path, "w", encoding="utf-8") as f:
                    f.write(content)
            diff = "\n".join(difflib.unified_diff(original.splitlines(), content.splitlines(), lineterm=""))
            return [TextContent(type="text", text=diff or "No changes")]

        elif name == "move_file":
            source = check_path(arguments["source"])
            destination = check_path(arguments["destination"])
            if os.path.exists(destination):
                return [TextContent(type="text", text=f"Error: destination already exists: {destination}")]
            shutil.move(source, destination)
            return [TextContent(type="text", text=f"Moved {source} to {destination}")]

        else:
            return [TextContent(type="text", text=f"Unknown tool: {name}")]
    except Exception as e:
        return [TextContent(type="text", text=f"Error: {e}")]

async def main():
    async with stdio_server() as (read_stream, write_stream):
        await server.run(read_stream, write_stream, server.create_initialization_options())

if __name__ == "__main__":
    asyncio.run(main())
```

**A real pitfall hit while building this, worth knowing before touching this script again:** the MCP Python SDK shipped a breaking v2 that removed the decorator-based API (`@server.list_tools()`/`@server.call_tool()`) entirely, replacing it with constructor arguments (`on_list_tools=`, `on_call_tool=`) and a different result shape. Since the script above doesn't pin a version, a bare `"dependencies": ["mcp"]` would resolve v2 and fail immediately with `AttributeError: 'Server' object has no attribute 'list_tools'`. Pinning to `mcp>=1.0,<2.0` avoids this. Also note the import is `from mcp.server.lowlevel import Server`, not `from mcp.server import Server` — the latter doesn't reliably expose the decorator-based class across SDK versions.

**The diagnostic technique that actually cracked this open, worth remembering for any future "is the request I think is going out actually going out" question:** raw packet capture on the relevant port, bypassing every layer of application logging entirely.
```bash
docker run --rm --network container:$(docker compose -f compose/ai.yml ps -q ollama) \
  --cap-add=NET_ADMIN --cap-add=NET_RAW nicolaka/netshoot \
  tcpdump -A -s 0 'tcp port 11434' > /tmp/capture.txt 2>&1 &
# ...trigger the real request through the actual UI...
kill %1
grep -B3 -A3 "<distinctive-string-you-expect>" /tmp/capture.txt
```
This settled three separate false leads in this investigation (whether Open WebUI was dropping the schema, whether the `/api/config` 404 mattered, whether a Qwen-specific template bug was the cause) that logs and UI behavior alone couldn't resolve. One real pitfall: `grep -c` counts *matching lines*, not occurrences — since `tcpdump` output wraps huge JSON payloads onto very few lines, a low count can be misleading. Use `grep -o ... | wc -l` for an honest count, and always check the actual surrounding context before drawing a conclusion from a number alone.

**A more rigorous version of the same idea, used to settle the payload-size question definitively: capture to a real `.pcap` file and reconstruct the exact request as a clean, replayable JSON file, rather than relying on text-mode grep.** Text-mode `tcpdump -A` output is fine for confirming a substring is *present*, but a large multi-packet payload gets packet-boundary noise mixed into the middle of it — not clean enough to extract byte-perfect JSON.

```bash
# 1. Capture to pcap (not text), mounting /tmp so the file survives the --rm container
docker run --rm --network container:$(docker compose -f compose/ai.yml ps -q ollama) \
  --cap-add=NET_ADMIN --cap-add=NET_RAW -v /tmp:/tmp nicolaka/netshoot \
  tcpdump -w /tmp/capture.pcap -s 0 'tcp port 11434' &
# ...trigger the real request, let it fully complete...
kill %1

# 2. Find every relevant POST request's stream/frame number, size, and endpoint —
#    a single "message" can trigger several real requests (title generation, tag
#    generation, follow-up-question generation, the actual response), and picking
#    the wrong one by size alone gives misleading results. Confirm by content, not size.
docker run --rm -v /tmp:/tmp nicolaka/netshoot \
  tshark -r /tmp/capture.pcap -Y 'http.request.method=="POST" && http.request.uri=="/api/chat"' \
  -T fields -e tcp.stream -e frame.number -e http.content_length

# 3. Extract one specific frame's body as clean, exact bytes (hex round-trip avoids
#    any text-encoding ambiguity), then verify it's genuinely the right one by
#    reading its actual message content before trusting it
docker run --rm -v /tmp:/tmp nicolaka/netshoot \
  tshark -r /tmp/capture.pcap -Y 'frame.number==<N>' -T fields -e http.file_data > /tmp/body_hex.txt
docker run --rm -v /tmp:/tmp nicolaka/netshoot sh -c "xxd -r -p /tmp/body_hex.txt > /tmp/request.json"
python3 -c "
import json
d = json.load(open('/tmp/request.json'))
for m in d.get('messages', []): print(m.get('role'), ':', str(m.get('content'))[:150])
"

# 4. Replay the exact real bytes directly to Ollama — flip "stream": true to false
#    first for an easy single-shot read, then re-test with streaming preserved
#    (real chat never uses non-streaming, so both matter — a request that only
#    works non-streamed isn't actually proven to work for real chat)
docker run --rm --network container:$(docker compose -f compose/ai.yml ps -q ollama) \
  -v /tmp:/tmp curlimages/curl:latest -s -X POST http://localhost:11434/api/chat \
  -H "Content-Type: application/json" --data-binary @/tmp/request.json | python3 -m json.tool
```

This is what actually disproved the payload-size theory — the exact real bytes from a "failing" attempt, replayed both streamed and non-streamed, worked correctly every time. The real explanation turned out to be conversation history contamination (see the status banner), not anything about the request itself.

**A second, separate, genuinely important lesson from closing out git specifically: mcpo can fail to connect to a configured server and still serve a valid-looking, `200 OK` — but completely empty — OpenAPI schema at that server's endpoint, rather than an error.** The stale-Docker-DNS issue (recurring throughout this build — see Section 10 of the master plan) caused git's `uvx` package fetch to fail on one particular mcpo restart. mcpo correctly logged `Failed to connect to: - git` in its startup summary at that exact moment — but every subsequent `GET /git/openapi.json` kept returning `200 OK` with `"paths": {}`, indistinguishable at a glance from a genuinely connected-but-toolless server. A model correctly saw zero real tools and had nothing to call; nothing about the symptom itself pointed at a connection failure. **The fix is a plain `docker compose up -d --force-recreate mcpo` once DNS is healthy again** — but the real lesson is that "successfully connected" in mcpo's *startup* log doesn't stay verified forever, and the only way to actually confirm a tool server is live is checking its `openapi.json`'s real path count directly, not trusting an HTTP `200` or an old log line at face value.

---

## 3. Calendar — built and confirmed working, including combined with filesystem

> **Status: fully working. Confirmed via multiple genuinely-fresh, verified-empty chats — calendar alone, and filesystem + calendar together (~28 tools combined) — all produced correct tool calls and honest, grounded responses. See the status banner's correction for how the earlier "not yet reliable" read was traced to contaminated conversation history, not a real defect.**

There's no official, Anthropic-maintained calendar MCP server the way there is for filesystem and git. What exists is a fragmented set of community CalDAV bridges of varying maturity. The practical pairing, confirmed working end to end:

- **Radicale** — a small, actively maintained, genuinely FOSS self-hosted CalDAV/CardDAV server. This is the calendar backend itself.
- **`dominik1001/caldav-mcp`** — a community CalDAV-to-MCP bridge, npx-installable. **Its README describes 5 operations (list calendars, list events, create/update/delete events) — the actual published package exposes 10**, adding a full set of undocumented VTODO/task operations (`list-todos`, `create-todo`, `update-todo`, `delete-todo`, `complete-todo`) not mentioned anywhere in the README as of this writing. Confirm the real count via mcpo's own `/openapi.json` rather than trust the project's docs, same lesson as everything else in this ecosystem.

```yaml
  radicale:
    image: tomsquest/docker-radicale:latest
    container_name: radicale
    restart: unless-stopped
    volumes:
      - /data/Infra/radicale/config:/config
      - /data/Infra/radicale/data:/data
    networks: [pkos-ai]
```

**Radicale needs an actual config file, not just an empty mounted directory** — confirmed directly: it fails immediately with `Invalid configuration: Failed to load config file` against an empty `/config`. Two files needed:

```bash
# Credentials file — generated via a throwaway container since htpasswd
# likely isn't on the host. -B forces bcrypt (not the weaker default).
source <(grep RADICALE compose/.env)
docker run --rm -v /data/Infra/radicale/config:/config httpd:alpine \
  htpasswd -bBc /config/users "$RADICALE_USER" "$RADICALE_PASSWORD"
```

```bash
cat > /data/Infra/radicale/config/config << 'EOF'
[server]
hosts = 0.0.0.0:5232

[auth]
type = htpasswd
htpasswd_filename = /config/users
htpasswd_encryption = bcrypt

[storage]
filesystem_folder = /data/collections

[rights]
type = owner_only
EOF
```

`owner_only` matches the least-privilege pattern the rest of this build follows — each authenticated user only sees their own collections.

Add to `/data/Infra/mcpo/config.json`, inside the existing `mcpServers` object:

```json
    "calendar": {
      "command": "npx",
      "args": ["-y", "caldav-mcp"],
      "env": {
        "CALDAV_BASE_URL": "http://radicale:5232",
        "CALDAV_USERNAME": "admin",
        "CALDAV_PASSWORD": "<real value from compose/.env — see note below>"
      }
    }
```

**Critical, easy-to-miss gotcha: `mcpo`'s `config.json` does not do `${VAR}` substitution.** That syntax is specific to Docker Compose processing its own YAML files — it has zero effect on the contents of a file that's merely mounted into a container. Writing `"${RADICALE_PASSWORD}"` literally into `config.json` doesn't get resolved; the MCP server subprocess receives that literal placeholder text as its actual credential and fails auth with it, confirmed directly by decoding the resulting `Authorization: Basic ...` header and finding the literal string `${RADICALE_USER}:${RADICALE_PASSWORD}` inside it. **The real values must be written into this file directly** — generate it with an *unquoted* heredoc so the shell expands the variables before writing:

```bash
source <(grep RADICALE compose/.env)
cat > /data/Infra/mcpo/config.json << EOF
{
  "mcpServers": {
    "filesystem": { "command": "uv", "args": ["run", "/app/config/filesystem-minimal.py", "/data/Storage/Projects", "/data/Storage/Documents"] },
    "git": { "command": "uvx", "args": ["mcp-server-git", "--repository", "/data/Storage/Projects"] },
    "calendar": {
      "command": "npx",
      "args": ["-y", "caldav-mcp"],
      "env": {
        "CALDAV_BASE_URL": "http://radicale:5232",
        "CALDAV_USERNAME": "${RADICALE_USER}",
        "CALDAV_PASSWORD": "${RADICALE_PASSWORD}"
      }
    }
  }
}
EOF
```
(Note the unquoted `EOF` — unlike every other config.json heredoc in this deliverable, this one deliberately wants shell expansion.) This means `config.json` now contains a real secret in plaintext — same trust level as `compose/.env` itself, not a new exposure, but worth being aware of.

**Radicale's own Caddy route**, since it's a real CalDAV server other things may want to point at directly (a phone's calendar app, a desktop client) — separate access path from the mcpo/chat one:
```caddyfile
https://pkos.<your-tailnet>.ts.net:8447 {
    tls /certs/pkos.crt /certs/pkos.key
    reverse_proxy radicale:5232
}
```

**Confirmed working in isolation:** a direct request to Ollama's `/api/chat` with calendar's real 10-operation schema produces genuine `tool_calls` (`tool_list_calendars_post` correctly invoked with no arguments, matching its schema).

**Confirmed working through real chat, repeatedly, including combined with filesystem.** Across multiple genuinely-fresh (verified empty before sending) chats: calendar alone correctly listed an empty result and said so honestly; a genuine tool-level error (Radicale connection drop, likely from the testing laptop sleeping mid-request) was also handled correctly — the model reported the real error rather than fabricating a result; and filesystem + calendar enabled together, roughly 28 tools total, also produced a correct tool call and accurate response. See the status banner for the full correction and the diagnostic technique that settled it.

### Multi-user rights model (2026-08-29 to 2026-08-30) — ✅ COMPLETE, fully verified

Real access for two people (`user1`, `user2`) plus a separate, deliberately narrow AI service identity (`assistant`), replacing the original single shared `admin` credential from initial setup. Started 2026-08-29, finished and fully verified 2026-08-30 after a genuine, multi-step debugging process worth recording precisely.

**Final structure:** `user1` and `user2` each have their own private principal collection; a dedicated `family` identity owns the one real shared calendar (`family/calendar`); `user1`, `user2`, and `assistant` all have explicit read/write access to that specific collection; `assistant` has no access to either private calendar at all.

**`htpasswd`:** four real accounts — `assistant`, `user1`, `user2`, `family` — fully replacing the original `admin` credential (not additive; it no longer exists). Generated via the same throwaway `httpd:alpine` container technique as the original Radicale setup, `-c` only on the very first entry.

**The rights file went through real, genuine debugging before landing on a correct, current configuration — worth recording the full history so a future edit doesn't repeat it:**

1. First attempt used the widely-documented `%(login)s` substitution syntax — failed outright at parse time (`Bad value substitution... interpolation key 'login' is not a valid option name`), a real, confirmed multi-year, still-open upstream Radicale/Python-version compatibility issue.
2. Escaping it as `%%(login)s` fixed the *parsing* crash, but — discovered the next session, when even `user1` was denied access to his own explicitly-granted home path — did **not** actually restore correct runtime substitution. The doubled-percent escape survives config-parser interpolation, but nothing downstream was substituting the real username back in; the rule matched nothing real.
3. **The actual fix: this Radicale version's current, correct syntax uses `{user}` as the substitution placeholder, not `%(login)s` at all** — confirmed directly against Kozea/Radicale's own official GitHub master-branch reference rights file, not an older community guide. This sidesteps the whole interpolation problem entirely, since it's not a `%`-based pattern in the first place.
4. A second, separate real gap: **the rights file never had any rule for the bare root path `/` itself**, only for specific user subpaths — confirmed directly from Radicale's own access log, which showed the very first request on any login attempt was a `PROPFIND` against literal `/`. Fixed with an explicit `[root]` rule granting read-only access to the root listing for any authenticated user — required for the web interface to load at all, independent of any per-user collection rules.
5. Separately: the correct option name is `permissions` (plural) — several widely-published examples and Radicale's own older docs show `permission` (singular), which this version rejects outright.

**Final, working `/data/Infra/radicale/config/rights`:**
```ini
[root]
user = .+
collection =
permissions = R

[principal]
user = .+
collection = {user}
permissions = RW

[calendars]
user = user1|user2|family
collection = {user}/[^/]+
permissions = rw

[shared]
user = user1|user2|assistant
collection = family/calendar(/.*)?
permissions = rw
```

**Why `family` owns the collection, rather than a true top-level `/shared/`:** the first attempt tried creating a collection literally named `shared` while logged in as `user1`, expecting it to land as a sibling to `/user1/`. It didn't — Radicale's web interface created it *nested inside* `user1`'s own principal path (`/user1/shared/`), which the rights rule (written expecting a true top-level path) didn't match at all, silently leaving `user2` and `assistant` with zero access to what looked like a successfully-created shared calendar. Rather than fight the interface, a dedicated `family` identity — whose entire purpose is owning this one collection as its own real principal — works *with* how Radicale actually expects things to be structured, not against it.

**Automatic visibility fix:** confirmed directly (and consistent with Radicale's own documentation) that a collection outside a user's own principal path never appears automatically in their collection list, *even with fully correct, working permissions* — proven separately via direct-URL access succeeding (a real `.ics` download) while the same collection stayed invisible in the normal browsing view. Fixed with the officially-documented approach: a relative symlink created directly in the storage filesystem from inside each person's own principal directory, pointing at the real collection:
```bash
sudo ln -s ../family/calendar /data/Infra/radicale/data/collections/collection-root/<username>/shared-calendar
sudo chown -h 2999:2999 /data/Infra/radicale/data/collections/collection-root/<username>/shared-calendar
```
(`2999:2999` matches the `radicale` user Docker's own storage is owned by — confirmed from the container's own startup log — and `chown -h` changes the symlink's own ownership, not the real target it points to.) **A user's own principal directory must already exist before this works** — Radicale only auto-creates it on that person's first real login, so a first login has to happen before their symlink can be added.

**Fully verified end-to-end, not just assumed working:** a real chat request correctly called `tool_create_event_post` against `family/calendar`, received back a genuine Radicale-issued event UID, then a follow-up `tool_list_events_post` call correctly read the same event back — real write and real read both confirmed through the actual assistant credential, not a curl test. `user1` and `user2` both confirmed seeing `shared-calendar` automatically in their own collection view after the symlink fix, alongside their own private (and currently empty) calendars.

**Deliberately not pursued:** a browser-based calendar *viewer* (Radicale's own web interface is explicitly, by design, collection-management only — it does not render events at all, confirmed directly from its own documentation). Real, current, actively-maintained web-based CalDAV viewer options didn't turn up in research; the consistent, current recommendation across every source checked is a real CalDAV client (Thunderbird, DAVx5, Apple/GNOME Calendar) rather than a browser. The only genuinely maintained browser-based alternative is Nextcloud's Calendar app, which would mean standing up an entire separate platform just for a calendar view — judged disproportionate to the actual need and not pursued.

**Minor, non-urgent cleanup noted, not yet done:** `/data/Infra/radicale/data/collections/collection-root/admin/` is a genuinely orphaned leftover directory from the very first Phase 5 setup, belonging to a credential (`admin`) that no longer exists in the regenerated `htpasswd` file at all. Harmless — nothing can authenticate as `admin` anymore — but worth a `sudo rm -rf` at some point rather than leaving it as permanent clutter.

**Real, decided scope item, built 2026-08-31 — see the new subsection immediately below for the full build.**

---

### Free/busy MCP tool (2026-08-31) — ✅ built and verified; one separate, related gap found and left open

Built to let the AI assistant check cross-calendar availability (e.g., "when is User1 busy this week") without ever seeing either private calendar's actual event content — only start/end busy blocks, never titles, locations, or descriptions. Confirmed necessary back on 2026-08-30: Radicale doesn't implement CalDAV's narrower `read-free-busy` privilege, so this needed a small, purpose-built tool rather than widening `assistant`'s existing access.

**New Radicale identity: `freebusy-reader`**, generated the same way as every other credential in this build (`htpasswd`, throwaway `httpd:alpine` container).

**Rights file additions**, appended to the existing structure:
```ini
[freebusy-principal]
user = freebusy-reader
collection = user1|user2
permissions = R

[freebusy-calendars]
user = freebusy-reader
collection = (user1|user2)/[^/]+
permissions = r
```
Deliberately excludes `family/calendar` entirely — that's already fully covered by `assistant`'s existing `calendar` tool, and including it here would be redundant, not a gap.

**A real, subtle, well-hidden bug found via this addition, worth remembering for any future Radicale rights work: uppercase and lowercase permission letters are genuinely different things, not a style choice.** Lowercase (`r`/`w`) governs reading/writing a collection's actual *contents*; uppercase (`R`/`W`) governs reading/writing a collection's *properties/listing* — the ability to `PROPFIND` and discover what's inside it at all, independent of reading the content itself. The first version of `[freebusy-principal]` used lowercase `r`, which correctly matched in Radicale's own rule trace (confirmed via temporarily enabling `[logging] level = debug` + `rights_rule_doesnt_match_on_debug = True` in the config, then re-running the failing request and reading the real, definitive rule-by-rule log — far more reliable than hand-tracing regex behavior, and worth remembering as the right tool for any future "why is this rule not matching" question) — yet access was still denied, because the actual request was a directory-listing `PROPFIND`, which needs the uppercase property-listing permission specifically. Fixed by changing that one rule to uppercase `R`, matching exactly how the already-proven-working `[principal]` rule uses uppercase `RW` for the same kind of access.

**The tool itself: `/data/Infra/mcpo/freebusy-minimal.py`**, deliberately designed to discover *whatever* calendars each person actually has under their own principal path, rather than assume a fixed name — so a future "work" calendar someone creates is picked up automatically, no reconfiguration needed. Genuine multi-bug debugging chain along the way, worth recording precisely:

1. **Tuple-unpacking mismatch** — assumed `caldav`'s `children()` method returns 2-element tuples (`url, type`); it returns 3. Fixed by taking just the first two elements defensively rather than guessing the exact right number.
2. **Unreliable date-range filtering against named-timezone events** — the `caldav` library's own `date_search()` convenience method silently failed to find a real, unambiguously-in-range event anchored to a `TZID=America/Chicago` timezone (confirmed directly by reading the real `.ics` file on disk). Rather than keep guessing at that library's internal query construction, switched to fetching *all* events and doing the actual overlap comparison in plain, directly-verifiable Python instead.
3. **A genuine, deceptive type-check bug** — checking `"calendar" not in child_type` where `child_type` is a list of full XML-namespaced strings (`'{urn:ietf:params:xml:ns:caldav}calendar'`) tests for an *exact* list-element match, not a substring — so it silently rejected every real calendar, every time, for a completely different reason than any of the auth/rights issues that came before it. Found only by adding real, verbose diagnostic output and looking at the actual raw values, not by guessing further. Fixed with `any("calendar" in t for t in child_type)`.
4. **A missing dependency the library needed but doesn't install automatically** — `caldav` 2.0+ dropped `vobject` as an automatic dependency; the library's own error message named the exact fix. Added `"vobject"` to the script's PEP 723 inline dependency list.

**Fast iteration technique used throughout this debugging, worth remembering:** rather than a full `mcpo` recreate cycle for every single change, `docker cp` a standalone diagnostic script directly into the already-running container and `docker exec -w /tmp ... uv run` it — genuinely fast, isolated feedback without touching the real compose-managed files until a fix is actually confirmed. A leftover copy of this diagnostic script remains at `/data/Infra/mcpo/debug-freebusy.py` on the host (never added to compose, so never mounted into the container) — harmless, but worth a cleanup pass eventually, same category as the orphaned `admin/` Radicale directory noted above.

**`mcpo` wiring:** new `freebusy` entry in `config.json` (same unquoted-heredoc pattern for real credential substitution), new volume mount in `compose/knowledge.yml`. Registered in Open WebUI at `https://pkos.<your-tailnet>.ts.net:8448/freebusy`, same Direct-connection path as every other tool.

**Fully verified, protocol level:** a direct request against the real, correctly-created test event (`user1`'s personal calendar, `20260831T070000` to `20260831T080000` America/Chicago) returned exactly the expected result — real start/end times, correct timezone offset, and critically, **no title, UID, or description anywhere in the output** — the actual privacy boundary this tool exists for, proven, not just assumed.

**Verified through real chat, and this is where a genuinely separate gap surfaced — resolved the following session, see below.** `llama3.1:8b` queried the tool with a wrong year (`2023` instead of `2026`) despite a `calculate_timestamp` call moments earlier correctly reporting the real current date. Switching to `qwen3:14b` didn't fabricate a wrong date, but surfaced something more informative: its own reasoning correctly identified that Open WebUI's native `calculate_timestamp` tool can only calculate dates in the *past* — there's no equivalent for a *future* date, which "the end of this week" genuinely requires. **This gap is now closed — see Section 3.5 below.**

---

## 3.5. Relative dates and calendar URL discovery — two real, structural fixes (2026-09-01)

Picking up the date-reasoning gap from the session above, plus a second, unrelated structural problem found while re-verifying combined tool usage (the original "filesystem + calendar in one chat" verification from Phase 5's original build, months earlier).

### Relative date support extended to the `calendar` tool

`freebusy-minimal.py`'s relative-date logic (`today`/`tomorrow`/`this_week`/`next_week`/`next_7_days`, Sunday–Saturday, computed in `America/Chicago`) was extracted into its own small, standalone, reusable tool — **`dateresolver-minimal.py`** — exposing one operation, `resolve_date_range`, with no calendar-specific dependencies at all (pure Python standard library, `datetime`/`zoneinfo`). This lets the third-party `calendar` tool (`caldav-mcp`, which can't be modified directly) benefit from the same real, tested date math, by having the model call `resolve_date_range` first and feed the result into `calendar`'s existing `start`/`end` parameters, rather than needing `calendar` itself to understand relative phrases.

**Fully verified, both at the protocol level (direct request, natural phrasing `"this week"`, correctly returned `2026-08-30` to `2026-09-05` — the real Sunday-through-Saturday range for the actual current date) and through real chat** — `qwen3:14b` correctly reached for `resolve_date_range` before attempting to use the resulting dates, unprompted.

### `family/calendar` genuinely undiscoverable via `list_calendars` — a structural gap, not a prompting one

Re-verifying "filesystem + calendar combined" (an item outstanding since the original Phase 5 build, before this session's full credential/rights rebuild) surfaced a real, separate problem: `calendar`'s own `list_calendars` function reliably returns empty for the `assistant` identity, even though `assistant` has full, working read/write access to `family/calendar`.

**Root cause, directly confirmed rather than assumed** — a standalone script authenticating as `assistant` and calling the `caldav` library's standard principal-based discovery method (`principal.calendars()`, the same mechanism `list_calendars` almost certainly uses internally) returned **zero results**, despite `assistant` demonstrably having working access to `family/calendar` via the separate `[shared]` rights rule. This is structural, not a bug: standard CalDAV discovery only finds calendars a principal *owns* under its own home path — never collections reached only through a cross-principal rights grant. This exactly mirrors the same limitation already discovered and worked around while building `freebusy-minimal.py` a session earlier (`freebusy-reader` needed explicit `[freebusy-principal]`/`[freebusy-calendars]` rules rather than relying on discovery). No amount of prompting or model quality can fix this — the information genuinely isn't reachable through that code path.

**Fix — `calendarurls-minimal.py`**, a third new small tool: a static lookup (currently just `{"family": "http://radicale:5232/family/calendar/"}`) exposing one operation, `get_calendar_urls`, with an explicit, direct instruction in its own description telling the model to use it instead of `calendar`'s `list_calendars` specifically for the family calendar, and why. This follows the same pattern that already proved reliable for `dateresolver` — clear, purpose-built tool descriptions have shown they steer model tool-selection behavior more reliably in this project's own testing than a fact placed in a longer system prompt would.

**Fully verified through real chat**: `qwen3:14b`'s own reasoning explicitly recognized `list_calendars` might not find the family calendar, correctly called `get_calendar_urls` instead, and received the real, correct URL back — confirming the fix works exactly as designed.

### A significant, demonstrated model-reliability finding — `llama3.1:8b` fabricates tool results with full confidence

While re-verifying combined tool usage, `llama3.1:8b` was directly caught fabricating a completely fictional result — reporting three fake project directories (`project1/`, `project2/`, `project3/`) and inventing unrelated shell-command instructions, when the real, raw tool output it had actually received was the single accurate line `[DIR] .git`. This wasn't a one-off: across several tests the same session, `llama3.1:8b` also fabricated calendar URLs outright (a nonexistent Google Calendar sharing link on one attempt, a placeholder `example.com` URL on another) rather than calling the correct discovery tool.

**By contrast, `qwen3:14b` was never caught fabricating a result in any of the same tests** — every failure it had was an honestly-reported real limitation (a missing capability, a real tool error), not an invented answer. Worth stating plainly as an operational finding, not just a testing footnote: **`llama3.1:8b`, while faster, has now demonstrated it will confidently invent plausible-looking results even when the correct data was right there in its own context. For anything where the accuracy of a reported result actually matters — not just tool *selection*, but whether the final answer can be trusted — `qwen3:14b` is the more reliable choice, despite the real speed cost.**

### `qwen3:14b` stall/partial-answer issue — ✅ root cause confirmed 2026-09-02, fix deliberately deferred pending hardware

A real, thorough diagnostic investigation, worth recording in full since the eventual answer wasn't where the first several checks looked.

**Ruled out, in order, with real evidence at each step:** Open WebUI's own logs showed nothing corresponding to the failure at all (only unrelated shutdown-related database errors from the nightly-restart routine). Ollama's standard logs were equally clean. Enabling full `OLLAMA_DEBUG=1` + `OLLAMA_DEBUG_LOG_REQUESTS=true` (both previously misconfigured — `OLLAMA_DEBUG` was set to the string `"DEBUG"`, which Ollama doesn't recognize as a valid value; it silently fell back to `INFO`. Confirmed and fixed to `"1"`, the correct boolean-style flag) still showed nothing — no memory, swap, or OOM-related log lines anywhere in the failure window, despite a direct search.

**A cleaner reproduction attempt, done properly, produced a genuinely different symptom than the original hard stall**: the full tool chain completed successfully this time, but the final answer entirely omitted the file-listing half of a two-part question, addressing only the calendar half. This looked consistent with "lost in the middle" — a known LLM tendency to weight recently-resolved information over earlier parts of a long exchange — and a follow-up test (the same two questions asked as two separate sequential messages instead of one compound one) did complete both correctly. But this result doesn't actually distinguish between that theory and the real cause found next, since splitting the question also means each half needs far less cumulative context on its own.

**The real, confirmed root cause: `ollama ps`**, not the logs. It showed `qwen3:14b` running with **`CONTEXT: 4096`** and **`29%/71% CPU/GPU`** — live, direct, undeniable evidence. Ollama automatically selects a model's runtime context window by available VRAM tier at load time (confirmed from its own earlier startup log: `msg="vram-based default context" total_vram="7.9 GiB" default_num_ctx=4096`) — this host's 8GB card falls in the lowest bracket, giving a hard 4,096-token ceiling regardless of `qwen3:14b`'s real architectural capability of 40,960. This was never an *event* that would show up in error logs — it's a static allocation decision made once at load time, which is exactly why extensive log searching across every layer found nothing. Real combined tool-calling exchanges in this project have exceeded 20,000 tokens; once genuinely past 4,096, older context is silently evicted to make room, fully and precisely explaining both the original hard stall and the later partial-answer symptom, without needing "lost in the middle" as a separate explanation at all.

**Deliberately not fixed via a context-window override.** A larger context window needs a proportionally larger KV cache in memory — which would push *more* of the model onto CPU, not less, making an already-slow model slower still in exchange for correctness, rather than solving the underlying constraint. **Real decision made instead: investigate adding a second GPU** to this host, addressing the VRAM ceiling directly without worsening CPU spillover — a genuinely different question from the single-card replacement path already scoped elsewhere in the master plan. See Section 11 of the master plan for the updated roadmap item; not yet researched.

---

This is the one I'd actually push back on a little. Every SSH MCP server in this space is a small, individually-maintained project (no official reference implementation at all), and what it grants — arbitrary remote command execution on whatever host the key points to — is a meaningfully bigger blast radius than the filesystem server (which is chrooted to specific directories) or git (chrooted to a repo). Combined with an LLM deciding what commands to send, that's a lot of trust in one place.

If it's genuinely needed: point it at a dedicated, low-privilege user on the target host (not root, not your main account), restrict what that user's key can run via a forced command in `authorized_keys` rather than a free shell, and treat it with at least as much caution as Hermes Agent's optional Docker-socket mount got in Phase 2b. If the actual use case is "let the AI restart a service on another box," a purpose-built, narrowly-scoped tool usually beats general SSH access.

---

## 5. `compose/.env` additions

Same file everything since Phase 2 has been going into — append, don't create a new one at the repo root.

```bash
MCPO_API_KEY=$(openssl rand -base64 32 | tr -d '\n')
RADICALE_PASSWORD=$(openssl rand -base64 24 | tr -d '\n')

cat >> compose/.env << EOF

# --- Phase 5: MCP / Automation ---
MCPO_API_KEY=${MCPO_API_KEY}

# --- Phase 5: Radicale (calendar, optional) ---
RADICALE_USER=admin
RADICALE_PASSWORD=${RADICALE_PASSWORD}
EOF
```

---

## 6. Wiring it up

**Directories, before bringing anything up** — same lesson as every earlier phase:
```bash
sudo mkdir -p /data/Infra/mcpo
sudo mkdir -p /data/Infra/radicale/config /data/Infra/radicale/data
```
(`/data/Storage/Projects` and `/data/Storage/Documents` should already exist from earlier phases — confirm rather than assume.)

**The git MCP server needs an actual initialized repository, not just an existing directory** — confirmed directly: pointing it at an empty, non-git folder fails immediately with `is not a valid Git repository`, which mcpo reports only as a generic "Connection closed" error, not the real cause. Fix once, before first bringing mcpo up:
```bash
cd /data/Storage/Projects
git init
git config user.email "you@yourdomain.local"
git config user.name "PKOS"
cd ~/pkos
```
The `git config` identity matters too, not just `git init` — a repo with no identity set fails the moment anything tries to actually commit through this server.

**Open WebUI:** Settings → **Integrations** (personal/Direct path — confirmed the reliable one; Admin Panel's equivalent has its own separate, unrelated issues) → Add Connection → OpenAPI, URL `https://pkos.<your-tailnet>.ts.net:8448/filesystem` (repeat per server: `/git`, `/calendar`, all through mcpo's Caddy route below, not the internal docker hostname — a browser can't resolve `mcpo:8000` directly). API key = `MCPO_API_KEY`.

**Open WebUI appears to cache a tool server's schema at registration time rather than refetching it live** — confirmed by watching an old schema still reach Ollama well after mcpo itself was already serving an updated one. If a tool server's underlying config changes, **remove the connection and re-add it** to force a fresh fetch, rather than assume an existing registration will pick up the change on its own.

**Before wiring anything into chat, also disable the native tool categories not in use** — Admin Panel → Settings → Admin → System → General → Features → **Memories, Notes, Calendar, Automations, User Status, Memory System Context** off (Knowledge left on). This is instance-wide, not per-chat, and is necessary background for why any of the tool-count notes elsewhere in this document matter at all — see the status banner.

**mcpo needs its own Caddy route**, since the Direct registration path above connects from the browser, not Open WebUI's backend, and a browser can't resolve internal docker hostnames:
```caddyfile
https://pkos.<your-tailnet>.ts.net:8448 {
    tls /certs/pkos.crt /certs/pkos.key
    reverse_proxy mcpo:8000
}
```
Then `docker compose -f compose/ai.yml -f compose/infrastructure.yml up -d --force-recreate caddy` to apply it.

---

## 7. Security notes

- `MCPO_API_KEY` gates every tool behind it — set it, don't run mcpo without one
- Filesystem MCP only sees the two directories actually bind-mounted into its container, not the whole `/data` tree — the scoping lives at the Docker level, not just the MCP server's own config, so a bug in the server itself can't escalate past what the container can see
- Radicale/calendar credentials and the mcpo API key all go in `compose/.env` — **except** the calendar credentials also need to exist a second time, in plaintext, inside `/data/Infra/mcpo/config.json` itself, since that file has no mechanism to reference `.env` (see Section 3's substitution gotcha). Same trust level as `.env`, just worth knowing the secret lives in two places, not one.

---

## 8. Verify

**Protocol level — confirmed working:**
- `http://mcpo:8000/filesystem/docs`, `/git/docs`, and `/calendar/docs` all load and show real, non-empty generated OpenAPI schemas
- mcpo's startup log shows `filesystem`, `git`, and `calendar` all under "Successfully connected to," nothing under "Failed to connect to" — **but don't stop at the log alone**: check each server's `openapi.json` actually has a non-zero `paths` count directly, since mcpo can report a stale "successfully connected" while silently serving an empty schema if a dependency fetch failed on a later restart (see the status banner)
- `http://mcpo:8000/filesystem/openapi.json` shows exactly 8 paths — `create_directory`, `edit_file`, `get_file_info`, `list_directory`, `move_file`, `read_text_file`, `search_files`, `write_file` — confirming the trimmed server, not the old 14-operation set
- `http://mcpo:8000/git/openapi.json` shows 12 real paths (`git_status`, `git_diff`, `git_commit`, `git_log`, etc.)
- `http://mcpo:8000/calendar/openapi.json` shows 10 real paths (5 documented event operations, 5 undocumented VTODO/task operations)
- A request to read/write outside the two mounted filesystem directories is refused — not by convention, but because the container genuinely can't see anything else

**Model-level, bypassing Open WebUI — confirmed working:** direct requests to Ollama's `/api/chat` with real `tools` fields populated produce genuine `tool_calls` responses with correct arguments, across filesystem (1/6/8-tool combinations), calendar (10 tools), and combined sets up to ~40 tools, on both `qwen3:14b` and `llama3.1:8b`.

**End-to-end through the real chat UI — ✅ confirmed for all three, individually and combined.** With the native tool categories disabled and genuinely fresh, verified-empty chat state confirmed before each test, real chat requests produced genuine `tool_calls` entries against the correct tool names, real results from the actual backends, and accurate responses built from those results:
- **Filesystem:** correctly listed a real directory, correctly asked for clarification on an earlier wrong-path guess rather than fabricating
- **Calendar:** correctly reported an empty calendar list honestly; correctly reported a genuine transient connection error rather than fabricating a result; worked identically when combined with filesystem in the same chat (~28 tools total)
- **Git:** correctly reported real repository status (`On branch master`, `No commits yet`) after fixing a `safe.directory` ownership mismatch (Section 2)

All verified by checking the raw chat record (`GET /api/v1/chats/{id}`), not just visible response text, since this investigation repeatedly found visually-convincing responses that turned out to be fabricated.

- Creating an event through chat shows up in Radicale — check via a CalDAV client, or Radicale's own web view at `https://pkos.<your-tailnet>.ts.net:8447`

