# Getting started

## Prerequisites

- An agent harness with Agent Skills support:
  [Antigravity CLI](https://antigravity.google/docs/skills),
  [Codex](https://learn.chatgpt.com/docs/build-skills),
  [Claude Code](https://code.claude.com/docs/en/slash-commands),
  [Gemini CLI](https://geminicli.com/docs/cli/skills/),
  [Cline](https://docs.cline.bot/customization/skills), or
  [OpenCode](https://opencode.ai/docs/skills/)
- A project that **builds cleanly** — the suite refuses to test broken code
- A test framework (Jest/Vitest, JUnit, pytest, GoogleTest, …). If missing, the skill will ask before installing one as a dev dependency
- Recommended: a git repository with a **clean working tree** — required by `agentic-refactor` and `agentic-mutation-check`, and checked by `agentic-unit-test`

## Installation

Installation is agent-guided only (no install scripts). Paste this into your coding agent:

```
Install Agentic Tests. Using git with my existing credentials (do not download
raw files or archives), clone https://github.com/AgentTooling/agentic-tests
at tag v4.0.1 with --depth 1 into a new temporary directory outside any
project. Then read AGENT-INSTALL.md from that clone and follow it exactly.
Merge with—never blindly overwrite—any existing files, ask me which harnesses
to install for, and report every file you created or changed.
```

This prompt pins release `v4.0.1` (cloned with `--branch v4.0.1`). To install
another release, change the tag; to track the default branch, drop
`at tag v4.0.1`. On a fork, mirror, or enterprise host, substitute the remote
you clone from.

**What the prompt does:** your agent clones this repository with your own git
credentials and executes [AGENT-INSTALL.md](../AGENT-INSTALL.md), the authoritative
install contract. It copies each skill from the authoritative `.agents/skills/`
tree into your **user-global** skill directories and writes nowhere else:
`~/.agents/skills/` (Codex, Gemini CLI, Cline, OpenCode), `~/.claude/skills/`
(Claude Code), and `~/.gemini/antigravity-cli/skills/` (Antigravity CLI).
There is no global rule. Nothing is added to your repos: the only per-project
footprint is the generated agent tests themselves, which are committed because
they are the safety net. The install is per-user; teammates install for
themselves. Re-run anytime to update; the contract also covers uninstall.

Ask the agent to use the relevant `agentic-*` skill. Host shortcuts are
optional, and every harness can activate a skill implicitly when your request
matches its description.

## Your first run

1. Commit or stash any pending changes (`git status` should be clean).
2. Ask your agent in portable wording:

   ```
   Use the agentic-unit-test skill on src/pricing.ts.
   ```

3. Answer the two questions (coverage metric, goal % + per-file/overall) — or skip them by passing everything inline:

   ```
   Use the agentic-unit-test skill on src/pricing.ts with branch coverage,
   a 90% per-file goal.
   ```

4. Watch the plan file `agentic-test-plan.md` appear at the repo root and
   tick over as each file completes. If the session dies, ask for the same
   skill again — it resumes from the plan.
5. Read the final report: goal MET/NOT MET, per-file coverage table, and anything the agent failed to test (with reasons).

Whole project instead of one file? Use `.` as the path, or just omit it and answer "whole project" when asked.

## What you'll have afterwards

- New test files next to your code (or in your test dir), clearly named: `pricing.agentic.spec.ts`, `PricingAgenticTest.java`, `test_agentic_pricing.py`, …
- `agentic-test-plan.md` — the run's plan/progress log. Keep it (it records
  the goal for the `agentic-coverage-report` skill) or delete it; it
  regenerates.
- **Zero changes** to your source code or your own tests. Verify: `git diff --stat` shows only new agent-test files and (possibly) test config.

## Next steps

- Prove the tests actually bite → [`agentic-mutation-check`](commands.md#agentic-mutation-check)
- Refactor with the net up → [`agentic-refactor`](commands.md#agentic-refactor)
- Understand the rules of the game → [Core concepts](concepts.md)
