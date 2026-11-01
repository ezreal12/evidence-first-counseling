---
name: counseling-memory
description: Use when a finished session or a user discussion must be recorded in the PC-global memory store before an insight document and briefing are produced. Handles session-analysis and user-discussion modes and refuses to treat the memory entry as the result.
---

# Counseling Memory

## Dependency gate

Requires obra/superpowers. Load `using-superpowers` and `verification-before-completion`. If either is missing, stop and say so.

## Core principle

**Memory is a reference record. The result is the insight document and the briefing.**

The store is shared by every project on this PC. The entry is not shown to the user as the deliverable.

## Mode gate

| User signal | Mode | Source behavior |
|---|---|---|
| "analyze my latest session", "session journal", "what happened in the last session" | `session-analysis` | Find one latest session. Do not interview the user. |
| "let's write a journal together", "talk it through", "record my thoughts" | `user-discussion` | Do not scan sessions. Use only the user's statements. |
| "finalize an existing audit", "produce the final deliverables" | `user-discussion` | Do not scan sessions. Record the audit path and the user's request. |
| Both signals, or neither | undecided | Ask one question: "Should I analyze the latest session, or write this with you?" |

1. Declare the mode in the first line of the run.
2. Do not read a session in `user-discussion` mode.
3. Do not ask the user to retell a session in `session-analysis` mode.
4. Never mix the two modes in one entry.

## Workflow

### Gate 1 — Mode

Write `mode: session-analysis` or `mode: user-discussion` before any read or write. If the mode is undecided, stop after the one question.

### Gate 2 — Source

- `session-analysis`: follow `references/session-discovery.md`. Select exactly one session. If every documented source is empty or unavailable, stop; never invent an id or a transcript.
- `user-discussion`: open a discussion record with `started_at`. Ask one question at a time. Quote the user verbatim; mark any paraphrase as `[paraphrase]`.

### Gate 3 — Transcript

- `session-analysis`: export text parts only. Drop tool calls, tool results, and reasoning blocks unless the user asks for them.
- `user-discussion`: the transcript is the discussion record itself.
- Redact secrets with the patterns in `../../references/memory-store.md`.
- Write to `<EFC_HOME>/transcripts/YYYY/MM/<source>-<session_id>.md` (session) or `<EFC_HOME>/transcripts/YYYY/MM/discussion-<timestamp>.md`.
- Report the redaction count.

### Gate 4 — Memory entry

Follow `references/memory-format.md`.
Write to `<EFC_HOME>/journals/YYYY/MM/<id>.md`.
Acquire the lock, write atomically, append the index line, regenerate `MEMORY.md`, release the lock. Follow `references/memory-store.md` for the protocol.

The entry contains no verdict. It records what happened, what was decided, and what is open.

### Gate 5 — Final outputs

- If the request is a career evidence question, run `career-evidence-audit` first.
- Then run `insight-report-text-graphs` to write deliverable 1.
- Then run `insight-briefing` to deliver deliverable 2.
- Store the two absolute output paths in the memory entry and the index line.

A run that ends with only a memory entry is incomplete.

### Gate 6 — Verification

- [ ] Mode was declared before any read.
- [ ] One source session, or a discussion record; not both.
- [ ] Transcript exists and contains no secret.
- [ ] Memory entry front matter parses; `id` matches the filename.
- [ ] `index.jsonl` has a line for this revision.
- [ ] Insight document exists.
- [ ] Briefing was delivered or its file exists.
- [ ] No file was written inside a project.

## Hard rules

- Never write memory inside a repository. Use `EFC_HOME`.
- Never store a secret. Redact before writing.
- Never let memory grade evidence. A memory-only claim is `미확인`.
- Never scan sessions in `user-discussion` mode.
- Never fabricate a session id, timestamp, or message.
- Never present the memory entry as the result.

## Rationalization table

| Thought | Reality |
|---|---|
| "The journal is the deliverable" | The deliverables are the insight document and the briefing. The journal is memory. |
| "I can write it in the project for convenience" | The store is PC-global and shared. A project write is a contract violation. |
| "The user is in a hurry, skip the transcript" | Without the transcript the entry is not reproducible. |
| "I remember the session, no need to read it" | Memory of a session is not a session record. Read it or stop. |
| "This quote is probably fine" | A paraphrase presented as a quote is fabrication. Mark it or drop it. |
| "No session was found, I'll analyze the current chat" | The current chat is not the requested session. Stop and report. |
| "One mode is enough, I'll blend them" | Blending hides whether the user or the session said it. |

## Red flags

- You are writing a file under the project root.
- You are about to output the memory entry as the final answer.
- You are reading a session in `user-discussion` mode.
- You are inventing a session id or a timestamp.
- You are skipping the briefing because the document is long.

## References

- `references/session-discovery.md`
- `references/memory-format.md`
- `references/memory-store.md`
- `../../references/memory-store.md`
- `../../references/output-contract.md`
