# Memory store operations

The authoritative path, layout, index schema, and redaction rules live in `../../references/memory-store.md`. This file is the operation checklist for `counseling-memory`.

## Resolve

1. If `EFC_HOME` is set and non-empty, use it.
2. Otherwise use `%USERPROFILE%\.evidence-first-counseling\` on Windows or `$HOME/.evidence-first-counseling/` elsewhere.
3. **Validate before writing.** A path is inside a repository if the path or any ancestor contains `.git` (directory or file). If it is inside one, stop and report: `STOP: memory root is inside a repository: <path>. No memory entry was written. Set EFC_HOME to a path outside any repository.`
4. Create `journals/YYYY/MM/`, `transcripts/YYYY/MM/`, and `outputs/YYYY/MM/` when missing. Never create these before step 3 passes.

## Lock

```
lock = <root>/.lock
for attempt in 1..5:
    if create lock exclusively: break
    wait 200ms
else: stop and report the lock path
```

Release the lock in a `finally` block.

## Atomic write

1. Write `<name>.tmp` in the destination directory.
2. Flush and close.
3. Rename `<name>.tmp` to `<name>` (replace on Windows).
4. Append the index line.
5. Regenerate `MEMORY.md`.
6. Release the lock.

If a step fails, delete the temp file, release the lock, and report the failed step. Do not leave a partial entry.

## Index append

Append exactly one line per revision:

```json
{"id":"2026-11-02-session-analysis-001","revision":1,"supersedes":null,"mode":"session-analysis","created_at":"2026-11-02T10:00:00+09:00","updated_at":"2026-11-02T10:00:00+09:00","source":"opencode","session_id":"ses_...","project":"C:\\work\\project","time_range":"2026-11-02T09:00~10:00","title":"...","tags":[],"memory_path":"C:\\Users\\...\\journals\\2026\\11\\2026-11-02-session-analysis-001.md","transcript_path":"C:\\Users\\...\\transcripts\\2026\\11\\opencode-ses_....md","insight_doc":"C:\\Users\\...\\outputs\\2026\\11\\2026-11-02-session-analysis-001-insight.md","briefing":null,"status":"final"}
```

## MEMORY.md

Regenerate from the latest revision per `id`, newest first:

```
# Memory index

- 2026-11-02 | session-analysis | <title> | <memory_path>
```

Do not hand-edit `MEMORY.md`; it is derived.

## Duplicate run

If the key already exists:

1. Read the previous revision number.
2. Write the new entry with `revision = previous + 1` and `supersedes = previous`.
3. Append one index line.
4. Keep the same `memory_path`.

Do not create `<id>-2.md` and do not append a second id to `MEMORY.md`.

## Failure handling

| Failure | Action |
|---|---|
| No `EFC_HOME` and no home directory | stop; report the missing home |
| Lock held after 5 attempts | stop; report the lock path |
| Rename fails | keep the `.tmp`; report its path; do not append the index |
| Index append fails | report the entry path; the entry exists but is unindexed; fix before claiming done |
| Redaction pattern matches | replace with `[REDACTED]`; record the count |
