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

### 10. Never-break rules → RULES
| Ask | Feeds |
|---|---|
| What must never happen? (data leak, wrong charge, early reveal…) | RULES with "why" |
| What would embarrass you in front of the first customer? | RULES, TEST_PLAN |

### 11. Ops → TEST_PLAN, DEPLOYMENT
Default: unit + integration tests on the rules from step 10, one end-to-end test of the core journey, CI on every PR, preview + production environments, uptime check. Ask only about expected load, peak times, and who gets paged.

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
## 4. Success criteria
## 5. Deadline and constraints
## 6. Riskiest assumptions (assumption | check | by when)
## 7. Data and personal data (entity | fields | retention)
## 8. Access and roles
## 9. Architecture and stack (+ rejected options)
## 10. Rules that must never break (rule | why)
## 11. Testing, deployment, monitoring
## 12. Decisions log (topic | decision | tag)
## 13. Open questions (question | who answers | needed by)
```
Every section starts as `OPEN`. Write answers in as they come; don't batch.
