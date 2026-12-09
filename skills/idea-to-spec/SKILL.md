---
name: idea-to-spec
description: Use when someone arrives with a new software project idea and no spec, PRD, AGENTS.md or design doc yet, and the project will be built mostly by AI coding agents
---

# Idea to spec

## Overview

A layer on top of `superpowers:brainstorming` for brand-new projects. Brainstorming runs the conversation — one question at a time, approaches, design sections, the written spec and its approval gates. This skill adds what an agent-built project needs on top of that: a spec complete enough for `project-doc-pack` to split into AGENTS.md and the docs without inventing anything.

Core principle: **don't duplicate brainstorming.** If a step is in brainstorming, follow brainstorming's version.

## When to use

- "I have an idea for an app/site/tool", "help me spec this", "grill me on my idea", "I want Claude/Codex to build X"
- No `docs/`, PRD, AGENTS.md or CLAUDE.md describing the product yet

**Not for:** changes to an existing codebase (plain brainstorming, bounded path), or when a complete spec already exists (go straight to `project-doc-pack`).

## Process

```dot
digraph idea_to_spec {
  "Invoke superpowers:brainstorming\n(architectural path)" -> "Clarifying questions\n+ coverage checklist";
  "Clarifying questions\n+ coverage checklist" -> "Approaches, design sections\n(brainstorming as written)";
  "Approaches, design sections\n(brainstorming as written)" -> "Write spec\n+ provenance tags, risks, open questions";
  "Write spec\n+ provenance tags, risks, open questions" -> "Spec self-review\n+ coverage check";
  "Spec self-review\n+ coverage check" -> "User approves spec?";
  "User approves spec?" -> "Write spec\n+ provenance tags, risks, open questions" [label="changes"];
  "User approves spec?" -> "project-doc-pack on the spec" [label="yes"];
  "project-doc-pack on the spec" -> "superpowers:writing-plans";
}
```

1. **Invoke `superpowers:brainstorming`.** A new project is the architectural path; say so when you classify. If superpowers isn't installed, tell the user once that it's recommended, then run its core loop yourself: one question per message, multiple choice where possible, 2–3 approaches with a recommendation, the design in sections approved one at a time, then the written spec for review. Everything below still applies.
2. **During clarifying questions, work through the coverage checklist** in `references/question-bank.md`. It is ordered by what's most expensive to change later. Brainstorming's rules still apply: one question per message, multiple choice when possible, skip what's already answered, default the cheap stuff.
3. **Approaches and design sections:** exactly as brainstorming says.
4. **Write the spec** to brainstorming's path (`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`) using the skeleton in the question bank, with these additions:
   - **Provenance tag on every decision:** `[decided]` the user said it · `[accepted]` you proposed it, the user agreed · `[assumed]` a cheap default you applied · `[open]` deferred. Later readers need to know which choices came from the project owner.
   - **Riskiest assumptions** — what must be true for this to work that nobody has confirmed, and the cheapest check for each.
   - **Out of scope** stated explicitly.
   - **Rules that must never break**, each with its reason.
5. **Self-review:** brainstorming's four checks, plus: every checklist area is answered, `[assumed]`, or `[open]`. An `[open]` item is allowed (brainstorming's "no TBD" check is satisfied by an owner and a "needed by" date in Open questions); a silently missing area is not.
6. **User reviews the written spec** — brainstorming's gate, unchanged.
7. **After approval, run `project-doc-pack` on the spec, then `superpowers:writing-plans`.** Brainstorming normally goes straight to writing-plans and forbids other skills in between; that rule exists to stop implementation starting early. `project-doc-pack` writes documentation only — no code, scaffolding or dependencies — and the plan is better when it can point at RULES and TASKS. Say in one line that you're inserting this step, so the user can skip it.

## Behaviour during the questions

These sharpen brainstorming's "YAGNI ruthlessly" for someone with only an idea:

- **Challenge in one sentence** when an answer contradicts an earlier one, adds scope without a link to the success criteria, or rests on something unconfirmed (a customer who hasn't said yes, an untried integration). Ask: keep, cut, or `[open]`? Don't lecture, don't refuse.
- **Price additions:** "X means another auth path / two more screens / a new table."
- **Never invent facts the user would know:** names, dates, prices, headcounts, legal positions. Ask, or mark `[open]`.
- **"You decide"** for a block → apply defaults, tag `[accepted]`, list them for one yes/no.
- **Progress line** every few answers: areas covered / open. People quit loops that feel endless.

## Red flags

| Thought | Reality |
|---|---|
| "I'll run my own question loop, it's faster" | Brainstorming owns the loop. Add the checklist to it. |
| "The user is excited, I'll skip the riskiest-assumption question" | That's exactly when it matters most. Ask it. |
| "I'll fill the company name / date myself so the spec looks complete" | Invented facts become rules agents follow. Mark `[open]`. |
| "Spec approved, I'll go straight to writing-plans" | Run project-doc-pack first unless the user said to skip it. |
