---
name: offline-newsroom-shell-setup
description: Set up, configure, test, and audit an offline, shell-only newsroom AI pipeline in Termux on ARM64 Android using llama-cli with Llama-3.2-1B-Instruct.Q4_K_M.gguf, British English editorial prompts, audit logging, and [y/N] human-in-the-loop clipboard approval. Use when deploying, running, testing, or auditing offline headlines, story copy-editing, or summarisation workflows on Android.
---

# offline-newsroom-shell-setup

## Summary

Deploy, configure, test, and audit a shell-only offline newsroom AI workflow (`headedit`, `storyedit`, `sumedit`) in Termux on ARM64 Android using `llama.cpp` (`llama-cli`), `Llama-3.2-1B-Instruct.Q4_K_M.gguf`, and `termux-api` with human-in-the-loop clipboard gating. Repository: `https://github.com/mallickm3/offline-newsroom-shell-setup` (raw file URL on `main` branch: `https://raw.githubusercontent.com/mallickm3/offline-newsroom-shell-setup/main/SKILL.md`).

## When to Use

* Setting up an offline shell-only newsroom AI pipeline on Android via Termux without a background HTTP server or browser UI.
* Creating or updating British English newsroom prompt templates (`system.txt`, `headlines.txt`, `rewrite.txt`, `summarise.txt`).
* Adding or refining human-in-the-loop `[y/N]` approval gates and audit logging around `llama-cli` and `termux-clipboard-get` / `termux-clipboard-set`.
* Generating an automated Termux installation script, offline smoke-test procedure, or system audit and backup steps for low-memory ARM64 devices (4 GB RAM baseline).

## Steps

1. **Verify prerequisites and storage access**: Confirm an ARM64 (`aarch64`) Android device with Termux and the Termux:API companion app installed, update packages (`pkg update && pkg upgrade -y`), install `python`, `git`, `clang`, `cmake`, `curl`, `wget`, `nano`, and `termux-api`, and run `termux-setup-storage` so `/storage/emulated/0/Download` can be accessed.

2. **Create workspace directories and stage the GGUF model**: Create `~/newsroom-ai/{models,prompts,audit-logs,scripts}` and copy `Llama-3.2-1B-Instruct.Q4_K_M.gguf` into `~/newsroom-ai/models/`.

3. **Build and verify `llama-cli`**: Clone `llama.cpp` into `~/llama.cpp` if not already present, build the `llama-cli` target with `cmake -B ~/llama.cpp/build -S ~/llama.cpp -DGGML_NATIVE=ON` and `cmake --build ~/llama.cpp/build --config Release -j 4 --target llama-cli`, and run a short dry run to confirm binary execution.

4. **Write British English newsroom prompts**: Create `~/newsroom-ai/prompts/system.txt`, `headlines.txt`, `rewrite.txt`, and `summarise.txt` enforcing strict British English spelling, zero external facts or fabricated names/figures/quotes, and clean output without conversational filler.

5. **Configure human-in-the-loop shell functions in `~/.bashrc`**: Define `_newsroom_run` and aliases (`headedit`, `storyedit`, `sumedit`, `newsroom-audit`) using 4 GB-safe flags (`-c 2048`, `-t 4`, `--temp 0.2`, `--repeat-penalty 1.1`, `-n 512`, `--no-display-prompt`). Read source text from `termux-clipboard-get`, print the draft with a fact-checking reminder, prompt `[y/N]` before calling `termux-clipboard-set`, keep the original clipboard text on rejection or non-`y` input, and log every run with source and output text to `~/newsroom-ai/audit-logs/`.

6. **Provide an idempotent installer, offline smoke test, and audit/backup steps**: Package setup into a re-runnable installer script (`~/install-offline-newsroom.sh`) with start/end markers in `~/.bashrc`, test all commands with Wi-Fi and mobile data disabled (testing both rejection and approval paths), and include `~/newsroom-ai/scripts/newsroom-audit.sh` plus a `tar` backup excluding large `.gguf` weights.

## Gotchas

* **Silent clipboard overwrites**: Never write AI output to the clipboard before explicit `[y/N]` human approval; default to rejection so unverified names, figures, dates, or quotes do not slip into news copy.
* **Memory pressure on 4 GB RAM devices**: Avoid background servers, heavy browser tabs, or oversized context windows; keep `-c 2048` and `-n 512` (or lower `-n` for long stories) to reduce Android out-of-memory kills.
* **Android permission boundaries**: Shell scripts cannot grant runtime storage or Termux:API clipboard permissions automatically; verify `termux-setup-storage` and Termux:API clipboard access in Android settings if `termux-clipboard-get` fails.
* **Duplicate `~/.bashrc` blocks**: Wrap managed shell additions between clear begin/end markers and strip existing marked blocks before appending on re-runs.
