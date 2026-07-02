# Local AI Coding Stack — OpenCode + Osaurus (Apple Silicon)

A working, tuned setup for agentic coding with a local model. Tuned on a
**64 GB Apple Silicon Mac** — scale the model/context down if you have less RAM.

## Components
- **Osaurus** (Mac app) — local OpenAI-compatible inference server, **v0.21+**,
  serves at `http://127.0.0.1:1337/v1` (requires an API key).
- **OpenCode** CLI — the agent, **v1.17+**.

## Model — download in Osaurus
- **Primary (use this): `OsaurusAI/Qwen3.6-35B-A3B-optiq-4bit`** (~18 GB)
  https://huggingface.co/osaurusai/qwen3.6-35b-a3b-optiq-4bit
  Why: `a3b` MoE (only ~3B active → **fast**), 4-bit (~18 GB → **stays resident
  in 64 GB → no deadlock**), strong Qwen tool-calling. Measured ~**7× faster
  generation** than the dense 27B, same correctness/tool-use.
- Optional "second opinion": `OsaurusAI/Qwen3.6-27B-MXFP8-MTP` (~27 GB) — 8-bit,
  marginally higher quality but **dense → much slower** (~48 vs ~334 ch/s) and
  heavier. Use only for a hard problem the 4-bit fumbles.
- **AVOID on 64 GB:** `Qwen3.6-35B-A3B-MXFP8` (37.6 GB). It won't stay resident;
  tool-prefills disk-thrash into a deadlock, and only a full reboot recovers.
- Note: general models (LFM2, Gemma) **don't do agentic tool use** — they ask
  you for info instead of reading files. Use the Qwen models for a coding agent.

## Osaurus settings (Server → Settings — set in the UI, NOT the JSON files;
## the engine re-derives several of these on launch and reverts file edits)
- **Max Concurrent Sequences: 2** ← important. OpenCode fires 2 requests/turn
  (title-gen + build). On 1 slot they contend and stall; 2 fixes it.
- **Generation context: 32768** (per-turn window). Match OpenCode's
  `limit.context` to this.
- Cache per-session window cap: 65536 (fine to leave).
- Paged-KV cache: ON. Prefix cache: ON.
- Speculative decoding (MTP): either is fine — it was NOT the cause of any
  issue here. Leave on for speed.

## OpenCode setup
1. Put the included `opencode.jsonc` at `~/.config/opencode/opencode.jsonc`.
2. Set YOUR OWN Osaurus API key for the provider (don't copy mine):
   `opencode auth login` → pick the `osaurus` provider, paste your key.
3. Make sure the provider `baseURL` matches your Osaurus (`http://127.0.0.1:1337/v1`).

## The hard-won parameters (and why)
| Setting | Value | Why |
|---|---|---|
| default model | `qwen3.6-35b-a3b-optiq-4bit` | fits + fast + real tool use |
| `temperature` | **0.2** | low entropy → fewer runaway/degenerate generations. **Set in the model `options`, NOT the agent** — OpenCode drops agent-level temperature for openai-compatible providers (verified on the wire). |
| `top_p` | 0.9 | same |
| `max_tokens` (+ `limit.output`) | **2048** | bounds a runaway generation so it can't occupy the slot forever |
| `limit.context` | **32768** | match Osaurus generation context; small KV keeps the model resident (the big lever against the deadlock) |
| `tool_call` | **true** | advertise function-calling capability to OpenCode |
| `timeout` / `headerTimeout` / `chunkTimeout` | **120000 / 60000 / 25000** | a rare server-side stall (stream opens, no tokens) becomes a *resendable error* instead of an infinite TUI freeze; resend succeeds ~95% |
| Osaurus `maxConcurrentSequences` | **2** | kills the title-gen/build contention |

## Gotchas
- OpenCode's CLI flag is **`--format json`**, not `--mode json`.
- Osaurus re-derives engine settings (concurrency, MTP, context) on launch and
  overwrites hand-edits to its JSON config — change those in the **UI**.
- An Osaurus *app* restart does NOT clear macOS swap; only a full reboot does.
  If a too-big model has filled swap, reboot before expecting recovery.
- This is tuned for 64 GB. On 32 GB, drop to the 8B or a smaller 4-bit and
  lower context further.
