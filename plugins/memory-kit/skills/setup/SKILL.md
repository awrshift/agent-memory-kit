---
name: setup
disable-model-invocation: true
description: Adopt the Memory Kit in THIS repository — scaffold the memory layers and the project folders, decide how the kit coexists with Claude Code's native auto memory, and decide whether secret files stay out of the conversation (`/memory-kit:setup adopt` after an install or upgrade sorts the kit's practices into take / adapt / skip). Use when the user says "/memory-kit:setup", "/memory-kit:setup adopt", "set up the memory kit", "adopt the kit here", "настрой кит", or when a session starts in a repo where the kit plugin is installed but no .claude/memory/MEMORY.md exists.
allowed-tools: Read, Glob, Grep
---

# /memory-kit:setup — adopt the kit in an existing repository

The plugin ships behaviour; the repository owns the state. This skill creates that state —
**always asking before the first write**, and never touching files the repo already has.

Running without a user who can answer (a headless or `-p` run)? Then "offer" means **skip and
report**: take the documented default where one exists, install nothing that the skill marks as
opt-in, and finish with a list of what was deliberately not installed and what question is still
open. Never invent a preference on the user's behalf and never present a skipped step as done.

## Step 0 — look before you write

Report in two lines what already exists: `.claude/memory/MEMORY.md`, `context/handoffs/`,
`knowledge/`, `projects/`, an existing documentation home (`docs/`, `doc/`, `documentation/`),
`.claude/settings.json`, `.gitignore`, env or key files at the root, and whether this repo already
holds work of its own — documents other than a bare README, or code (a real project) — or is
effectively empty (a fresh memory workspace). Content decides, not the folder names. Everything
after this is a proposal the user confirms once, not a sequence of prompts.

## Step 1 — the shared memory layers

These four are shared across every project in the repo. Create only what is missing, copying
from `${CLAUDE_PLUGIN_ROOT}/templates/`:

| Path | From | Purpose |
|---|---|---|
| `.claude/memory/MEMORY.md` | `templates/MEMORY-TEMPLATE.md` | the hot cache the hook injects every session |
| `context/handoffs/HANDOFF-TEMPLATE.md` | `templates/HANDOFF-TEMPLATE.md` | the per-session note format |
| `knowledge/index.md` | `templates/workspace/knowledge-index.md` | the catalog of deep memory |
| `knowledge/concepts/.gitkeep` | — | where promoted patterns land |
| `.claude/state/.gitkeep` | — | hook bookkeeping (gitignored) |

`.claude/rules/` is the fourth layer; it starts empty. A rule is written only when a pattern is
promoted on the user's yes, from `${CLAUDE_PLUGIN_ROOT}/templates/rule-template.md`.

## Step 1b — the project layer (`projects/<name>/`)

The layers above hold MEMORY. The work's own documents — tasks, research, decisions, client
materials — belong to a PROJECT, and the kit is multi-project by design: one folder per client or
product, so that a backlog and a decision ledger each describe exactly ONE thing. **This applies to
a repository with a single client or product too** — it simply has one project folder, named after
it. Without it, backlogs and notes have no home and scatter into the repo root.

Ask for the name(s), then create per project — nothing more:

| Path | From | Purpose |
|---|---|---|
| `projects/<name>/README.md` | `templates/workspace/project/README-TEMPLATE.md` | what it is + **the map of where its documents live** |
| `projects/<name>/BACKLOG.md` | `templates/workspace/project/BACKLOG-TEMPLATE.md` | tasks and their real status |

The rest of the project layer — `research/`, `decisions-log.md`, `materials/` — is **created on
first use by whoever produces the document**, never scaffolded upfront. An empty folder is not a
layer; it is a promise nobody kept.

**If the repository already has a documentation home**, do NOT move anything and do NOT propose a
migration. Fill the README's map table with the paths it already uses, written from the repo root
with a leading `/` so they can't be misread as project-relative. That table is the single home for
"where does a document go" — the defaults are a default, not a law, and a repo's own layout
outranks them.

The test for "already has one" is **committed content, not a folder**: a `docs/` (or `doc/`,
`documentation/`) holding at least one markdown file that a human wrote and the repo keeps. An
empty directory, or one holding only scaffolding you cannot attribute to anyone, does not count —
use the defaults. When the call is genuinely close, ASK; it decides where every future document
gets looked for, and it is cheap to ask once and expensive to split a repo's documents across two
homes.

Brand-new empty workspace, first time with the kit, and **exactly one project**? Offer
`templates/workspace/ONBOARDING-BACKLOG.md` as its backlog: five guided tasks for day one. With
two or more real projects on day one, skip it (a tutorial mixed into a client's backlog is noise,
and a third fake project to hold it is worse) and offer `/memory-kit:tour` instead.

## Step 2 — the auto-memory decision (ask, do not assume)

Claude Code has its own auto memory (`~/.claude/projects/<project>/memory/`, loaded every
session, written by Claude without asking). Running it alongside the kit means two writers and
two truths. Put the choice to the user in one question:

- **Kit owns memory (default).** Write `"autoMemoryEnabled": false` into `.claude/settings.json`
  (for a headless run, `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` does the same). You get dated
  entries, human-confirmed promotion, handoffs, and one file the user can read.
- **Both, side by side.** Leave auto memory on. It keeps writing its own index under
  `~/.claude/projects/<project>/memory/` (machine-local, outside the repo); the kit keeps the
  repo files and the ritual. Two writers, two truths — say so, and make the kit's `MEMORY.md`
  the one that counts for handoffs and promotion.

Do NOT point `autoMemoryDirectory` at the kit's `.claude/memory`: the setting only accepts an
absolute path or one starting with `~/` (so it cannot be committed portably), and Claude Code
would rewrite the kit's `MEMORY.md` in its own index format, overwriting the dated cache
(last verified 2026-09-02).

Whichever is chosen, say plainly which system now owns the file.

## Step 3 — secret files (offer only when the repo has them)

The kit's secrets guard hook already keeps private key files (`*.pem`, `id_rsa*`, `*.p12`) out of
the conversation: a read, an edit or a shell command that names one is refused. Env files are
NOT guarded by default.

If Step 0 found env files at the root (`.env`, `.env.local`, `.env.*.local`, `.env.development`,
`.env.production`, `.env.test`, `.env.staging`), offer ONE choice: guard them too, by writing
`"env": { "CMK_SECRETS_GUARD": "all" }` into `.claude/settings.json` (merged, diff shown first).
Then Claude no longer reads or edits those files; a process can still load them. Say the cost
plainly: the agent can no longer update that file for the user. `.env.example`, `.env.sample` and
`.env.template` are never guarded — they are meant to be read. `CMK_SECRETS_GUARD=off` turns the
guard off entirely; never suggest it unasked.

Prefer this to a `Read(./.env)` deny rule in permissions: a Read deny on env files can make Claude
Code ask on harmless shell commands in some repos. No env files at the root → skip this step and
say so in one line. Headless: write nothing, report the proposal.

## Step 4 — .gitignore

Append only the lines that are missing, each with its reason in one comment:

```gitignore
.claude/state/*
!.claude/state/.gitkeep
.claude/memory/MEMORY.md      # personal hot cache — commit deliberately if the team shares it
context/handoffs/*.md         # session notes; keep the template
!context/handoffs/HANDOFF-TEMPLATE.md
```

For a **team** repository — more than one person committing, or a shared remote anyone on the
team can push to — ask instead: shared memory (commit both) is often the point. Solo or private:
the defaults above. No git in this folder → skip the step.

## Step 5 — sort the kit's practices (`setup adopt`)

**`/memory-kit:setup adopt`** (the argument `adopt`, after an install or an upgrade) runs THIS step alone: skip every
other step. Walk `${CLAUDE_PLUGIN_ROOT}/reference/adoption.md` row by row, test each row's condition on this
repository (with the row's command where it gives one) — decide from the repository first and ask only what it
cannot show, once, in one message, each question with your default — and show the user ONE table: practice · take /
adapt / skip · the reason. Apply only what the user approves, by the rule in `adoption.md`; end with the took /
adapted / skipped report. A full setup offers this step, never runs it unasked. Headless: write nothing, report the
table.

## Step 6 — verify, then hand back

The files you just created were NOT in context when this session started, so nothing you can see
right now proves the injection works. Prove it the only honest way — run the hook yourself and
read what it would inject next time:

```bash
HOOK="${CLAUDE_PLUGIN_ROOT}/hooks/session-start.py"
# the variable expands in this skill's text, not in your shell — fall back to finding the file
[ -f "$HOOK" ] || HOOK=$(find ~/.claude/plugins -path '*memory-kit*' -name session-start.py | head -1)
CLAUDE_PLUGIN_ROOT="$(dirname "$(dirname "$HOOK")")" python3 "$HOOK" <<< '{"source":"startup"}'
```

1. The output must contain the working agreement AND a section holding your new `MEMORY.md`
   body. If it still shows the "not set up in this repository" pointer, the scaffold landed in
   the wrong place — say so; do not claim the kit is live.
2. Then, in an interactive session only, `/context` as a second check — it shows THIS session's
   opening injection, so a missing hot cache there is expected today and confirmed on the next
   start. In a headless run there is no `/context`; the hook output above is the whole proof.
3. Tell the user, in three lines: what was created, who owns memory now, and that
   `/memory-kit:close-session` is what they type at the end of the day. Offer `/memory-kit:tour`.

## What NOT to do

- Don't scaffold silently, and don't create the project subfolders (`research/`, `materials/`,
  …) upfront — they appear when something is actually written into them.
- Don't move a repository's existing `docs/` into `projects/`. Map it, never migrate it.
- Don't overwrite an existing `MEMORY.md`, `settings.json` or `.gitignore` — merge, and show
  the diff before writing.
- Don't invent layers. Memory is `MEMORY.md`, `context/handoffs/`, `knowledge/concepts/`,
  `.claude/rules/`; the work's documents live in `projects/<name>/`. That is the whole system.
- Don't declare success from the file listing alone. A file that exists, or a hook that reads it, does
  not prove its body reaches the model; the only proof is seeing it in context.
