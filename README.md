# 三份文档、三个会话 / Three docs, three sessions

**Plan → build → accept.** A three-session workflow for people who direct AI coding agents instead of writing code.
**规划 → 开发 → 验收。** 给"指挥 AI 写代码、自己不写代码"的人用的三会话工作流。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugin_%2B_skills-D97757)
![Codex](https://img.shields.io/badge/Codex-skills-412991)
![Cursor](https://img.shields.io/badge/Cursor-rules-000000)
![AGENTS.md](https://img.shields.io/badge/AGENTS.md-compatible-2ea44f)
![zh/en](https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E4%B8%AD%E6%96%87_%7C_English-lightgrey)

```
# In Claude Code / 在 Claude Code 里运行
/plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
/plugin install three-session@three-session-workflow
```

[中文](#中文) · [English](#english)

---

## 中文

一套给"只做决定、不写代码"的负责人（owner）用的 AI 编程工作流：**规划 → 开发 → 验收**，每一步由一个独立的 AI 会话完成，规则写在三份文档里，负责人批准后才生效。

```mermaid
flowchart TD
    O([负责人：只做决定]) -->|讨论、选择| P[规划会话]
    P -->|起草，负责人批准后生效| D[(PB · DoD · 增量清单)]
    D --> B[开发会话：一个 increment = 一个分支 = 一个 PR]
    B --> A{验收会话：独立，只按范围 + DoD 检查}
    A -->|全部通过| M([合并])
    A -->|有失败| B
    A -->|连续失败 2 次| S([停下，写卡点说明给负责人])
```

### 解决什么问题

- AI 在一个会话里既写代码又自己宣布"做完了"，没人独立核对。→ 开发和验收分成两个会话，验收只认检查命令的退出码。
- AI 悄悄改需求、改规则。→ 规则文档对 agent 只读，CI 检查让改规则的 PR 自动变红，只能你合并。
- 同一个问题来回循环，越修越乱。→ 同一 increment 连续验收失败 2 次就停下，写说明给你。
- 一次抛给你一堆待定问题。→ 一次一个问题，带推荐选项。

### 核心规则

1. **三份规则文档**：产品待办清单（Product Backlog，PB）写做什么；完成定义（Definition of Done，DoD）写完成标准，**每一条都能用命令检查**；增量清单（Incrementslist）写每次开发的范围和验收条款。
2. **agent 对规则文档只读**。改动只能提议，由负责人批准并亲自合并；GitHub Actions 检查 `rule-files` 让改到规则文件的 PR 自动变红。
3. **不新增审批关卡**：任何会话都不得在文档里加审核、审计或流程步骤。
4. **一次问一个问题**，给选项和推荐；回答前先做不受影响的部分。
5. **停下必须说明原因**。

### 仓库里有什么

| 路径 | 是什么 | 给谁用 |
| --- | --- | --- |
| `prompts/zh/`、`prompts/en/` | 三段纯文本提示词（规划 / 开发 / 验收） | 任何聊天式 AI：ChatGPT、Claude.ai、Kimi、DeepSeek 等，直接粘贴 |
| `skills/` | 4 个 Agent Skills（`SKILL.md`）：`plan-session`、`dev-session`、`accept-session`、`three-session-setup` | Claude Code（同时也是斜杠命令）、OpenAI Codex |
| `skills/three-session-setup/templates/` | 规则模板：`AGENTS.md`、`CLAUDE.md`、三份规则文档、防篡改检查 `rule-files.yml`（中英各一套） | 放进你的项目仓库 |
| `cursor/.cursor/rules/` | 3 条 Cursor 规则（`.mdc`，手动调用） | Cursor |
| `.claude-plugin/` | Claude Code 插件（plugin）和插件市场（marketplace）清单 | Claude Code 一条命令安装 |

### 安装

**第 1 步（所有工具通用）：把规则模板放进你的项目。** 复制 `skills/three-session-setup/templates/zh/` 下的文件到项目根目录，`templates/github/workflows/rule-files.yml` 复制到 `.github/workflows/`。用 Claude Code 或 Codex 的话，装好技能后运行 `three-session-setup` 让 agent 帮你复制。

`AGENTS.md` 是开放格式，Codex、Cursor、GitHub Copilot、Gemini CLI、Windsurf、Aider、Zed 等都会读（见 [agents.md](https://agents.md/)）。Claude Code 读 `CLAUDE.md`，模板里的 `CLAUDE.md` 只有一行 `@AGENTS.md`，意思是"导入 AGENTS.md"，两边规则保持一份。

**第 2 步：按你用的工具安装三个会话。**

- **Claude Code（插件，推荐）**：在 Claude Code 里运行
  ```
  /plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
  /plugin install three-session@three-session-workflow
  ```
  然后用 `/three-session:plan-session`、`/three-session:dev-session INC-01`、`/three-session:accept-session INC-01 #12`、`/three-session:three-session-setup zh`。
- **Claude Code（手动）**：把 `skills/` 下的 4 个文件夹复制到项目的 `.claude/skills/`（只对这个项目）或 `~/.claude/skills/`（所有项目）。命令变成 `/plan-session`、`/dev-session INC-01` 等。旧的斜杠命令格式 `.claude/commands/` 已并入技能（skills），不需要另装。
- **OpenAI Codex**：把 `skills/` 下的 4 个文件夹复制到项目的 `.agents/skills/` 或 `~/.agents/skills/`。在 Codex 里用 `/skills` 选择，或输入 `$dev-session INC-01`。
- **Cursor**：把 `cursor/.cursor/rules/` 下的 `.mdc` 文件复制到项目的 `.cursor/rules/`。对话里输入 `@dev-session` 调用，再写上 increment 编号。
- **聊天应用或其他工具**：打开 `prompts/zh/` 里对应的文件，点代码块右上角的复制按钮，粘贴到新对话开头。

### 怎么用

1. **规划**：开一个会话，运行规划会话。和 AI 讨论，把三份文档写到负责人满意，然后负责人合并。
2. **开发**：每个 increment 开一个新会话，运行开发会话并写上编号。它会开一个 PR。
3. **验收**：再开一个**新**会话（不能用写代码的那个），运行验收会话，写上编号和 PR。通过就合并（`AGENTS.md` 允许时），不通过就在 PR 上留 "Acceptance FAIL #n" 退回开发会话。
4. 同一个 increment 连续失败 2 次，验收会话会停下，写一段卡点说明给你。

### 参与贡献

欢迎提 Issue 和 PR，见 [CONTRIBUTING.md](CONTRIBUTING.md)。觉得有用的话，点个 Star 让更多人看到。

### 许可证

MIT，见 [LICENSE](LICENSE)。

---

## English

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

### What it fixes

- One AI session writes the code and also declares it done, with no independent check. → Building and accepting are separate sessions, and acceptance trusts only the exit codes of check commands.
- The AI quietly changes the requirements or the rules. → Rule docs are read-only for agents; a CI check turns any PR that touches them red, so only you merge it.
- The same bug loops forever. → Two acceptance failures in a row on one increment stop the loop with a note to you.
- A wall of open questions at once. → One question at a time, with a recommended option.

### Core rules

1. **Three rule docs**: the Product Backlog (PB) says what to build; the Definition of Done (DoD) lists done criteria, **each checkable by a command**; the Incrementslist gives each increment's scope and acceptance checks.
2. **Rule docs are read-only for agents.** Agents only propose changes; the owner approves and merges them. The GitHub Actions check `rule-files` turns any PR that touches a rule file red.
3. **No new gates**: no session may add reviews, audits or process steps to the docs.
4. **One question at a time**, with options and a recommendation; keep working on what the answer doesn't affect.
5. **Never stop silently**: every pause states its reason.

### What's in this repo

| Path | What | For |
| --- | --- | --- |
| `prompts/en/`, `prompts/zh/` | Three plain-text prompts (planning / development / acceptance) | Any chat AI (ChatGPT, Claude.ai, …): paste them |
| `skills/` | 4 Agent Skills (`SKILL.md`): `plan-session`, `dev-session`, `accept-session`, `three-session-setup` | Claude Code (where they are also slash commands), OpenAI Codex |
| `skills/three-session-setup/templates/` | Rule templates: `AGENTS.md`, `CLAUDE.md`, the three rule docs, the `rule-files.yml` anti-tamper check (English and Chinese) | Your project repo |
| `cursor/.cursor/rules/` | 3 Cursor rules (`.mdc`, applied manually) | Cursor |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests | One-command install in Claude Code |

### Install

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

### How to use it

1. **Plan**: open a session and run the planning session. Work with the AI until the three docs say what you want, then merge them yourself.
2. **Build**: open a new session per increment and run the development session with the increment ID. It opens one PR.
3. **Accept**: open **another new** session (never the one that wrote the code) and run the acceptance session with the increment ID and PR. It merges if everything passes and `AGENTS.md` allows it; otherwise it posts "Acceptance FAIL #n" on the PR for the development session.
4. If the same increment fails twice in a row, the acceptance session stops and writes you a short blocker note.

### Contributing

Issues and PRs are welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). If this helps you, a star helps others find it.

### License

MIT, see [LICENSE](LICENSE).
