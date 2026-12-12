# Agentic Tests repository instructions

Follow the
[Portable Agent Authoring](https://github.com/AgentTooling/portable-agent-authoring)
guides — especially *Agent toolkit repositories* — for every skill or harness
change.

- Edit skills only under `.agents/skills/`.
- Regenerate `.claude/skills/` as byte-identical full-directory mirrors; never
  edit them independently.
- Keep run-time reference material in each skill's `references/` and
  templates in `assets/`; no skill may fetch this repository's files over raw
  HTTP.
- Preserve the safety boundary: Agentic Tests may edit agent-authored tests
  and their plans/configuration only as each skill explicitly allows.
- Update `AGENT-INSTALL.md`, `README.md`, and focused docs when discovery,
  invocation, or installation changes.
- Validate frontmatter, relative resource links, and mirror equality for all
  six skills.
- Dogfooding collision: with Agentic Tests installed globally, every harness
  also sees this repository's skills. Claude Code and Cline prefer the global
  copy (your edits seem to have no effect), Codex lists both, and Gemini CLI
  and OpenCode prefer the workspace copy. Test changes in a fresh session with
  the global copy temporarily removed or disabled.
