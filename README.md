# Evidence-First Counseling

커리어 고민을 **증거 등급과 판정**으로 끝내고, 최종적으로 **종합 인사이트 문서**와 **인사이트 브리핑**을 제공하는 스킬셋입니다.
위로나 응원 대신, 확인된 것과 확인되지 않은 것을 분리합니다.

이 스킬셋은 **obra/superpowers**에 의존합니다. 슈퍼파워 스킬을 사용할 수 없는 환경에서는 실행되지 않습니다.

## 무엇을 하는가

두 가지 모드가 있습니다.

| 모드 | 입력 | 하는 일 |
|---|---|---|
| `session-analysis` | 최신 OpenCode / Claude Code 세션 | 세션을 찾아 읽고, 전역 메모리에 기록하고, 증거를 감사한 뒤 문서와 브리핑을 만듭니다. |
| `user-discussion` | 사용자와의 직접 토론 | 세션을 읽지 않고, 사용자 진술만으로 기록하고 문서와 브리핑을 만듭니다. |

중요한 경계:

- **일지(메모리)는 결과가 아닙니다.** PC 전역에 쌓이는 참고 기록입니다.
- **최종 산출물은 두 개입니다.** ① 종합 인사이트 문서 파일 ② 인사이트 브리핑.
- **메모리는 증거가 아닙니다.** 메모리에만 있는 주장은 `미확인`(3급)이며 판정에 계수되지 않습니다.

## 구성

| 스킬 | 역할 |
|---|---|
| `evidence-first-counseling` | 진입점. 모드 게이트, 라우팅, 출력 계약, superpowers 의존성 검사 |
| `career-evidence-audit` | 판정 엔진. 기준 동결, 1/2/3급 등급, 판정 산수, 반증, 적대적 리뷰 |
| `counseling-memory` | 전역 메모리. 세션 분석 / 사용자 토론 두 모드, 전사 기록, 중복 실행 처리 |
| `insight-report-text-graphs` | 최종 산출물 1. ASCII 텍스트 그래프가 있는 인사이트 문서 |
| `insight-briefing` | 최종 산출물 2. 저장된 문서를 3~5분 브리핑으로 투영 |

```
evidence-first-counseling/
├── SKILL.md
├── manifest.json
├── SET.md
├── install.ps1
├── references/
│   ├── memory-store.md
│   ├── output-contract.md
│   ├── dependency-check.md
│   ├── adding-a-skill.md
│   └── handoff-bundle.md
└── skills/
    ├── career-evidence-audit/
    ├── counseling-memory/
    ├── insight-report-text-graphs/
    └── insight-briefing/
```

## 요구 사항

- OpenCode 1.18 이상 (SKILL.md 탐색은 `**/SKILL.md`)
- obra/superpowers의 다음 스킬:
  `using-superpowers`, `brainstorming`, `writing-plans`, `subagent-driven-development`, `verification-before-completion`, `writing-skills`
- Windows 설치는 PowerShell 5.1 이상
- macOS/Linux는 폴더를 직접 복사해 설치할 수 있습니다.

## 설치

### 전역 설치 (모든 프로젝트에서 사용)

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

기본값:

- 스킬: `%USERPROFILE%\.config\opencode\skills\evidence-first-counseling`
- 전역 메모리: `%USERPROFILE%\.evidence-first-counseling`

설치 스크립트는 `.git`을 복사하지 않으며, 기존 메모리 파일을 덮어쓰지 않습니다.

### 프로젝트 전용 설치

```powershell
Copy-Item -Recurse -Force .\evidence-first-counseling <project>\.opencode\skills\
```

### 설치 확인

```powershell
Get-ChildItem -Recurse -Filter SKILL.md "$env:USERPROFILE\.config\opencode\skills\evidence-first-counseling"
opencode debug skill | Select-String "evidence-first-counseling|career-evidence-audit|counseling-memory|insight-report-text-graphs|insight-briefing"
```

기대 결과: `SKILL.md` 5개, 스킬 이름 5개 검출.

설치 후 **OpenCode를 재시작**해야 합니다. 스킬은 시작 시 한 번만 로드됩니다.

### 설치 옵션

```powershell
.\install.ps1 -SkillRoot <path> -DataHome <path>
.\install.ps1 -NoDataHome
```

- `-SkillRoot`: 스킬을 복사할 상위 디렉터리
- `-DataHome`: 전역 메모리 루트
- `-NoDataHome`: 메모리 디렉터리를 만들지 않음
- `EFC_HOME` 환경변수로 메모리 루트를 덮어쓸 수 있습니다.

## 사용법

### 1. 세션 분석 일지 모드

```text
최근 OpenCode 세션을 분석해서 일지로 남기고,
종합 인사이트 문서와 브리핑을 파일로 만들어줘.
```

동작 순서:

1. 모드를 `session-analysis`로 선언
2. 최신 세션 1개 선택 (OpenCode/Claude Code, 마지막 메시지 시각 기준)
3. 세션 텍스트를 `EFC_HOME/transcripts/`에 저장
4. 메모리 엔트리를 `EFC_HOME/journals/`에 저장하고 `index.jsonl`에 추가
5. 커리어 질문이면 `career-evidence-audit` 실행
6. 인사이트 문서와 브리핑 작성
7. 출력 계약 검증

### 2. 사용자 토론 일지 모드

```text
내 커리어 고민에 대해 같이 일지를 쓰자.
한 번에 하나씩 질문해줘.
```

동작 순서:

1. 모드를 `user-discussion`으로 선언
2. 세션을 읽지 않음
3. 사용자 진술을 그대로 기록 (의역은 `[paraphrase]` 표시)
4. 메모리 엔트리와 토론 기록 저장
5. 인사이트 문서와 브리핑 작성
6. 출력 계약 검증

### 3. 기존 감사 최종화

```text
기존 감사 문서에서 최종 산출물을 만들어줘.
인사이트 문서와 브리핑을 파일로 원해.
```

기존 감사를 다시 분석하지 않고, 감사에 기록된 판정·근거를 최종 문서와 브리핑으로 옮깁니다.
감사 파일에 원 질문이 없으면 사용자 요청을 인용하고, 원 질문이 없다는 사실을 문서에 적습니다.

### 모드 규칙

- 모드는 읽기/쓰기 전에 먼저 선언합니다.
- `session-analysis`는 사용자에게 세션을 다시 말해달라고 하지 않습니다.
- `user-discussion`은 세션을 스캔하지 않습니다.
- 두 모드를 한 엔트리에 섞지 않습니다.
- 세션이 없으면 중단합니다. 세션 ID나 전사를 만들어내지 않습니다.

## 산출물

### 1. 종합 인사이트 문서

필수 섹션:

1. 원 질문 (전문 인용, `path:line` 또는 `session prompt (no file path)`)
2. 한 문장 결론
3. 판정 블록 (`1~2급 역량 수`, `판정`, `판정일`, 또는 `검증 불가`)
4. 증거 표 (ID, 역량, 등급, 전체 `path:line`, 전문 인용)
5. ASCII 텍스트 그래프 (`n`, 출처, 하나의 모집단)
6. 확인되지 않은 것
7. 한계
8. 다음 행동 하나

기본 저장 위치: `<EFC_HOME>/outputs/YYYY/MM/YYYY-MM-DD-<slug>-insight.md`

### 2. 인사이트 브리핑

3~5분 분량, 5개 섹션:

1. 한 줄 결론
2. 세 가지 발견 (각각 문서 섹션 표시)
3. 무엇을 의미하는가
4. 다음 행동 하나
5. 한 가지 한계

브리핑은 문서에 없는 주장·숫자·권고를 추가하지 않습니다.

## 전역 메모리

```
%USERPROFILE%\.evidence-first-counseling\
├── MEMORY.md
├── index.jsonl
├── journals/YYYY/MM/
├── transcripts/YYYY/MM/
└── outputs/YYYY/MM/
```

- 한 PC의 모든 프로젝트가 같은 저장소를 공유합니다.
- `EFC_HOME`으로 위치를 바꿀 수 있습니다.
- 저장소 안에 메모리를 쓰지 않습니다. `EFC_HOME`이 저장소 안이면 중단합니다.
- 같은 세션을 다시 분석하면 새 파일을 만들지 않고 revision 2로 갱신합니다.
- 비밀키 패턴은 `[REDACTED]`로 치환하고, 원문을 저장하지 않습니다.
- 메모리는 결과가 아니며, 사용자에게 산출물로 제시하지 않습니다.

## 증거 감사 규칙

- 기준을 먼저 동결하고 바꾸지 않습니다.
- 등급: 1급 공개 검증 가능 / 2급 비공개지만 익명화 가능 / 3급 말로만 / 미확인 = 3급.
- 조건부 2급은 등급이 아닙니다.
- 계획서·연구 문서는 성과 증거가 아닙니다.
- 모든 증거 행은 전체 저장소 기준 `path:line`이 필요합니다.
- 코퍼스가 없으면 판정을 계산하지 않고 `검증 불가`로 끝냅니다.
- 개인의 채용·연봉·승진 확률은 말하지 않습니다.

## 확장

새 스킬을 추가하려면:

1. `references/adding-a-skill.md`를 읽습니다.
2. `writing-skills`의 RED-GREEN-REFACTOR를 따릅니다.
3. `skills/<name>/SKILL.md`를 만들고 `manifest.json`과 진입 라우팅 표에 등록합니다.
4. `install.ps1`을 실행하고 `SKILL.md` 검출을 확인합니다.

버전 규칙:

- 스킬 추가/삭제: minor
- 기존 스킬 규칙 변경: major

현재 버전: `2.0.0` (2026-11-02)

## 검증

이 저장소의 v2.0.0은 다음을 확인했습니다.

- RED 기준선 3개: v1.0.0에서 모드·전역 메모리·브리핑 부재 확인
- GREEN 3개: 세션 분석 / 사용자 토론 / 기존 감사 최종화
- REFACTOR 6개: 저장소 경로 차단, 중복 실행, 세션 없음, 60초 동률, 비밀키 치환, 메모리만 있는 주장
- `SKILL.md` 5개, frontmatter 이름 일치, 참조 링크 해석
- 임시 설치: 5개 복사, `.git` 미복사, 메모리 트리 생성, 2회 실행 멱등
- `install.ps1` 비ASCII 0바이트

## 한계

- 전역 메모리는 PC 단위입니다. 여러 PC 간 동기화는 없습니다.
- 코퍼스가 없으면 판정하지 않습니다.
- 이 스킬은 채용 결과를 예측하지 않습니다. 증거의 가시성과 시장 신호를 평가합니다.
- 비공개 회사 자료는 익명화 허락이 확인되기 전까지 3급입니다.
- Windows 설치 스크립트만 제공합니다. macOS/Linux는 수동 복사가 필요합니다.

## 저장소

```powershell
git clone https://github.com/ezreal12/evidence-first-counseling.git
```

이 저장소에는 스킬 패키지만 있습니다. 전역 메모리와 최종 산출물은 저장소 밖(`EFC_HOME`)에 생성됩니다.
