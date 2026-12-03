# claude

Personal Claude Code plugin marketplace.

| Plugin | What it is |
|---|---|
| [`team`](plugins/team/README.md) | Generic agent team (front, back, database, designer, ai, reviewer) that combines with each repo's own specialists. Off by default |
| [`guardrails`](plugins/guardrails/README.md) | Safety rules enforced with hooks: no commit or push, database writes only on local databases, confirmation before destructive changes. On everywhere |
| [`sdd`](plugins/sdd/README.md) | Spec-Driven Development orchestrator on demand: `/sdd:new`, `/sdd:continue`, `/sdd:ff`. The protocol loads only when you use them |

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup).
- **`jq`, required.** `guardrails` and `team` read every hook's input with it. Without it they fail closed: `guardrails` blocks every command and `team` blocks every call in a team project, until you install it.
- For `team` only:
  - `mysql` client: the `database` agent's `db-query` uses it on every query.
  - `docker`: only to check that a local database runs in a container.
  - `node` and `npm`: [Miniverse](#miniverse).

```bash
brew install jq node mysql-client
echo 'export PATH="/opt/homebrew/opt/mysql-client/bin:$PATH"' >> ~/.zshrc   # keg-only: Homebrew doesn't add it to PATH (Apple Silicon path)
```

## Install

To use the plugins, add the marketplace straight from GitHub:

```bash
claude plugin marketplace add MarckvsPerez/claude
claude plugin install guardrails@marcperez-plugins
claude plugin install team@marcperez-plugins
claude plugin install sdd@marcperez-plugins
```

To change them, clone the repo and add the marketplace from the folder instead. The repo is `claude`; the folder is `agent-team-kit`:

```bash
git clone https://github.com/MarckvsPerez/claude.git ~/Code/agent-team-kit
claude plugin marketplace add ~/Code/agent-team-kit
# then the same three 'claude plugin install' lines
```

Claude Code runs an installed copy, not the folder. After changing a plugin, bump `version` in its `.claude-plugin/plugin.json` and run `claude plugin update <plugin>@marcperez-plugins`.

`team` is off by default. Turn it on in each repo where you want the team:

```bash
claude plugin enable team@marcperez-plugins --scope project
```

## Miniverse

[`miniverse/`](miniverse) is the pixel-art office where the team works. The `team` plugin starts it and opens its window when a team session begins, and builds the office from the repo's `.claude/team.json`.

Run these in the marketplace folder: your clone, or `~/.claude/plugins/marketplaces/marcperez-plugins` if you added it from GitHub.

```bash
cd miniverse && npm install
scripts/login-item.sh install     # keep the server running from login (macOS LaunchAgent)
scripts/login-item.sh status
```

Characters: `scripts/fix-citizens.mjs && scripts/recolor-citizens.mjs` rebuilds the 8 looks from the 4 bundled sprites.

## Test

```bash
plugins/team/tests/run.sh
plugins/guardrails/tests/run.sh
```
