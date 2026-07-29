# Agentic Tests repository instructions

Follow the
[Portable Agent Authoring](https://github.com/jpbaking/portable-agent-authoring)
guides for every skill or harness change.

- Edit skills only under `.agents/skills/`.
- Regenerate `.claude/skills/` as byte-identical full-directory mirrors.
- Keep `.clinerules/workflows/` files as thin invocation shims; never copy a
  procedure into them.
- Preserve the safety boundary: Agentic Tests may edit agent-authored tests
  and their plans/configuration only as each skill explicitly allows.
- Update `AGENT-INSTALL.md`, README, and focused docs when discovery,
  invocation, or installation changes.
- Validate frontmatter, relative resource links, mirror equality, and shim
  coverage for all six skills.
