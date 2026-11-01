# Session discovery

## Source order

1. **Runtime session tools** (preferred)
   - OpenCode: `session_list` to enumerate, then `session_read` for the chosen id.
   - Use the runtime's own timestamps; do not infer time from message order.
2. **OpenCode files**
   - Read-only access to `~/.local/share/opencode/opencode.db` when session tools are unavailable.
   - Never write to the database or its `-wal`/`-shm` files.
3. **Claude Code files**
   - `~/.claude/projects/**/*.jsonl`.
   - One JSONL file per session; the project directory name is encoded, not the real path.

## Selection

- Pick the session with the latest last-message timestamp.
- If the two most recent candidates (any sources) differ by 60 seconds or less, the choice is undecided. Ask exactly: "Both sources have a session within 60 seconds - OpenCode (last message <time>) and Claude Code (last message <time>). Which source should I use?" Use each source's raw timestamp string. Do not select one silently.
- A tie is undecided, not a failure and not a selection.
- If more than two candidates exist, compare the top two by last-message timestamp; if they tie, ask.
- A tie is undecided, not a failure and not a selection.
- If the runtime lists sessions only for the current project, record that scope in the memory entry.
- If every documented source is empty or unavailable, stop. Do not fall back to the current conversation unless the user says to.
- Record: source, session id, project, time range, message count.

## Extraction

- Keep text parts only.
- Drop tool calls, tool results, and reasoning blocks unless the user asks for them.
- Preserve order and timestamps.
- Do not summarize inside the transcript file; the summary belongs in the memory entry.

## Transcript file

```markdown
# <source> session <session_id>

- Project: <absolute path>
- Range: <start> ~ <end>
- Messages: <n>

## [user] <timestamp>
<verbatim text>

## [assistant] <timestamp>
<verbatim text>
```

Path: `<EFC_HOME>/transcripts/YYYY/MM/<source>-<session_id>.md`.

## Redaction

Apply the patterns in `../../references/memory-store.md` before writing.
Report the number of redactions in the memory entry.

## Failure handling

| Failure | Action |
|---|---|
| No session after checking every documented source | stop; report "no session found" with the sources checked; do not fabricate |
| Session tools return empty | probe the file source; if you do not probe it, say so; do not claim "no session found" from an unprobed source |
| Two sources whose last-message timestamps differ by 60 seconds or less | ask once with the canonical question; do not choose silently |
| Transcript is unreadable | stop; report the path and the parse error |
| Transcript exceeds 10 MB | ask whether to keep the full text or a text-only excerpt |
| Secret found | redact; report the count; never write the raw value |

## Never

- Never modify the source session or database.
- Never read a session in `user-discussion` mode.
- Never claim a session was analyzed when it was not read.
- Never invent a session id, timestamp, or message count.
