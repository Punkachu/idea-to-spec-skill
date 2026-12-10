# Coverage checklist and spec skeleton

Use this during brainstorming's clarifying-questions step. It's a checklist of areas to cover, not a script: ask in brainstorming's style (one per message, multiple choice when possible), skip anything already answered, and default what's cheap to change. The "Feeds" column names the doc `project-doc-pack` will put the answer in — an area left empty means a thin doc later.

## Questions by priority

### 1. Problem → PRD
| Ask | Feeds | Good answer looks like |
|---|---|---|
| What problem does this solve, and for whom? | PRD §Problem | One person type, one pain, in their words |
| What do they do today instead? | PRD §Problem | A named workaround or competitor; "nothing" is a warning sign |
| Why now / why you? | PRD §Problem | A trigger: a client asking, a deadline, an access advantage |

### 2. Users and journey → PRD, DESIGN
| Ask | Feeds |
|---|---|
| Who uses it, and who pays (if different)? | PRD §Users |
| Walk me through the one journey that must work on day one. | PRD §Functional requirements, DESIGN §Screens |
| Which devices / where are they when they use it? | PRD §Non-functional, DESIGN §Principles |

### 3. Scope → PRD
| Ask | Feeds |
|---|---|
| What is in the first usable version? (aim for 3–7 capabilities) | PRD §Scope, TASKS milestones |
| What is explicitly **not** in it? | PRD §Scope (later column) |
| If you had to cut one thing, which? | Tells you what's actually core |

### 4. Success → PRD, TEST_PLAN
| Ask | Feeds |
|---|---|
| How will you know it worked? Numbers if possible. | PRD §Goals, TEST_PLAN manual checklist |
| What would make it a failure even if it ships? | PRD §Goals |
| For each criterion: what check proves it, and what does passing look like? | TEST_PLAN verification gates |

Rewrite each criterion as a check that passes or fails (a command, a test, a manual step). An agent can verify "the core journey's end-to-end test passes" but not "feels fast"; vague criteria end up unverified.

### 5. Deadline and constraints → PRD, TASKS, DEPLOYMENT
| Ask | Feeds |
|---|---|
| Hard date? What happens if it slips? | TASKS, MEMORY key dates |
| Who builds it — you, a team, mostly AI agents? Hours per week? | CONTRIBUTING, TASKS sizing |
| Budget for hosting/services? | ARCHITECTURE, DEPLOYMENT |
| Compliance (GDPR, HIPAA, SOC2), regions, existing systems to integrate? | SECURITY, ARCHITECTURE |

### 6. Riskiest assumption → MEMORY, TASKS
| Ask | Feeds |
|---|---|
| What has to be true for this to work that you haven't confirmed? | MEMORY open questions |
| What's the cheapest way to check it before building much? | TASKS first milestone |

### 7. Data → DATABASE, SECURITY
| Ask | Feeds |
|---|---|
| What gets stored? List the nouns (users, orders, …). | DATABASE tables |
| Any personal data? Whose? How long kept? Who can delete it? | SECURITY data inventory, retention |
| Where does initial data come from (import, signup, API)? | ARCHITECTURE flows, API |

### 8. Access → SECURITY, API
| Ask | Feeds |
|---|---|
| Who logs in, and how (SSO, email, social, none)? | SECURITY authn, DECISIONS |
| Roles and what each can see/do? | SECURITY authz, RULES |
| One customer or many sharing one system? | ARCHITECTURE tenancy, RULES |

### 9. Stack and hosting → ARCHITECTURE, DECISIONS, DEPLOYMENT
Recommend one stack that fits the constraints and the builder's skills, with one rejected alternative and why. Ask only: "any language/platform you must or won't use?"

### 10. Never-break rules and agent guardrails → RULES, SECURITY, `.claude/settings.json`
| Ask | Feeds |
|---|---|
| What must never happen? (data leak, wrong charge, early reveal…) | RULES with "why" |
| What would embarrass you in front of the first customer? | RULES, TEST_PLAN |
| While an AI agent builds this, what should it never do, even if asked? (read the real `.env`, push to main, deploy to prod, touch the live database, send data to an outside API) | RULES (agent action), settings |
| Where will code be pushed and deployed, and which hosts, buckets or databases are yours? *Ask only when a trigger below is present.* | SECURITY auto mode block (`environment`) |

**Classify every rule** you collect:
- **Product rule**: the app must never do it ("a day can't open early", "a user never sees another tenant's data"). Enforced by code and tests.
- **Agent action**: the coding agent could do it while working. Enforced by Claude Code settings.

**Triggers.** Collect agent-action rules and the environment question only when at least one is present: secrets on disk, production deploys or infrastructure, a remote database, personal or regulated data, payments, third-party data flows, a public repository. No trigger means no guardrails section, and that's fine for a local prototype.

**Where an agent-action rule will live** (write it in the spec's "Enforced by" column; `project-doc-pack` builds the files):

| Rule shape | Layer | Example |
|---|---|---|
| A tool call that must never run | `permissions.deny` in `.claude/settings.json` | reading `.env`, `git push --force`, the prod deploy command |
| An action that needs a human yes first | `permissions.ask` in `.claude/settings.json` | `git push`, opening a PR, a staging deploy |
| Shell commands must not read secrets or reach unknown hosts | `sandbox` in `.claude/settings.json` | test runs that install third-party packages |
| A judgment rule in prose for auto mode | `autoMode.hard_deny` / `soft_deny` in the user's `~/.claude/settings.json` (never the repo: the classifier ignores it there) | "never send user data to services not in DEPLOYMENT.md" |
| "Done" must mean the checks pass | hook that exits with code 2 | full test suite before Claude stops |

Note for the user when relevant: in auto mode Claude can push to the working repo, including the default branch, without asking unless an ask rule exists. A push checkpoint belongs in the spec whenever a remote exists.

### 11. Ops → TEST_PLAN, DEPLOYMENT
Default: unit + integration tests on the rules from step 10, one end-to-end test of the core journey, CI on every PR, preview + production environments, uptime check. Ask only about expected load, peak times, and who gets paged. Once the stack is chosen, name the exact lint and test commands: they become the verification hooks (lint after edits, fast tests when a task completes, the full suite before Claude stops).

### 12. Review agents → `.claude/agents/`, AGENTS.md, CONTRIBUTING
Derive these; don't ask about each one. A reviewer is a Claude Code subagent that checks a change against the project's docs with a fresh context, without the reasoning of whoever wrote the change.

| Reviewer | Add when the spec has… |
|---|---|
| code | any code (almost always) |
| security | a guardrail trigger from §10, or login, roles, multi-tenancy |
| UX/UI | a user interface |
| database | a schema that will change through migrations |
| API | an HTTP API, internal or public |
| privacy | regulated personal data (GDPR, HIPAA…) with retention rules |
| performance | numeric load or latency targets |

Tag each `[assumed]` with its trigger. Then ask once: "Is any other review needed before a change ships? For example brand copy, legal wording, or a domain expert's rules." Each answer becomes a custom reviewer with its own checks.

## Spec skeleton

```
# <Project> — Design Spec
- Date: <YYYY-MM-DD>
- Status: Draft (interview in progress) | Complete
- Source: interview with <user>; tags: [decided] [accepted] [assumed] [open]

## 0. Idea in one paragraph
## 1. Problem and current workaround
## 2. Users, buyer, core journey
## 3. Scope (MVP | later | never)
## 4. Success criteria (criterion | check | passing means)
## 5. Deadline and constraints
## 6. Riskiest assumptions (assumption | check | by when)
## 7. Data and personal data (entity | fields | retention)
## 8. Access and roles
## 9. Architecture and stack (+ rejected options)
## 10. Rules that must never break (rule | why | kind: product / agent action | enforced by)
## 11. Agent guardrails — triggers found; trusted environment (repos, hosts, buckets, prod targets); or "None needed yet"
## 12. Testing, deployment, monitoring (incl. exact lint/test commands)
## 13. Review agents (reviewer | trigger | checks beyond the defaults)
## 14. Decisions log (topic | decision | tag)
## 15. Open questions (question | who answers | needed by)
```
Every section starts as `OPEN`. Write answers in as they come; don't batch.
