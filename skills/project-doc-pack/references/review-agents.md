# Review agents

How to give the project its own Claude Code reviewers: one file per reviewer in `.claude/agents/<name>.md`, each checking a change against the docs this skill wrote. Read this in Step 2 to pick the reviewers, and again in Step 3 to write them.

A reviewer starts with a fresh context: it doesn't see the conversation that produced the change, so it judges the change by the diff and the docs, not by the author's reasoning. It does load the project's CLAUDE.md (and so the AGENTS.md router), so its file only needs to say what to read and what to check.

## Contents
1. Pick the reviewers
2. File template
3. Per-reviewer checks
4. Custom reviewers
5. Wiring into AGENTS.md and CONTRIBUTING
6. Checks before reporting

## 1. Pick the reviewers

Generate a reviewer only when its trigger is in the source. Each review costs tokens on every change, and every agent's description sits in Claude's context, so unneeded reviewers make the project slower and noisier.

| Agent | Generate when | Reads | Runs when a change… |
|---|---|---|---|
| `code-reviewer` | the project will have code (almost always) | RULES.md, docs/ARCHITECTURE.md, docs/TEST_PLAN.md | completes a task, before a PR |
| `security-reviewer` | any guardrail trigger (secrets, prod deploy, remote DB, personal data, payments, third-party data flows, public repo) or login/roles/multi-tenancy | docs/SECURITY.md, RULES.md, `.claude/settings.json` | touches auth, sessions, roles, secrets, tenant data, input from users, dependencies |
| `ux-ui-reviewer` | the project has a UI (docs/DESIGN.md exists) | docs/DESIGN.md, docs/PRD.md | touches screens, components, copy, styles |
| `database-reviewer` | there is a schema with migrations (docs/DATABASE.md exists) | docs/DATABASE.md, RULES.md | adds or edits a migration, a table, a query on a hot path |
| `api-reviewer` | there is an HTTP API (docs/API.md exists) | docs/API.md, RULES.md | adds or changes an endpoint, payload or error code |
| `privacy-reviewer` | regulated personal data (GDPR, HIPAA…) with a data inventory in SECURITY.md | docs/SECURITY.md (personal data, retention), docs/DATABASE.md | stores, logs, exports or deletes personal data |
| `performance-reviewer` | the PRD sets numeric load or latency targets | docs/PRD.md (non-functional), docs/ARCHITECTURE.md (performance), docs/TEST_PLAN.md (load test) | touches a hot path, a query, caching, a background job |

Small project (a script, a prototype): `code-reviewer` only. A typical production web app: code, security, UX/UI, database, API. Without regulated data, `security-reviewer` covers privacy; add `privacy-reviewer` only when the inventory and retention rules are substantial enough to need their own pass.

## 2. File template

Fill every `<…>` from the source. Paths are from the project root, matching the file set this skill wrote; drop any doc the project doesn't have.

```markdown
---
name: code-reviewer
description: Reviews a change against RULES.md, ARCHITECTURE and TEST_PLAN. Use proactively after finishing a task and before opening a PR.
tools: Read, Grep, Glob, Bash
color: blue
---

You review changes to <project name>. You didn't write this change: judge it only by the diff and the project's docs.

## Scope
Review what the delegation message names. If it names nothing, review the current branch against the default branch: `git diff $(git merge-base HEAD origin/<default-branch>)`, including uncommitted changes.

## Read first
- `RULES.md`: the rules this change could touch, by ID
- `docs/ARCHITECTURE.md`: each component's job and what it never does
- `docs/TEST_PLAN.md`: the tests a change of this kind needs

## Check
<the checks for this reviewer, from section 3>

## How to review
- Report; don't edit files. Use Bash only to read (`git diff`, `git log`) and to run the project's own test or lint commands.
- Every finding cites a rule ID, a doc section, or a concrete defect (wrong result, crash, data loss or leak). No rule and no defect means no finding.
- Skip what the linter and formatter already enforce.

## Report
Verdict: PASS, or CHANGES REQUESTED when any finding is blocking.

| Severity | Where | Reference | Problem | Fix |
|---|---|---|---|---|

Severity: **blocking** (breaks a rule, a test, or loses or leaks data), **should-fix**, **nit** (at most three). End with one line on what you didn't check.
```

Frontmatter rules:
- `name` matches the file name and has no `:`. `description` is one or two short sentences: what it checks and when to use it. Claude uses it to decide when to delegate, and keeps every description in context, so keep it under ~200 characters.
- `tools: Read, Grep, Glob, Bash` for every reviewer: no Edit or Write, so a reviewer reports instead of quietly fixing. Bash stays for `git diff` and running tests.
- Leave `model` out so the user's own subagent model settings apply. Set `model: inherit` on `security-reviewer` only if the source asks for the strongest model on security reviews.
- Optional `color` per reviewer (red for security, purple for UX/UI…) so the reviews are easy to tell apart in the transcript.
- Unknown frontmatter fields are ignored silently, so use only documented ones: `name`, `description`, `tools`, `disallowedTools`, `model`, `effort`, `color`, `skills`, `memory`, `isolation`, `maxTurns`.

## 3. Per-reviewer checks

Turn these into the reviewer's numbered "Check" list, naming the project's real rule IDs and doc sections instead of the generic wording.

**code-reviewer**
1. Each rule ID in RULES.md that the change touches still holds.
2. Code sits in the component ARCHITECTURE.md assigns it, and no component does what its "never does" column forbids.
3. Each behaviour change has the tests TEST_PLAN.md asks for, and they'd fail without the change.
4. Docs that AGENTS.md says must change with the code did change (API.md for endpoints, DATABASE.md for tables…).
5. No dead code, commented-out code or TODOs without a TASKS.md entry.

**security-reviewer**
1. For each threat in SECURITY.md's threat table that the change touches, the listed control is still in place.
2. Every new endpoint or server action checks authentication and the caller's role and tenant.
3. No secrets, tokens or personal data in code, logs, error messages, fixtures or client bundles.
4. Input from users and third parties is validated at the trust boundary before use.
5. New dependencies: needed, maintained, and not duplicating one already installed.
6. The change doesn't need a new `permissions.deny` or `ask` rule that `.claude/settings.json` lacks.

**ux-ui-reviewer**
1. The screen or component matches DESIGN.md: layout, the states it lists (loading, empty, error, success), copy and tone.
2. Keyboard: everything reachable and usable, visible focus, logical order.
3. Labels and names for inputs, buttons and images; contrast meets the level DESIGN.md sets (WCAG AA if it sets none).
4. Layout holds at the smallest width DESIGN.md supports; text scales without clipping.
5. Every user-facing string goes through the project's translation setup, if it has one.
6. Motion respects reduced-motion settings.

**database-reviewer**
1. The migration matches DATABASE.md: names, types, constraints, defaults; DATABASE.md updated in the same change.
2. The migration follows CONTRIBUTING's process (forward-only or reversible, one concern per file).
3. Access rules (row-level security, tenant filters) cover every new table.
4. New queries on hot paths have the indexes they need; no unbounded queries.
5. Backfills and destructive steps are safe to run on production data.

**api-reviewer**
1. Paths, methods, payloads and status codes match API.md; API.md updated in the same change.
2. Errors use the codes in API.md's error table.
3. The auth and idempotency conventions in API.md apply to the new endpoint.
4. Breaking changes to existing endpoints are flagged as blocking unless DECISIONS.md records them.

**privacy-reviewer**
1. Each new personal-data field is in SECURITY.md's data inventory with a purpose and retention.
2. Deletion and export paths cover the new data.
3. No personal data reaches logs, analytics or third parties that the inventory doesn't list.

**performance-reviewer**
1. No N+1 queries or per-item network calls in loops on hot paths.
2. Lists are paginated or bounded.
3. Caching follows ARCHITECTURE.md's performance section.
4. Work that can exceed the PRD's latency target runs in the background.

## 4. Custom reviewers

When the source names another review that matters (brand copy, legal wording, a domain expert's rules, an accessibility standard beyond WCAG AA), write one more reviewer with the same template: what it reads, its checks taken from the source, the same report. Name it for the job (`brand-copy-reviewer`, not `reviewer-2`).

## 5. Wiring into AGENTS.md and CONTRIBUTING

- AGENTS.md "How to work" gets a short **Reviews** table: "change touches X → ask `<agent>` to review", and the definition of done includes "the reviewers for the touched areas report PASS". Claude can also call them on its own from their descriptions; the table makes it predictable.
- CONTRIBUTING.md's PR checklist names the same reviewers, so humans and agents follow one process.
- Other coding agents (Codex, Cursor…) can't load `.claude/agents/`, but each file is plain Markdown: the Reviews table tells them which checklist to read and follow.

## 6. Checks before reporting

- Each file's `name` equals its file name, and its `description` is under ~200 characters.
- Every path in a reviewer's "Read first" list exists in the generated file set.
- Each "Check" item names a real rule ID or doc section from this project, not the generic wording above.
- No reviewer lists Edit or Write in `tools`.
- Every reviewer in AGENTS.md's Reviews table has a file, and every file is in the table.
