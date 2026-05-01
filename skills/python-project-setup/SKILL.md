---
name: python-project-setup
description: Use this skill when creating or initializing a general Python project, including repository setup, environment management, configuration management, and CLI construction.
---

# Python Project Setup Skill

## Core Conventions

- Initialize every new Python project as a Git repository.
- Use `uv` for Python environment and dependency management.
- If the project requires parameter or configuration management, use `YAML + OmegaConf + Hydra`.
- If the project needs a CLI, use `Typer + pyproject.toml console script entry points`.

## Default Stack

```text
Git
uv
YAML + OmegaConf + Hydra
Typer + pyproject.toml
```

## Notes

- Do not rely on loose script-based workflows when a formal CLI is appropriate.
- Do not hard-code important runtime parameters in source code.
- Do not mix dependency management tools without a clear project-level reason.
