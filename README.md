# offline-newsroom-shell-setup

Step-by-step guidance for students using **Google AI Edge Gallery** to set up, configure, test, and audit an offline, shell-only newsroom AI pipeline in **Termux** on ARM64 Android using `llama-cli` with `Llama-3.2-1B-Instruct.Q4_K_M.gguf`.

## How It Works

* **Guided setup in Google AI Edge Gallery:** Students use the skill in Gallery as an interactive step-by-step tutor to understand each stage, troubleshoot errors, and copy commands or scripts. Gallery does not execute Termux shell commands, edit `~/.bashrc`, or call `termux-api` directly.
* **Local execution in Termux:** Students paste and run the setup steps, scripts, and editorial commands (`headedit`, `storyedit`, `sumedit`, and audit tools) directly inside Termux on their ARM64 Android device.
* **Editorial and safety guardrails:** Designed around British English prompts, `[y/N]` human-in-the-loop approval before overwriting the clipboard, audit logging under `~/newsroom-ai/audit-logs/`, and practical resource settings for 4 GB RAM baselines.

## Repository Files

* `README.md`: Project overview, student learning model, and workflow notes.
* `SKILL.md`: Skill definition used to guide learners step-by-step through Termux setup, testing, and auditing.
