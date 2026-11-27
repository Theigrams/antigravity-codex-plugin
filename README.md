# Antigravity Codex Plugin (`codex-worker`)

A lightweight, native **Google Antigravity** plugin that delegates coding, debugging, review, and research tasks to your local **OpenAI Codex CLI** (`codex exec` / `codex exec resume`) through a thin forwarding subagent (`codex-worker`).

Designed specifically for Antigravity's native strengths — **no app-server broker, no job queue daemon, no timeout workarounds, and only 1 slash command (`/codex`)**.

## Why This Architecture?

Instead of porting Claude Code's heavy daemon/broker stack, this plugin leans directly on Antigravity's native primitives:

- **Native Subagent UI observability**: `codex-worker` streams `codex exec` output live into the Subagent UI card (reasoning summaries, shell commands, outputs, diffs, token usage) while keeping the main conversation clean.
- **Clean, truncation-proof presentation**: `run-codex.mjs` persists Codex's exact final answer via `codex exec -o` into `/tmp/codex-worker-outputs/` and prints `Final response file: <path>` alongside `Codex session id` at the end. Even when long Codex traces get middle-truncated by the terminal preview, `codex-worker` reads the complete `.md` file and outputs the full formatted reply directly in the Subagent UI (which Antigravity automatically delivers once to the main agent without duplicate `send_message` calls). The main agent then digests it and explains the outcome clearly in its own words.
- **1 Subagent ⇄ 1 Codex Thread (Parallel, Resume & Optional Fork)**:
  - Spawn multiple `codex-worker` subagents in parallel in one main conversation — each runs an independent Codex thread in its own Subagent UI card.
  - Reuse any interactive Codex Desktop/TUI session (`codex://threads/<uuid>` or bare UUID) via `--resume` by default — `run-codex.mjs` automatically strips the `codex://threads/` prefix and inherits the original session's `cwd`. Pass `--fork <id|uri>` only when you explicitly want to branch into a separate thread.
  - Follow up on an existing `codex-worker` via `send_message` — it automatically continues its own thread inside the **same Subagent UI card**.
  - Take over any thread in your terminal via `codex resume <session-id>`.
- **Zero polling, no 120s kill limit**: Long-running Codex tasks automatically transition into Antigravity background tasks and wake `codex-worker` via Reactive Wakeup on exit.

## Structure

```text
antigravity-codex-plugin/
├── plugin.json             # Antigravity plugin manifest
├── assets/logo.svg         # Plugin icon
├── agents/codex-worker.md  # Thin forwarding subagent (model: flash; tools: run_command, manage_task, read_file)
├── scripts/run-codex.mjs   # Zero-dependency Node wrapper around codex exec / resume
├── skills/codex/SKILL.md   # Single /codex slash command
└── rules/AGENTS.md         # Main-agent delegation, concurrency, resume, and result-handling rules
```

## Available Models & Smart Selection

By default, tasks use **`gpt-6.2-sol`**, and the agent/subagent selects an appropriate tier when the task clearly calls for it (explicit `--model` always wins):

| Display Name | Model ID | Alias | Positioning |
| :--- | :--- | :--- | :--- |
| **GPT-6.2 Astra** | `gpt-6.2-astra` | `astra` | Highest intelligence, most expensive — hardest architecture/debugging/high-stakes tasks |
| **GPT-6.2 Sol** *(Default)* | `gpt-6.2-sol` | `sol` | Slightly below Astra in intelligence, very cheap — best general-purpose default (`CODEX_WORKER_DEFAULT_MODEL` overrides) |
| **GPT-6.1 Terra** | `gpt-6.1-terra` | `terra` | Lower intelligence than Sol, slightly cheaper, **very fast** — straightforward command execution & quick edits |
| **GPT-6 Luna** | `gpt-6-luna` | `luna` | Lowest intelligence, **negligible cost**, slower than Terra — simple, non-urgent cost-sensitive tasks |

Any other explicit model ID is passed directly through to `codex exec -m <model>`. Pass `--model default` to defer to `~/.codex/config.toml`.

## Requirements

- [OpenAI Codex CLI](https://developers.openai.com/codex/cli/) installed and authenticated (`npm install -g @openai/codex && codex login`).
- Node.js 18+.

## Install

Copy or clone into Antigravity's global plugins directory (`~/.gemini/config/plugins/codex`):

```bash
git clone https://github.com/Theigrams/antigravity-codex-plugin.git ~/.gemini/config/plugins/codex
rm -rf ~/.gemini/config/plugins/codex/.git
```

Or validate with the Antigravity CLI:

```bash
agy plugin validate --strict ~/.gemini/config/plugins/codex
```

Antigravity automatically discovers `~/.gemini/config/plugins/codex/` — the `codex-worker` subagent and `/codex` slash command are available on the next turn.

## Usage Examples

### Natural language or `/codex`

```text
/codex investigate why the integration tests fail and apply the smallest safe fix
/codex --read-only review my uncommitted git changes for race conditions
/codex --model gpt-6-luna --effort low summarize how scripts/run-codex.mjs works
/codex --model sol --effort xhigh redesign the retry logic
/codex --worktree refactor the parser in an isolated git worktree
```

### Multiple parallel Codex threads

Simply ask the main agent to fan out across multiple `codex-worker` subagents in parallel:

```text
派两个 codex-worker 并行处理：一个用 GPT-6.1 Terra 排查认证模块 bug，另一个用 GPT-6 Luna 补全解析器单元测试。
```

### Resuming (or optionally forking) an existing Codex thread

- **From Codex Desktop / TUI (`codex://threads/<uuid>`)**: just paste the link in chat, e.g. `看看 codex://threads/01a212d5-...，了解当前情况，给我解释一下再接着干` — the plugin defaults to `--resume` and automatically inherits the original session's working directory. Explicitly mention `fork` (or pass `--fork`) if you want to branch without touching the original thread.
- **Same conversation follow-up**: just ask the main agent to continue with that worker (it sends a `send_message` to the idle `codex-worker`, continuing its own thread inside the same Subagent UI card).
- **In terminal**: `codex resume <session-id>`.

## License

MIT
