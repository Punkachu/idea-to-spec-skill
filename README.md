# idea-to-spec

Two Claude skills that take a software project from a bare idea to a doc set an AI coding agent can actually follow.

```
idea ──► idea-to-spec ──► design spec ──► project-doc-pack ──► AGENTS.md + RULES + TASKS + docs/
         (interview)      (approved)      (split)              + .claude/settings.json and
                                                               .claude/agents/ reviewers (when needed)
```

| Skill | Use it when | You get |
|---|---|---|
| **idea-to-spec** | You have an idea and no spec, PRD or AGENTS.md | One design spec: every decision tagged by where it came from, success criteria written as pass/fail checks, riskiest assumptions, open questions, and each "never" rule marked as a product rule or an agent action |
| **project-doc-pack** | You have one long AGENTS.md, CLAUDE.md or spec, or idea-to-spec just produced one | A short AGENTS.md router, plus README, RULES, TASKS and `docs/` (PRD, ARCHITECTURE, DATABASE, API, SECURITY, TEST_PLAN, DEPLOYMENT, DECISIONS, MEMORY), sized to the project. When the project has secrets, a deploy target, user data or similar, also a `.claude/settings.json` with deny rules, push checkpoints, sandbox and verification hooks. Plus review agents in `.claude/agents/` (code review, and security, UX/UI, database, API, privacy or performance review when the project calls for them) |

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add Punkachu/idea-to-spec-skill
/plugin install idea-to-spec@idea-to-spec-skill
```

Or, from your shell:

```bash
claude plugin marketplace add Punkachu/idea-to-spec-skill
claude plugin install idea-to-spec@idea-to-spec-skill
```

The skills then load as `/idea-to-spec:idea-to-spec` and `/idea-to-spec:project-doc-pack`. Claude also picks them up on its own when a request matches.

**Recommended:** install [Superpowers](https://github.com/obra/superpowers). idea-to-spec runs its questions through `superpowers:brainstorming` and hands off to `superpowers:writing-plans`. Without Superpowers it still works and runs a simpler version of the same loop itself.

```
/plugin install superpowers@claude-plugins-official
```

### Claude Code (copy the skills, no plugin)

```bash
git clone https://github.com/Punkachu/idea-to-spec-skill
cp -r idea-to-spec-skill/skills/* ~/.claude/skills/
```

### Claude apps (claude.ai, desktop, mobile)

Zip each skill folder (the folder itself, not its contents):

```bash
cd idea-to-spec-skill/skills
zip -r idea-to-spec.zip idea-to-spec
zip -r project-doc-pack.zip project-doc-pack
```

Then in Claude go to **Customize > Skills**, click **+ > Create skill > Upload a skill**, and upload each ZIP. Code execution must be on. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Use

Start from an idea:

> I want to build a booking tool for small climbing gyms. Help me spec it before Claude Code builds it.

Claude interviews you one question at a time: problem, users, scope (including what's out), success criteria, constraints, the riskiest assumption, then data, access, stack, rules and ops. It challenges scope that has no link to your success criteria, and marks anything it doesn't know as `[open]` rather than inventing it. Once you approve the written spec, it offers to run project-doc-pack on it.

Or start from an existing file:

> Split our 900-line CLAUDE.md into proper project docs.

project-doc-pack lists every fact in the source, gives each one exactly one owner file, writes the docs with AGENTS.md last as a short router, keeps the original marked "superseded", and checks every internal link before it reports. Contradictions it finds in the source are flagged for you, not silently resolved.

### Decision tags in the spec

| Tag | Meaning |
|---|---|
| `[decided]` | You said it |
| `[accepted]` | Claude proposed it, you agreed |
| `[assumed]` | A cheap default Claude applied, listed so you can challenge it |
| `[open]` | Deferred; listed in Open questions with who answers it and by when |

### Agent guardrails: where each rule lives

A rule written in a doc is easy for an agent to forget. When the project needs it (secrets on disk, a production deploy, a remote database, personal data, payments, third-party data flows, or a public repo), the skills put each "never" rule in the firmest place that can enforce it. A local prototype with none of these gets no settings file.

| Kind of rule | Where it goes | Example |
|---|---|---|
| Something the app must never do | code + tests, listed in RULES.md | "a calendar day can't open before its date" |
| A tool call the agent must never make | `permissions.deny` in `.claude/settings.json` | reading `.env`, force-push, the prod deploy command |
| An action that needs your yes first | `permissions.ask` in `.claude/settings.json` | `git push`, `gh pr create` |
| Shell commands must not read secrets or reach unknown hosts | `sandbox` in `.claude/settings.json` | test runs that install packages |
| A judgment rule for auto mode | `autoMode` block in **your** `~/.claude/settings.json` (Claude Code ignores it inside the repo); the skill writes it into `docs/SECURITY.md` for you to paste or apply with `/auto-mode-setup` | "never send user data to services not in DEPLOYMENT.md" |
| "Done" means the checks pass | hooks that exit with code 2 (`.claude/hooks/gate.sh`) | full test suite before Claude stops |

Two things that catch people out:
- In auto mode, Claude can push to the repo you're working in, including the default branch, without asking. The generated `permissions.ask` rule for `git push` adds the checkpoint.
- Most test runners exit with code 1 on failure, and hooks only block on exit code 2. `gate.sh` converts any failure to 2.

The generated docs use plain sentences instead of IMPORTANT/NEVER in capitals, and AGENTS.md keeps only what an agent can't learn from the code. Once code exists, run `/doctor prompt-audit` in Claude Code to find instruction lines that went stale.

### Review agents

project-doc-pack also writes the project's reviewers as Claude Code subagents in `.claude/agents/`. Each one starts with a fresh context, so it judges a change only by the diff and the project's docs, not by the reasoning of whoever wrote it. Each reviewer is read-only (no Edit or Write tools), cites a rule ID or doc section for every finding, and ends with PASS or CHANGES REQUESTED.

| Reviewer | Added when the project has… | Checks a change against |
|---|---|---|
| `code-reviewer` | code (almost always) | RULES.md, ARCHITECTURE, TEST_PLAN |
| `security-reviewer` | secrets, a deploy target, personal data, payments, logins or several tenants | SECURITY.md's threat table, RULES.md, `.claude/settings.json` |
| `ux-ui-reviewer` | a user interface | DESIGN.md (states, copy, accessibility, responsive layout) |
| `database-reviewer` | a schema with migrations | DATABASE.md |
| `api-reviewer` | an HTTP API | API.md (paths, payloads, error codes) |
| `privacy-reviewer` | regulated personal data with retention rules | SECURITY.md's data inventory |
| `performance-reviewer` | numeric load or latency targets | PRD non-functional targets, ARCHITECTURE |

A reviewer is added only when its trigger is there: each one runs on every matching change and costs tokens. idea-to-spec asks once whether you need any other review (brand copy, legal wording, a domain expert) and those become custom reviewers. AGENTS.md gets a "change touches X → ask this reviewer" table, so other coding agents can follow the same checklists by hand. In Claude Code, `/agents` lists them, and you can call one directly: `@"security-reviewer (agent)" review the login changes`.

### Keeping the handoff order with Superpowers

`superpowers:brainstorming` says that only `writing-plans` may run after a spec is approved, so Claude can skip project-doc-pack at that point. To keep the docs step, add this line to your project's or user `CLAUDE.md`:

```
After a brainstorming spec for a new project is approved, run project-doc-pack on it before superpowers:writing-plans.
```

## Repository layout

```
.claude-plugin/
  marketplace.json      marketplace catalog (one plugin, at the repo root)
  plugin.json           plugin manifest
skills/
  idea-to-spec/
    SKILL.md
    references/question-bank.md   coverage checklist + spec skeleton
  project-doc-pack/
    SKILL.md            includes the file-ownership table, skeletons and the link checker
    references/guardrails.md      deny/ask/sandbox/auto mode/hook rules and templates
    references/review-agents.md   which reviewers to add, the agent file template, each reviewer's checks
```

## Develop

```bash
claude plugin validate .
claude plugin marketplace add ./      # install from your local checkout
claude plugin install idea-to-spec@idea-to-spec-skill
```

Bump `version` in `.claude-plugin/plugin.json` when you release changes, so installed copies update.

## License

[Apache-2.0](LICENSE)
