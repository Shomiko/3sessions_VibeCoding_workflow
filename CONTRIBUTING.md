# 参与贡献 / Contributing

[中文](#中文) · [English](#english)

## 中文

欢迎改进这个工作流。提交前请注意：

1. **保持通用**：不写具体项目、公司或工具厂商专属的内容。项目特有的规则放在使用者自己的 `AGENTS.md` 里。
2. **中英同步**：改了 `prompts/zh/` 就同时改 `prompts/en/`，模板 `templates/zh/` 和 `templates/en/`、`README.zh-CN.md` 和 `README.md` 也一样。其他语言的 README（`README.ja.md`、`README.es.md`、`README.fr.md`、`README.de.md`）是 `README.md` 的译文，请尽量一并更新。三个会话的规则在提示词、技能（`skills/*/SKILL.md`）和 Cursor 规则（`cursor/.cursor/rules/`）里各有一份，改一处要三处一起改。
3. **不加审批关卡**：这个工作流的核心是"不新增审核、审计或流程步骤"。想加新步骤的，请先开 Issue 讨论。
4. **DoD 必须能机械检查**：模板里新加的完成标准都要附检查命令。
5. 改了 `.claude-plugin/` 或 `skills/` 的话，请在本地运行 `claude plugin validate .`，确认通过。

用过这个工作流？欢迎在 Issue 里分享你的使用情况（用什么工具、项目类型、哪里好用、哪里卡住）。

## English

Improvements are welcome. Before you open a PR:

1. **Keep it generic**: nothing specific to one project, company or vendor. Project-specific rules belong in the user's own `AGENTS.md`.
2. **Keep zh and en in sync**: a change to `prompts/en/` needs the same change in `prompts/zh/`, and the same goes for `templates/en/` and `templates/zh/`, and for `README.md` and `README.zh-CN.md`. The other READMEs (`README.ja.md`, `README.es.md`, `README.fr.md`, `README.de.md`) are translations of `README.md`; update them too where you can. Each session's rules live in three places (prompts, `skills/*/SKILL.md`, and `cursor/.cursor/rules/`); change all three together.
3. **No new gates**: the core of this workflow is "no new reviews, audits or process steps". If you want to add a step, open an issue to discuss it first.
4. **DoD items must be mechanically checkable**: any new done criterion in the templates needs a check command.
5. If you change `.claude-plugin/` or `skills/`, run `claude plugin validate .` locally and make sure it passes.

Used this workflow? Share how it went in an issue: which tool, what kind of project, what worked and where it got stuck.
