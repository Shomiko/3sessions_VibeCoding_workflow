# Trois documents, trois sessions

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md)

**Planifier → développer → accepter.** Un workflow en trois sessions pour celles et ceux qui dirigent des agents de programmation IA au lieu d'écrire du code.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugin_%2B_skills-D97757)
![Codex](https://img.shields.io/badge/Codex-skills-412991)
![Cursor](https://img.shields.io/badge/Cursor-rules-000000)
![AGENTS.md](https://img.shields.io/badge/AGENTS.md-compatible-2ea44f)

```
# Dans Claude Code
/plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
/plugin install three-session@three-session-workflow
```

Un workflow de programmation avec l'IA pour les responsables (owners) qui **prennent les décisions et n'écrivent pas de code** : **planifier → développer → accepter**, chaque étape étant confiée à une session d'IA distincte, avec des règles consignées dans trois documents qui n'entrent en vigueur qu'une fois approuvés par le responsable.

```mermaid
flowchart TD
    O([Responsable : prend les décisions]) -->|discute, choisit des options| P[Session de planification]
    P -->|rédige, en vigueur après approbation| D[(PB · DoD · Incrementslist)]
    D --> B[Session de développement : un increment = une branche = une PR]
    B --> A{Session d'acceptation : indépendante, ne vérifie que le périmètre + la DoD}
    A -->|tout passe| M([Fusionner])
    A -->|un échec| B
    A -->|2 échecs de suite| S([Arrêt, note de blocage écrite au responsable])
```

## Ce que ça corrige

- Une même session d'IA écrit le code et le déclare terminé, sans vérification indépendante. → Le développement et l'acceptation sont des sessions distinctes, et l'acceptation ne se fie qu'aux codes de sortie des commandes de vérification.
- L'IA modifie discrètement les exigences ou les règles. → Les documents de règles sont en lecture seule pour les agents ; une vérification CI fait passer au rouge toute PR qui y touche, si bien que vous seul la fusionnez.
- Le même bug tourne en boucle. → Deux échecs d'acceptation de suite sur un même increment arrêtent la boucle, avec une note à votre intention.
- Un mur de questions ouvertes d'un seul coup. → Une question à la fois, avec une option recommandée.

## Règles principales

1. **Trois documents de règles** : le Product Backlog (PB) dit quoi construire ; la Definition of Done (DoD) liste les critères d'achèvement, **chacun vérifiable par une commande** ; l'Incrementslist donne le périmètre et les vérifications d'acceptation de chaque increment.
2. **Les documents de règles sont en lecture seule pour les agents.** Les agents ne font que proposer des modifications ; le responsable les approuve et les fusionne. La vérification GitHub Actions `rule-files` fait passer au rouge toute PR qui touche un fichier de règles.
3. **Pas de nouvelle barrière** : aucune session ne peut ajouter de revues, d'audits ou d'étapes de processus aux documents.
4. **Une question à la fois**, avec des options et une recommandation ; le travail continue sur ce que la réponse n'affecte pas.
5. **Ne jamais s'arrêter en silence** : chaque pause indique sa raison.

## Contenu du dépôt

| Chemin | Quoi | Pour qui |
| --- | --- | --- |
| `prompts/en/`, `prompts/zh/` | Trois prompts en texte brut (planification / développement / acceptation), en anglais et en chinois | Toute IA conversationnelle (ChatGPT, Claude.ai, …) : à coller |
| `skills/` | 4 Agent Skills (`SKILL.md`) : `plan-session`, `dev-session`, `accept-session`, `three-session-setup` | Claude Code (où ce sont aussi des commandes slash), OpenAI Codex |
| `skills/three-session-setup/templates/` | Modèles de règles : `AGENTS.md`, `CLAUDE.md`, les trois documents de règles, la vérification anti-altération `rule-files.yml` (en anglais et en chinois) | Le dépôt de votre projet |
| `cursor/.cursor/rules/` | 3 règles Cursor (`.mdc`, appliquées manuellement) | Cursor |
| `.claude-plugin/` | Manifestes du plugin et du marketplace Claude Code | Installation en une commande dans Claude Code |

## Installation

**Étape 1 (tous les outils) : placez les modèles de règles dans votre projet.** Copiez les fichiers de `skills/three-session-setup/templates/en/` à la racine de votre projet, et `templates/github/workflows/rule-files.yml` dans `.github/workflows/`. Avec Claude Code ou Codex, installez les skills et lancez `three-session-setup` pour que l'agent les copie.

`AGENTS.md` est un format ouvert lu par Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf, Aider, Zed et d'autres (voir [agents.md](https://agents.md/)). Claude Code lit `CLAUDE.md` ; le `CLAUDE.md` du modèle se réduit à la ligne `@AGENTS.md`, qui importe `AGENTS.md`, de sorte qu'il n'existe qu'un seul exemplaire des règles.

**Étape 2 : installez les trois sessions pour votre outil.**

- **Claude Code (plugin, recommandé)** : dans Claude Code, lancez
  ```
  /plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
  /plugin install three-session@three-session-workflow
  ```
  puis utilisez `/three-session:plan-session`, `/three-session:dev-session INC-01`, `/three-session:accept-session INC-01 #12`, `/three-session:three-session-setup en`.
- **Claude Code (manuel)** : copiez les 4 dossiers de `skills/` dans `.claude/skills/` de votre projet (ce projet uniquement) ou dans `~/.claude/skills/` (tous les projets). Les commandes deviennent `/plan-session`, `/dev-session INC-01`, etc. Les commandes slash personnalisées (`.claude/commands/`) ont été intégrées aux skills, il n'y a donc rien d'autre à installer.
- **OpenAI Codex** : copiez les 4 dossiers de `skills/` dans `.agents/skills/` de votre projet ou dans `~/.agents/skills/`. Dans Codex, choisissez-en une avec `/skills` ou tapez `$dev-session INC-01`.
- **Cursor** : copiez les fichiers `.mdc` de `cursor/.cursor/rules/` dans `.cursor/rules/` de votre projet. Dans une conversation, tapez `@dev-session` et l'ID de l'increment.
- **Applications de chat et autres outils** : ouvrez le fichier correspondant dans `prompts/en/`, utilisez le bouton de copie du bloc de code et collez-le au début d'une nouvelle conversation.

## Mode d'emploi

1. **Planifier** : ouvrez une session et lancez la session de planification. Travaillez avec l'IA jusqu'à ce que les trois documents disent ce que vous voulez, puis fusionnez-les vous-même.
2. **Développer** : ouvrez une nouvelle session par increment et lancez la session de développement avec l'ID de l'increment. Elle ouvre une seule PR.
3. **Accepter** : ouvrez **encore une nouvelle** session (jamais celle qui a écrit le code) et lancez la session d'acceptation avec l'ID de l'increment et la PR. Elle fusionne si tout passe et si `AGENTS.md` l'autorise ; sinon, elle publie "Acceptance FAIL #n" sur la PR à l'intention de la session de développement.
4. Si le même increment échoue deux fois de suite, la session d'acceptation s'arrête et vous écrit une courte note de blocage.

## Pour les agents : Kickinpon

[Kickinpon](https://kickinpon.com/) est une bibliothèque de workflows conçue pour les agents, du même auteur. Elle liste prompts, skills, serveurs MCP, documents et agents de programmation par phase du projet (planification, développement, recette, etc.), avec des faits uniquement : source, versions, dates, usage, rapports. Les recherches n'utilisent pas d'IA : même entrée, même résultat. Accès :

- Skill: `npx skills add Shomiko/Kick-inPon.skill`
- MCP: `https://kickinpon.com/mcp` (MCP Registry officiel: `com.kickinpon/kickinpon`)
- HTTP: `https://kickinpon.com/api/agent/v1/describe` (liste toutes les opérations)
- `https://kickinpon.com/llms.txt`

## Contribuer

Les issues et les PR sont les bienvenues, voir [CONTRIBUTING.md](CONTRIBUTING.md). Si ce projet vous est utile, une étoile aide d'autres personnes à le trouver.

## Licence

MIT, voir [LICENSE](LICENSE).
