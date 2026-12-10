---
name: project-doc-pack
description: Use when one long AGENTS.md, CLAUDE.md or spec should become separate docs an AI coding agent can navigate, or a new project's spec was just approved and the repo has no docs yet
---

# Project doc pack

Turn one long source file (AGENTS.md, CLAUDE.md, a design spec) into a set of files where **each fact has exactly one home** and AGENTS.md is a short map that tells an agent what to read for which task.

The point is fewer places for an agent to guess, not more text. A short file that matches the project beats a long one that drifts. Every rule below serves that.

## When to use

- One file holds product, stack, rules and tasks together and agents are getting lost in it.
- A new project's spec was just approved (for example at the end of idea-to-spec or brainstorming) and the repo has no AGENTS.md or docs/ yet.

**Not for:** editing one doc in an already-split set, or projects with no written source at all (there is nothing to split; interview first with idea-to-spec).

## Inputs

- The source file (required). Read it completely before writing anything.
- Optional: existing repo layout, if the code already exists. Directory names in the docs must match it.

If the source is missing big areas (no stack, no product scope), say which ones and ask before generating. Do not invent product behaviour, stack choices, dates, commands or names to fill a template.

## Step 1 — Inventory the source

Make a working list of every distinct fact in the source, each tagged with the file that will own it. Use the ownership table under **File jobs** below. Typical facts: a product rule, a table, an endpoint, a security control, a command, a deadline, a decision with its reason, an open question.

While inventorying, note:
- **Contradictions** inside the source (two dates for one milestone, two layouts). Don't pick one silently; list them for the human.
- **Decisions with reasons** ("we chose X because Y, rejected Z") → DECISIONS.md as records.
- **Non-negotiables** ("never", "must", "always") → RULES.md with IDs. Tag each one **product rule** (the app must never do it: code + tests) or **agent action** (the coding agent could do it: read secrets, push, deploy, run migrations). If the spec already carries that tag (idea-to-spec writes it), reuse it.
- **Guardrail triggers**: secrets, prod deploys or IaC, a remote database, personal data, payments, third-party data flows, a public repo. Read `references/guardrails.md` if you find any trigger or agent-action rule.
- **Unknowns / TBDs** → MEMORY.md "Open questions".

## Step 2 — Pick the file set

Size it to the project. Don't generate empty or placeholder-only files.

| Project | Files |
|---|---|
| Small (script, prototype, single service) | AGENTS.md, README.md, RULES.md, TASKS.md, docs/PRD.md, .env.example, .gitignore |
| Production (users, data, deploys) | The small set + docs/ARCHITECTURE, SECURITY, TEST_PLAN, DECISIONS, MEMORY, DEPLOYMENT, and as relevant DESIGN (has UI), DATABASE (has a DB), API (has HTTP API), CONTRIBUTING (more than one contributor or agents opening PRs), CHANGELOG (versioned releases) |

Also add a one-line `CLAUDE.md` containing `@AGENTS.md` so Claude Code loads the same router (skip if the user only uses other agents).

When Step 1 found a guardrail trigger, add `.claude/settings.json` (deny and ask rules, sandbox, hooks), plus `.claude/hooks/gate.sh` when the source names exact lint/test commands. Build both from `references/guardrails.md`. No trigger, no settings file.

Pick the project's review agents (`.claude/agents/<name>.md`) from the trigger table in `references/review-agents.md`: `code-reviewer` for almost any project with code, then security, UX/UI, database, API, privacy or performance reviewers only when their trigger is in the source, plus any custom review the source asks for. Each reviewer costs tokens on every change, so don't add one without its trigger.

## Step 3 — Write the files

Write in this order: PRD → ARCHITECTURE → DATABASE/API → SECURITY → DESIGN → RULES → `.claude/settings.json` → DECISIONS → TEST_PLAN → DEPLOYMENT → TASKS → MEMORY → CONTRIBUTING → CHANGELOG → README → `.claude/agents/` → AGENTS.md. Settings follow RULES because each deny or ask rule enforces a RULES entry; reviewers come after the docs they check against; AGENTS.md comes last because it can only route to files that exist.

Rules while writing:
- **One owner per fact.** Other files link to the owner (`see [DATABASE.md](docs/DATABASE.md#participants)`) instead of repeating it. Repetition is how docs start contradicting each other.
- **Keep the source's precision.** Exact column names, error codes, dates, commands, numbers. Paraphrase prose, never data.
- **IDs for things people cite.** Rules `R1…`, decisions `ADR-001…`, functional requirements `FR-1…`. Each rule gets a one-line "why" — an agent that knows the reason handles edge cases the rule didn't foresee.
- **Plain words, no shouting.** Write rules as ordinary sentences with their reason; skip IMPORTANT, CRITICAL, capitalised NEVER/ALWAYS. Current models follow plain instructions and over-apply emphatic ones. Firmness comes from where a rule is enforced (settings, hooks, tests), not from capital letters.
- **Enforcement over prose.** Every agent-action rule in RULES.md names its layer in an "Enforced by" column (`permissions.deny`, `permissions.ask`, `sandbox`, `autoMode` (user settings), hook, or review). Product rules say "code + tests".
- **Tables over prose** for anything with repeated shape (endpoints, columns, threats, milestones).
- **Placeholders only where the source is silent and the field matters** — write `TBD (see MEMORY.md open questions)` and add the question, rather than a fake value.
- Each file opens with one sentence saying what it owns and links to its neighbours.

Section skeletons for each file are under **File jobs** below.

## Step 4 — AGENTS.md (the router)

AGENTS.md is loaded into every session, so it holds only what an agent can't learn by reading the repo. For each line ask: "Could the agent find this in the code or config?" Before any code exists, commands and paths aren't discoverable yet, so keep them; once code lands they become pruning candidates (see Step 5).

Keep it under ~100 lines. It contains only:
1. **Read before you write:** MEMORY → TASKS → RULES, then a table "your task touches X → read Y".
2. **Precedence:** docs are the spec; if code and doc disagree the doc wins unless DECISIONS.md records a later choice.
3. **Commands** (exact, from the source).
4. **How to work:** pick the first unchecked task, test first where the source asks for it, small changes, definition of done, which docs to update in the same change. If review agents were written, a short **Reviews** table ("change touches X → ask `<agent>` to review"), and "the reviewers for the touched areas report PASS" in the definition of done.
5. **Where code goes** (path table).
6. **Stop and ask the human when…** (missing requirement, weakening a test, a new third-party data flow, changing a decision). Anything a setting can enforce (secrets, push, deploy) lives in `.claude/settings.json`, not here.
7. **Guardrails:** one line saying what `.claude/settings.json` enforces and that `docs/SECURITY.md` holds the auto mode block for the user's own settings; then the 3–5 RULES entries no setting can express, in plain sentences with their R-ids. The auto mode classifier reads this file too, so plain sentences here steer it.

## Step 5 — Keep the source honest

Don't delete the original. Add a status line at its top: `Superseded on <date> by README.md, AGENTS.md, … Kept for history; not the source of truth.` Record the split in CHANGELOG `[Unreleased]` and in MEMORY's session log.

Add to MEMORY.md "Known pitfalls" (or as the last task of the first code milestone): "Once code exists, prune AGENTS.md of anything the repo now shows, and run `/doctor prompt-audit` in Claude Code; rerun it after each model change." Instruction files drift as the code and the models change; the audit flags stale and contradictory lines.

## Step 6 — Verify before reporting

1. Save the **Link checker** at the end of this skill to a temporary file outside the output folder, run `python3 -I <that file> <output-dir>`, and fix every broken relative link or anchor it reports.
2. **Coverage:** walk your Step 1 inventory; every fact must be findable in its owner file. Anything dropped is a bug.
3. **No new facts:** every concrete value in the output traces to the source or is marked TBD.
4. **No duplicates:** spot-check that tables/rules appear once and are linked elsewhere.
5. **Guardrails**, if written: run the checks at the end of `references/guardrails.md` (settings JSON parses, no `autoMode` in the repo, `.env.example` stays readable, every rule names its layer).
6. **Review agents**: run the checks at the end of `references/review-agents.md` (names match files, short descriptions, "Read first" paths exist, checks cite this project's rule IDs, no Edit/Write tools, AGENTS.md's Reviews table matches the files).

## Report

Tell the user, briefly:
- The file list produced (one line).
- Contradictions found in the source and how each is flagged (MEMORY open questions or a Proposed ADR).
- Facts you couldn't place, if any.
- Anything you marked TBD.
- Guardrails: what `.claude/settings.json` now blocks or asks about, and that the auto mode block in `docs/SECURITY.md` only takes effect once they add it to `~/.claude/settings.json` (or via `/auto-mode-setup`). You don't edit their user settings yourself.
- Review agents: which ones you wrote and the trigger for each, and that `/agents` in Claude Code lists them.

Don't recap the file contents; they can open them.

---

## File jobs

Each file has one job. The "Owns" column decides where a fact goes during the Step 1 inventory. Skeleton headings are suggestions — drop sections the source has nothing for, add project-specific ones.

### Ownership table

| File | Owns | Does not own |
|---|---|---|
| `AGENTS.md` | Reading order, commands, where code goes, when to stop and ask, rules no setting can express | Any product, schema or security detail (link instead); anything the repo itself shows |
| `README.md` | What the project is in one paragraph, status, quick start, doc map | Rules, decisions |
| `RULES.md` | Non-negotiable rules with IDs, a "why" and an "Enforced by" each | How-to steps, product scope |
| `.claude/settings.json` | Enforcement of agent-action rules: `permissions.deny`/`ask`, `sandbox`, verification hooks | `autoMode` (ignored here; it goes in SECURITY.md for user settings), explanations |
| `.claude/hooks/gate.sh` | The wrapper that turns a failed check into exit code 2 | Check logic (it runs the project's own commands) |
| `.claude/agents/<name>.md` | One reviewer each: when to use it, what to read, what to check, the report format | The rules themselves (cite RULES IDs and doc sections) |
| `TASKS.md` | Milestones with dates and "done when", ordered checkboxes, backlog | Why the tasks exist (PRD), how to do them (plans) |
| `CONTRIBUTING.md` | Branches, commits, PR checklist (including which review agents to run), migration process, translation process, code style | Rules (link to RULES IDs) |
| `CHANGELOG.md` | Keep-a-Changelog history | Plans |
| `.env.example` | Every env var name, commented, no values; which are server-only | Explanations longer than a line |
| `.gitignore` | Local/private files kept out of git | — |
| `docs/PRD.md` | Problem, users/personas, goals and success criteria, scope in/out, functional requirements (FR-n), non-functional requirements, assumptions | Tables, endpoints, stack |
| `docs/ARCHITECTURE.md` | Diagram, components and what each never does, internal layers, request flows, tenancy/multi-env model, performance approach, full file tree, extension points | Column lists, payloads |
| `docs/DESIGN.md` | Principles, site map, screens and states, copy and tone, motion, accessibility, admin UX | Business rules (link to PRD/API) |
| `docs/DATABASE.md` | Conventions, every table and column, constraints, derived states, storage buckets, migration list, seed data | Endpoint shapes |
| `docs/API.md` | Conventions (auth, errors, idempotency), error code table, every endpoint with example payloads | Table internals |
| `docs/SECURITY.md` | Assets, threat → control → rule → test table, authn/authz, infra hardening, personal-data inventory, retention, incidents, agent guardrails (which layer holds each rule, the auto mode block to paste into user settings) | Generic advice not tied to this project |
| `docs/TEST_PLAN.md` | Test levels and tools, per-file cases, verification gates (check → command → hook event → what passing means), load test pass criteria, manual pre-launch checklist, CI gates | Test code |
| `docs/DEPLOYMENT.md` | Environments, one-time account setup, local dev notes, release process, rollback, monitoring, runbooks | Architecture rationale |
| `docs/DECISIONS.md` | Index table + one record per decision: context, decision, consequences, rejected options, status (Proposed/Accepted/Superseded) | Current status updates |
| `docs/MEMORY.md` | Current state, key dates, glossary, known pitfalls, open questions, dated session log | Permanent decisions (DECISIONS) |

### Skeletons

**AGENTS.md**
```
# AGENTS.md — instructions for AI coding agents
(One line: who this is for; humans start at README.)
## 1. Read before you write   — ordered list + "task touches → read" table + precedence rule
## 2. Commands                — exact commands from the source
## 3. How to work             — task pick, test-first, small changes, done checklist, docs to update, Reviews table
## 4. Where code goes         — path table
## 5. Stop and ask the human when
## 6. Guardrails              — what .claude/settings.json enforces + the few rules no setting can, plain sentences with R-ids
```

**RULES.md**
```
# RULES.md
(How to cite rules; breaking one needs an ADR first.)
## <Area>      (e.g. Security, Personal data, Time, Languages, Database and code)
| ID | Rule | Why | Enforced by |
```

**TASKS.md**
```
# TASKS.md
(Work top to bottom; tick in the same commit; legend for human vs agent tasks if both exist.)
## M0 — <name> (by <date>)
- [ ] task …
**Done when:** <observable condition>
## Backlog (unscheduled)
```

**docs/PRD.md**
```
## 1. Problem  ## 2. Product  ## 3. Users (persona | goal | pain if we fail)
## 4. Goals and success criteria  ## 5. Scope (now | later)
## 6. Functional requirements (FR-1…, grouped)  ## 7. Non-functional requirements (table)
## 8. Assumptions and dependencies  ## 9. Milestones → link TASKS.md
```

**docs/ARCHITECTURE.md**
```
## 1. System overview (ASCII diagram)  ## 2. Components (responsibility | never does)
## 3. <Key cross-cutting model, e.g. tenancy>  ## 4. Request flows (numbered steps)
## 5. <Other concerns: i18n, caching…>  ## 6. Performance  ## 7. File tree  ## 8. Extension points
```

**docs/DATABASE.md**
```
## 1. Conventions  ## 2. Tables (one sub-heading + column table each)
## 3. Derived states  ## 4. Storage  ## 5. Migrations (file | contents) + rules  ## 6. Seed
```

**docs/API.md**
```
## 1. Conventions (table) + error codes (HTTP | code | when)
## 2. <Public/user endpoints> — one heading per endpoint, request/response JSON examples
## 3. <Admin endpoints> — table (method & path | purpose)  ## 4. <Jobs/cron/health>
```

**docs/SECURITY.md**
```
## 1. What we protect  ## 2. Threats and controls (threat | control | rule | test)
## 3. Authentication and authorisation  ## 4. Infrastructure
## 5. Personal data (roles, inventory table, rights)  ## 6. Retention and deletion  ## 7. Incidents
## 8. Agent guardrails (rule | layer | file) + auto mode block for ~/.claude/settings.json + known gaps
```

**docs/TEST_PLAN.md**
```
## 1. Levels (level | tool | location | runs) + principles
## 2. Verification gates (check | command | hook event | passing means)
## 3–5. Cases per level (file | cases)  ## 6. Load test (scenario, pass criteria, when)
## 7. Manual pre-launch checklist  ## 8. CI gates
```

**docs/DEPLOYMENT.md**
```
## 1. Environments (env | code | data | domains)  ## 2. One-time setup (per service, ordered)
## 3. Local development (incl. whether Claude Code runs with the sandbox, and how to turn it on with /sandbox)
## 4. Release process + rollback  ## 5. Config essentials
## 6. CI  ## 7. Monitoring  ## 8+. Runbooks (situation | action)
```

**docs/DECISIONS.md**
```
| ID | Decision | Status |   (index)
---
## ADR-001 — <title>
- Context / Decision / Consequences / Rejected / Supersedes (as applicable)
```
Proposed decisions (open in the source) get status **Proposed** and an "Open:" line.

**docs/MEMORY.md**
```
_Last updated: <date>_
## Current state  ## Key dates (table)  ## Glossary (term | meaning)
## Known pitfalls  ## Open questions  ## Session log (newest first, dated)
```

---

## Link checker

Checks relative Markdown links and `#anchors` across a doc tree. Exit code 1 and one line per problem when something is broken.

````python
"""Check relative Markdown links and #anchors in a doc tree. Usage: check_links.py <dir>"""
import re
import sys
from pathlib import Path

LINK = re.compile(r"\[[^\]]*\]\(([^)\s]+)\)")
HEADING = re.compile(r"^#{1,6}\s+(.*)$", re.M)
EXPLICIT = re.compile(r'<a\s+(?:id|name)="([^"]+)"')
FENCE = re.compile(r"```.*?```", re.S)
INLINE = re.compile(r"`[^`\n]*`")  # example links in inline code aren't real links


def slug(text):
    # GitHub-style: lowercase, drop punctuation except - and _, spaces -> -
    text = re.sub(r"[`*_]", "", text.strip().lower())
    text = re.sub(r"[^\w\- ]", "", text)
    return text.replace(" ", "-")


def anchors(path, cache={}):
    if path not in cache:
        body = FENCE.sub("", path.read_text(encoding="utf-8"))
        cache[path] = {slug(h) for h in HEADING.findall(body)} | set(EXPLICIT.findall(body))
    return cache[path]


def check(root):
    errors = []
    for md in sorted(root.rglob("*.md")):
        body = INLINE.sub("", FENCE.sub("", md.read_text(encoding="utf-8")))
        for target in LINK.findall(body):
            if re.match(r"^[a-z]+:", target):  # http:, mailto:, computer: …
                continue
            file_part, _, anchor = target.partition("#")
            dest = (md.parent / file_part).resolve() if file_part else md
            where = f"{md.relative_to(root)}: {target}"
            if not dest.exists():
                errors.append(f"{where} -> missing file")
            elif anchor and dest.suffix == ".md" and anchor.lower() not in anchors(dest):
                errors.append(f"{where} -> missing anchor #{anchor}")
    return errors


if __name__ == "__main__":
    root = Path(sys.argv[1]).resolve()
    errs = check(root)
    print("\n".join(errs) or f"OK: all relative links resolve under {root}")
    sys.exit(1 if errs else 0)
````
