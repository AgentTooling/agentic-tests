# Skill reference

Every procedure is a portable [Agent Skill](https://agentskills.io/). Invoke it
by asking your agent to “use the `agentic-…` skill”; implicit activation also
works when your request matches the description. Host-specific selectors are
optional: Antigravity CLI and Claude Code use slash commands, Codex uses `$`,
Cline supports native slash commands and committed `.md` shims, and Pi uses
`/skill:<name>` when skill commands are enabled. Supply requested inputs in
plain language; the skills do not depend on positional interpolation.

---

## `agentic-unit-test` — generate the safety net {#agentic-unit-test}

| Request | Meaning |
|---|---|
| “Use the `agentic-unit-test` skill.” | fully interactive |
| “Use the skill on `src/foo.ts`.” | one file; asks metric + goal |
| “Use it on `src/foo.ts`: branch, 90%, per-file.” | zero questions |
| “Use it on the whole project: line, 80%, overall.” | whole project |

**Does:** precondition checks → baseline coverage (agent tests only) → crash-proof plan → per-file generation with 3-attempt / flakiness / quality gates → final report.
**Writes:** agent tests, `agentic-test-plan.md`, test config if needed. Nothing else.

---

## `agentic-mutation-check` — prove the net holds {#agentic-mutation-check}

**Requires:** all agent tests passing; clean git tree. **Tools:** StrykerJS (JS/TS), PIT (Java & Spock), mutmut (Python), gremlins (Go), cargo-mutants (Rust); C/C++ unsupported.
**Does:** runs mutations against agent tests only → strengthens assertions to kill survivors (3 attempts each) → reports score before/after, unkilled mutants, and justified equivalents.
**Never:** edits main code or user tests — mutation tools mutate source *temporarily and automatically*; the agent itself touches only agent tests.

---

## `agentic-refactor` — change code, tests frozen {#agentic-refactor}

**Requires:** git with a clean tree; full suite (agent + user tests) green; shows you per-file agent coverage of the targets first so you can bail if the net is thin.
**Does:** small steps, full suite after each, checkpoint commit per green step, `git checkout` revert after 3 failed attempts. Performance goals get measured before/after.
**Never:** edits any test. A failing test means the change was wrong. Intentional behavior change? That's the `agentic-test-update` skill.

---

## `agentic-test-update` — re-lock after intentional change {#agentic-test-update}

**Does:** runs agent tests → groups failures by source file → shows each as `old locked vs new actual` → asks **per diff**: intended change, or regression? Confirmed diffs get tests rewritten to lock the new behavior (same quality/flakiness gates); unconfirmed ones **stay red** and are reported loudly as regressions.
**Never:** batch-updates, weakens an assertion to pass both behaviors, or touches main code.

---

## `agentic-coverage-report` — where do we stand? {#agentic-coverage-report}

Read-only. Runs agent-tests-only coverage and prints: goal from `agentic-test-plan.md` (MET/NOT MET), overall + per-file table, failing agent tests. Creates and modifies nothing.

---

## `agentic-test-clean` — remove everything {#agentic-test-clean}

Finds every agent test + plan file, shows the full list, and deletes **only after an explicit yes**. Main code, user tests, and test config are untouched — one command returns your repo to its pre-suite state.
