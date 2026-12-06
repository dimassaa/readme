# readme

A coding-agent skill for creating, updating, or reviewing README files. It keeps a mandatory core, adds project-specific sections only when they help, and enforces honest, accessible formatting.

Based on The Ultimate README Guide.

## When it runs

- The user asks for a README or project documentation.
- A repository is about to be published.
- An existing README needs review.

Match the depth to the request: a typo fix is not a README review.

## What it does

- Mandatory core: title, tagline, what/why/who, tech stack, install and run variants, usage, testing, limitations, license.
- Optional sections by project type: data/ML, results, cost, demo, deployment, roadmap, contributing.
- Accessibility: alt text, contrast, no color-only meaning, no decorative emojis.
- Honesty: mark untested variants `not verified here`, never invent a license or a badge.

## Install

Copy `SKILL.md` to your harness's skills directory. For OpenCode:

```bash
mkdir -p ~/.config/opencode/skills/readme
cp SKILL.md ~/.config/opencode/skills/readme/SKILL.md
```

## License

MIT. Copyright (c) 2026 dimassaa.
