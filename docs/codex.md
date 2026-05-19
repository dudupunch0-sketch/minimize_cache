# OpenAI Codex 캐시·컨텍스트 절약 가이드

## 기본 원칙

Codex는 단발 `exec` 작업과 명확한 sandbox/검증 범위를 줄 때 가장 효율적입니다. 긴 대화 흐름에 모든 결정을 누적하기보다, 작업 brief를 작게 만들어 반복 실행하는 방식이 좋습니다.

권장 기본값:

- 단발 작업: `codex exec`
- 작업 범위: 관련 파일 후보와 검증 명령 명시
- 탐색 제한: “먼저 이 파일들만 읽고, 추가 필요 시 보고”
- 단계 분리: 계획, 구현, 리뷰, CI 분석 분리

## 좋은 Codex prompt 구조

```text
Goal: <한 문장 목표>

Relevant files:
- <file 1>
- <file 2>
- <test file>

Evidence:
<핵심 실패 로그 또는 요구사항>

Constraints:
- Read the listed files first.
- Do not scan the whole repository unless you explain why.
- Keep changes minimal.
- Do not touch generated/vendor/build files.

Validation:
- <targeted test command>

Stop conditions:
- Stop after validation passes or after reporting the blocker.
```

## 계획과 구현을 분리한다

나쁜 패턴:

```text
설계하고 구현하고 테스트하고 리뷰까지 다 해줘.
```

좋은 패턴:

1. 계획 세션

```text
Read only. Propose a minimal implementation plan for this failing test.
Do not edit files. Limit yourself to the listed files first.
```

2. 구현 세션

```text
Implement only the approved plan below. Keep changes within these files unless you ask first.
```

3. 리뷰 세션

```text
Review only this diff for correctness, security, and missing tests.
```

효과:

- 각 세션 context가 작아집니다.
- 불필요한 탐색과 수정 범위 이탈이 줄어듭니다.
- 리뷰가 구현자의 긴 reasoning history에 오염되지 않습니다.

## 재시도할 때 전체 transcript를 붙이지 않는다

실패 후 재시도할 때 필요한 것은 보통 전체 대화가 아닙니다.

재시도 brief에는 이것만 남깁니다.

```markdown
## Previous attempt summary
- Tried X.
- It failed because Y.

## Current state
- Files changed: ...
- Current failing command: ...
- Error excerpt: ...

## New instruction
- Avoid X; try Y.
```

## monorepo에서는 작업 경계를 좁힌다

가능하면 하위 디렉터리나 worktree 단위로 Codex를 실행합니다.

```bash
cd packages/backend
codex exec 'Fix the targeted failing backend test. Read only listed files first.'
```

또는 별도 worktree를 사용해 독립 작업을 분리합니다.

## 로그 절약 패턴

전체 로그 대신 다음 구조로 전달합니다.

```text
Command:
pytest tests/test_auth.py::test_expired_token -q

Observed:
AssertionError: expected 401, got 200

Trace excerpt:
<50~100 lines around the first failure>

Recent diff summary:
<optional>
```

## Codex에게 추가 context 요청 방식을 지시한다

```text
If you need more context, do not browse broadly. Ask for the exact file path or command output you need, with one sentence explaining why.
```

한국어 버전:

```text
추가 context가 필요하면 넓게 탐색하지 말고, 필요한 파일 경로나 명령 출력과 그 이유를 한 문장으로 먼저 요청해라.
```

## 검증 체크리스트

- [ ] 목표가 한 문장으로 명확하다.
- [ ] 관련 파일 후보를 지정했다.
- [ ] 전체 repo 탐색 금지 또는 사전 보고 규칙을 넣었다.
- [ ] 검증 명령이 있다.
- [ ] generated/vendor/build 파일 제외를 명시했다.
- [ ] 재시도 시 전체 transcript 대신 요약을 제공했다.
- [ ] 계획/구현/리뷰를 분리했다.
