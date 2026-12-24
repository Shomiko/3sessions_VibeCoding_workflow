# Tres documentos, tres sesiones

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md)

**Planificar → desarrollar → aceptar.** Un flujo de trabajo de tres sesiones para quienes dirigen agentes de programación con IA en lugar de escribir código.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code](https://img.shields.io/badge/Claude_Code-plugin_%2B_skills-D97757)
![Codex](https://img.shields.io/badge/Codex-skills-412991)
![Cursor](https://img.shields.io/badge/Cursor-rules-000000)
![AGENTS.md](https://img.shields.io/badge/AGENTS.md-compatible-2ea44f)

```
# En Claude Code
/plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
/plugin install three-session@three-session-workflow
```

Un flujo de trabajo de programación con IA para responsables (owners) que **toman las decisiones y no escriben código**: **planificar → desarrollar → aceptar**, cada paso a cargo de una sesión de IA distinta, con las reglas en tres documentos que solo entran en vigor cuando el responsable los aprueba.

```mermaid
flowchart TD
    O([Responsable: toma las decisiones]) -->|debate, elige opciones| P[Sesión de planificación]
    P -->|redacta, en vigor tras la aprobación| D[(PB · DoD · Incrementslist)]
    D --> B[Sesión de desarrollo: un increment = una rama = un PR]
    B --> A{Sesión de aceptación: independiente, solo comprueba alcance + DoD}
    A -->|todo pasa| M([Fusionar])
    A -->|algo falla| B
    A -->|2 fallos seguidos| S([Parar y escribir al responsable una nota de bloqueo])
```

## Qué resuelve

- Una misma sesión de IA escribe el código y además lo da por terminado, sin ninguna comprobación independiente. → Desarrollar y aceptar son sesiones separadas, y la aceptación solo se fía de los códigos de salida de los comandos de comprobación.
- La IA cambia sin avisar los requisitos o las reglas. → Los documentos de reglas son de solo lectura para los agentes; una comprobación de CI pone en rojo cualquier PR que los toque, así que solo tú lo fusionas.
- El mismo error se repite sin fin. → Dos fallos de aceptación seguidos en un mismo increment detienen el bucle con una nota para ti.
- Un muro de preguntas abiertas de golpe. → Una pregunta cada vez, con una opción recomendada.

## Reglas principales

1. **Tres documentos de reglas**: el Product Backlog (PB) dice qué construir; la Definition of Done (DoD) enumera los criterios de finalización, **cada uno comprobable con un comando**; la Incrementslist indica el alcance y las comprobaciones de aceptación de cada increment.
2. **Los documentos de reglas son de solo lectura para los agentes.** Los agentes solo proponen cambios; el responsable los aprueba y los fusiona. La comprobación `rule-files` de GitHub Actions pone en rojo cualquier PR que toque un archivo de reglas.
3. **Sin nuevas barreras**: ninguna sesión puede añadir revisiones, auditorías ni pasos de proceso a los documentos.
4. **Una pregunta cada vez**, con opciones y una recomendación; mientras tanto se sigue trabajando en lo que la respuesta no afecta.
5. **Nunca parar en silencio**: toda pausa indica su motivo.

## Qué hay en este repositorio

| Ruta | Qué es | Para quién |
| --- | --- | --- |
| `prompts/en/`, `prompts/zh/` | Tres prompts en texto plano (planificación / desarrollo / aceptación), en inglés y en chino | Cualquier IA de chat (ChatGPT, Claude.ai, …): se pegan |
| `skills/` | 4 Agent Skills (`SKILL.md`): `plan-session`, `dev-session`, `accept-session`, `three-session-setup` | Claude Code (donde también son comandos de barra), OpenAI Codex |
| `skills/three-session-setup/templates/` | Plantillas de reglas: `AGENTS.md`, `CLAUDE.md`, los tres documentos de reglas y la comprobación antimanipulación `rule-files.yml` (en inglés y en chino) | El repositorio de tu proyecto |
| `cursor/.cursor/rules/` | 3 reglas de Cursor (`.mdc`, de aplicación manual) | Cursor |
| `.claude-plugin/` | Manifiestos del plugin y del marketplace de Claude Code | Instalación con un solo comando en Claude Code |

## Instalación

**Paso 1 (todas las herramientas): coloca las plantillas de reglas en tu proyecto.** Copia los archivos de `skills/three-session-setup/templates/en/` a la raíz de tu proyecto, y `templates/github/workflows/rule-files.yml` a `.github/workflows/`. Con Claude Code o Codex, instala las skills y ejecuta `three-session-setup` para que el agente los copie.

`AGENTS.md` es un formato abierto que leen Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf, Aider, Zed y otros (consulta [agents.md](https://agents.md/)). Claude Code lee `CLAUDE.md`; el `CLAUDE.md` de la plantilla es la única línea `@AGENTS.md`, que importa `AGENTS.md`, de modo que hay una sola copia de las reglas.

**Paso 2: instala las tres sesiones para tu herramienta.**

- **Claude Code (plugin, recomendado)**: en Claude Code, ejecuta
  ```
  /plugin marketplace add Shomiko/3sessions_VibeCoding_workflow
  /plugin install three-session@three-session-workflow
  ```
  y después usa `/three-session:plan-session`, `/three-session:dev-session INC-01`, `/three-session:accept-session INC-01 #12`, `/three-session:three-session-setup en`.
- **Claude Code (manual)**: copia las 4 carpetas de `skills/` a `.claude/skills/` en tu proyecto (solo este proyecto) o a `~/.claude/skills/` (todos los proyectos). Los comandos pasan a ser `/plan-session`, `/dev-session INC-01`, etc. Los comandos de barra personalizados (`.claude/commands/`) se han integrado en las skills, así que no hace falta nada más.
- **OpenAI Codex**: copia las 4 carpetas de `skills/` a `.agents/skills/` en tu proyecto o a `~/.agents/skills/`. En Codex, elige una con `/skills` o escribe `$dev-session INC-01`.
- **Cursor**: copia los archivos `.mdc` de `cursor/.cursor/rules/` a `.cursor/rules/` en tu proyecto. En un chat, escribe `@dev-session` y el ID del increment.
- **Aplicaciones de chat y otras herramientas**: abre el archivo correspondiente en `prompts/en/`, usa el botón de copiar del bloque de código y pégalo al principio de un chat nuevo.

## Cómo se usa

1. **Planificar**: abre una sesión y ejecuta la sesión de planificación. Trabaja con la IA hasta que los tres documentos digan lo que quieres y fusiónalos tú mismo.
2. **Desarrollar**: abre una sesión nueva por increment y ejecuta la sesión de desarrollo con el ID del increment. Abre un único PR.
3. **Aceptar**: abre **otra sesión nueva** (nunca la que escribió el código) y ejecuta la sesión de aceptación con el ID del increment y el PR. Fusiona si todo pasa y `AGENTS.md` lo permite; si no, publica "Acceptance FAIL #n" en el PR para la sesión de desarrollo.
4. Si el mismo increment falla dos veces seguidas, la sesión de aceptación se detiene y te escribe una breve nota de bloqueo.

## Para agentes: Kickinpon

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

## Contribuir

Los issues y PR son bienvenidos, consulta [CONTRIBUTING.md](CONTRIBUTING.md). Si te resulta útil, una estrella ayuda a que otros lo encuentren.

## Licencia

MIT, consulta [LICENSE](LICENSE).
