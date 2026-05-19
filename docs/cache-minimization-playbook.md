# AI 코딩 에이전트 캐시·컨텍스트 최소화 Playbook

## 목표

Claude Code, OpenAI Codex, Hermes subagent, OpenCode 같은 AI 코딩 에이전트를 사용할 때 불필요한 cache/context/token/disk 사용량을 줄이면서 결과 품질을 유지하는 팀 운영 기준을 정의합니다.

여기서 cache는 다음을 모두 포함합니다.

- 모델/API 관점: prompt token, context, cached input token, 비용, latency
- 세션 관점: 긴 대화 히스토리, resume/continue로 누적되는 transcript
- 도구 관점: tool output, MCP result, 검색 결과, 테스트/빌드 로그
- 로컬 디스크 관점: `~/.claude`, `~/.codex`, `~/.cache`, npm/pip/build/test cache

## 핵심 원칙

### 1. 작업 단위를 작게 만든다

한 세션에 설계, 구현, 리뷰, CI 분석, 리팩터링을 계속 이어붙이면 context가 커지고 모델이 오래된 결정에 끌립니다.

권장:

- 설계 세션과 구현 세션 분리
- 구현 세션과 리뷰 세션 분리
- CI 실패 분석은 실패 로그 핵심부만 들고 새 세션에서 수행
- 장기 세션이 필요하면 중간 handoff summary를 만들고 새 세션으로 이동

handoff summary 최소 필드:

```markdown
## Goal
## Decisions already made
## Files changed or relevant
## Current evidence / failure
## Validation command
## Remaining questions
```

### 2. repo 전체 탐색을 기본값으로 두지 않는다

나쁜 요청:

```text
이 repo를 보고 문제를 고쳐줘.
```

좋은 요청:

```text
Goal: `tests/test_auth.py::test_expired_token` 실패를 고쳐라.
Relevant files: `src/auth.py`, `src/token.py`, `tests/test_auth.py`.
Constraint: 먼저 이 파일들만 읽고 원인 가설을 말해라. 추가 파일이 필요하면 이유와 파일명을 먼저 요청해라.
Validation: `pytest tests/test_auth.py::test_expired_token -q`.
```

효과:

- 불필요한 파일 read 감소
- 모델 input token 감소
- 수정 범위 이탈 감소
- 리뷰/검증 비용 감소

### 3. 로그는 “증거”만 전달한다

CI 로그, test output, compiler output은 그대로 넣으면 context를 빠르게 소모합니다.

전달할 것:

- 실패한 test 이름
- 첫 번째 실제 에러
- 관련 stack trace 50~200줄
- 재현 명령
- 현재 diff 요약

제외할 것:

- dependency install progress
- 반복 warning
- coverage/html report 전체
- 성공한 테스트 목록 전체
- vendor/generated/build artifact

### 4. 고정 instruction은 짧게 유지한다

`CLAUDE.md`, `AGENTS.md`, system prompt, project rule이 길면 모든 세션의 기본 비용이 커집니다.

권장 구조:

```text
CLAUDE.md 또는 AGENTS.md
  - 프로젝트 한 줄 설명
  - 필수 명령
  - 절대 금지 사항
  - 테스트/검증 원칙
  - 자주 틀리는 프로젝트 규칙

docs/agent-context/
  - backend.md
  - frontend.md
  - deployment.md
  - legacy.md
```

root instruction에는 항상 필요한 것만 둡니다. 드문 규칙은 필요할 때만 명시적으로 참조합니다.

### 5. tool/MCP 출력에 상한을 둔다

MCP, 검색, DB query, log fetch는 결과가 크기 쉽습니다.

권장:

- 검색 결과는 상위 N개만
- DB query는 필요한 column만
- JSON은 필요한 field만
- 로그는 첫 실패 지점 주변만
- MCP 서버를 작업별로 최소 구성

### 6. “더 많은 context가 필요하면 먼저 요청”하게 한다

프롬프트에 다음 문장을 넣으면 broad exploration을 줄일 수 있습니다.

```text
Do not scan the whole repository by default. If more context is needed, first list the exact file or command you need and why.
```

한국어 버전:

```text
기본적으로 전체 저장소를 스캔하지 마라. 추가 context가 필요하면 필요한 파일/명령과 이유를 먼저 보고해라.
```

## 추천 workflow

### 버그 수정

1. 실패 테스트 또는 버그 재현 명령을 확보합니다.
2. 관련 파일 후보를 3~5개로 좁힙니다.
3. `templates/bugfix-brief.md`를 채웁니다.
4. 에이전트에게 먼저 원인 가설을 짧게 말하게 합니다.
5. 수정 후 targeted test를 먼저 실행합니다.
6. 필요한 경우 전체 test/lint를 실행합니다.
7. 리뷰 세션은 별도로 엽니다.

### 기능 구현

1. `templates/implementation-brief.md`를 채웁니다.
2. non-goal과 수정 금지 영역을 명시합니다.
3. 파일 후보와 검증 명령을 줍니다.
4. 큰 기능은 설계 → slice별 구현 → 리뷰로 나눕니다.
5. 한 세션에서 2개 이상의 독립 기능을 처리하지 않습니다.

### 코드 리뷰

1. 리뷰 대상 diff만 전달합니다.
2. 전체 repo 설명 대신 변경 의도와 위험 영역을 제공합니다.
3. 리뷰 관점은 명시합니다.
   - correctness
   - security
   - performance
   - maintainability
   - tests
4. 리뷰 결과를 구현 세션에 그대로 붙이지 말고, blocking issue만 요약해서 전달합니다.

### CI 실패 분석

1. 전체 CI 로그를 저장하지 말고 첫 실패 구간을 추출합니다.
2. `templates/ci-failure-brief.md`를 채웁니다.
3. 에이전트에게 실패 원인 후보를 1~3개로 제한하게 합니다.
4. 재현 명령이 없으면 먼저 재현 명령을 만들게 합니다.

## 로컬 디스크 cache 관리

### 측정 먼저

삭제 전에는 크기를 먼저 봅니다.

```bash
du -sh ~/.claude ~/.codex ~/.cache ~/.npm ~/.local/share 2>/dev/null
```

repo 내부 후보:

```bash
du -sh .pytest_cache .mypy_cache .ruff_cache node_modules/.cache dist build coverage 2>/dev/null
```

### 삭제 후보

상대적으로 안전한 후보:

- `.pytest_cache/`
- `.mypy_cache/`
- `.ruff_cache/`
- `node_modules/.cache/`
- `dist/`, `build/`, `coverage/` 같은 재생성 가능한 artifact
- 오래된 세션 transcript 또는 로그, 단 보존 정책 필요

주의 후보:

- `~/.claude`
- `~/.codex`
- `~/.config`
- `~/.local/share`

절대 자동 삭제하지 말 것:

- auth token
- OAuth cache
- API key
- config file
- project memory
- active workspace

### 권장 retention 정책

팀에서 자동 정리 스크립트를 만든다면 기본은 dry-run이어야 합니다.

예시:

- repo-local build/test cache: generated/ignored/regenerable artifact인지 확인한 뒤 삭제 가능, 단 active process 확인
- agent session logs: 14~30일 보존
- 대형 transcript: 크기 상위 목록을 보여주고 수동 승인
- auth/config/token: 삭제 대상 제외

## 효과 측정 방법

같은 작업을 두 방식으로 비교합니다.

A. broad prompt:

```text
이 repo를 보고 버그를 고쳐줘.
```

B. scoped brief:

```text
Goal, relevant files, failure evidence, validation command만 제공
```

비교 지표:

- input token / cached token
- 총 비용
- 실행 시간
- 읽은 파일 수
- 수정 파일 수
- 테스트 통과 여부
- 리뷰에서 나온 수정 범위 이탈 여부

## 팀 적용 체크리스트

- [ ] README의 10가지 팁을 팀 채널에 공유했다.
- [ ] `templates/*.md`를 팀 표준 prompt로 안내했다.
- [ ] 각 repo의 `CLAUDE.md` / `AGENTS.md`가 100~200줄 이내인지 검토했다.
- [ ] CI 실패 로그 공유 방식이 “전체 로그”에서 “첫 실패 증거”로 바뀌었다.
- [ ] Claude/Codex별 권장 명령이 문서화되었다.
- [ ] cache 정리 정책이 측정/dry-run/승인 순서로 되어 있다.
- [ ] auth/config/token 파일이 삭제 제외 목록에 있다.

## 흔한 실수

1. context를 줄이려다가 필수 제약까지 빼는 것
   - 보안 규칙, 검증 명령, 수정 금지 영역은 반드시 남깁니다.

2. 오래된 세션을 계속 resume하는 것
   - 독립 작업이면 새 세션이 더 싸고 정확합니다.

3. 전체 로그를 붙여넣는 것
   - 첫 실패 구간만 전달합니다.

4. root instruction에 모든 지식을 넣는 것
   - 항상 필요한 규칙과 참조용 문서를 분리합니다.

5. cache 삭제를 먼저 하는 것
   - 항상 측정과 dry-run이 먼저입니다.
