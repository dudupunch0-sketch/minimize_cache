# Claude/Codex 캐시·컨텍스트 다이어트 키트

Claude Code, OpenAI Codex 같은 AI 코딩 에이전트를 사용할 때 비용, 지연 시간, 로컬 캐시 사용량을 줄이기 위한 회사 공유용 노하우 모음입니다.

이 저장소는 세 가지 용도로 배포합니다.

1. 빠른 팁: 처음 쓰는 사람도 바로 적용할 수 있는 1-page 체크리스트
2. 운영 가이드: 팀/프로젝트 단위로 적용할 수 있는 상세 playbook
3. 재사용 템플릿/스킬: Claude, Codex, Hermes, OpenCode 등에 붙여넣어 쓰는 작업 brief와 agent skill

## 10가지 빠른 팁

1. 작업마다 새 세션을 기본값으로 사용합니다.
   - 이전 대화가 정말 필요할 때만 continue/resume을 씁니다.

2. repo 전체를 던지지 말고 관련 파일 후보를 3~5개로 좁힙니다.
   - “이 repo 봐서 고쳐줘”보다 “이 테스트 실패를 이 파일 후보 안에서 봐줘”가 더 싸고 정확합니다.

3. CI 로그 전체를 붙이지 않습니다.
   - 첫 번째 실제 에러, 관련 stack trace, 재현 명령만 전달합니다.

4. 프롬프트에는 목표, non-goal, 수정 범위, 검증 명령을 항상 씁니다.
   - 에이전트가 불필요하게 탐색하는 것을 막습니다.

5. `CLAUDE.md`, `AGENTS.md` 같은 고정 instruction은 짧게 유지합니다.
   - 항상 필요한 규칙만 root에 두고, 드문 지식은 별도 문서로 분리합니다.

6. Claude Code에서는 `--max-turns`, `--allowedTools`, `/context`, `/compact`를 활용합니다.
   - 단발 작업은 가능하면 `claude -p`를 씁니다.

7. Codex에서는 `codex exec`에 작업 범위와 검증 명령을 명확히 줍니다.
   - 계획, 구현, 리뷰를 한 장기 세션에 계속 쌓지 않습니다.

8. MCP/tool output은 필요한 필드만 가져옵니다.
   - 대형 JSON, 긴 검색 결과, 빌드 로그 전체를 모델 context에 넣지 않습니다.

9. 디스크 cache 정리는 측정 → dry-run → 삭제 순서로 합니다.
   - auth/config/token 파일은 자동 삭제 대상에서 제외합니다.

10. 반복 작업은 템플릿으로 표준화합니다.
    - `templates/`의 brief를 복사해서 쓰면 context 낭비와 누락을 줄일 수 있습니다.

## 바로 쓰기

버그 수정 요청:

```text
templates/bugfix-brief.md 내용을 복사해서 채운 뒤 Claude/Codex에 전달
```

코드 리뷰 요청:

```text
templates/review-brief.md 내용을 복사해서 diff와 함께 전달
```

CI 실패 분석:

```text
templates/ci-failure-brief.md에 첫 실패 로그와 재현 명령만 채워 전달
```

반복 적용용 agent skill:

```text
skills/agent-cache-minimization/SKILL.md
```

## 문서 구성

- [docs/cache-minimization-playbook.md](docs/cache-minimization-playbook.md): 전체 운영 playbook
- [docs/claude-code.md](docs/claude-code.md): Claude Code 전용 사용법
- [docs/codex.md](docs/codex.md): Codex 전용 사용법
- [templates/bugfix-brief.md](templates/bugfix-brief.md): 버그 수정 brief
- [templates/review-brief.md](templates/review-brief.md): 코드 리뷰 brief
- [templates/ci-failure-brief.md](templates/ci-failure-brief.md): CI 실패 분석 brief
- [templates/implementation-brief.md](templates/implementation-brief.md): 기능 구현 brief
- [skills/agent-cache-minimization/SKILL.md](skills/agent-cache-minimization/SKILL.md): agent가 자동으로 따르게 할 스킬

## 팀에 배포하는 추천 방식

Slack/Teams에는 이 README의 “10가지 빠른 팁”만 공유하고, 상세 링크로 playbook과 templates를 연결하는 방식을 권장합니다.

```text
공지: Claude/Codex 비용 줄이는 10가지 습관
링크: 이 저장소 README
실무자용: docs/cache-minimization-playbook.md
복붙용: templates/*.md
파워 유저용: skills/agent-cache-minimization/SKILL.md
```

## 안전 원칙

- cache 삭제보다 먼저 측정합니다.
- 인증 파일, token, config 파일은 자동 정리하지 않습니다.
- 에이전트가 더 많은 context를 요구하면, repo 전체를 열기 전에 필요한 파일/로그를 구체적으로 말하게 합니다.
- context를 줄이더라도 필수 제약, 보안 규칙, 검증 명령은 절대 생략하지 않습니다.
