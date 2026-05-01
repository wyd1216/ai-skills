# AI Skills

This repository maintains reusable Codex skills for common project workflows.

## Layout

```text
skills/
  <skill-name>/
    SKILL.md
```

Each skill should be self-contained, concise, and focused on instructions an agent needs at runtime. Add scripts, references, or assets only when they directly support the skill.

## Current Skills

- `python-project-setup`: General Python project initialization and baseline engineering conventions.

## Adding a Skill

1. Create `skills/<skill-name>/SKILL.md`.
2. Include YAML frontmatter with `name` and `description`.
3. Keep the body focused on essential workflow guidance.
4. Avoid auxiliary docs inside the skill folder unless they are runtime resources.
