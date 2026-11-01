# Memory format

## Front matter

```yaml
---
id: 2026-11-02-session-analysis-001
revision: 1
supersedes: null
mode: session-analysis
created_at: 2026-11-02T10:00:00+09:00
updated_at: 2026-11-02T10:00:00+09:00
source: opencode
session_id: ses_...
project: C:\work\project
time_range: 2026-11-02T09:00:00+09:00 ~ 2026-11-02T10:00:00+09:00
title: One line
tags: []
memory_path: C:\Users\...\journals\2026\11\2026-11-02-session-analysis-001.md
transcript_path: C:\Users\...\transcripts\2026\11\opencode-ses_....md
outputs:
  insight_doc: C:\Users\...\outputs\2026\11\2026-11-02-session-analysis-001-insight.md
  briefing: null
status: final
---
```

`mode` is `session-analysis` or `user-discussion`.
`source` is `opencode`, `claude-code`, or `conversation`.
`briefing` is an absolute path when a `briefing.md` was written, otherwise null.

## `session-analysis` body

```markdown
## 분석 대상
Source, session id, project, time range, message count.

## 세션 요약
What the session did, in order. Facts only.

## 핵심 발언
Verbatim user statements, each with a timestamp. Mark paraphrase as `[paraphrase]`.

## 결정
Decisions made in the session.

## 미해결
Open questions and unfinished work.

## 증거 포인터
Files or artifacts the session produced or cited. Use `path:line` when a file exists.

## 다음 맥락
What the next run should know. No verdict here.
```

## `user-discussion` body

```markdown
## 논의 주제
The topic as the user framed it, quoted verbatim.

## 사용자 진술
The user's statements, in order. Verbatim; mark paraphrase.

## 합의
What the user and the assistant agreed on.

## 미해결
What is still open.

## 다음 맥락
What the next run should know. No verdict here.
```

## Rules

1. No verdict, grade, or pass/fail in the memory entry.
2. No claim that the user did not make and no quote that was not said.
3. A paraphrase is marked `[paraphrase]`; an unattributed inference is not allowed.
4. Absolute paths in the front matter; no relative paths.
5. One entry per session or discussion. A second run is a new revision, not a new file.
6. The entry links the final outputs. If an output is missing, set it to null and mark `status: open`.
