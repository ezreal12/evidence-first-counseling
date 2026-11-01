# Dependency check — obra/superpowers

This set does not run without superpowers. Check before any other step.

## Required skills

| Skill | Used for |
|---|---|
| `using-superpowers` | skill discovery rule |
| `brainstorming` | intent, success definition, approach selection |
| `writing-plans` | implementation plan |
| `subagent-driven-development` | task execution + independent review |
| `verification-before-completion` | evidence before "done" |
| `writing-skills` | adding a new skill to this set |

`executing-plans` may replace `subagent-driven-development` only when the user explicitly chooses inline execution.

## How to check

1. Call the `skill` tool with each name. A successful load means available.
2. If the tool cannot load it, confirm the file exists:
   - project: `.claude\skills\<name>\SKILL.md`
   - user: `%USERPROFILE%\.claude\skills\<name>\SKILL.md`
   - cross-runtime: `%USERPROFILE%\.agents\skills\<name>\SKILL.md`
3. If any required skill is missing, stop.

## Stop message

> 이 스킬셋은 obra/superpowers에 의존합니다. 지금 환경에서 `<missing>` 스킬을 불러올 수 없습니다.
> 슈퍼파워를 설치한 뒤 다시 실행해 주세요. 다른 방법론으로 대체하지 않습니다.

## Rules

- Do not substitute another skill pack.
- Do not improvise the workflow.
- Do not partially run the set and call it complete.
- A missing optional skill is not a failure; a missing required skill is.
