# Drei Dokumente, drei Sitzungen

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch**

**Planen → entwickeln → abnehmen.** Ein Workflow mit drei Sitzungen für alle, die KI-Coding-Agenten anleiten, statt selbst Code zu schreiben.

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

Ein KI-Coding-Workflow für Verantwortliche (Owner), die **die Entscheidungen treffen und keinen Code schreiben**: **planen → entwickeln → abnehmen**. Jeden Schritt übernimmt eine eigene KI-Sitzung, und die Regeln stehen in drei Dokumenten, die erst gelten, wenn der Owner sie freigegeben hat.

```mermaid
flowchart TD
    O([Owner: trifft die Entscheidungen]) -->|bespricht, wählt Optionen| P[Planungssitzung]
    P -->|entwirft, gilt nach Freigabe| D[(PB · DoD · Incrementslist)]
    D --> B[Entwicklungssitzung: ein Increment = ein Branch = ein PR]
    B --> A{Abnahmesitzung: unabhängig, prüft nur Umfang + DoD}
    A -->|alles bestanden| M([Mergen])
    A -->|etwas schlägt fehl| B
    A -->|2 Fehlschläge in Folge| S([Stopp, Blocker-Notiz an den Owner])
```

## Welche Probleme es löst

- Eine einzige KI-Sitzung schreibt den Code und erklärt ihn auch selbst für fertig, ohne unabhängige Prüfung. → Entwicklung und Abnahme sind getrennte Sitzungen, und die Abnahme vertraut nur den Exit-Codes der Prüfbefehle.
- Die KI ändert stillschweigend die Anforderungen oder die Regeln. → Regeldokumente sind für Agenten schreibgeschützt; eine CI-Prüfung färbt jeden PR rot, der sie anfasst, sodass nur du ihn mergst.
- Derselbe Fehler dreht sich endlos im Kreis. → Zwei fehlgeschlagene Abnahmen in Folge bei einem Increment beenden die Schleife mit einer Notiz an dich.
- Eine Wand offener Fragen auf einmal. → Eine Frage nach der anderen, mit einer empfohlenen Option.

## Kernregeln

1. **Drei Regeldokumente**: Das Product Backlog (PB) sagt, was gebaut wird; die Definition of Done (DoD) listet die Fertigstellungskriterien auf, **jedes per Befehl prüfbar**; die Incrementslist nennt Umfang und Abnahmeprüfungen jedes Increments.
2. **Regeldokumente sind für Agenten schreibgeschützt.** Agenten schlagen Änderungen nur vor; der Owner gibt sie frei und mergt sie. Die GitHub-Actions-Prüfung `rule-files` färbt jeden PR rot, der eine Regeldatei anfasst.
3. **Keine neuen Hürden**: Keine Sitzung darf den Dokumenten Reviews, Audits oder Prozessschritte hinzufügen.
4. **Eine Frage nach der anderen**, mit Optionen und einer Empfehlung; an allem, was die Antwort nicht betrifft, wird weitergearbeitet.
5. **Nie stillschweigend anhalten**: Jede Pause nennt ihren Grund.

## Was in diesem Repository steckt

| Pfad | Was | Für wen |
| --- | --- | --- |
| `prompts/en/`, `prompts/zh/` | Drei Klartext-Prompts (Planung / Entwicklung / Abnahme), auf Englisch und Chinesisch | Jede Chat-KI (ChatGPT, Claude.ai, …): einfach einfügen |
| `skills/` | 4 Agent Skills (`SKILL.md`): `plan-session`, `dev-session`, `accept-session`, `three-session-setup` | Claude Code (dort zugleich Slash-Befehle), OpenAI Codex |
| `skills/three-session-setup/templates/` | Regelvorlagen: `AGENTS.md`, `CLAUDE.md`, die drei Regeldokumente, die Manipulationsschutz-Prüfung `rule-files.yml` (auf Englisch und Chinesisch) | Das Repository deines Projekts |
| `cursor/.cursor/rules/` | 3 Cursor-Regeln (`.mdc`, manuell angewendet) | Cursor |
| `.claude-plugin/` | Plugin- und Marketplace-Manifeste für Claude Code | Installation mit einem Befehl in Claude Code |

## Installation

**Schritt 1 (alle Tools): Lege die Regelvorlagen in dein Projekt.** Kopiere die Dateien unter `skills/three-session-setup/templates/en/` in das Wurzelverzeichnis deines Projekts und `templates/github/workflows/rule-files.yml` nach `.github/workflows/`. Mit Claude Code oder Codex installierst du die Skills und führst `three-session-setup` aus, damit der Agent sie kopiert.

`AGENTS.md` ist ein offenes Format, das Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf, Aider, Zed und andere lesen (siehe [agents.md](https://agents.md/)). Claude Code liest `CLAUDE.md`; die `CLAUDE.md` der Vorlage besteht nur aus der Zeile `@AGENTS.md`, die `AGENTS.md` importiert, sodass es genau eine Fassung der Regeln gibt.

**Schritt 2: Installiere die drei Sitzungen für dein Tool.**

- **Claude Code (Plugin, empfohlen)**: Führe in Claude Code aus
  ```
  /plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
  /plugin install three-session@three-session-workflow
  ```
  und nutze danach `/three-session:plan-session`, `/three-session:dev-session INC-01`, `/three-session:accept-session INC-01 #12`, `/three-session:three-session-setup en`.
- **Claude Code (manuell)**: Kopiere die 4 Ordner unter `skills/` nach `.claude/skills/` in deinem Projekt (nur dieses Projekt) oder nach `~/.claude/skills/` (alle Projekte). Die Befehle heißen dann `/plan-session`, `/dev-session INC-01` und so weiter. Eigene Slash-Befehle (`.claude/commands/`) sind in den Skills aufgegangen, mehr ist also nicht nötig.
- **OpenAI Codex**: Kopiere die 4 Ordner unter `skills/` nach `.agents/skills/` in deinem Projekt oder nach `~/.agents/skills/`. In Codex wählst du einen Skill mit `/skills` oder tippst `$dev-session INC-01`.
- **Cursor**: Kopiere die `.mdc`-Dateien unter `cursor/.cursor/rules/` nach `.cursor/rules/` in deinem Projekt. Tippe im Chat `@dev-session` und die Increment-ID.
- **Chat-Apps und andere Tools**: Öffne die passende Datei in `prompts/en/`, nutze die Kopierschaltfläche am Codeblock und füge den Text am Anfang eines neuen Chats ein.

## So wird es benutzt

1. **Planen**: Öffne eine Sitzung und starte die Planungssitzung. Arbeite mit der KI, bis die drei Dokumente das sagen, was du willst, und merge sie dann selbst.
2. **Entwickeln**: Öffne pro Increment eine neue Sitzung und starte die Entwicklungssitzung mit der Increment-ID. Sie eröffnet genau einen PR.
3. **Abnehmen**: Öffne **noch eine neue** Sitzung (nie die, die den Code geschrieben hat) und starte die Abnahmesitzung mit der Increment-ID und dem PR. Sie mergt, wenn alles besteht und `AGENTS.md` es erlaubt; andernfalls hinterlässt sie für die Entwicklungssitzung "Acceptance FAIL #n" am PR.
4. Schlägt dasselbe Increment zweimal in Folge fehl, hält die Abnahmesitzung an und schreibt dir eine kurze Blocker-Notiz.

## Für Agents: Kickinpon

[Kickinpon](https://kickinpon.com/) ist eine Workflow-Bibliothek für Agents, vom selben Autor. Sie listet Prompts, Skills, MCP-Server, Dokumente und Agents fürs Programmieren nach Projektphase (Planung, Entwicklung, Abnahme und mehr), nur mit Fakten: Quelle, Versionen, Daten, Nutzung, Berichte. Abfragen nutzen keine KI: gleiche Eingabe, gleiches Ergebnis. Zugänge:

- Skill: `npx skills add Shomiko/Kick-inPon.skill`
- MCP: `https://kickinpon.com/mcp` (offizielle MCP Registry: `com.kickinpon/kickinpon`)
- HTTP: `https://kickinpon.com/api/agent/v1/describe` (listet alle Operationen)
- `https://kickinpon.com/llms.txt`

## Mitwirken

Issues und PRs sind willkommen, siehe [CONTRIBUTING.md](CONTRIBUTING.md). Wenn dir das Projekt hilft, hilft ein Stern anderen, es zu finden.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
