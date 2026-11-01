# Adding a skill to the set

A new skill is not part of the set until it is tested and registered.

## Checklist

1. **Load `writing-skills`.** Do not write the skill first.
2. **RED.** Run a baseline scenario without the skill. Record the exact failure, including the agent's wording.
3. **GREEN.** Write `skills/<name>/SKILL.md` addressing those failures. Add references only when the content is heavy or reusable.
4. **Test with the skill.** Run the same scenario and check compliance. Fix loopholes and re-run.
5. **Register.** Add the skill to `manifest.json` (`skills[]`) and to the entry `SKILL.md` routing table.
6. **Bump the version.** Adding or removing a skill = minor bump. Changing rules = major bump.
7. **Reinstall and verify.** Run `install.ps1`, then confirm the new `SKILL.md` is found.
8. **Update `SET.md`** with the new structure line and purpose.

## Naming

- Lowercase, hyphen-separated, up to 64 characters, matches the folder name.
- Do not reuse a superpowers skill name. If the behavior already exists in superpowers, reference it instead of duplicating it.

## Description

- Start with "Use when...".
- Include the literal words a user would say.
- State the dependency on obra/superpowers when the skill requires it.
- Do not summarize the workflow; a summary makes agents follow the description instead of the skill.

## Required sections

| Section | Why |
|---|---|
| Dependency gate | the set's hard rule |
| Core principle | one sentence the skill is built around |
| Workflow | ordered gates, each with a checkable result |
| Hard rules | prohibitions + rationalization counters |
| Quick reference | lookup table |
| Common mistakes | observed baseline failures |
| References | only heavy or reusable content |

## What not to add

- A skill that duplicates a superpowers skill.
- A skill without a baseline failure.
- A skill that works only in one project.
- A skill that silently falls back to another methodology.
