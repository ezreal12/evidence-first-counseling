# Handoff bundle

Turn a finished session into a folder another agent can pick up without the original chat.

## When to use

- The session produced research, decisions, and a handoff note.
- Another machine or another agent will continue the work.
- The user asks to export "everything we did" as a reusable bundle.

## Structure

```
bundle/
├── 00-INDEX.md          # reading order
├── 01-MANIFEST.md       # what was copied, what was excluded, why
├── HANDOFF.md           # one-file context for the next agent
├── chats/
│   ├── <agent>/main/*.md
│   └── <agent>/subagents/*.md
├── context/             # stable profile/state documents
└── research/            # research assets, if in scope
```

## Extraction rules

1. Export text parts only. Drop tool calls, tool results, and reasoning blocks unless the user asks for them.
2. Keep raw JSONL separately when the user needs the original.
3. Per session, write one Markdown file. Do not merge sessions into one file.
4. Name files by topic, not by session id, when the topic is stable.

## Handoff rules

`HANDOFF.md` must contain, in this order:

1. 30-second summary: who, current mode, the core question, where it stopped.
2. A quote-to-source table: what the user said, and which file answers it.
3. Corrections the user made that must not be re-argued.
4. What is done, what is not done, what is waiting.
5. What the next agent must not do.
6. Which superpowers skill to use for each next situation.

## Privacy

- Never copy `.env`, `auth.json`, tokens, or credentials.
- Check for secrets before copying a chat log.
- Note the exclusion of caches, telemetry, and duplicate copies in `01-MANIFEST.md`.

## Verification

- [ ] Every file in `00-INDEX.md` exists.
- [ ] `HANDOFF.md` cites at least one `path:line` per claim.
- [ ] No secret file is present.
- [ ] Chat files contain no tool output unless intended.
- [ ] Line counts and file counts in `01-MANIFEST.md` match the folder.
- [ ] A fresh reader can state the current question and the next action after reading only `HANDOFF.md`.

## Limits to write down

- Text exports lose tool output and reasoning.
- Subagent files often contain prompts only; results live in the parent session.
- File timestamps may be copy times, not creation times.
- A bundle is a snapshot. It does not re-verify the research it carries.
