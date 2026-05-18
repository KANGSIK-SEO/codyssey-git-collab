# CONTRIBUTING

## Branches

- `main`: 항상 깨지지 않는 기준 브랜치
- `feature/<name>-<topic>`: 모든 작업 브랜치
- 예: `feature/A-initial-kit`, `feature/B-word-count`

## Commits

다음 prefix 사용:

- `feat:` 새 기능
- `fix:` 버그 수정
- `docs:` 문서
- `refactor:` 리팩터링
- `test:` 테스트

금지: `update`, `wip`, `fix`(대상 불명), `temp`, `final` 등 모호한 메시지.

## Pull Requests

PR 본문 필수:

- `Closes #<issue_number>`
- What: 무엇을 바꿨는가
- Why: 왜 바꿨는가
- How: 어떻게 검증했는가

병합 조건:

- main 대상 PR
- 1명 이상 승인
- 실질 코멘트 1개 이상
- 작성자가 답글 또는 수정 커밋으로 응답

## Code Review

`LGTM`만 금지. 특정 파일 또는 라인을 근거로 질문, 위험 지적, 대안 제안, 개선 제안.

## Conflict Response

1. 충돌 마커 확인
2. PR 작성자가 `docs/conflict-resolution.md` 기록 책임
3. 해결 전략 결정 (keep both / choose one / split)
4. 커밋 및 push

## Safety

- main 직접 push 금지
- `--force` push 금지
- 공유 이력 재작성 금지 (revert 우선)
