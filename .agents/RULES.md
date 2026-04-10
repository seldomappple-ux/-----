# Local Rules

This repository compares multiple open source infinite canvas solutions.

## Intent

- Keep governance lightweight and readable.
- Prefer placing durable process decisions under `.agents/`.
- Avoid adding new root-level files unless they are generated entrypoints or clearly necessary.

## Comparison Work

- Record stable evaluation rules here before applying them across all candidates.
- Keep benchmark scenarios and score definitions in repository docs, not in generated adapter files.
- When project-specific preferences change, update `.agents/overrides/rules.yaml` if the rule is overrideable.
