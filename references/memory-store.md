# Global memory store

The memory store is one directory per PC, shared by every project on that PC.
It is a reference record, not a deliverable.

## Root

| Platform | Default |
|---|---|
| Windows | `%USERPROFILE%\.evidence-first-counseling\` |
| macOS / Linux | `$HOME/.evidence-first-counseling/` |
| Override | `EFC_HOME` |

Never write inside a repository. If `EFC_HOME` points inside one, stop and ask the user to choose a path outside.
If a project path would receive a memory file, stop and move the write to `EFC_HOME`.

## Layout

```
<EFC_HOME>/
├── .lock                  # writer lock
├── MEMORY.md              # human-readable index, regenerated from index.jsonl
├── index.jsonl            # one JSON object per revision
├── README.md              # what this store is, how to read it
├── journals/YYYY/MM/      # memory entries
├── transcripts/YYYY/MM/   # text-only session records
└── outputs/YYYY/MM/       # final insight documents and briefings
```

## `index.jsonl`

One line per revision. The latest revision for an `id` wins.

| Field | Type | Meaning |
|---|---|---|
| `id` | string | `YYYY-MM-DD-<mode>-<slug>` |
| `revision` | integer | starts at 1 |
| `supersedes` | integer or null | previous revision |
| `mode` | string | `session-analysis` or `user-discussion` |
| `created_at` | ISO 8601 | first write |
| `updated_at` | ISO 8601 | this revision |
| `source` | string | `opencode`, `claude-code`, or `conversation` |
| `session_id` | string or null | source session id |
| `project` | string | absolute project path |
| `time_range` | string | session or discussion range |
| `title` | string | one line |
| `tags` | array | free tags |
| `memory_path` | string | absolute path to the entry |
| `transcript_path` | string or null | absolute path |
| `insight_doc` | string or null | absolute path to deliverable 1 |
| `briefing` | string or null | absolute path to deliverable 2, if written |
| `status` | string | `open` or `final` |

## Write protocol

1. Resolve the root. Expand `EFC_HOME` first.
Validate the root before creating any directory: if the path or any ancestor contains `.git`, stop.
2. Acquire `<root>\.lock` with retry (5 attempts, 200 ms apart).
3. Write the entry to a temp file in the same directory.
4. Rename the temp file onto `memory_path`.
5. Append one line to `index.jsonl`.
6. Regenerate `MEMORY.md` from the latest revision per id.
Sort `MEMORY.md` by `updated_at` descending.
7. Release the lock.

If the lock cannot be acquired, stop and report the lock path. Do not write without it.

## Idempotency

| Mode | Key | On duplicate |
|---|---|---|
| `session-analysis` | `source` + `session_id` | write a new revision to the same `memory_path`, `supersedes` the previous revision, append one index line |
| `user-discussion` | `mode` + `started_at` + `slug` | same |

Never create a second memory file for the same key.
The `id` is the dedupe key. `source` + `session_id` determines the id. If two ids share one session, stop and report the collision.
Never delete an older revision unless the user asks.

## Redaction

Scan the transcript and entry before writing. Redact:

- `sk-`, `sk-cp-`, `ghp_`, `github_pat_`, `AKIA`
- `password=`, `passwd=`, `token=`, `secret=`, `api_key=`
- `Authorization: Bearer ...`

Replace the value with `[REDACTED]`, keep the key. Report the redaction count in the memory entry.
Example: `sk-cp-ABC123` becomes `sk-cp-[REDACTED]`; `password=hunter2` becomes `password=[REDACTED]`.

## Memory is not evidence

A memory entry records what was discussed, decided, or promised.
It is not proof that a capability exists.

- Memory may frame the question and recover prior decisions.
- Memory may not supply a grade, a count, or a quote for an audit row.
- A claim that exists only in memory is `미확인`.

## Retention

- Keep all revisions by default.
- Delete only on explicit user request.
- `outputs/` mirrors the final deliverables; deleting a memory entry does not delete an output unless the user asks.

## Cross-project sharing

Every project reads the same root. Do not create per-project subdirectories.
The `project` field records origin; it does not partition the store.
