![Claude Memory Kit: built-in memory decides what to remember, this one asks](.github/assets/og-banner-claude-code.png)

# Claude Memory Kit

**Built-in memory decides what to remember. This one asks.**

A Claude Code plugin for one person running several clients and projects: it gives the agent a memory made of plain
text files in your own folder. Session two opens with *"you were on Nestlé, the client hates em-dashes, next step: the
Q3 deck"* — without you explaining anything again. The agent notes small facts as dated lines and tells you; nothing
becomes a rule or a knowledge article until you say yes. No database, no service, no API key.
An independent project, not made or endorsed by Anthropic.

[![Version](https://img.shields.io/github/v/release/awrshift/agent-memory-kit?label=version&color=CFEF4A&cacheSeconds=1800)](https://github.com/awrshift/agent-memory-kit/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-55503E?labelColor=55503E&color=55503E)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-CFEF4A)](#install)

**On this page:** [How it works](#how-it-works) · [Install](#install) ·
[Why not built-in memory](#why-not-the-built-in-memory) · [Many clients, one agent](#many-clients-one-agent) ·
[What is inside the plugin](#what-is-inside-the-plugin) · [What it creates in your folder](#what-it-creates-in-your-folder) ·
[Privacy and cost](#privacy-and-cost)

## How it works

![How it works: you talk, Claude Code writes plain files in your folder, hooks load them at the next start](.github/assets/01-system-map-claude-code.png)

1. **You talk.** "We're working on Nestlé." "The client hates em-dashes." You never open a memory file.
2. **The agent writes.** Something worth keeping becomes one dated line in `MEMORY.md`, and the agent tells you
   ("saved", with the line). The work itself — the backlog, notes, decisions — goes into that client's own folder,
   `projects/<client>/`.
3. **You close the day.** Say "we're done for today". The agent looks for patterns across dates ("you rejected
   em-dashes on four different days, make it a rule?"), writes what you approve, and leaves a handoff note.
4. **Tomorrow starts already knowing.** At the next session start a hook loads the memory, the newest handoff and the
   knowledge index. Nothing becomes a rule without your yes, and every line carries its date, so a stale fact looks stale.

![How a session works: open with memory injected, work while the agent saves dated lines, close with an audit and a handoff, and the next session opens with that note](.github/assets/02-session-loop-agent.png)

No slash commands in any of this. You talk, the skills trigger from what you said:

![Opening a session that already knows where the work stopped](.github/assets/demo-1-open-already-knowing.gif)

The whole session, uncut except for the model's thinking time: [68-second video](.github/assets/demo-full-session.mp4).

## Install

Inside the folder you work in, in Claude Code:

```shell
/plugin marketplace add awrshift/agent-memory-kit
/plugin install memory-kit@memory-kit
/memory-kit:setup
```

`setup` reads what the folder already has and **proposes before writing anything**; your `CLAUDE.md` stays yours.
Git is optional. To upgrade later: `claude plugin marketplace update memory-kit`, then
`claude plugin update memory-kit@memory-kit` (the full id is needed), and restart the session. Upgrades never touch
your files. In a folder that never ran `setup`, the hooks inject one pointer line and write nothing.

## Why not the built-in memory?

Claude Code ships its own auto memory, on by default. It is effortless, and it lives outside your folder.

| | Claude Code auto memory | Claude Memory Kit |
|---|---|---|
| Who decides what is remembered | the agent, silently | the agent proposes, **you approve** |
| Where it lives | `~/.claude/projects/`, on this machine only | **plain files in your folder** |
| Can you read it, diff it, fix a wrong belief | partly | **yes, it is text** |
| One memory per client | no | **yes**, `projects/<client>/` |
| Shared with a second machine or a colleague | no | **yes**, if you commit it |
| How staleness shows | it doesn't | **every line is dated**; caps force a prune |
| Cost at session start | up to 200 lines / 25 KB of its index (Claude Code docs, read 2026-09-02) | about 6.5–8.5k tokens on three working repositories (measured 2026-09-26), bounded by the caps, plus the skill descriptions |

Running both means two writers and two truths, so `setup` asks you to pick one.

This is the moment the table is about. "That's all for today, wrap up" — the close finds the pattern on four dates
and asks; the rule exists only after the yes:

![Closing the day: the agent finds a pattern on four dates and asks before it writes a rule](.github/assets/demo-3-wrap-up-this-one-asks.gif)

And the next morning, a new session, a plain question:

![The next morning: a new session answers from memory](.github/assets/demo-4-next-morning.gif)

## Many clients, one agent

The line is **memory vs paperwork**. What the agent *learned* is shared across everything you do: patterns,
knowledge, rules. What the work *produced* belongs to one client: `projects/<client>/` holds that client's map
(`README.md`) and backlog (`BACKLOG.md`), plus whatever the work adds later. Say "we're working on Nestlé" and the
agent reads that folder only. One folder per client, or one repository per client: both work.

![Multi-project context: say which client, the agent loads that folder; the memory, the knowledge and the rules apply across every project](.github/assets/05-multi-project-layer.png)

"Now IKEA" — the agent reads that client's folder, and a schedule change becomes a dated line without leaving the
conversation:

![Switching between two clients in one conversation](.github/assets/demo-2-two-clients.gif)

![One operator, many projects: install the plugin per folder, each folder keeps its own memory and rules](.github/assets/08-one-operator-claude-code.png)

## What is inside the plugin

A plugin install hides its file tree, so here is all of it.

![What is inside the plugin: four hooks and four skills](.github/assets/06-whats-inside.png)

### Hooks — run by themselves

Wired in `hooks/hooks.json`; nothing to add to your settings.

| Hook | When | What it does | Off-switch / knob |
|---|---|---|---|
| `session-start.py` | every session start (startup · clear · resume · compact · fork) | Loads the working agreement (`context/identity.md`), the nudges that fire (memory over its caps, blocks in memory headed by a session or a date, a path in memory that no longer exists), session stats, your `MEMORY.md`, the newest handoff and `knowledge/index.md`. After a compaction it gives back what compaction dropped; on `resume` only the nudges and stats. It runs as six parts (`--part 1` … `--part 6`), each under Claude Code's 10,000-character cap on one hook's context — over that cap the model would see only a short preview | `CMK_INJECT_BUDGET` (48000) · `CMK_MEMORY_LINE_CAP` (180) · `CMK_MEMORY_BYTE_CAP` (32768) · `CMK_MEMORY_MAXLINE_CAP` (3000) |
| `pre-compact.sh` | before the conversation is compacted | A manual `/compact` waits until memory was saved in the last 2 minutes and sits inside its caps. An automatic compaction is never blocked (that would fail your request); if it ran over unsaved memory, the next context opens with "save memory now" | none |
| `guard-secrets.py` | before a read, an edit, a write or a shell command | Keeps private keys and certificates (`*.pem`, `id_rsa*`, `*.p12`) out of the transcript, whether by a file tool, a shell command or a redirection. With `CMK_SECRETS_GUARD=all` it guards env files too (`.env`, `.env.local`, …; `.env.example` is never secret) | `CMK_SECRETS_GUARD=all` · `CMK_SECRETS_GUARD=off` |
| `session-end.sh` | when the session ends | Appends one timestamp line to `.claude/state/session-end.log`, nothing else | none |

The secrets guard blocks the action if it crashes or times out, instead of letting it through (Claude Code 2.1.295 or
later). Shared code in `hooks/lib/`: `cmdparse.py` (the shell-command parser the secrets guard reads commands with),
`stale-refs.py` (finds paths in memory that no longer exist), `statefs.py` and `state.sh` (write the kit's state files
safely: never through a symlink, never outside the project). Every limit in detail:
[`plugins/memory-kit/README.md`](plugins/memory-kit/README.md).

### Skills — you call them, or just say what you want

All are named `/memory-kit:<name>`. Until a skill runs, only its one-line description sits in the context.

| Skill | What it does |
|---|---|
| `close-session` | The end-of-day ritual: capture what is new, look for patterns on 3+ dates, promote on your yes, refresh the memory header, write the handoff. Also triggers from plain words ("we're done for today"). |
| `memory-audit` | When memory trips a cap: a table of moves (to the knowledge base, to a rule, or out) for your approval, then the moves. Also triggers from plain words ("audit memory"). |
| `setup` | Adopts the kit in this folder and settles how it coexists with Claude Code's own auto memory. You start it by typing `/memory-kit:setup`. |
| `tour` | A walkthrough of the kit on your own files. You start it by typing `/memory-kit:tour`. |

`setup` and `tour` are user-invoked only (`disable-model-invocation: true`): their descriptions stay out of the
context, and the agent never starts them on its own.

### Reference — depth, read only when needed

`reference/` costs nothing until opened.

| Doc | Read it when |
|---|---|
| `reference/adoption.md` | After an install or an upgrade: which of the kit's habits to take as is, adapt or skip in this folder |
| `reference/doc-governance.md` | Keeping documents true: one home per fact, dated status, stale documents deleted (git keeps the past) |
| `reference/decisions-log.md` | Recording a decision in a lean numbered ledger, one per project |

### Templates and the working agreement

Copied by `setup` or a skill when needed; none loads by itself.

- **Memory files:** `templates/MEMORY-TEMPLATE.md`, `templates/HANDOFF-TEMPLATE.md`,
  `templates/workspace/knowledge-index.md`.
- **Rules:** `templates/rule-template.md` — the shape of a good rule: one checkable always/never, scoped by `paths:`
  so it loads only where it applies.
- **Per project:** `templates/workspace/project/README-TEMPLATE.md` (the project's map) and `BACKLOG-TEMPLATE.md`.
- **First day:** `templates/workspace/ONBOARDING-BACKLOG.md` — a first day in five tasks.
- **The working agreement:** `context/identity.md`, injected at every session start. It is the kit's only always-on
  instruction text.

```
plugins/memory-kit/
├── hooks/        hooks.json · session-start.py · pre-compact.sh · guard-secrets.py · session-end.sh · lib/ · tests/
├── skills/       close-session · memory-audit · setup · tour
├── reference/    adoption.md · doc-governance.md · decisions-log.md
├── templates/    memory · rule · workspace · project
└── context/      identity.md
```

## What it creates in your folder

Only state, and only after `setup`:

```
your-folder/
├── .claude/memory/MEMORY.md     hot cache: dated one-liners, capped at 180 lines / 32 KB / 3000 chars a line
├── .claude/state/               session counter, logs (kit-owned)
├── context/handoffs/            one note per session; the newest is loaded at the next start
├── knowledge/                   index.md + concepts/: one article per settled topic, written after your yes
├── .claude/rules/               always / never, only what you promoted
└── projects/<client>/           each client's own documents: README (the map), BACKLOG, and what the work adds
```

![Memory layers: hot cache, handoffs, wiki and rules, all written by the agent](.github/assets/03-where-memory-lives.png)

A pattern's path: a dated line, then (seen on 3+ dates, with your yes) a knowledge article, then (stable and
mechanical) a rule. The raw lines are pruned once promoted, which is how memory stays under its caps.

![Promotion: an observation, the same pattern on 3+ dates, your yes, then a knowledge article or a rule](.github/assets/04-promotion-agent.png)

`setup` writes `.claude/settings.json` only after you approve the diff it shows (`"autoMemoryEnabled": false` if the
kit owns memory).

## Privacy and cost

- **The kit itself sends nothing.** No hook opens a network connection; all are readable Python or shell, standard
  library only. Claude Code sends what it reads, memory included, to the model, as with any file in the conversation.
- **Private by default.** The hot cache and handoffs are gitignored, so they stay local even if you push. The
  knowledge base and rules are tracked: keep the repository private or prune before publishing. Working from two
  machines? Say so at `setup` and the hot cache gets committed instead.
- **Forgot to close the session?** Nothing breaks: the next session still opens with your memory. You lose that
  session's handoff note and the pattern audit.
- **Cost at session start:** about 6.5–8.5k tokens on three working repositories (measured 2026-09-26), bounded by the
  memory caps, plus the skill descriptions. Skill bodies, `reference/` and templates cost nothing until used.

## Origin

Built and used daily by one operator since March 2026, across marketing, research and product work. Layers that
quietly rotted were retired — a daily journal, a rolling status file, a staging layer
([Architecture](docs/ARCHITECTURE.md), «What's NOT in the architecture»).

**Tell me how your first week went:** [open a note](https://github.com/awrshift/agent-memory-kit/issues/new?template=first-week.md).

[Architecture](docs/ARCHITECTURE.md) · [Changelog](docs/CHANGELOG.md) · [Contributing](docs/CONTRIBUTING.md) ·
[Privacy](PRIVACY.md) · [Security](SECURITY.md) ·
[Issues](https://github.com/awrshift/agent-memory-kit/issues) · MIT, see [LICENSE](LICENSE).
