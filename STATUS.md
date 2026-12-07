# local-ai: status

_Last updated: (date)_

Every agent reads this first and updates it at the end of every session. This file is how work
moves between devices: whatever machine you open next, it says where you left off.

## Current step
**v1-0 Secure base**: not started

## Next steps
- Machine: **Your PC**
- Start with the v1-0 prompt in `prompts/PROMPTS.md`, following `docs/setup/PC.md`.

## Last worked on
- (nothing yet)

## Open problems / decisions
- **2026-12-07 · Qwen upgrade on the Mac (approved in principle, tags/sizes not yet confirmed).**
  Candidates: `qwen3.8:27b-mlx` (~18 GB per search results; direct successor to `qwen3.6:27b-mlx`) and
  Qwen4-35B-A3B (MoE, released ~2026-12-03; the only MLX tag seen is `qwen4:35b-a3b-mlx-bf16`, likely far
  over the Mac's ~30 GB memory budget; `qwen4:35b-a3b-nvfp4` is the likely fit, size unconfirmed).
  The cloud session couldn't reach ollama.com, so nothing is verified. See the Mac runbook below.
- `qwen3.6:27b-mlx` stays until a replacement passes first load **and** the v1-1 eval, and the
  model-origin rule (vs `gemma4:31b-mlx`) is applied. Then ask before `ollama rm`.

## v1 checklist
### v1-0 Secure base [Your PC]
- [ ] NVIDIA driver updated; `nvidia-smi` shows your GPU memory
- [ ] WSL2 + Ubuntu; GPU visible inside WSL
- [ ] uv, Git, PowerShell 7, gh
- [ ] Claude Code installed and logged in on Your PC and Your Mac
- [ ] Repo in a **private** Git repository, cloned on each device
- [ ] gitleaks pre-commit hook on each device
- [ ] Tailscale on Your PC, Your Mac, phone; MFA on; deny-by-default policy tested; device approval on
- [ ] Ollama installed, bound to 127.0.0.1; models pulled with your OK; first load passed with no network
- [ ] Open WebUI running; admin created; sign-ups off; reachable only over Tailscale
- [ ] Verified: chat from Mac + phone; `bash services/tailscale/check-edge.sh` passes

### Your Mac: local models (optional)
- [ ] Ollama app: cloud off, localhost only (`check-mac.sh` passes)
- [ ] Per-app firewall (e.g. LuLu) blocks Ollama except during approved downloads
- [ ] Each model: `modelcheck.py verify` + `firstload-mac.sh` pass (incl. tool call)
- [ ] Open WebUI on the Mac (`start-mac.sh`), admin created

### v1-1 Bake-off + skill guides [Your PC + Your Mac]
- [ ] Refactor checks into `services/ollama/modelcheck.py` (pytest); `ruff` + `pytest` in CI
- [ ] Eval set (20–30 synthetic items, JSONL with answer keys) in `evals/sets/`
- [ ] Eval runner: rule checks + grader, tool-call reliability, Ollama version + digest stamped, results in SQLite, pytest-tested
- [ ] Every installed model run on both machines; `evals/results.db`, `logs/benchmarks.md` (SQL), README results table
- [ ] Primary + fast model chosen per machine
- [ ] Base skill per task type + per-model additions earned on held-out items
- [ ] Capability views (SQL) over the eval results
- [ ] `docs/releases/v1-1.md` case study + tagged public release

### v1-2 Gateway [Your PC]
- [ ] Keys stored in Credential Manager (you do this yourself)
- [ ] LiteLLM in Docker, pinned by digest; launcher passes keys via keyring
- [ ] Virtual keys + budgets per client; aliases; caps; provider-side limits set
- [ ] Open WebUI, goose, Cline → gateway; a call over the cap is refused
- [ ] OpenTelemetry traces → Langfuse + a local SQLite copy
- [ ] Claude eval adapter; Haiku + Opus on the eval sets; routing replay vs baselines
- [ ] Automatic routing stage 1: first-message classifier, role aliases, per-repo keys, secret scan
- [ ] Route badge + "try a stronger model" in Open WebUI

### v1-3 Handoff both ways + retrieval
- [ ] Handoff Packet schema + validator
- [ ] Synthetic policy KB indexed with embeddinggemma-2 (SQLite); `search_kb` tool; grounded-answer evals with citations
- [ ] `ask_local_model` MCP server (endpoint URL from config)
- [ ] `escalate_to_cloud` with the four-tier table, routed per task type
- [ ] Agents: Opus advisor + shadow advisor logging
- [ ] Automatic routing stage 2: per-turn routing, advisor tool, restart-on-failure backstop; coding evals; routing A/B
- [ ] Quality assurance: sampled audits, daily canary set, negative signals, automatic tier moves
- [ ] `delegate-to-local` skill
- [ ] Verified from Your Mac over Tailscale

### v1-4 Demo + ops [Your PC]
- [ ] Recorded end-to-end demo with a UI (TypeScript or Gradio); GPU benchmark report
- [ ] Business case: local vs Claude on the same tasks (accuracy, latency, $/task)
- [ ] Open WebUI + LiteLLM start at boot; PC power policy
- [ ] Backup of Open WebUI data, evals, skills + restore test

## Mac runbook: Qwen upgrade + qwen3.6 retirement [Your Mac]
1. On ollama.com, confirm each tag: size on disk, `tools` badge, license. Approve exact tag + size
   (memory rule: file + context + ~6 GB < ~30 GB). Check `df -h` for free disk.
2. LuLu: allow Ollama only for the download. `ollama pull <tag>`. Turn the rule back off.
3. `uv run services/ollama/modelcheck.py verify <tag>` and `... safeguards <tag>`.
4. `bash services/ollama/firstload-mac.sh <tag> 8192` (must pass all checks, incl. the tool call).
5. Add the model to `router/models.json`, run `uv run ops/docs.py`.
6. `uv run evals/run.py run --models <new-tag> qwen3.6:27b-mlx gemma4:31b-mlx`, then `compare`.
7. Only if the new model wins or ties qwen3.6 and the origin rule keeps it: confirm, then
   `ollama rm qwen3.6:27b-mlx`, remove it from `router/models.json`, rerun `ops/docs.py`, update skills.

## Session log
<!-- newest first: date · machine · what changed · verified? -->
- 2026-12-07 · cloud · Qwen upgrade planned (runbook above); nothing installed; ollama.com unreachable from cloud · not verified
