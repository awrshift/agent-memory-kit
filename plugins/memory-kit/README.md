# Claude Memory Kit (`memory-kit` plugin)

For one person running several clients and projects with Claude Code: memory as plain dated files in your own folder —
injected every session, size-capped, promoted to a knowledge article or a rule only on your yes — and a guard that
keeps private keys out of the transcript. An independent project, not made or endorsed by Anthropic.

```shell
/plugin marketplace add awrshift/agent-memory-kit
/plugin install memory-kit@memory-kit
/memory-kit:setup
```

Upgrading later — both steps, and the full `plugin@marketplace` id on the second one (the bare
name returns `Plugin "memory-kit" not found`):

```shell
claude plugin marketplace update memory-kit
claude plugin update memory-kit@memory-kit
```

## What it does at runtime

- **SessionStart — `session-start.py`** — injects the working agreement (`context/identity.md`), the memory nudges
  that fire (the three caps, blocks headed by a session or a date, a path in memory that no longer exists), session
  stats, **the hot cache itself**, the newest handoff (its opening-note section first) and the knowledge index.
  Profile depends on `source`: `startup` · `clear` · `fork` get everything; `compact` gets back exactly what
  compaction dropped, plus a loud "save memory now" when the compaction ran over unsaved memory; `resume` gets only the
  nudges and stats. Runs as `--part 1..6`, each under Claude Code's 10,000-character cap on one hook's context.
- **PreCompact — `pre-compact.sh`** — a manual `/compact` waits until `MEMORY.md` is fresh and inside its three caps
  (180 lines / 32 KB / 3000 chars per line). An automatic compaction is never blocked: Claude Code would fail the
  request (on a context-limit recovery) or skip the compaction.
- **PreToolUse(Read|Edit|Write|Bash) — `guard-secrets.py`** — blocks reading or writing `*.pem`, `id_rsa*`, `*.p12` —
  by the file tools or by a shell command, inline script or redirection; `source` / `.`, `cp`/`ln`/`mv`, `ls`, `test`,
  `git`, `rm` pass. Env files (`.env`, `.env.local`, `.env.*.local`, `.env.production` and the other `.env.*` variants)
  are guarded only with `CMK_SECRETS_GUARD=all` (then one literal `echo`/`printf` appending a line passes, and
  `.env.example` is never secret); `CMK_SECRETS_GUARD=off` turns the guard off.
- **SessionEnd — `session-end.sh`** — appends one timestamp line to `.claude/state/session-end.log` (Claude Code gives
  plugin SessionEnd hooks a 1.5-second budget).

The secrets guard carries `"onFailure": "block"` (Claude Code 2.1.295+; it first checks that `python3` actually runs,
so the macOS stub never blocks a session): a guard that crashes or times out blocks the call instead of letting it
through, and its own internal errors become an explicit "ask".

In a repository that never ran `/memory-kit:setup`, the hooks inject one pointer line and write
nothing.

## What it reads, writes and sends

- **Network: none.** No server, no telemetry, no package downloads: no hook in this folder opens a
  connection. Every one is readable Python or shell, standard library only.
- **Reads** the memory files of the repository you work in (below), and `.claude/settings.json`
  when `/memory-kit:setup` runs.
- **Writes** only in an adopted repository: the memory state below and `.claude/state/` (session
  counter, logs). `/memory-kit:setup` writes into `.claude/settings.json` only after you approve
  the diff it shows: `"autoMemoryEnabled": false` if you choose kit-owned memory; it never removes
  your own settings.
- **Blocks**, through the secrets guard above, which names its opt-out variable.

## Skills

| Skill | For |
|---|---|
| `close-session` | the end-of-session ritual: capture → audit for 3+-date repetition → promote on a yes → handoff; the close begins while there is room to finish it, with no context count; a memory line is merged into its topic at write time, never stacked |
| `memory-audit` | cap-trip surgery on the hot cache, by an approved move plan |
| `setup` · `tour` | adopt the kit here · walk through it on your own files |

`setup` and `tour` are **user-invoked only** (`disable-model-invocation: true`): their descriptions stay out of the
model's context in every turn, and you start them by typing `/memory-kit:<name>`. When another skill or a hook points
at one of them, the agent asks you to run it.

Depth that costs nothing until opened lives in `reference/`: `adoption.md` (what to take, adapt or skip after an
install or upgrade), `doc-governance.md` (one home per fact, stale documents deleted) and `decisions-log.md` (a lean
numbered ledger per project).

## State it owns in your repository

Shared memory: `.claude/memory/MEMORY.md` · `context/handoffs/` · `knowledge/` · `.claude/rules/`.
Per project: `projects/<name>/` — `README.md` (the map of where that project's documents live)
and `BACKLOG.md`; anything else, such as a `decisions-log.md`, appears on first use.

## Environment knobs

`CMK_INJECT_BUDGET` (48000) · `CMK_MEMORY_LINE_CAP` (180) · `CMK_MEMORY_BYTE_CAP` (32768) ·
`CMK_MEMORY_MAXLINE_CAP` (3000) · `CMK_SECRETS_GUARD=all|off`.

Architecture and rationale: the kit repository's
[`docs/ARCHITECTURE.md`](https://github.com/awrshift/agent-memory-kit/blob/main/docs/ARCHITECTURE.md).
