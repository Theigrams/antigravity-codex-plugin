---
name: codex
description: >-
  Delegate coding, debugging, research, or code-review tasks to the local OpenAI Codex CLI via the codex-worker subagent.
  Supports parallel multi-subagent runs, in-place thread resume via send_message, and selectable models (GPT-6.2 Sol, GPT-6.2 Astra, GPT-6.1 Terra, GPT-6 Luna).
  Use when the user runs /codex or asks to delegate work to Codex.
---

# Codex Worker (`/codex`)

Delegate tasks to the local OpenAI Codex CLI through the dedicated `codex-worker` subagent (`invoke_subagent`), keeping the main thread clean while letting the user inspect Codex's full live execution inside Antigravity's Subagent UI.

## Available Models & Smart Selection

Choose the model based on the task (always respecting an explicit user choice; default to **`gpt-6.2-sol`** in general cases):

| Display Name | Model ID | Alias | Intelligence | Cost | Speed | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GPT-6.2 Astra** | `gpt-6.2-astra` | `astra` | Highest | Highest | Standard | Hardest architectural design, subtle deep root-cause debugging, high-risk refactors, complex reasoning |
| **GPT-6.2 Sol** *(Default)* | `gpt-6.2-sol` | `sol` | Slightly below Astra | Very cheap | Standard | **General default** — best cost/performance for almost all coding, debugging, review, and research tasks |
| **GPT-6.1 Terra** | `gpt-6.1-terra` | `terra` | Much lower than Sol | Slightly cheaper than Sol | **Very fast** | Fast, well-specified directive/command execution, quick mechanical edits, latency-sensitive simple tasks |
| **GPT-6 Luna** | `gpt-6-luna` | `luna` | Lowest | **Negligible** | Slower than Terra | Non-urgent, simple/bulk background tasks where cost should be near-zero and latency doesn't matter |

Selection rules:
- If the user specifies a model (in flags or natural language), always honor it.
- Otherwise, default to **`gpt-6.2-sol`**.
- Escalate to **`gpt-6.2-astra`** only for genuinely hard, subtle, or high-stakes tasks.
- Use **`gpt-6.1-terra`** for fast, straightforward instruction execution where speed matters more than deep reasoning.
- Use **`gpt-6-luna`** only for simple, non-urgent tasks where minimizing cost is the primary goal.
- Any other explicit model ID is passed through unchanged. Reasoning effort (`--effort low|medium|high|xhigh|max|ultra`) is optional and defaults to `~/.codex/config.toml`.

## Supported Flags

`[--model <id|sol|astra|terra|luna>] [--effort <low|medium|high|xhigh|max|ultra>] [--read-only|--write] [--resume <id|codex://threads/<uuid>>|--resume-last|--fork <id|codex://threads/<uuid>>] [--worktree] [--cwd <dir>] <task>`

## Step 1: Parse Intent and Choose Model

- If the user explicitly names a model or effort (flag or natural language, e.g. "用 GPT-6.2 Astra" → `--model gpt-6.2-astra`, "用 GPT-6.2 Sol" → `--model gpt-6.2-sol`, "用 GPT-6.1 Terra" → `--model gpt-6.1-terra`, "用 GPT-6 Luna" → `--model gpt-6-luna`), pass it through.
- Otherwise pick the model using the **Available Models & Smart Selection** rules above (defaulting to **`gpt-6.2-sol`** for general tasks).
- **Reusing an external / interactive Codex session** (e.g. the user pastes a `codex://threads/<uuid>` link or a session ID from Codex Desktop/TUI or another conversation):
  - **Default to `--resume <id-or-uri>`** so work continues cleanly in the same thread without cluttering thread history with extra branches.
  - Use **`--fork <id-or-uri>`** ONLY when the user explicitly asks to fork / branch without modifying the original thread.
  - **Omit `--cwd`** unless the user explicitly specified a directory override — `run-codex.mjs` will automatically inherit the original session's `cwd`.
- For fresh runs (no `--resume` / `--fork`), determine workspace root from `--cwd <dir>` or the active workspace directory and always forward `--cwd "<workspace>"`.
- If the request is pure diagnosis, research, explanation, or code review without file edits, add `--read-only`. Otherwise default to `--write` (`workspace-write`). (You can start `--read-only` to inspect & explain a resumed thread, then upgrade to `--write` on follow-up via `send_message`.)
- If the user did not supply any task text, ask what Codex should do.

## Step 2: Launch, Resume, or Fork `codex-worker`

### A. Continuing an existing `codex-worker` in THIS conversation
- If this conversation already spawned a `codex-worker` subagent for this task/thread, call **`send_message`** to that exact subagent's `conversationId` instead of spawning a new one.
- `codex-worker` remembers its own `Codex session id` and will automatically continue it inside the **same Subagent UI card**.

### B. Starting a fresh thread, reusing an external session (`codex://threads/...`), or running multiple threads in parallel
- Call `invoke_subagent`:
  - `TypeName`: `"codex-worker"`
  - `Model`: `"flash_lite"`
  - `Role`: short descriptive label with the model so it is easy to identify in the Subagent UI, e.g. `Codex: Fix auth race (gpt-6.2-sol)` or `Codex: Resume thread 01a212d5 (gpt-6.2-sol)`
  - `Prompt`: include `--resume <id|uri>` (default when reusing an external session; or `--fork <id|uri>` only if explicitly requested) or `--cwd "<workspace>"` (for fresh runs), any resolved flags (`--model`, `--effort`, `--read-only`/`--write`, `--worktree`), and the user's task text.
- **Parallel subagents**: When a task splits cleanly into independent pieces (e.g. investigating two modules or implementing independent parts), you may invoke **multiple `codex-worker` subagents in parallel** in the same turn — each owns its own isolated Codex thread and Subagent UI card. If concurrent workers will edit files in the same repo, consider passing `Workspace: "share"` on `invoke_subagent` or `--worktree` to avoid edit collisions.

### C. Waiting Reactively
- Do NOT poll `manage_subagents` or sleep while `codex-worker` is running.
- Let Antigravity notify you automatically via Reactive Wakeup when the subagent finishes (you may tell the user briefly which subagent(s) were launched so they can open the Subagent UI card to watch progress live).

## Step 3: Digest and Explain to the User

- **Do NOT echo or paste Codex's raw output verbatim to the user.** Codex's raw output is often dense and hard to read directly, and the user can already inspect the full raw output and trace inside the `codex-worker` Subagent UI card.
- Instead, **thoroughly read and understand** what `codex-worker` returned, then explain the conclusions, key takeaways, or results to the user **in your own clear, natural words** — freely deciding what to highlight and how to organize your response for the current context.
- Keep technical accuracy for any file paths, line numbers, facts, or uncertainties you reference (and include the `Codex session id` when resuming the thread might be useful).
- If Codex ran a read-only review or analysis, do not auto-apply code fixes unless the user asks you to.
- If Codex failed or exited with an error, report the failure honestly instead of pretending it succeeded or silently substituting your own work.
