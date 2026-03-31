# Agent Skills

Agent Skills for career workflows and decision-making. Installable via the [Skills CLI](https://github.com/vercel-labs/skills).

## How to Use

Install with the Skills CLI:

```bash
bunx skills add washi4/skills
```

Or with npm:

```bash
npx skills add washi4/skills
```

To install a specific skill:

```bash
bunx skills add washi4/skills --skill job-matcher
```

## Skills Catalog

| Name | Description | Bundled Assets |
|------|-------------|----------------|
| [`elon-advisor`](skills/elon-advisor/SKILL.md) | Elon Musk thinking advisor — apply first-principles reasoning, mental models, and decision frameworks from "The Book of Elon" to your toughest decisions. | — |
| [`job-matcher`](skills/job-matcher/SKILL.md) | AI-powered job matching — search Boss直聘 and Google Jobs, score and rank listings against your resume. | `references/` |

## Repository Layout

Each skill lives in its own folder and follows the Agent Skills specification:

```
skills/
  <skill-name>/
    SKILL.md
    references/   # optional
    scripts/      # optional
```

## License

Licensed under [MIT License](LICENSE).
