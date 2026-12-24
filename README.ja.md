# 3つのドキュメント、3つのセッション

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

**計画 → 開発 → 受け入れ。** 自分ではコードを書かず、AI コーディングエージェントに指示を出す人のための 3 セッション・ワークフローです。

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugin_%2B_skills-D97757)
![Codex](https://img.shields.io/badge/Codex-skills-412991)
![Cursor](https://img.shields.io/badge/Cursor-rules-000000)
![AGENTS.md](https://img.shields.io/badge/AGENTS.md-compatible-2ea44f)

```
# Claude Code で実行
/plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
/plugin install three-session@three-session-workflow
```

**判断だけを行い、コードは書かない**オーナー（owner）のための AI コーディング・ワークフローです。**計画 → 開発 → 受け入れ**の各ステップを別々の AI セッションが担当し、ルールは 3 つのドキュメントに書かれ、オーナーが承認して初めて有効になります。

```mermaid
flowchart TD
    O([オーナー：判断だけを行う]) -->|議論し、選択する| P[計画セッション]
    P -->|起草し、オーナーの承認後に有効| D[(PB · DoD · Incrementslist)]
    D --> B[開発セッション：1 increment = 1 ブランチ = 1 PR]
    B --> A{受け入れセッション：独立、スコープと DoD だけを確認}
    A -->|すべて合格| M([マージ])
    A -->|不合格あり| B
    A -->|2 回連続で不合格| S([停止し、オーナーにブロッカーの説明を書く])
```

## 何を解決するか

- 1 つの AI セッションがコードを書き、自分で「完了」と宣言し、誰も独立に確認しない。→ 開発と受け入れを別のセッションに分け、受け入れはチェックコマンドの終了コードだけを信用します。
- AI がこっそり要件やルールを変える。→ ルール文書はエージェントにとって読み取り専用です。CI チェックにより、ルール文書に触れた PR は自動的に赤くなり、マージできるのはあなただけです。
- 同じ不具合がいつまでも繰り返される。→ 同じ increment で受け入れに 2 回連続で失敗するとループを止め、あなたに説明を書きます。
- 未決の質問が一度に大量に届く。→ 質問は 1 回に 1 つ、推奨の選択肢つきです。

## 中心となるルール

1. **3 つのルール文書**：プロダクトバックログ（Product Backlog、PB）は何を作るかを書きます。完成の定義（Definition of Done、DoD）は完了基準を列挙し、**どの項目もコマンドで確認できます**。増分リスト（Incrementslist）は各 increment のスコープと受け入れチェックを示します。
2. **ルール文書はエージェントにとって読み取り専用です。** エージェントは変更を提案するだけで、承認とマージはオーナーが行います。GitHub Actions のチェック `rule-files` により、ルールファイルに触れた PR は赤くなります。
3. **新しい関門を増やさない**：どのセッションも、レビュー・監査・プロセス手順を文書に追加してはいけません。
4. **質問は 1 回に 1 つ**、選択肢と推奨を添えます。回答に影響されない部分の作業は先に進めます。
5. **黙って止まらない**：中断するときは必ず理由を述べます。

## このリポジトリの内容

| パス | 内容 | 対象 |
| --- | --- | --- |
| `prompts/en/`, `prompts/zh/` | 3 つのプレーンテキスト・プロンプト（計画 / 開発 / 受け入れ）。英語版と中国語版 | あらゆるチャット AI（ChatGPT、Claude.ai など）：貼り付けて使う |
| `skills/` | 4 つの Agent Skills（`SKILL.md`）：`plan-session`, `dev-session`, `accept-session`, `three-session-setup` | Claude Code（スラッシュコマンドとしても使える）、OpenAI Codex |
| `skills/three-session-setup/templates/` | ルールのテンプレート：`AGENTS.md`, `CLAUDE.md`、3 つのルール文書、改ざん防止チェック `rule-files.yml`（英語版と中国語版） | あなたのプロジェクトのリポジトリ |
| `cursor/.cursor/rules/` | 3 つの Cursor ルール（`.mdc`、手動で適用） | Cursor |
| `.claude-plugin/` | Claude Code のプラグインとマーケットプレイスのマニフェスト | Claude Code でコマンド 1 つでインストール |

## インストール

**ステップ 1（すべてのツール共通）：ルールのテンプレートをプロジェクトに置きます。** `skills/three-session-setup/templates/en/` 以下のファイルをプロジェクトのルートにコピーし、`templates/github/workflows/rule-files.yml` を `.github/workflows/` にコピーします。Claude Code または Codex を使う場合は、スキルをインストールして `three-session-setup` を実行すれば、エージェントがコピーしてくれます。

`AGENTS.md` はオープンなフォーマットで、Codex、Cursor、GitHub Copilot、Gemini CLI、Windsurf、Aider、Zed などが読み込みます（[agents.md](https://agents.md/) を参照）。Claude Code は `CLAUDE.md` を読みます。テンプレートの `CLAUDE.md` は `@AGENTS.md` の 1 行だけで、`AGENTS.md` をインポートするため、ルールは 1 か所にまとまります。

**ステップ 2：使っているツールに合わせて 3 つのセッションをインストールします。**

- **Claude Code（プラグイン、推奨）**：Claude Code で次を実行します
  ```
  /plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
  /plugin install three-session@three-session-workflow
  ```
  その後、`/three-session:plan-session`、`/three-session:dev-session INC-01`、`/three-session:accept-session INC-01 #12`、`/three-session:three-session-setup en` を使います。
- **Claude Code（手動）**：`skills/` 以下の 4 つのフォルダをプロジェクトの `.claude/skills/`（このプロジェクトのみ）または `~/.claude/skills/`（すべてのプロジェクト）にコピーします。コマンドは `/plan-session`、`/dev-session INC-01` などになります。カスタムスラッシュコマンド（`.claude/commands/`）はスキルに統合されたので、ほかに必要なものはありません。
- **OpenAI Codex**：`skills/` 以下の 4 つのフォルダをプロジェクトの `.agents/skills/` または `~/.agents/skills/` にコピーします。Codex では `/skills` で選ぶか、`$dev-session INC-01` と入力します。
- **Cursor**：`cursor/.cursor/rules/` 以下の `.mdc` ファイルをプロジェクトの `.cursor/rules/` にコピーします。チャットで `@dev-session` と increment の ID を入力します。
- **チャットアプリやその他のツール**：`prompts/en/` の該当ファイルを開き、コードブロックのコピーボタンを使って、新しいチャットの冒頭に貼り付けます。

## 使い方

1. **計画**：セッションを開き、計画セッションを実行します。3 つの文書が望みどおりの内容になるまで AI と作業し、自分でマージします。
2. **開発**：increment ごとに新しいセッションを開き、increment の ID を付けて開発セッションを実行します。PR が 1 つ作られます。
3. **受け入れ**：**さらに別の新しい**セッション（コードを書いたセッションは不可）を開き、increment の ID と PR を付けて受け入れセッションを実行します。すべて合格し、`AGENTS.md` が許可していればマージします。そうでなければ、開発セッション向けに PR へ "Acceptance FAIL #n" を投稿します。
4. 同じ increment が 2 回連続で不合格になると、受け入れセッションは停止し、短いブロッカーの説明をあなたに書きます。

## エージェント向け：Kickinpon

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

## コントリビュート

Issue と PR を歓迎します。[CONTRIBUTING.md](CONTRIBUTING.md) をご覧ください。役に立ったら、Star を付けていただけると他の人にも見つけてもらいやすくなります。

## ライセンス

MIT。[LICENSE](LICENSE) を参照してください。
