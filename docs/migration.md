# Migration Guide

## Previous Structure

The repository previously used:

```text
_agent/
  skills/
    linkedin_writer/
    illustrator/
```

That layout worked for a single agent, but it mixed reusable skill definitions with one implicit agent container and did not define a standard contract for generating future agents.

## New Structure

The canonical structure is now:

```text
agents/
  linkedin-content-agent/
    AGENT.md
    agent.yaml

skills/
  linkedin-writing/
    SKILL.md
    skill.yaml
  linkedin-illustration/
    SKILL.md
    skill.yaml

blueprints/
  agent/
  skill/
```

## Mapping

- `_agent/skills/linkedin_writer/` -> `skills/linkedin-writing/`
- `_agent/skills/illustrator/` -> `skills/linkedin-illustration/`
- implicit repository-level agent -> `agents/linkedin-content-agent/`

## Migration Intent

This change standardizes:

- how agents are declared
- how skills are declared
- how agents reference skills
- how future agents and skills are generated

It does not introduce application-layer architecture, service layers, or software module boundaries, because those are outside the repository's purpose.

## Legacy Folder

The `_agent/` folder is retained only as a temporary compatibility reference. New work should use `agents/` and `skills/`.
