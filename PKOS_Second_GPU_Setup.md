# PKOS — Second GPU (dual-GPU Ollama) Setup Notes

*Written 2026-10-11, from a live install-and-tuning session. Intended to be folded into the master plan (Section 7 compose starter, Section 11 GPU item, and a new changelog entry — see the end). Measured results are marked as measured; anything inferred is marked as inference.*

## 1. Status

Second GPU installed and working. Ollama sees both cards and `qwen3:14b` now runs 100% on GPU (previously 29%/71% CPU/GPU at 4096 context). The "only remaining open item" in the Section 11 GPU entry (exact PSU make/model) is moot in practice: the card powers on and runs under load. The PSU model is still unrecorded.

## 2. Hardware as installed

| | GPU 0 | GPU 1 |
|---|---|---|
| Card | GTX 1080 (Pascal, cc 6.1) | Gigabyte G1.Gaming Windforce GTX 970 (`GV-N970G1-GAMING-4GD`, Maxwell, cc 5.2) |
| Slot / PCI ID | `PCIEX16_1`, `0000:01:00.0` | `PCIEX16_2`, `0000:04:00.0` |
| VRAM seen by Ollama | 7.9 GiB | 3.9 GiB (the 970 has a slow 0.5 GB segment) |

- The GTX 970 needs one 6-pin and one 8-pin PCIe power connector (145 W TDP). A second 970 (MSI GTX 970 Gaming 4G, same needs) was not installed.
- Driver stays on the 580 branch (580.173.02), the last branch supporting both Maxwell and Pascal. Ollama's `cuda_v12` library supports cc 5.2 and 6.1; `cuda_v13` skips the 1080.
- After the install the host briefly lost its LAN link. It came back as `enp6s0`; the cause was not recorded.

## 3. Compose changes (`compose/ai.yml`, `ollama` service)

**The starter snippet in master-plan Section 7 has `count: 1`, which exposes only one GPU to the container. It must be `count: all`:**

```yaml
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    environment:
      OLLAMA_CONTEXT_LENGTH: "12288"
      OLLAMA_FLASH_ATTENTION: "true"
      OLLAMA_KV_CACHE_TYPE: "q8_0"
```

Verify with `docker logs --since 5m ollama | grep "inference compute"`: expect two lines (the 1080 as `CUDA0`, the 970 as `CUDA1`).

## 4. Model lineup (all measured on this machine)

| Model | Context | Layout | Generation speed | Notes |
|---|---|---|---|---|
| `hermes3-14k` (Modelfile variant of `hermes3:8b`, `num_ctx 14336`) | 14,336 | 1080 only | ~37 tok/s | Best speed at long context |
| `llama3.1:8b` (raw tag, uses the global 12288) | 12,288 | 1080 only | ~32 tok/s | See reliability caveat below |
| `qwen3-8k` (variant of `qwen3:14b`, `num_ctx 8192`) | 8,192 | split across both cards, 100% GPU | ~15 tok/s | Most trustworthy for tool results |
| raw `qwen3:14b` | 12,288 | split, ~7% CPU spill | ~6 tok/s | Don't use; use `qwen3-8k` |

Variants are made with a one-line Modelfile (`FROM <base>` + `PARAMETER num_ctx N`) and `ollama create`; no weights are duplicated.

## 5. Findings

- **Single-card limit (measured):** `hermes3` stays on the 1080 alone at 14,336 context and splits across both cards at 16,384+. Split runs generated at ~30 tok/s vs ~38.7 on one card, and prompt processing dropped from ~320 to ~78 tok/s, because the 970 is much slower.
- **q8_0 KV cache (measured):** halves cache memory (24,576 tokens: 3072 MiB at f16 vs 1632 MiB at q8_0) and flash attention loads fine on the 1080. It did not let `hermes3` fit on one card at 24k context (still split, 25 tok/s). It cost `hermes3-14k` about 4% speed (38.7 to 37.1 tok/s). It helped `qwen3` most: CPU spill at 12288 dropped from 18% to 7%, and `qwen3-8k` fits fully on GPU.
- **Inference (not confirmed):** Ollama appears to size the KV cache as f16 when deciding whether a model fits on one card, even with q8_0 set. The results above fit that pattern, so treat the context limits in the table as the real cutoffs rather than computing them.
- **Context limit:** raised from 4,096 (old VRAM-tier default) via `OLLAMA_CONTEXT_LENGTH` and per-model variants. The 20,000+ token tool-calling exchanges noted in Section 10.5 still exceed every limit above.

## 6. Operational rules learned

1. **Always run Compose with the full `-f` chain** (`ai`, `infrastructure`, `knowledge`, `monitoring`, `homepage`, `whisper`, `piper`). Running `compose/ai.yml` alone makes Compose try to recreate the shared `pkos-ai` network, which fails with "active endpoints" (about 20 containers attached). Nothing is damaged, but the targeted service can be left stopped. Use `up -d --force-recreate --no-deps <service>`; never `down`.
2. **Recreate `caddy` after any Tailscale restart** (full chain, `--no-deps`). Caddy shares Tailscale's network namespace; otherwise Tailscale logs `could not connect to local backend server at 127.0.0.1:443` and the tailnet UI is unreachable.
3. **Check GPU visibility with Ollama's own log lines, not `nvidia-smi`** (`nvidia-smi` is still a dummy package here; see the Pascal note in Phase 1). `nvidia-container-cli info` and `lspci | grep -iE "vga|nvidia"` are the host-side checks.
4. **Watch VRAM neighbors:** anything else using the 1080 (e.g. Whisper) can push the single-card variants onto the 970 and cut their speed. Check `ollama ps` and the `CUDA1` lines in `docker logs ollama`.
5. A typo in an Ollama env var (`OLLAMA_KV_CACHE_TRUE` instead of `_TYPE`) is silently ignored; confirm settings in the `server config` log line.

## 7. Corrections to existing docs

- **Master plan Section 7:** change `count: 1` to `count: all` (see Section 3 above).
- **Master plan Section 11, GPU item:** mark the second-GPU plan as done and the PSU item as moot (above).
- **`docs/01-architecture.md` (in the repo, lines 5-7)** lists three models. Update to the lineup in Section 4.
- **Model reliability caveat, from the master plan itself (v2.21, v2.41):** `llama3.1:8b` was repeatedly caught fabricating tool results; `qwen3:14b` never was; `hermes3:8b` once emitted a fake literal tool call. The architecture doc's "solid tool selection" note for llama conflicts with this. For tool-calling where accuracy matters, `qwen3-8k` is the trustworthy choice even at its smaller 8k context; `hermes3-14k` is the speed/long-context choice.

## 8. Suggested changelog entry for the master plan (v2.47)

*v2.47: Second GPU (Gigabyte GTX 970) installed alongside the GTX 1080 and verified. Root cause of "Ollama only sees one GPU" was `count: 1` in the compose GPU reservation (now `count: all`). `qwen3:14b` now runs 100% on GPU. Context raised from 4096 via a global 12288 default plus per-model variants; flash attention and a q8_0 KV cache enabled. Measured single-card limit for `hermes3` is 14,336 tokens; above that it splits onto the slower 970 and loses speed. Lessons: always use the full `-f` chain (single-file runs try to recreate the shared network), and recreate `caddy` after any Tailscale restart. See PKOS_Second_GPU_Setup.md for the full numbers.*
