# Skill Authoring Conventions

Use this reference when creating or updating skills in this repository.

## Shared Output Contract

All skills should reference `.agents/skills/_shared/assets/standard-output-contract.md` as the default output contract for formal outputs.

Do not duplicate the full contract inside each `SKILL.md`. Instead, each skill should:

- Link to the shared contract.
- Declare stricter domain-specific additions in its own `Output Contract` section.
- Keep domain examples in its own `examples/` folder.
- Keep reusable templates in its own `assets/` folder.

## Update Rule

If the default output format changes, update only:

```text
.agents/skills/_shared/assets/standard-output-contract.md
```

Then update individual skills only when they need domain-specific exceptions or examples.
