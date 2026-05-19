# Claude Code 캐시·컨텍스트 절약 가이드

## 기본 원칙

Claude Code는 강력하지만 긴 세션, 많은 tool output, 큰 `CLAUDE.md`, MCP 결과 때문에 context와 비용이 빠르게 커질 수 있습니다.

권장 기본값:

- 단발 작업: `claude -p`
- 긴 상호작용: 필요한 경우만 interactive session
- 작업 제한: `--max-turns`
- 도구 제한: `--allowedTools`
- context 감시: `/context`
- context 정리: `/compact` 또는 새 세션

Claude Code 옵션과 환경 변수 지원은 버전, 인증 방식, 조직 정책에 따라 달라질 수 있습니다. 실제 적용 전에는 `claude --help`와 사내 표준 설정을 확인하세요.

## 단발 작업은 print mode 우선

```bash
claude -p 'Fix the failing test described below. Read only the listed files first.' --max-turns 5
```

장점:

- 세션이 짧게 끝납니다.
- 자동화와 CI에 적합합니다.
- runaway loop를 `--max-turns`로 제한할 수 있습니다.

## tool 권한을 좁힌다

리뷰만 필요할 때:

```bash
claude -p 'Review this diff for correctness and security.' --allowedTools 'Read,Bash(git diff*)' --max-turns 3
```

수정 작업일 때:

```bash
claude -p 'Fix the targeted failing test.' --allowedTools 'Read,Edit,Bash(pytest *)' --max-turns 8
```

효과:

- 불필요한 파일 탐색 감소
- 위험한 명령 실행 방지
- agent loop 감소

## `/context`와 `/compact` 사용 기준

interactive session에서:

- 70% 이상: `/compact` 고려
- 85% 이상: 새 세션 권장
- 독립 작업으로 넘어갈 때: `/clear` 또는 새 세션

compact 전에는 다음을 남기면 좋습니다.

```markdown
## Compact focus
Preserve only:
- current goal
- final decisions
- files changed
- validation command
- unresolved blockers
Discard:
- brainstorming
- successful command logs
- unrelated discussion
```

## side question은 `/btw`로 분리

본 작업과 관계없는 질문은 context를 오염시킵니다.

```text
/btw 이 라이브러리 버전 차이가 뭐야?
```

## `CLAUDE.md` 관리

좋은 `CLAUDE.md`:

```markdown
# Project
One-line project summary.

## Commands
- test: `pytest -q`
- lint: `ruff check .`

## Rules
- Do not edit generated files under `src/generated/`.
- Prefer small targeted tests before full suite.
- Ask before broad repository scans.
```

피할 것:

- 완료된 migration 기록
- 오래된 설계 논쟁
- 모든 팀 회의 결정 전문
- 일반론적 “좋은 코드를 작성하라” 문구

## CI/스크립트성 작업에서는 session persistence를 줄인다

일회성 분석이나 CI 작업에서는 저장된 세션이 필요 없을 수 있습니다.

```bash
claude -p 'Summarize this failure log.' --no-session-persistence --max-turns 2
```

주의:

- 조직 설정이나 인증 방식에 따라 사용 가능 여부가 다를 수 있습니다.
- 중요한 추적/감사가 필요한 작업에는 session persistence를 유지합니다.

## bare mode는 반복 자동화에만 신중히 사용

```bash
claude --bare -p 'Analyze this diff.' --max-turns 3
```

장점:

- hooks, plugins, MCP discovery, 일부 project context 로딩을 줄일 수 있습니다.

주의:

- 필요한 project instruction까지 빠질 수 있습니다.
- 인증 방식 제약이 있을 수 있습니다.
- 일반 개발 세션의 기본값으로 쓰기보다는 CI/반복 분석에 적합합니다.

## MCP 출력 제한

MCP 서버가 큰 결과를 반환하면 context가 빠르게 찹니다.

권장:

- 필요 없는 MCP 서버는 끕니다.
- 작업별 최소 MCP config를 사용합니다.
- 대형 결과는 서버/query 쪽에서 limit을 둡니다.
- 환경에서 지원하면 `MAX_MCP_OUTPUT_TOKENS` 같은 상한을 둡니다.

## 프롬프트 예시

```text
Goal: Fix `tests/test_auth.py::test_expired_token`.

Relevant files:
- src/auth.py
- src/token.py
- tests/test_auth.py

Failure evidence:
<first failing stack trace only>

Constraints:
- Do not scan the whole repo initially.
- If more files are needed, list exact paths and why.
- Do not modify public API unless necessary.

Validation:
- pytest tests/test_auth.py::test_expired_token -q

Stop conditions:
- Stop after targeted test passes and summarize the diff.
```

## 검증 체크리스트

- [ ] `--max-turns`를 지정했다.
- [ ] 필요한 tool만 허용했다.
- [ ] 전체 로그 대신 실패 핵심부만 제공했다.
- [ ] `/context`가 70%를 넘으면 compact 또는 새 세션을 고려했다.
- [ ] `CLAUDE.md`가 과도하게 길지 않다.
- [ ] MCP 결과가 너무 크지 않다.
