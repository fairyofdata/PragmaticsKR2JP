# 설계 결정 기록 (ADR)

ADR(Architecture Decision Record) = 중요한 설계 결정 하나를 "맥락 → 결정 → 버린 대안 → 결과" 순서로 짧게 적은 문서.
결정을 뒤집을 때는 기존 ADR을 지우지 않고 상태를 "대체됨"으로 바꾸고 새 ADR을 쓴다.

**기록 규칙 (2026-09-30~):** 주요 작업 변동사항은 따로 지시가 없어도 작업한 턴 안에서 ADR로 남긴다.
새 기능, 설계 결정과 버린 대안, 버전 변경(유형표·프롬프트·스키마), 외부 리뷰 반영, 실험이 바꾼 판단, 발견한 버그와 원인이 대상이다.
판단이 들어가지 않은 변경(오타, 문구)은 커밋 메시지로 충분하다.

| 번호 | 결정 | 상태 | 날짜 |
|---|---|---|---|
| [0001](0001-llm-as-annotator.md) | LLM은 주석자, 측정의 나머지는 코드 | 채택 | 2026-09-20 |
| [0002](0002-code-checks-over-prompt-rules.md) | 끌려가지 않기: 프롬프트 부탁 대신 코드 검증 | 채택 | 2026-09-20 |
| [0003](0003-no-fixed-fewshot-majority-vote.md) | 고정 few-shot 없이 코드북, 흔들림은 3회 다수결 | 채택 | 2026-09-20 |
| [0004](0004-grammar-expression-modes.md) | 문법 모드 / 표현 모드 분리 | 채택 | 2026-09-20 |
| [0005](0005-llm-provider-openai.md) | LLM 제공자: Gemini → OpenAI | 채택 | 2026-09-20 |
| [0006](0006-taxonomy-v1-priority.md) | 유형표 v1: 더 구체적인 유형을 우선 | 채택 | 2026-09-20 |
| [0007](0007-eval-set-from-user-translations.md) | 평가 세트를 사용자의 실제 번역에서 만든다 | 제안 | 2026-09-20 |
| [0008](0008-language-layer-split.md) | 범용 검증 층과 일본어 층을 분리 | 채택 | 2026-09-20 |
| [0009](0009-quote-resolution-version-filter.md) | 인용 위치 결정, 버전 필터, 확정 태그 교정문 (외부 리뷰) | 채택 | 2026-09-21 |
| [0010](0010-personal-learner-corpus.md) | 개인 학습자 코퍼스: 빈출 오답, 오타 거르기, 사용자 판정 | 채택 | 2026-09-29 |
| [0011](0011-weekly-trend.md) | 유형별 주간 추이 (비율, 걸린 시간 중앙값) | 채택 | 2026-09-30 |
| [0012](0012-version-filter-measurement-only.md) | 버전 필터는 측정 도구만 본다 (스키마 제외) | 채택 | 2026-09-30 |
| [0013](0013-learning-loop.md) | 학습 순환: 고쳐 쓰기, 약점 겨냥 연습, 표현 참고 | 채택 | 2026-09-30 |
| [0014](0014-backup-export-import.md) | 백업: 내보내기 / 불러오기 (JSONL zip), 분석용 CSV | 채택 | 2026-10-03 |
| [0015](0015-direction-check-mobile-deploy.md) | 방향 점검: 최초 기획과의 정렬, 모바일 UI·Firebase 배포 검토 | 제안 | 2026-10-03 |
| [0016](0016-ci-tests-mobile-over-lan.md) | CI(테스트만), 폰 화면 정리, 같은 망에서 폰 접속 | 채택 | 2026-10-03 |
| [0017](0017-session-handoff-hook.md) | 세션 인수인계 문서와 SessionStart 훅 | 채택 | 2026-10-07 |
| [0018](0018-readme-restructure-korean-source.md) | README 재구성: 한국어 원본, 상태·측정 도구를 앞에, 실험 상세는 분리 | 채택 | 2026-10-26 |
| [0019](0019-own-japanese-input-register-contrast.md) | 실제로 쓴 일본어 입력, 상대가 바뀌면 어떻게, PII 게이트 연계 보류 | 채택 | 2026-10-07 |
| [0020](0020-import-format.md) | 외부 교정 기록의 가져오기 형식: 오답 노트가 아니라 문장 쌍(JSONL) | 제안 | 2026-10-07 |
| [0021](0021-public-repo-local-notes.md) | 공개 저장소에서 개인·로컬 서술을 분리한다 (CLAUDE.local.md, HANDOFF 로컬 전용) | 채택 | 2026-10-31 |
| [0022](0022-standard-harness-state-file.md) | 표준 하네스 v2: 지금 상태는 state.md 하나에, CLAUDE.md 에는 쓰지 않는다 | 채택 | 2026-11-16 |
| [0023](0023-harness-plugin.md) | 갱신 스킬과 Stop 훅을 레포 사본에서 사용자 범위 플러그인으로 옮긴다 | 채택 | 2026-11-24 |
| [0024](0024-shared-ci-workflows.md) | CI 단계를 공용 재사용 워크플로(Concordia)에 맡기고, 공개 위생 검사를 더한다 | 채택 | 2026-11-24 |
| [0025](0025-claude-md-rules-only.md) | CLAUDE.md에는 규칙만 15줄로, 원칙 전문은 docs/PRINCIPLES.md로 | 채택 | 2026-11-28 |
