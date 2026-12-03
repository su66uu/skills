# Agent Skills

A collection of reusable agent skills.

Each skill lives in its own directory under `skills/` and follows the standard `skills/<name>/SKILL.md` layout used by the `skills` CLI.

## Skills

| Skill | Description |
| --- | --- |
| `daily-work-advisor` | Reviews daily Jira work and unreviewed team PRs, researches selected tickets, and advises on progress and PR readiness without taking external actions. |
| `engagement-onboarding` | Progressively discovers and configures a single client workspace for a local, read-only work advisor. |
| `expert-lens` | Adds practitioner-grade context, gotchas, trends, and expert mental models to learning and exploration requests. |
| `gilfoyle` | Gives concise, dry, answer-first replies in a senior-engineer voice. |
| `letmecode` | Preserves developer reasoning while teaching unknowns and allowing bounded delegation of low-learning-value work. |
| `review-ticket` | Produces one consolidated pre-implementation critique of a well-defined ticket. |

## Install

List available skills:

```bash
npx skills add su66uu/skills --list
```

Install all skills from this repository:

```bash
npx skills add su66uu/skills --skill '*'
```

Install one skill:

```bash
npx skills add su66uu/skills --skill expert-lens
```

Install one skill globally for Codex:

```bash
npx skills add su66uu/skills --skill expert-lens -g -a codex
```

Install one skill globally for Claude Code:

```bash
npx skills add su66uu/skills --skill expert-lens -g -a claude-code
```

## Local Install

From this repository checkout:

```bash
npx skills add . --list
```

Install all local skills:

```bash
npx skills add . --skill '*'
```

Install one local skill:

```bash
npx skills add . --skill expert-lens
```

## Repository Layout

```text
skills/
  <skill-name>/
    SKILL.md
```

Current layout:

```text
skills/
  daily-work-advisor/
    agents/
      openai.yaml
    scripts/
      acli-readonly-search.sh
    SKILL.md
  engagement-onboarding/
    agents/
      openai.yaml
    SKILL.md
  expert-lens/
    agents/
      openai.yaml
    SKILL.md
    SPEC.md
    SOURCES.md
  gilfoyle/
    SKILL.md
  letmecode/
    PRODUCT-CONCEPT.md
    SKILL.md
  review-ticket/
    agents/
      openai.yaml
    SKILL.md
```

## Adding a Skill

Create a new directory under `skills/`:

```text
skills/
  my-new-skill/
    SKILL.md
```

The `SKILL.md` frontmatter should include at least:

```markdown
---
name: my-new-skill
description: What this skill does and when an agent should use it.
---
```

Keep the `name` value aligned with the directory name.

## skills.sh

Installs through the `skills` CLI can make the repository and its skills appear on skills.sh:

```bash
npx skills add su66uu/skills --skill expert-lens
```

Do not disable telemetry if you want installs to count toward skills.sh discovery and ranking.
