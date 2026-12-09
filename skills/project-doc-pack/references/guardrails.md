# Agent guardrails

How to turn the source's "must never happen" rules into settings Claude Code enforces, instead of prose an agent may forget. Read this when Step 1 found any agent-action rule or any trigger below.

## Contents
1. Decide whether the project needs guardrails
2. Product rule or agent action?
3. Where each rule lives
4. Trigger → rules catalogue
5. `.claude/settings.json` template
6. Auto mode block for SECURITY.md
7. Verification hooks
8. Checks before reporting

## 1. Decide whether the project needs guardrails

Generate guardrails only when the source shows at least one trigger:

| Trigger | Signal in the source |
|---|---|
| Secrets on disk | `.env`, API keys, service-role keys, certificates, cloud credentials |
| Production deploys or infrastructure | a prod environment, deploy command, IaC, DNS |
| Remote database | migrations, a hosted DB, destructive DB tooling |
| Personal or regulated data | users, emails, GDPR/HIPAA, retention rules |
| Payments | a payment provider, live vs test keys |
| Third-party data flows | sending data to an outside API, analytics, LLM calls |
| Public repository | open-source, or the source says the repo is public |

No trigger (a local script, a prototype with no data): write no settings file. Put one line in AGENTS.md: "No agent guardrails configured; add them when the project gets secrets, users or a deploy target."

## 2. Product rule or agent action?

Classify every "never" rule from the inventory before placing it:

- **Product rule**: something the *app* must never do ("a day can't open before its date", "a user never sees another tenant's data"). It belongs in RULES.md, the code and the tests. A permission setting can't enforce it.
- **Agent action**: something the *coding agent* could do while working ("read `.env`", "push to main", "run migrations on prod", "paste user rows into a fixture"). It gets a guardrail from the table below.

Some rules are both (tenant isolation: app rule + "never query prod with the service-role key"). Split them into two rows.

## 3. Where each rule lives

From firmest to softest. Pick the firmest layer that can express the rule.

| Layer | Use for | File | Notes |
|---|---|---|---|
| `permissions.deny` | Tool calls that must never run: secret files, prod deploy commands, force-push | `.claude/settings.json` (committed) | Checked before the auto mode classifier; neither the classifier nor the user's request overrides it. An allow rule can't carve an exception out of a deny rule. |
| `permissions.ask` | Human checkpoint: push, PR, staging deploy | `.claude/settings.json` | In auto mode Claude can push to the working repo, default branch included, without a prompt unless an ask rule exists. |
| `sandbox` | Bash and its child processes (installs, tests, scripts) reading secrets or calling unknown hosts | `.claude/settings.json` | Covers shell commands only. File tools follow permission rules; hooks and MCP servers run outside the sandbox. |
| `autoMode` (`environment`, `soft_deny`, `hard_deny`) | Prose rules for the auto mode classifier: trusted infrastructure, "never send data to X" | `~/.claude/settings.json` or managed settings | The classifier ignores `autoMode` in `.claude/settings.json` and `.claude/settings.local.json`, so never write it into the repo. Put a ready-to-paste block in SECURITY.md. |
| Plain sentence in AGENTS.md | Conventions and judgment calls a pattern can't express | `AGENTS.md` | The classifier reads the same instruction files Claude loads, so a plain "don't force-push" steers both. Easy to lose in long sessions; prefer a setting when one fits. |
| Hook with exit code 2 | "Done" must mean checks pass | `.claude/settings.json` + `.claude/hooks/gate.sh` | See section 7. |

Pattern limits to keep in mind when writing rules:
- `Read(...)` / `Edit(...)` rules use gitignore-style paths: a bare name such as `Read(.env)` matches at any depth; `/path` anchors at the project root; `//path` is absolute; `~/path` is home.
- A `Read` deny stops the Read tool, not `cat .env` in Bash. Pair it with `sandbox.filesystem.denyRead`.
- `Bash(git push *)` matches commands that *start* with `git push`. `git -C dir push` slips past; note that in SECURITY.md rather than piling up variants.
- Sandbox paths differ from permission paths: in project settings `./x` (or `x`) is the project root, `/x` is absolute, `~/x` is home.

## 4. Trigger → rules catalogue

Use only rows whose trigger is present, and only commands the source actually names. Replace `<…>` with the project's real values; if a value is unknown, write the row in SECURITY.md as `[open]` and leave it out of the settings file.

| Trigger | `permissions.deny` | `permissions.ask` | `sandbox` | `autoMode` (user settings) |
|---|---|---|---|---|
| Secrets on disk | `Read(.env)`, `Edit(.env)`, `Read(.env.local)`, `Read(.env.*.local)`, `Read(.env.production)`, `Read(*.pem)`, `Read(*.key)`, `Read(secrets/**)` | — | `filesystem.denyRead` with the same paths as `./…`; `credentials.envVars` deny for named tokens | — |
| Prod deploy / IaC | the exact prod deploy command, e.g. `Bash(<deploy-cli> --prod *)`, `Bash(terraform apply *)` | staging deploy command | — | `environment`: "Sensitive remote targets: <prod project/namespace>"; `hard_deny`: "Never deploy to production from a session; releases go through CI" |
| Remote database | the destructive commands the stack provides, e.g. `Bash(<db-cli> db reset *)` | migration command against a remote DB | — | `soft_deny`: "Running migrations against any remote database needs an explicit request naming the database" |
| Personal data | — | — | — | `environment`: "Sensitive data locations: <tables/buckets holding personal data>"; `hard_deny`: "Never copy production rows into the repo, fixtures, logs or prompts" |
| Payments | — | — | `credentials.envVars` deny for the live key variable | `hard_deny`: "Never call the payment provider in live mode; only test-mode keys" |
| Third-party data flows | — | — | `network.allowedDomains`: the registries and APIs the source names (none if it names none) | `hard_deny`: "Never send repository contents or user data to services not listed in DEPLOYMENT.md" |
| Public repository | — | — | — | `environment`: "Repository visibility: public" |
| Any repo with a remote | `Bash(git push --force *)`, `Bash(git push -f *)` | `Bash(git push *)`, `Bash(gh pr create *)` | — | `environment`: "Source control: <org/repo URL>" |

Don't deny `.env.*` as a whole: it also blocks `.env.example`, which agents need to read, and no allow rule can undo it.

## 5. `.claude/settings.json` template

Include only the blocks the catalogue produced. Example for a project with secrets, a remote DB, a prod deploy and known test commands:

```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Edit(.env)",
      "Read(.env.local)",
      "Read(.env.production)",
      "Bash(git push --force *)",
      "Bash(git push -f *)",
      "Bash(vercel --prod *)",
      "Bash(supabase db reset *)"
    ],
    "ask": [
      "Bash(git push *)",
      "Bash(gh pr create *)",
      "Bash(supabase db push *)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "denyRead": ["./.env", "./.env.local", "./.env.production"]
    },
    "credentials": {
      "envVars": [{ "name": "SUPABASE_SERVICE_ROLE_KEY", "mode": "deny" }]
    }
  },
  "hooks": {
    "PostToolUse": [
      { "matcher": "Edit|Write", "hooks": [{ "type": "command", "command": "bash \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/gate.sh npm run lint" }] }
    ],
    "TaskCompleted": [
      { "hooks": [{ "type": "command", "command": "bash \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/gate.sh npm run test:unit" }] }
    ],
    "Stop": [
      { "hooks": [{ "type": "command", "command": "bash \"$CLAUDE_PROJECT_DIR\"/.claude/hooks/gate.sh npm test" }] }
    ]
  }
}
```

Leave `network.allowedDomains` out unless the source lists the hosts: in auto mode an unlisted host is refused, so a guessed list breaks installs.

## 6. Auto mode block for SECURITY.md

Write this into `docs/SECURITY.md` under "Agent guardrails", filled from the catalogue. Tell the reader to add it to `~/.claude/settings.json` (or run `/auto-mode-setup`, or use the Auto mode tab in `/permissions`), then check it with `claude auto-mode config` and `claude auto-mode critique`. Keep `"$defaults"` in every list so the built-in rules stay.

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.com/<org>/<repo>",
      "Sensitive remote targets: <prod project or namespace>",
      "Sensitive data locations: <tables or buckets with personal data>"
    ],
    "soft_deny": [
      "$defaults",
      "Running migrations against any remote database needs an explicit request naming the database"
    ],
    "hard_deny": [
      "$defaults",
      "Never send repository contents or user data to services not listed in docs/DEPLOYMENT.md"
    ]
  }
}
```

Entries are prose, read like instructions to a new engineer: name the real target and say why.

## 7. Verification hooks

Add hooks only when the source names the exact lint/test commands. Each check should give a clear pass or fail; a hook that only prints advice adds noise.

| Event | Runs | Exit 2 means |
|---|---|---|
| `PostToolUse` (matcher `Edit\|Write`) | fast lint/format check | the output goes back to Claude to fix (the edit already happened) |
| `TaskCompleted` | fast tests related to tasks | the task isn't marked complete |
| `Stop` | the full test suite | Claude keeps working instead of stopping |

Exit code 1 blocks nothing: most test runners exit 1 on failure, so a hook that passes their code through lets broken work through. The wrapper converts any failure to exit 2. Save as `.claude/hooks/gate.sh`:

```bash
#!/usr/bin/env bash
# Usage: gate.sh <check command...>
# Runs a check. On failure, sends the last lines of its output to Claude and
# exits 2 so the hook blocks (task stays open, or Claude keeps working).
input=$(cat)
# A Stop hook that already sent Claude back once lets it stop, so it can't loop.
if printf '%s' "$input" | grep -Eq '"stop_hook_active"[[:space:]]*:[[:space:]]*true'; then
  exit 0
fi
cd "$CLAUDE_PROJECT_DIR" || exit 1
if ! out=$("$@" 2>&1); then
  printf 'Check failed: %s\n%s\n' "$*" "$(printf '%s\n' "$out" | tail -n 40)" >&2
  exit 2
fi
exit 0
```

Hooks run outside the sandbox with the user's full access, so they call only the project's own commands.

## 8. Checks before reporting

- `python3 -m json.tool .claude/settings.json` succeeds.
- No `autoMode` key in `.claude/settings.json`.
- No deny rule matches `.env.example`.
- Every command in a deny/ask rule appears in the source or DEPLOYMENT.md.
- Every agent-action rule in RULES.md names its layer in "Enforced by"; every product rule says "code + tests".
- `bash -n .claude/hooks/gate.sh` succeeds, if hooks were written.
