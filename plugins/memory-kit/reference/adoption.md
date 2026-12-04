---
created: 2026-11-11
last-reviewed: 2026-12-04
---

# Adoption — what it means, how to start, what to take

> Read after an install or an upgrade of the kit. Installing the plugin changes nothing in a repository: the kit
> works in a repository only once that repository has adopted it. `/memory-kit:setup` adopts it; `/memory-kit:setup
> adopt` walks the practices table below with you.

**Applies when:** the kit was just installed or upgraded, a session start says the kit is not set up here, or the
user asks which of its practices this repository uses.

## What adopting means

A repository has adopted the kit when it holds `.claude/memory/MEMORY.md` or `context/handoffs/`. Until then the
SessionStart hook injects nothing but a short pointer to `/memory-kit:setup`, the PreCompact hook never blocks, and
the hooks write nothing. After it:

- the four memory layers live in the repository — the hot cache `.claude/memory/MEMORY.md`, session handoffs
  `context/handoffs/`, deep memory `knowledge/concepts/` with `knowledge/index.md`, hard rules `.claude/rules/`;
- each client or product has a folder `projects/<name>/` with a `README.md` (the map of where its documents live)
  and a `BACKLOG.md`;
- every session starts with the working agreement, the hot cache, the newest handoff and the knowledge index
  injected; every session ends with `/memory-kit:close-session`.

The repository owns these files; the plugin only reads and injects them. Uninstalling the plugin leaves them in
place as plain markdown.

## How to start

1. Run `/memory-kit:setup`. It looks first, proposes the whole scaffold in one message, and writes only after a
   yes — never over a file the repository already has. It also settles who owns memory (the kit or Claude Code's
   native auto memory) and, if the root holds env files, whether they stay out of the conversation.
2. Work as usual. Say what is worth keeping; the agent writes the dated line.
3. At the end of the day, `/memory-kit:close-session`. The next session opens with the handoff it leaves.
4. Optional: `/memory-kit:tour` walks the layers on your own files.

## The rule for the practices below

- **Decide from the repository first** — the command in the row, the files, the git history, the handoffs; ask
  the user only what the repository cannot show, once, in one message, each question with the default you would take.
- **The condition matches** → adopt the practice's «Take», set its «Adapt» to fit this repository.
- **The condition does not match** → skip it, and say so.
- **Never adopt in order to reorganise.**
- **A change to rules or settings** (`.claude/rules/`, `.claude/settings.json`, `CLAUDE.md`) is proposed to the
  user and written after a yes.
- **Report** what you took, adapted and skipped, with the reason for each skip.

## The table

A command in the condition cell is a quick test — its output is a hint, read it before you decide.

| Condition (testable on your repository) | Open | Strength | Take · Adapt |
|---|---|---|---|
| The kit keeps memory here (`ls .claude/memory/MEMORY.md`) | `skills/close-session/SKILL.md` step 1 | one project's practice | Take: grep the topic before adding a line; replace or merge, never stack · Adapt: nothing |
| Your sessions run long enough to near an automatic compaction (`/context` late in a session) | `skills/close-session/SKILL.md` «Also check» | one project's practice | Take: the close begins while there is room to finish it, with no context count · Adapt: your project's own session-length rule |
| More than one document tracks progress or the order of work | `reference/doc-governance.md` R1 | one project's practice | Take: what can be derived is not kept by hand; the order of work has one home · Adapt: which file is it |
| You delete, move or reorganise more than a handful of files | `reference/doc-governance.md` R3 | measured (one reorganisation) | Take: the change rewrites live references in the same change · Adapt: how you find them |
| Decisions about a project get made and later re-asked (`ls projects/*/decisions-log.md`) | `reference/decisions-log.md` | one project's practice | Take: one numbered ledger per project, lean enough to grep · Adapt: the soft cap |
| The same question is answered differently in two places (a price, a status, a name) | `reference/doc-governance.md` R2 | one project's practice | Take: change a fact → grep the old value and fix every copy in the same change · Adapt: nothing |
