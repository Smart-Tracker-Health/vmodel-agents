# vmodel-agents

Claude Code Agent-Definitionen für das [vmodel-framework](https://github.com/Smart-Tracker-Health/vmodel-framework).

Jede Datei ist ein dünner Wrapper der die zugehörige Skill-Datei lädt und die Rolle vollständig übernimmt.

## Agents

| Datei | Rolle | Phase |
|---|---|---|
| `pm.md` | PM / Orchestrator | Koordination |
| `requirements-engineer.md` | Requirements Engineer | 01 |
| `architect.md` | Software Architect | 02 |
| `developer.md` | Developer | 03 |
| `unit-tester.md` | Unit Tester | 04 |
| `integration-tester.md` | Integrations Tester | 05 |
| `system-tester.md` | System Tester | 06 |
| `reviewer.md` | Reviewer | nach 01–06 |
| `kaizen.md` | Kaizen / Prozessoptimierer | nach Release |

## Voraussetzung

Das `vmodel-framework` muss im Projekt unter `.claude/skills/` als Submodul eingehängt sein.
Die Agents lesen ihre Skill-Dateien von dort zur Laufzeit.

## Einbindung ins Projekt

```bash
# Beide Submodule einhängen
git submodule add https://github.com/Smart-Tracker-Health/vmodel-framework .claude/skills
git submodule add https://github.com/Smart-Tracker-Health/vmodel-agents .claude/agents

# Nach dem Klonen
git submodule update --init --recursive
```
