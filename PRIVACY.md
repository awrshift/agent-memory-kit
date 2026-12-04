# Privacy

The kit collects nothing. It has no server, no account, no analytics and no telemetry, and no
hook in the plugin opens a network connection.

- **What it stores:** the memory you approve — `MEMORY.md`, handoffs, knowledge articles, rules —
  as plain files in your own repository, plus a session counter and logs in `.claude/state/`.
  They stay there until you delete them; nothing is copied anywhere else.
- **What it reads:** files in the repository you work in, and its `.claude/settings.json` when
  `/memory-kit:setup` runs. Results stay in your conversation.
- **What leaves your machine:** only what your agent already sends to its model provider as part
  of the session.

Details of every hook: [`plugins/memory-kit/README.md`](plugins/memory-kit/README.md#what-it-reads-writes-and-sends).
Questions: [open an issue](https://github.com/awrshift/agent-memory-kit/issues).
