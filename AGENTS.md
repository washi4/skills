# AGENTS.md — washi4/skills

## Overview

This repository contains Agent Skills — installable instruction sets for AI coding assistants. Each skill is a `SKILL.md` file with optional bundled references and scripts.

## Structure

```
skills/
  <skill-name>/
    SKILL.md              # Main skill instructions (required)
    references/           # Optional reference material
    scripts/              # Optional helper scripts
```

## Adding a New Skill

1. Create a new directory under `skills/`
2. Write a `SKILL.md` with YAML frontmatter (`name` and `description`)
3. Add `references/` or `scripts/` as needed
4. Update the Skills Catalog table in `README.md` and `README.zh.md`
5. Commit and push

## SKILL.md Format

```markdown
---
name: skill-name
description: Use when [triggering conditions]...
---

# Skill Title

[Instructions for the AI agent]
```

The `description` field should start with "Use when" and describe triggering conditions only — not the skill's workflow.

## Conventions

- Skill names use lowercase with hyphens
- SKILL.md frontmatter has only `name` and `description`
- Description max 1024 characters
- Keep instructions actionable and concrete
- Include error handling and common mistakes
