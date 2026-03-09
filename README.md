# AI Agent Workspace

This repository is now structured as a model-agnostic workspace for defining, composing, and evolving AI agents and their skills.

The goal is to keep agent design independent from any single orchestrator or model provider. The same agent definition should be understandable whether it is executed by Codex, Claude, Antigravity, or another runtime.

## Core Principles

- Use agent-first and skill-first contracts, not framework-specific code layouts.
- Keep prompts, operating rules, inputs, outputs, and artifact conventions explicit.
- Separate reusable skills from agent compositions.
- Standardize creation through blueprints and manifests.

## Repository Structure

- `agents/`: Canonical agent definitions.
- `skills/`: Reusable skill definitions shared across agents.
- `blueprints/`: Templates for creating new agents and skills.
- `blueprints/agent-with-publication-assets/`: Template for agents that always combine content and image generation.
- `docs/`: Architecture, nomenclature, and migration guidance.
- `publications/`: Agent-generated output artifacts.
- `_agent/`: Legacy structure kept temporarily for migration reference.

## Standard Agent Contract

Each agent should contain:

- `AGENT.md`: Human-readable operating contract.
- `agent.yaml`: Structured manifest with purpose, inputs, outputs, policies, and required skills.

Optional supporting files can be added later if they stay agent-specific, such as checklists, examples, or artifact schemas.

## Standard Skill Contract

Each skill should contain:

- `SKILL.md`: Human-readable capability definition.
- `skill.yaml`: Structured manifest with triggers, boundaries, inputs, outputs, and artifact rules.

Skills should be reusable and independent from a single agent whenever possible.

## Creating a New Agent

1. Copy `blueprints/agent/`.
2. Rename the folder under `agents/`.
3. Fill in `AGENT.md` and `agent.yaml`.
4. Reference existing skills from `skills/` before creating new ones.
5. Create new skills only when the capability cannot be expressed cleanly by composition.

If the agent must always return a content artifact together with an image, start from `blueprints/agent-with-publication-assets/` instead.

## Creating a New Skill

1. Copy `blueprints/skill/`.
2. Rename the folder under `skills/`.
3. Fill in `SKILL.md` and `skill.yaml`.
4. Define clear boundaries, expected artifacts, and naming conventions.
5. Keep the skill portable across agents and orchestrators.

## Current Canonical Agent

- `agents/linkedin-content-agent/`: Agent composition for LinkedIn content creation.

## Documentation

- `docs/agent-architecture.md`
- `docs/migration.md`
