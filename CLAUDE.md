# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Maintenance rules (read first)

- This file is the single source of truth for the plan. Update it in the **same change** as the work: tick a step, add a decision, or revise a phase. Never leave it describing something that is no longer true.
- Progress is tracked only by the `- [ ]` / `- [x]` checkboxes in the phases. The counter at the end of the file is derived from them. After ticking a box, recompute it: `grep -c '^- \[x\]' CLAUDE.md` (done) and `grep -c '^- \[[ x]\]' CLAUDE.md` (total). The `^` anchor matters: unanchored patterns also match this paragraph and over-count.
- Facts marked **(verify)** are from memory or were observed once. Re-check them against current docs before relying on them.

## Project direction

Build **Omni**, our own terminal coding agent in TypeScript, in the same category as Claude Code and OpenAI Codex CLI: an interactive and headless CLI that runs an agent loop in a chosen directory, edits files and runs commands, behind a permission gate. It is **not** an always-on assistant or messaging gateway, and it is **not** a wrapper around the Claude Agent SDK. We own the agent loop, tools, permissions, context management and checkpoints.

### Decided

- Language: TypeScript, strict, ESM. Node runtime.
- We write the agent loop and tools ourselves on top of a raw model API client, behind a `Provider` interface.
- Resource lifetimes use explicit resource management (see [Resource management](#resource-management-the-raii-equivalent)).
- Providers: Anthropic only in v1. `Provider` stays neutral; an OpenAI-compatible provider proves it in Phase 5.
- Repo layout: TypeScript lives in `ts/` beside `Package_project/`. Move it to the repo root at Phase 2 parity, when the Python package goes to a `legacy/` branch.
- Package: npm name `omni-cli`, license MIT. On 2026-12-11 `omni-cli` was unpublished but `omnicli` exists, and npm may reject names that differ only by punctuation **(verify with a dry-run publish in Phase 7)**. Fallback: a scoped name.
- Project memory: read `OMNI.md`, then `AGENTS.md`, then `CLAUDE.md`, first match wins.
- Runtime: Node 24 or later (`engines: ">=24"`), so `using` runs natively with no polyfill. Confirm Node 24 has `DisposableStack`, `AsyncDisposableStack` and `SuppressedError` when scaffolding **(verify)**.

## Starting point: legacy Python Omni (reference only)

`Package_project/` holds the current ~1,900-line Python app. It is a thin shell over `claude-agent-sdk`: the loop, tools, MCP and checkpointing live in the Claude Code subprocess, so almost none of it is reusable as an engine. What is worth porting, with its tests as the spec:

- **Approval gate** (`agent.make_approval_gate`): read-only tools auto-run only when the path, resolved against the session cwd, stays inside a workspace root (neutralises `../` and symlinks). Anything else prompts: approve / deny with reason / edit input as JSON / full payload / deny and stop.
- **Workspaces and trust** (`workspace_manage.py`): root plus extra dirs, saved and recent lists, trust asked before anything in the folder can run, and a drive root or home never remembered.
- **Config**: `~/.omni/config.json`, validated defensively (wrong types logged and ignored).
- **UI ideas**: one input box for tasks and approvals, diff and syntax previews, interrupt, busy indicator.

Legacy commands, from `Package_project/`: `pip install -e .[dev]`, then `pytest` (69 tests; collection fails with `ModuleNotFoundError` until installed). Single test: `pytest tests/test_Package.py::test_gate_deny_with_reason`. Naming in the legacy files is inconsistent (omni-cli / omni-unity / project-omni / "Unity Editor agent"); don't fix it piecemeal.

## Resource management (the RAII equivalent)

Rule: **every resource with a lifetime is owned through `using` / `await using`.** This is the closest TypeScript has to RAII (language feature since TS 5.2).

Resources here: child processes (Bash tool), MCP/stdio connections, HTTP/SSE streams, file handles, checkpoint snapshots and temp dirs, terminal raw mode / alt-screen, timers, event listeners, `AbortController`s.

Patterns:
- A class that owns something implements `[Symbol.asyncDispose]()` (or `[Symbol.dispose]()` if sync) and is created with `await using x = ...`. Disposal runs on return, throw and break, in reverse order of declaration.
- Compose with `AsyncDisposableStack`: `stack.use(...)`, `stack.adopt(handle, closeFn)`, `stack.defer(fn)`. Use `adopt` to wrap handles from libraries that predate this feature.
- Dispose must be idempotent, must not hang (bounded timeout, then force-kill), and should not throw. If both the body and dispose throw, JS wraps them in `SuppressedError`.
- Cancellation is separate from cleanup: pass an `AbortSignal` down; dispose aborts it, then awaits shutdown.
- Ownership: the caller of a factory owns the result. For anything dangerous to leak (processes, file edits), also expose a scoped `withX(fn)` helper.

Pitfalls to design around:
- It is opt-in: `const x = new Thing()` compiles and silently leaks. No lint rule enforces `using` **(verify before assuming one exists)**, so write tests that assert cleanup happened (process gone, listener removed, temp dir deleted).
- `FinalizationRegistry` is not a cleanup mechanism; at most use it to log a leak in dev.
- `await using` needs an `async` function; `using` is block-scoped only.

Toolchain, as observed on 2026-12-11 in this environment (verify when scaffolding): Node 22 cannot parse `using` natively; esbuild (0.28.2) lowers it for a `node22` target and the cleanup order is correct; Node 22 has `Symbol.dispose` / `Symbol.asyncDispose` but **not** `DisposableStack`, `AsyncDisposableStack` or `SuppressedError`. That is why the runtime decision is Node 24+; this sandbox's Node 22 can't run the built package, so install Node 24 before scaffolding. `tsconfig`: include `esnext.disposable` in `lib`. `npm` latest `typescript` was 7.0.2.

## Phases

Each phase lists goal, steps (checkboxes, the only progress record), recommendations and exit criteria. Do phases in order; do not start Phase 5 before Phases 1 to 4 ship.

### Phase 0: Decisions and spec

Goal: remove ambiguity before writing the new code.

- [x] 0.1 Answer the open decisions and record them under "Decided".
- [ ] 0.2 Scaffold the TS package: strict `tsconfig`, ESM, vitest, eslint, CI matrix on supported Node versions.
- [ ] 0.3 Port the legacy tests (gate, workspace, trust, config) to vitest as failing specs before porting the code.
- [ ] 0.4 Write the event model: the typed stream the loop emits (text delta, tool request, tool result, permission request, usage, error, done). The UI, headless mode and tests all consume only this.

Recommendations: keep the legacy Python package in place until Phase 2 parity, then move it to a `legacy/` branch. Define interfaces (`Provider`, `Tool`, `Engine`) before implementations.

Exit: CI is green on an empty package, and the ported specs fail for the right reasons.

### Phase 1: Core runtime (headless)

Goal: a working agent with no UI: `omni -p "task"`.

- [ ] 1.1 `Provider` interface plus an Anthropic implementation: streaming, tool-call parsing, usage, abort.
- [ ] 1.2 Agent loop: messages, tool-use turns, max turns, interrupt via `AbortSignal`, error and retry boundaries.
- [ ] 1.3 `Tool` interface: zod input schema, permission class (read / write / exec), output truncation, cancellation.
- [ ] 1.4 Tools: Read (line ranges), Glob, Grep (ripgrep), Write, Edit (exact-match replace, fail on ambiguity), Bash (timeout, output cap, process owned via `await using`).
- [ ] 1.5 Port the approval gate with its path-containment logic and tests; add permission modes (plan, accept-edits, default, bypass).
- [ ] 1.6 Headless CLI: `-p`, `--project`, `--add-dir`, `--max-turns`, plain and JSON output, exit codes.

Recommendations: path containment must resolve symlinks and `..` before comparing. Make Edit refuse non-unique matches rather than guess. Cap tool output sizes from day one; the context window is the scarcest resource.

Exit: completes a multi-file edit task end to end headlessly; gate tests pass; cleanup tests prove no leaked processes after interrupt.

### Phase 2: Interactive terminal UI

Goal: parity with legacy Omni's interactive experience.

- [ ] 2.1 Ink app driven only by the event stream: transcript, input box, busy indicator, scroll.
- [ ] 2.2 Approval overlay (approve / deny with reason / edit / full payload / stop) with diff and syntax previews.
- [ ] 2.3 Slash commands registry: `/model`, `/mode`, `/clear`, `/exit`, `/rewind` (stub until Phase 3), `/workspace`.
- [ ] 2.4 Workspaces, extra dirs, folder trust, and `~/.omni/config.json` (zod-validated, atomic writes).
- [ ] 2.5 Terminal lifecycle owned by `using`: raw mode and alt-screen restored on any exit, including crash and Ctrl-C.

Recommendations: the UI must not call the model or tools directly; it renders events and sends decisions. Test the UI with a fake engine and `node-pty` for a few E2E smoke tests.

Exit: every feature in the legacy README works in the new app; terminal is always restored.

### Phase 3: Reliability and sessions

Goal: long tasks that do not fall over.

- [ ] 3.1 Token accounting and tool-result truncation.
- [ ] 3.2 Auto-compaction: summarise old turns when nearing the window, keep recent turns and the plan.
- [ ] 3.3 Session persistence, `--resume` / `--continue`, transcript log.
- [ ] 3.4 Checkpoints: snapshot files before each edit, per user message; multi-step `/rewind` with a picker.
- [ ] 3.5 Project memory file loading and `/init`.
- [ ] 3.6 Retries with backoff, rate-limit handling, cost reporting per task.

Recommendations: store checkpoints as file snapshots keyed by message id, not git operations, so it works outside repos. Compaction needs tests with recorded transcripts.

Exit: a 100+ tool-call task completes; resume restores the conversation; rewind restores files exactly.

### Phase 4: Evals and prompt quality

Goal: make changes measurable.

- [ ] 4.1 Eval harness: fixed tasks in throwaway workspaces, automatic pass/fail checks, cost and turn counts.
- [ ] 4.2 Initial suite of 20 to 30 tasks (bug fix, refactor, multi-file feature, search-only, refusal/permission cases).
- [ ] 4.3 System prompt and tool descriptions v1, tuned against the suite.
- [ ] 4.4 CI job that runs a cheap subset and reports regressions.

Recommendations: change one thing at a time and record the score. Keep prompts in versioned files, not inline strings.

Exit: a baseline score is recorded here and CI flags regressions.

### Phase 5: Extensibility

Goal: Claude Code / Codex-class customisation.

- [ ] 5.1 MCP client (stdio and HTTP) with `/tools`, `/reconnect`, and per-server permissions.
- [ ] 5.2 Hooks (pre and post tool use) configured in JSON.
- [ ] 5.3 Custom slash commands and skills loaded from files.
- [ ] 5.4 Subagents: a Task tool running its own loop with its own context and tool subset.
- [ ] 5.5 Plan mode (read-only exploration then an approved plan).
- [ ] 5.6 Second provider (OpenAI-compatible) to prove the `Provider` abstraction.

Recommendations: treat MCP servers and hooks as code execution, so they are gated by folder trust. Subagent cleanup uses the same `await using` ownership as tools.

Exit: an MCP server, a hook and a subagent each have an E2E test.

### Phase 6: Safety and sandboxing

Goal: safe by default for unattended runs.

- [ ] 6.1 Permission rules: allow / deny lists by tool and pattern (e.g. `Bash(npm test:*)`), "always allow for session / project".
- [ ] 6.2 OS-level sandbox for Bash: bubblewrap on Linux, Seatbelt on macOS, with read-only / workspace-write / full-access levels like Codex's **(verify current Codex naming)**.
- [ ] 6.3 Network policy for the sandbox and for WebFetch.
- [ ] 6.4 Prompt-injection hardening: label untrusted tool output, never let it change permissions, redact secrets in logs.

Recommendations: the sandbox is the real boundary; the approval prompt is a UX layer on top. Test escapes (symlink, `..`, env, subprocess) explicitly.

Exit: a red-team test list passes in CI.

### Phase 7: Packaging and release

Goal: installable, cross-platform, documented.

- [ ] 7.1 Windows support (paths, shells, terminal) with CI on Windows and macOS.
- [ ] 7.2 npm packaging, bin entry, engines range, provenance, changesets.
- [ ] 7.3 Docs: README, config reference, permission model, tool reference.
- [ ] 7.4 Telemetry decision (default off, opt-in) and crash reporting policy.
- [ ] 7.5 v1.0 release and legacy Python package archived.

Exit: `npx omni` works on Linux, macOS and Windows.

## Risks

- Context management and prompt quality decide whether it feels good; budget for iteration in Phases 3 and 4.
- Security is ours now: path traversal, shell execution, MCP and hooks. Keep the gate tests as a permanent regression suite.
- Windows is easy to postpone and expensive to retrofit; keep path and shell code behind small modules from Phase 1.

## Milestone counter

Derived from the checkboxes above. Update after every tick.

| Phase | Done / Total |
|---|---|
| 0 Decisions and spec | 1 / 4 |
| 1 Core runtime | 0 / 6 |
| 2 Interactive UI | 0 / 5 |
| 3 Reliability and sessions | 0 / 6 |
| 4 Evals and prompts | 0 / 4 |
| 5 Extensibility | 0 / 6 |
| 6 Safety and sandboxing | 0 / 4 |
| 7 Packaging and release | 0 / 5 |

**Milestones complete: 1 / 40**
