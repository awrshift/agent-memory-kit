# Claude Memory Kit — Architecture

> The memory layers, the hooks, the skills, the caps and why each exists. Read after the plugin's
> `context/identity.md` for depth.

## The two invariants

1. **User only talks. Agent captures, proposes, writes.** If a design asks the user to periodically open and edit
   memory files, it is wrong by definition.
2. **Every entry is dated.** A dated line can show its age; an undated one always looks current.

## Layer map (what lives where)

The kit ships as ONE Claude Code plugin. The plugin owns behaviour (hooks, skills, templates); your repository owns
state (memory, handoffs, knowledge). Nothing is copied into `.claude/` except the state you agreed to in
`/memory-kit:setup`, and there is no `CLAUDE.md` block to paste — a plugin cannot ship `CLAUDE.md` or
`.claude/rules/`, so the working agreement is injected by the SessionStart hook and versioned with the plugin.

```
╔══════════════════════════════════════════════════════════════╗
║  SESSION ENTRY (injected by the plugin's session-start.py)   ║
║  ──────────────────────────────────────────────────────────  ║
║  1. context/identity.md — the working agreement (plugin)     ║
║  2. Memory nudges — ONLY when they fire                      ║
║       (the three MEMORY.md caps, session-headed blocks,      ║
║        stale file references)                                ║
║  3. Session stats — MEMORY.md size vs caps, projects,        ║
║       git state                                              ║
║  4. .claude/memory/MEMORY.md — THE HOT CACHE ITSELF          ║
║  5. context/handoffs/<newest>.md — "where we left off"       ║
║  6. knowledge/index.md — the catalog of deep memory          ║
║                                                              ║
║  Profiles: startup/clear/fork → all six · compact → what     ║
║  compaction dropped · resume → 2 + 3 only                    ║
╠══════════════════════════════════════════════════════════════╣
║  ALSO IN CONTEXT (loaded by Claude Code itself)              ║
║  ──────────────────────────────────────────────────────────  ║
║  CLAUDE.md                  — YOUR project's own, if any     ║
║  .claude/rules/*.md         — unconditional or `paths:`-     ║
║                               scoped project rules           ║
║  (+ every model-invoked skill's `description`)               ║
╠══════════════════════════════════════════════════════════════╣
║  ON-TRIGGER (loaded when relevant)                           ║
║  ──────────────────────────────────────────────────────────  ║
║  skills/<task>/SKILL.md     — body loads only when invoked   ║
║  reference/*.md             — depth, read on demand          ║
║  knowledge/concepts/*.md    — deep reference articles        ║
║  projects/<active>/         — that project's OWN documents:  ║
║      README.md (the map) · BACKLOG.md · what the work adds   ║
╠══════════════════════════════════════════════════════════════╣
║  HANDOFFS (only the newest is injected)                      ║
║  ──────────────────────────────────────────────────────────  ║
║  context/handoffs/<topic>-YYYY-MM-DD.md                      ║
║      — one note per closed session                           ║
╠══════════════════════════════════════════════════════════════╣
║  SKILLS (all namespaced /memory-kit:<name>)                  ║
║  ──────────────────────────────────────────────────────────  ║
║  close-session    end-of-session AUDIT ritual + handoff      ║
║  memory-audit     cap-trip surgery on the hot cache          ║
║  setup · tour     adopt the kit here · walkthrough           ║
║                   (both user-invoked only)                   ║
╚══════════════════════════════════════════════════════════════╝
```

![Memory layers: hot cache, handoffs, wiki and rules](../.github/assets/03-where-memory-lives.png)

## What each layer is FOR (and is NOT)

### context/identity.md (in the plugin) — the working agreement
**Is:** how the agent works with memory here — the two invariants, the layer map, the caps, what needs a "yes", and
the pointer to `reference/`, so depth that costs nothing until opened can be found. Injected at session start and
after compaction; versioned with the plugin.
**Is not:** your project's `CLAUDE.md`. That one is yours: stack, conventions, domain. The kit never writes to it.

### .claude/memory/MEMORY.md — hot cache
**Is:** a current-state header (at most 3 lines, replaced every close) followed by date-tagged one-liners captured
during sessions — each with the date it was seen, so that repetition on 3+ distinct dates becomes visible. Held under
three caps (below).
**Is not:** full session logs (those live in the handoffs). Not detailed articles.

### context/handoffs/*.md — session handoffs
**Is:** one short note per closed session, `<topic>-YYYY-MM-DD.md`, written at `/memory-kit:close-session` from
`HANDOFF-TEMPLATE.md`. The SessionStart hook injects the NEWEST one, so tomorrow's session opens already knowing where
you left off. An older handoff nothing live cites is deleted — git keeps the past.
**Is not:** a rolling file that gets overwritten (retired, see below). Not a chronicle stacked into MEMORY.md.

### .claude/rules/*.md — rules
**Is:** mechanical constraints. "Don't use X", "Always check Y". Short, checkable, optionally `paths:`-scoped so a
rule loads only where it applies.
**Is not:** advice. Not judgment heuristics. Not raw facts (those are concepts).

### knowledge/concepts/*.md — deep reference
**Is:** facts + rationale, topic-oriented, one article per settled topic, listed in `knowledge/index.md`.
**Is not:** a workflow (that is a skill or a rule). Not date-tagged short notes (that is MEMORY.md).

### skills/<task>/SKILL.md (in the plugin) — skills
**Is:** a repeatable workflow invoked as `/memory-kit:<task>`. Only the `description` of a model-invoked skill sits in
context; the body loads on invoke. `setup` and `tour` are user-invoked only, so not even their description is loaded.
**Is not:** knowledge or rules. "Do these steps" → skill. "Always X" → rule. "What is X" → concept.

### projects/<name>/ — the work's own documents
**Is:** what the work produces for ONE client or product, and the only layer that is not memory. `README.md` — what
the project is plus **the map of where its documents live**. `BACKLOG.md` — tasks and their honest status. Anything
else (a `decisions-log.md`, notes, materials the user drops in) appears on first use.
**Is not:** memory — a dated pattern never lands here. Not shared knowledge: something true across every client is a
`knowledge/concepts/` article. **When the repository already has a `docs/`,** it stays where it is: the map repoints
to it, and the kit moves nothing.

## Date-tagging convention (load-bearing)

| Layer | Date placement |
|---|---|
| `.claude/memory/MEMORY.md` | `[YYYY-MM-DD]` prefix on every entry |
| `context/handoffs/<topic>-YYYY-MM-DD.md` | date in the filename |
| `.claude/rules/*.md` | frontmatter `created:`, `last-reviewed:` |
| `knowledge/concepts/*.md` | frontmatter `updated:`, plus `[YYYY-MM-DD]` inline when appending |

Dates are what let the close ritual ask "did this come up on 3+ different days?" and what make a stale fact look
stale. ISO dates, local time zone, never relative ("yesterday"). An entry without a date is a bug: fix it before
continuing.

## Why three caps on MEMORY.md (line count alone lies)

`MEMORY.md` is a HOT CACHE, not an archive. The `session-start.py` hook checks **three independent caps** and prompts
an audit when any trips:

| Cap | Threshold | Catches |
|---|---|---|
| Line count | 180 lines | the obvious "too many entries" case |
| Byte size | 32 KB | dense content that stays under the line cap |
| Longest line | 3000 chars | a single giant "chronicle" line |

In real long-running use a MEMORY.md packed **51.5 KB into 152 lines** — under a 180-line cap, yet unreadable,
because content densified into ever-longer lines. The byte and longest-line caps catch what the line count cannot.

**Header discipline.** The top of `MEMORY.md` is the current state of work — 2-3 sentences, **replaced** at every
close, never a stack of "previous session" paragraphs. Per-session detail belongs in the handoff.

**Session-headed blocks.** The same chronicle can grow below the header as blocks headed by a session or a date
(`### s66 (2026-09-25) — …`, `## Findings [2026-05-04] — …`). The hook flags them — a nudge, never a block; a tag in
parentheses on a topic heading (`Engine track (s37, …)`) is provenance and left alone. `/memory-kit:memory-audit`
plans to at most ~60 % of the byte cap, because an audit that stops "just under" is undone within days.

## The promotion flow (pattern → law)

![Promotion: an observation, the same pattern on 3+ dates, your yes, then a knowledge article or a rule](../.github/assets/04-promotion-agent.png)

1. **Captured.** Something worth keeping comes up. The agent writes a date-tagged one-liner to `MEMORY.md` and says
   "saved". The user does nothing.
2. **Audited.** At the close, the agent reads the dated entries and looks for repetition: **did this pattern appear on
   3+ different dates?** It surfaces a few candidates, specific and dated.
3. **Promoted on "yes".** The agent writes a `knowledge/concepts/<topic>.md` article or a `.claude/rules/<name>.md`
   constraint, updates `knowledge/index.md`, and prunes the promoted raw lines — that is how memory stays under its
   caps.

3× repetition makes a CANDIDATE, not a rule. There is no background detector: an earlier staging layer plus a
detection script found nothing in practice, and the agent at the close, with the whole session in context, notices
patterns with intent.

## The audit ritual (mechanics of /memory-kit:close-session)

![How a session works: open, work, close with an audit and a handoff](../.github/assets/02-session-loop-agent.png)

1. **Capture** — this session's new patterns become dated one-liners in MEMORY.md.
2. **Audit** — the dated entries are read against `knowledge/concepts/` and `.claude/rules/`: what repeated on 3+
   dates, what contradicts an existing rule. 0-4 candidates go to the user in plain words; "yes" writes, "no" writes
   nothing.
3. **Refresh** — the MEMORY.md header is replaced with the current state.
4. **Handoff** — `HANDOFF-TEMPLATE.md` is copied to `context/handoffs/<topic>-YYYY-MM-DD.md` and filled. The next
   session opens with it.

The user never opens a file during the ritual.

## Many projects

![One operator, many projects: each folder keeps its own memory and rules](../.github/assets/08-one-operator-claude-code.png)

The split is **memory vs paperwork**. What the agent LEARNED (MEMORY.md, handoffs, knowledge, rules) is shared and
loaded every session; what the work PRODUCED lives in `projects/<name>/` and is read when the project is named. Say
"we're working on client-a" and the agent reads that folder. A project-scoped rule uses
`paths: [projects/client-a/**]`. Keeping one ledger or backlog per project matters: two clients interleaved in one
file make the ids collide and the status lie.

## Hooks (automatic, no user action)

Four hooks, declared in the plugin's `hooks/hooks.json` — nothing to wire in your settings.

- **session-start.py** — injects the working agreement, the nudges that fire, session stats, THE HOT CACHE ITSELF,
  the newest handoff and the knowledge index, with a profile per `source` (see the layer map). In a repository that
  never ran `/memory-kit:setup` it injects one pointer line and writes nothing — a plugin can be installed user-wide
  and must not scaffold uninvited. It runs `hooks/lib/stale-refs.py` to check that file paths mentioned in CLAUDE.md
  and MEMORY.md still exist: a stale belief that looks current is the commonest memory failure.
- **pre-compact.sh** — a MANUAL `/compact` waits until MEMORY.md is BOTH fresh AND inside all three caps. An AUTOMATIC
  compaction is never blocked: Claude Code would skip a proactive one, and on a context-limit recovery blocking fails
  the user's request. Over unsaved memory it writes `.claude/state/compact-unsaved`, and the next context
  (`source: compact`) opens with a loud "save memory now".
- **guard-secrets.py** — PreToolUse(Read|Edit|Write|Bash): blocks a read or write of a private key or certificate
  (`*.pem`, `id_rsa*`, `*.p12`) by a file tool, or by a shell command that names one in its argv, an inline script or
  a redirection, found by a shell-aware parser (`hooks/lib/cmdparse.py`). `CMK_SECRETS_GUARD=all` adds env files;
  `CMK_SECRETS_GUARD=off` turns it off. Why a hook and not a `Read` deny rule: a deny on env files makes Claude Code's
  static check ask on harmless commands in some repositories. An internal error becomes an explicit "ask", and
  `"onFailure": "block"` blocks the call when the hook crashes or times out.
- **session-end.sh** — one timestamp line, adopted repositories only. Plugin SessionEnd hooks share a 1.5-second
  budget, so the script stays well inside it.

State writes go through `hooks/lib/statefs.py` and `hooks/lib/state.sh`: never through a symlink, never outside the
project. Each hook's tests (`hooks/tests/`) run it through the exact command string in `hooks.json`.

### Injection in parts

Claude Code caps ONE hook's `additionalContext` at 10,000 characters; over it the model gets a file path and a short
preview, so a hook can print the hot cache and the model still never see it. `hooks.json` therefore runs the script
six times (`--part 1` … `--part 6`, in parallel); each run builds the same full text, packs it into parts of ≤ 9,500
characters at `#`/`##` section boundaries, and prints its own part under a «part N of K» header. Only part 1 writes
(state pruning, the session counter); parts 2–6 are read-only. More than six parts: part 6 tells the agent to read
MEMORY.md itself and run `/memory-kit:memory-audit`. Without `--part` the script prints the whole text at once.

**What the injection costs:** measured 2026-09-26 on three working repositories, 26,183 – 34,263 characters
(≈ 6.5–8.5k tokens) reach the model, in 3–4 parts. The caps are what make that a ceiling instead of a trend. For
comparison, Claude Code's own auto memory loads the first 200 lines or 25 KB of its index at every start (its docs,
read 2026-09-02).

## Privacy

No hook opens a network connection; there is no server, account or telemetry. The kit reads the repository you work
in and writes only in an adopted one: the memory layers and `.claude/state/`. The hot cache and handoffs are
gitignored by default; knowledge and rules are tracked, so keep the repository private or prune before publishing.
Claude Code sends what it reads, memory included, to the model, as with any file in the conversation. Details:
[`PRIVACY.md`](../PRIVACY.md).

## One host: Claude Code

The kit is a Claude Code plugin and nothing else. Every guarantee it makes — injection at session start, the
PreCompact block, the secrets guard — is a Claude Code hook, and the skills and `${CLAUDE_PLUGIN_ROOT}` paths follow
the Claude Code plugin format. The memory STATE is plain markdown in your repository, so any tool can read it; the
kit makes no promise about a tool it does not run in.

## What's NOT in the architecture (by design)

- **`context/next-session-prompt.md`** — a single rolling "where we left off" file; retired because a stale copy looks
  identical to a fresh one (one carried phantom "open" items for 35 days). Replaced by per-session handoffs, where the
  date in each name shows its age.
- **`daily/` + `/close-day`** — a per-day journal: days went unclosed and the record grew holes. Retired; the close
  ritual covers the same ground per session.
- **`experiences/` + `promote-patterns.py`** — a staging layer and a background 3×-detection script; replaced by the
  audit ritual.
- **`playbooks/`, `wisdom/`, `lessons/`, `knowledge/connections/`, `knowledge/meetings/`** — layers nobody filled, or
  synonyms of existing ones; collapsed into `knowledge/concepts/`.
- **Trigger keyword tables in CLAUDE.md** — Claude invokes skills from their `description`; no hand-kept routing.
- **Automatic rule generation** — rules are user-approved only, never auto-written.
- **Other hosts** — manifests for other agents were removed in 8.0: each enforced a different subset of the
  guarantees. Still in git history (tag `v7.3.0`).

## Related

- `README.md` — what the kit is and how to install it (repo root)
- `plugins/memory-kit/README.md` — every hook, limit and knob
- `plugins/memory-kit/context/identity.md` — what the agent is told every session
- `plugins/memory-kit/skills/close-session/SKILL.md` — the full end-of-session ritual
- `plugins/memory-kit/reference/` — adoption, doc governance, the decisions log
- `docs/CHANGELOG.md` — version history
- Anthropic docs: `code.claude.com/docs/en/skills`, `code.claude.com/docs/en/memory`, `code.claude.com/docs/en/hooks`
