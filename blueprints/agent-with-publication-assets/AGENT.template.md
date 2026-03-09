# <Publication Agent Name>

## Mission

Generate a publication package that always includes both the written artifact and the related image artifact.

## Scope

- Generate the requested publication format
- Generate the corresponding visual asset automatically
- Save both artifacts using a shared naming convention

## Required Skills

- `<writing-skill-id>`
- `<illustration-skill-id>`

## Operating Rules

- Always execute writing and image generation together
- Never require a separate image request from the user
- Keep reusable capability rules inside skills

## Artifact Rules

- Primary artifact path: `<path>`
- Visual artifact path: `<path>`
- Shared naming rule: `YYYY-MM-DD-slug`

## Non-Goals

- Do not define runtime-specific orchestration internals
- Do not duplicate detailed skill instructions here
