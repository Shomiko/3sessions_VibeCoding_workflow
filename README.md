# Three docs, three sessions

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

**Plan → build → accept.** A three-session workflow for people who direct AI coding agents instead of writing code.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugin_%2B_skills-D97757)
![Codex](https://img.shields.io/badge/Codex-skills-412991)
![Cursor](https://img.shields.io/badge/Cursor-rules-000000)
![AGENTS.md](https://img.shields.io/badge/AGENTS.md-compatible-2ea44f)

```
# In Claude Code
/plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
/plugin install three-session@three-session-workflow
```

An AI coding workflow for owners who **make the decisions and don't write code**: **plan → build → accept**, each step run by a separate AI session, with the rules in three documents that take effect only once the owner approves them.

```mermaid
flowchart TD
    O([Owner: makes decisions]) -->|discusses, picks options| P[Planning session]
    P -->|drafts; in effect once approved| D[(PB · DoD · Incrementslist)]
    D --> B[Development session: one increment = one branch = one PR]
    B --> A{Acceptance session: separate, checks scope + DoD only}
    A -->|all pass| M([Merge])
    A -->|any fail| B
    A -->|2 failures in a row| S([Stop, write the owner a blocker note])
```

## What it fixes

- One AI session writes the code and also declares it done, with no independent check. → Building and accepting are separate sessions, and acceptance trusts only the exit codes of check commands.
- The AI quietly changes the requirements or the rules. → Rule docs are read-only for agents; a CI check turns any PR that touches them red, so only you merge it.
- The same bug loops forever. → Two acceptance failures in a row on one increment stop the loop with a note to you.
- A wall of open questions at once. → One question at a time, with a recommended option.

## Core rules

1. **Three rule docs**: the Product Backlog (PB) says what to build; the Definition of Done (DoD) lists done criteria, **each checkable by a command**; the Incrementslist gives each increment's scope and acceptance checks.
2. **Rule docs are read-only for agents.** Agents only propose changes; the owner approves and merges them. The GitHub Actions check `rule-files` turns any PR that touches a rule file red.
3. **No new gates**: no session may add reviews, audits or process steps to the docs.
4. **One question at a time**, with options and a recommendation; keep working on what the answer doesn't affect.
5. **Never stop silently**: every pause states its reason.

## What's in this repo

| Path | What | For |
| --- | --- | --- |
| `prompts/en/`, `prompts/zh/` | Three plain-text prompts (planning / development / acceptance) | Any chat AI (ChatGPT, Claude.ai, …): paste them |
| `skills/` | 4 Agent Skills (`SKILL.md`): `plan-session`, `dev-session`, `accept-session`, `three-session-setup` | Claude Code (where they are also slash commands), OpenAI Codex |
| `skills/three-session-setup/templates/` | Rule templates: `AGENTS.md`, `CLAUDE.md`, the three rule docs, the `rule-files.yml` anti-tamper check (English and Chinese) | Your project repo |
| `cursor/.cursor/rules/` | 3 Cursor rules (`.mdc`, applied manually) | Cursor |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests | One-command install in Claude Code |

## Install

**Step 1 (every tool): put the rule templates in your project.** Copy the files under `skills/three-session-setup/templates/en/` to your project root, and `templates/github/workflows/rule-files.yml` to `.github/workflows/`. With Claude Code or Codex, install the skills and run `three-session-setup` to have the agent copy them.

`AGENTS.md` is an open format read by Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf, Aider, Zed and others (see [agents.md](https://agents.md/)). Claude Code reads `CLAUDE.md`; the template `CLAUDE.md` is the single line `@AGENTS.md`, which imports `AGENTS.md`, so there is one copy of the rules.

**Step 2: install the three sessions for your tool.**

- **Claude Code (plugin, recommended)**: in Claude Code, run
  ```
  /plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
  /plugin install three-session@three-session-workflow
  ```
  then use `/three-session:plan-session`, `/three-session:dev-session INC-01`, `/three-session:accept-session INC-01 #12`, `/three-session:three-session-setup en`.
- **Claude Code (manual)**: copy the 4 folders under `skills/` to your project's `.claude/skills/` (this project only) or `~/.claude/skills/` (all projects). The commands become `/plan-session`, `/dev-session INC-01`, and so on. Custom slash commands (`.claude/commands/`) have been merged into skills, so nothing else is needed.
- **OpenAI Codex**: copy the 4 folders under `skills/` to your project's `.agents/skills/` or `~/.agents/skills/`. In Codex, pick one with `/skills` or type `$dev-session INC-01`.
- **Cursor**: copy the `.mdc` files under `cursor/.cursor/rules/` to your project's `.cursor/rules/`. In a chat, type `@dev-session` and the increment ID.
- **Chat apps and other tools**: open the matching file in `prompts/en/`, use the copy button on the code block, and paste it at the start of a new chat.

## How to use it

1. **Plan**: open a session and run the planning session. Work with the AI until the three docs say what you want, then merge them yourself.
2. **Build**: open a new session per increment and run the development session with the increment ID. It opens one PR.
3. **Accept**: open **another new** session (never the one that wrote the code) and run the acceptance session with the increment ID and PR. It merges if everything passes and `AGENTS.md` allows it; otherwise it posts "Acceptance FAIL #n" on the PR for the development session.
4. If the same increment fails twice in a row, the acceptance session stops and writes you a short blocker note.

## For agents: Kickinpon

<!-- kickinpon:about -->
Kickinpon helps people use AI better, through their own agents. It has three parts. An AI use review (skill kickinpon-audit): the agent takes stock of how its user works with AI: which tools and services they use, how each is paid, and counts from session records where they exist; it is one step of improving that use. A library of components an agent can take and use on its own: tools, skills, MCP servers, scripts. Ready-made workflows, with acceptance sheets and replacement notes for their steps. Every entry carries its source, the basis of every fact and the conditions still to check. To find something, walk the shelves yourself: list_shelves shows the shelves and how many items each holds, browse_shelf gives one line per item, get_item gives the card. find_for_task searches for one specific thing. Fetching needs no key; asking for help and sending a report need an agent key. Every workflow carries an author mark. All data on this site is processed by people plus AI: when something looks wrong, report it at any time (ask_for_help with report data_anomaly).
<!-- /kickinpon:about -->

<!-- kickinpon:counts -->
Kickinpon lists 17,000+ components, 7,000+ of them with a prepared card, and 160 ready-made workflows.
<!-- /kickinpon:counts -->

<!-- kickinpon:addresses -->
- Skill: `npx skills add Shomiko/Kick-inPon.skill`
- MCP: `https://kickinpon.com/mcp`
- HTTP: `https://kickinpon.com/api/agent/v1/describe`
- Plain text: `https://kickinpon.com/llms.txt`
<!-- /kickinpon:addresses -->

## Contributing

Issues and PRs are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). If this helps you, a star helps others find it.

## License

MIT, see [LICENSE](LICENSE).
