# Evidence-First Counseling — skill set

A reusable OpenCode skill set for career counseling that ends in graded evidence, not encouragement.
The set is plugin-like: one folder, one entry skill, nested sub-skills, a manifest, and an installer.

## Dependency

Every skill in this set requires **obra/superpowers**. If superpowers is unavailable, the set refuses to run and tells the user which skill is missing.
Required superpowers skills: `using-superpowers`, `brainstorming`, `writing-plans`, `subagent-driven-development`, `verification-before-completion`, `writing-skills`.

This is a deliberate limit, not a bug. The set does not ship fallback methodologies.

## Modes

Two modes, one at a time:

| Mode | Source | Result |
|---|---|---|
| `session-analysis` | one latest Claude Code / OpenCode session | memory entry + transcript + insight document + briefing |
| `user-discussion` | the user's statements only | memory entry + discussion record + insight document + briefing |

The mode is declared before any read or write. It is never mixed.

## Memory

The memory store is one directory per PC, shared by every project:

```
%USERPROFILE%\.evidence-first-counseling\
├── MEMORY.md
├── index.jsonl
├── journals/YYYY/MM/
├── transcripts/YYYY/MM/
└── outputs/YYYY/MM/
```

`EFC_HOME` overrides the root. The memory entry is a reference record, not a deliverable. Memory is not evidence.

## Outputs

Every run ends with two deliverables:

1. **Insight document** — a Markdown file with verdict, evidence table, ASCII graphs, limits, and one next action.
2. **Insight briefing** — a 3-5 minute projection of the document, with no new claims.

The memory entry is never presented as the result.


## Structure

```
evidence-first-counseling/
├── SKILL.md                      # entry + router + dependency gate
├── SET.md                        # this file
├── manifest.json                 # version, dependency, skill registry
├── install.ps1                   # copy to the OpenCode skills directory
├── references/
│   ├── dependency-check.md
│   ├── adding-a-skill.md
│   ├── handoff-bundle.md
│   ├── memory-store.md
│   └── output-contract.md
└── skills/
    ├── career-evidence-audit/
    │   ├── SKILL.md
    │   └── references/
    │       ├── corpus-triage.md
    │       ├── citation-integrity.md
    │       └── verdict-arithmetic.md
    ├── counseling-memory/
    │   ├── SKILL.md
    │   └── references/
    │       ├── memory-store.md
    │       ├── memory-format.md
    │       └── session-discovery.md
    ├── insight-report-text-graphs/
    │   ├── SKILL.md
    │   └── references/
    │       └── ascii-graphs.md
    └── insight-briefing/
        └── SKILL.md
```

OpenCode scans `**/SKILL.md` inside a skills directory, so the nested skills are discovered without extra config.

## Install

Project-only:

```powershell
Copy-Item -Recurse -Force .\evidence-first-counseling <project>\.opencode\skills\
```

User-wide:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Then restart OpenCode. Skills are loaded once at startup and are not hot-reloaded.

`install.ps1` also creates the PC-global memory store (default `%USERPROFILE%\.evidence-first-counseling`, override with `-DataHome` or `EFC_HOME`). It never overwrites an existing entry. Test install: `powershell -File .\install.ps1 -SkillRoot <temp>\skills -DataHome <temp>\data`.

## Verify

```powershell
Get-ChildItem -Recurse -Filter SKILL.md "$env:USERPROFILE\.config\opencode\skills\evidence-first-counseling" |
  Select-Object FullName
```

Expected: five files (entry, career-evidence-audit, counseling-memory, insight-report-text-graphs, insight-briefing).

## Version

`2.0.0` — 2026-11-02. Adds two modes, the PC-global memory store, and two final deliverables.

Semver rule: adding or removing a skill is a minor bump; changing an existing skill's rules is a major bump.

## Adding a skill

See `references/adding-a-skill.md`. The short version: write it with `writing-skills` (baseline first), register it in `manifest.json` and the entry routing table, bump the version, reinstall, verify.

## Limits

- The set does not judge individual hiring outcomes, salary, or promotion; it grades evidence and market signals.
- It cannot verify private company artifacts. It can only record them as conditional evidence.
- It does not replace legal review for anonymized case studies.
- The memory store is local to one PC. It does not sync across machines.
- The memory entry is not evidence. A claim that exists only in memory is `미확인`.
- A run without an insight document and a briefing is incomplete.
