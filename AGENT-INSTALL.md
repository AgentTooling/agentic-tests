# Agentic Tests — agent-guided install

You are an AI coding agent installing Agentic Tests. Follow these steps
exactly. This procedure is merge-aware — it never blindly overwrites files
the user already owns — and it is the only install path; there are no
install scripts.

Agentic Tests is a **user-global** toolkit: its skills install once per user
into each harness's global discovery paths. Nothing is installed into
projects — the per-project footprint is the generated agent-test files the
skills produce during use (`*.agentic.spec.*`, …), which are the project's
safety net and **belong in version control** (never gitignore them).
Project-level adapter install is an explicit opt-in (see the last section).

Source repository: `https://github.com/jpbaking/agentic-tests`. If the user
named a fork or tag, substitute it below.

## 1. Acquire the sources

Obtain the sources in a temporary directory (never inside a project):

- `git clone --depth 1 https://github.com/jpbaking/agentic-tests <tmp>/agentic-tests`
  (add `--branch <tag>` for a pinned tag), or
- download and extract `https://github.com/jpbaking/agentic-tests/archive/refs/heads/main.zip`
  (or the tarball `https://codeload.github.com/jpbaking/agentic-tests/tar.gz/main`), or
- `gh repo clone jpbaking/agentic-tests <tmp>/agentic-tests`.

Copy from this staging directory below; delete it when done.

## 2. Survey before writing

Check for same-named `agentic-*` skills in the global directories listed
below and, if you are inside a project, under its `.agents/skills/`,
`.claude/skills/`, `.cline/skills/`, `.clinerules/skills/`, and
`.pi/skills/`, plus `.clinerules/workflows/agentic-*.md` files. A current
thin shim is expected after a project-level install; report any older file
that contains a copied procedure instead of delegating to the matching skill.
A project-level skill with the same name can shadow or duplicate the global
install.

Confirm which of Antigravity CLI, Codex, Claude Code, Cline, and Pi the user
wants. Do not infer consent from a detected configuration directory.

## 3. Install the skills (byte-identical copies)

For each skill directory:

- `agentic-unit-test` (includes its `docs/` recipes and templates)
- `agentic-mutation-check`
- `agentic-refactor`
- `agentic-test-update`
- `agentic-coverage-report`
- `agentic-test-clean`

copy the whole directory from `.agents/skills/<name>/` (replacing any
existing same-named directory so retired resources cannot linger) to each
selected harness's global skills directory:

| Harness | Destination |
| --- | --- |
| Antigravity CLI (`agy`) | `~/.gemini/antigravity-cli/skills/<name>/` |
| Codex | `~/.agents/skills/<name>/` |
| Claude Code | `~/.claude/skills/<name>/` |
| Cline | `~/.cline/skills/<name>/` |
| Pi | `~/.agents/skills/<name>/` |

Codex and Pi share one physical `~/.agents/skills/` copy. If both are
selected, install it once.

All copies must be byte-identical across harnesses. Never touch other
skills.

## 4. Validate and report

1. Verify every installed `agentic-*` directory is byte-identical across the
   selected destinations and to the canonical source, and that each
   `SKILL.md` frontmatter `name` matches its directory.
2. Remove the temporary staging directory.
3. Report every file created, changed, or intentionally left alone, plus
   collisions and divergent legacy workflow files from step 2 (suggest
   replacing a copied-procedure workflow with the current thin shim, or
   deleting old gitignored project adapters, only with user approval).
4. Tell the user the entry point: ask their agent to use the
   `agentic-unit-test` skill (then `agentic-mutation-check`,
   `agentic-refactor`, and the rest as needed). Codex: `$` mention;
   Antigravity CLI and Claude Code: `/agentic-unit-test`; Cline:
   `/agentic-unit-test` or the project shim `/agentic-unit-test.md`; Pi:
   `/skill:agentic-unit-test` when skill commands are enabled. Remind them the
   generated agent-test files are committed project files.

## Project-level adapter install (opt-in only)

Only on explicit user request: copy the six skill directories to the
project's `.agents/skills/` and `.claude/skills/` (byte-identical), and
copy the six thin invocation shims from `.clinerules/workflows/` into the
same project path. Optionally merge this section into the project's
`AGENTS.md` (create it with
a `# Project rules` heading if missing; leave it if it already mentions
`agentic-unit-test`; preserve all existing content):

> ## Agentic Tests
>
> This project uses the Agentic Tests skill suite (agentic-unit-test,
> agentic-mutation-check, agentic-refactor, agentic-test-update,
> agentic-coverage-report, agentic-test-clean): use the matching skill when
> its description applies, and never edit main code or user-written tests
> while doing test work. If the skills are not available, they are an
> optional user-global install — offer to install them from
> https://github.com/jpbaking/agentic-tests and proceed only if the user
> agrees.

For `CLAUDE.md`: if missing, create it containing only `@AGENTS.md`; if it
already imports `AGENTS.md`, leave it; otherwise prepend the import once and
preserve the rest. Commit `AGENTS.md`, `CLAUDE.md`, both skill trees, and the
Cline shims together. Never touch the project's `.gitignore`; never gitignore
the generated agent-test files. If existing ignore rules hide an adapter,
report the exact pattern instead of changing it.
