# osaurus-setup

A working, tuned setup for **agentic coding with a local model** on Apple Silicon,
using [OpenCode](https://opencode.ai) as the agent and
[Osaurus](https://github.com/osaurus-ai/osaurus) as the local inference server.

## Contents

- **[osaurus-opencode-setup.md](./osaurus-opencode-setup.md)** — the full guide:
  which model to use, Osaurus server settings, the hard-won OpenCode parameters
  (and why each one matters), plus gotchas.
- **[opencode.jsonc](./opencode.jsonc)** — the OpenCode config referenced by the
  guide. Copy it to `~/.config/opencode/opencode.jsonc`.

## Quick start

1. Read **[osaurus-opencode-setup.md](./osaurus-opencode-setup.md)**.
2. Copy `opencode.jsonc` to `~/.config/opencode/opencode.jsonc`.
3. Set your own Osaurus API key: `opencode auth login` → pick the `osaurus`
   provider → paste your key. (No key is stored in this repo.)

> Tuned on a 64 GB Apple Silicon Mac — scale the model and context down if you
> have less RAM.
