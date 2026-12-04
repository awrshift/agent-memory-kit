# Changelog

All notable changes to the kit are documented here. Breaking changes marked **BREAKING**.

<a id="v860"></a>

## [8.6.0] — 2026-12-04 — memory and the secrets guard

**BREAKING.** The plugin now covers memory only. Takes effect in a new session after `claude plugin update
memory-kit@memory-kit`.

- **Kept:** the four memory layers (hot cache, session handoffs, knowledge base, rules), per-project folders,
  the SessionStart / PreCompact / SessionEnd hooks, the secrets guard, and the skills `close-session`,
  `memory-audit`, `setup` and `tour`.
- **Removed:** every other skill and the plugin's agents; the git, test-file and zsh guards and the permission rails;
  the `scripts/` folder; the templates and reference files that served them. Files that `/memory-kit:setup` copied
  into your repository earlier stay yours and keep working as plain files; nothing is deleted from your repository.
- **Secrets guard:** default guards key files only (`*.pem`, `id_rsa*`, `*.p12`); `CMK_SECRETS_GUARD=all` adds env
  files, `CMK_SECRETS_GUARD=off` turns it off.

Earlier versions are available as git tags.
