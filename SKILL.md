---
name: evidence-first-counseling
description: Use when starting, routing, or extending the evidence-first counseling skill set - session-analysis or user-discussion memory, career evidence audits, insight documents, insight briefings, or adding a new skill. Requires obra/superpowers and refuses to run without it.
---

# Evidence-First Counseling (skill set entry)

A packaged skill set for career counseling that ends in graded evidence, not encouragement.
This entry skill routes work to its sub-skills and enforces one rule: every skill here runs on obra/superpowers.

## Hard dependency gate

Run this before anything else.

1. Confirm the `obra/superpowers` skills are available. The required set is:
   `using-superpowers`, `brainstorming`, `writing-plans`, `subagent-driven-development`, `verification-before-completion`, `writing-skills`.
2. Check by loading each with the `skill` tool, or by confirming `SKILL.md` exists in the runtime's skills directory.
3. If any required skill is missing: **stop**. Tell the user which skill is missing and that this set is limited without superpowers. Do not substitute another methodology, and do not improvise the workflow.

Details and the exact stop message: `references/dependency-check.md`.

## Mode gate

Decide the mode before any read or write.

| Signal | Mode | Source |
|---|---|---|
| "analyze my latest session", "session journal" | `session-analysis` | one latest Claude Code / OpenCode session |
| "let's write a journal together", "talk it through" | `user-discussion` | the user's statements only |
| both or neither | undecided | ask one question, then stop |

1. Declare the mode in the first line.
2. `session-analysis` does not interview; `user-discussion` does not scan sessions.
3. Never mix modes in one entry.
4. If no session exists, stop. Never invent one.
5. If the run finalizes an existing audit, use `user-discussion` mode, record the audit path, and do not scan sessions.

The mode is executed by `counseling-memory`.

## Routing

| Request | Load | Superpowers entry point |
|---|---|---|
| "Did I do well? Am I behind? Will I get a job?" | `career-evidence-audit` | `brainstorming` → `writing-plans` → `subagent-driven-development` |
| "Write an insight report with percentage graphs" | `insight-report-text-graphs` | `verification-before-completion` |
| "Analyze my latest session and journal it" | `counseling-memory` (session-analysis) → `career-evidence-audit` → `insight-report-text-graphs` → `insight-briefing` | `writing-plans` → `verification-before-completion` |
| "Let's write a journal together / discuss my concerns" | `counseling-memory` (user-discussion) → `insight-report-text-graphs` → `insight-briefing` | `brainstorming` → `verification-before-completion` |
| "Produce the final deliverables from an existing audit" | `counseling-memory` (user-discussion) → `insight-report-text-graphs` → `insight-briefing` | `verification-before-completion` |
| "Add another skill to this set" | this skill, then `references/adding-a-skill.md` | `writing-skills` |
| "Package or reinstall the set" | this skill, then `SET.md` | `verification-before-completion` |
| "Build a reusable handoff bundle / export this session" | this skill, then `references/handoff-bundle.md` | `verification-before-completion` |
| Wrong result, broken output, failed test | none of the above | `systematic-debugging` |

## Output contract

Every run ends with two deliverables:

1. an insight document file (`insight-report-text-graphs`)
2. an insight briefing (`insight-briefing`)

The memory entry under `EFC_HOME` is a reference record. It is not a deliverable and is never presented as one.
Details: `references/output-contract.md`.

## Non-negotiable rules

1. **Superpowers first.** Load the superpowers skill named in the routing table before starting. If it cannot be loaded, stop.
2. **No methodology substitution.** Do not replace a superpowers skill with a personal checklist, another skill pack, or "just this once" reasoning.
3. **No skill without a test.** A new skill in this set is written with `writing-skills`: baseline failure first, then the skill, then a compliance run. See `references/adding-a-skill.md`.
4. **The set is the unit.** A new skill must be registered in `manifest.json` and in the routing table above, or it is not part of the set.
5. **Evidence over comfort.** When a sub-skill produces a verdict, the verdict wins over the user's mood. A negative verdict about evidence is not a negative verdict about the person.
6. **Mode before work.** No read or write before the mode is declared.
7. **Memory is not evidence.** A memory-only claim is `미확인`.
8. **Global memory.** Records go to `EFC_HOME`, never inside a project. The document and briefing are separate deliverables.

## Adding a future skill

1. Read `references/adding-a-skill.md`.
2. Load `writing-skills` and follow its RED-GREEN-REFACTOR cycle.
3. Create `skills/<name>/SKILL.md` plus references only when needed.
4. Register it in `manifest.json` and the routing table.
5. Run `install.ps1`, then verify all `SKILL.md` files are found.

## Install

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Default target: `%USERPROFILE%\.config\opencode\skills\evidence-first-counseling`.
For a project-only install, copy the folder to `<project>\.opencode\skills\evidence-first-counseling` and restart OpenCode.

## Common mistakes

| Mistake | Result |
|---|---|
| Answering from this entry skill without loading a sub-skill | Generic advice, no grading, no verdict |
| Running without checking superpowers | Silent methodology substitution |
| Adding a skill file but not the manifest | The skill exists but the set does not know it |
| Treating a planning document as performance evidence | Inflated verdict |
| Using Unicode bars or emoji in a "text" graph | Broken rendering in some terminals |
| Treating the journal as the result | The result is the document + briefing |
| Writing memory into the project | use `EFC_HOME` |
| Answering a session request without reading the session | read one session or stop |
