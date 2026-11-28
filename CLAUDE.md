# PragmaticsKR2JP — 한국어 화자를 위한 개인 일본어 작문 코치

LLM이 오류를 주석하고, 측정·집계·검증은 코드가 하는 일본어 작문 코치. 설계 원칙 전문은 `docs/PRINCIPLES.md`.

## 세션 규칙 (표준 하네스 v3)

- 작업 상황은 저장소 루트 `state.md`(git 제외, 이 PC에만)에 있다. `CLAUDE.local.md`(git 제외)의 `@state.md`로 매 세션 읽힌다. 응답을 시작할 때 보류·사용자 답 대기 중 지금 작업과 관련된 것이 있으면 먼저 상기시킨다. 그것을 임의로 정하지 않는다 — 미결이 조용히 확정되는 것을 막는다.
- 작업 단위가 끝나면 `/harness:state` 절차로 state.md를 갱신한다. 커밋했는데 state.md를 안 고쳤으면 Stop 훅이 한 번 알린다.
- 이 레포에는 개인 산출물(이직·구직 서류와 준비물, 개인 신상·재무·관계, 사내 정보, 개인 메모)을 만들거나 커밋하지 않는다. 지시가 그런 자리를 가리키면 멈추고 묻는다. 불가피하면 `_private/`(git 밖)에 둔다.
- 이 파일에는 지금 상태를 쓰지 않는다(상태는 state.md 하나에만).
- 주요 결정은 `docs/adr/`에 남긴다(결정 하나에 파일 하나). 작업 전에 그 색인 `docs/adr/README.md`를 읽는다. 뒤집으면 지우지 않고 상태를 「대체됨」이나 「뒤집음」으로 바꾼다.
- `이 프로젝트의 규칙` 절은 15줄까지. 새 규칙을 넣으려면 하나를 지우거나 장치(훅·스크립트·테스트)로 옮긴다. 규칙에는 무엇을 막으려는지를 함께 적는다.
- 원칙·구조는 이 파일, 결정의 이유는 ADR, 진행 상태는 state.md에만 둔다(ADR 0021·0022·0023).
- SessionStart 훅(`tools/session_handoff.py`)은 지금의 git 상태만 덧붙인다.
- SessionStart 훅 등록은 `.claude/settings.local.json`(git 제외). Stop 훅과 `/harness:state`는 사용자 범위 플러그인 `harness`가 맡는다(ADR 0023).

## 먼저 읽을 곳

| 경로 | 무엇 |
|---|---|
| `docs/PRINCIPLES.md` | 설계 원칙(LLM은 주석자·끌려가지 않기·프롬프트·모드·코퍼스·학습 순환·동기부여)·구조·범위·개인정보·결정 기록 규칙 전문 |
| `docs/adr/README.md` | 결정 기록 색인 |
| `CLAUDE.local.md` | 사용자 프로필·일하는 방식·로컬 경로 규칙(git 제외, ADR 0021) |
| `README_KR.md` | 원본 README(영 `README.md`·일 `README_JP.md`), 실험 수치는 `experiments/README.md` |

## 이 프로젝트의 규칙

- 대화는 한국어, 코드는 단순하게. **큰 설계 결정은 먼저 묻는다** — 설계가 조용히 바뀌는 것을 막는다.
- LLM에게 점수·수준 판정·누적·순위·추세·자기 결과 검증을 맡기지 않는다. 측정과 집계는 코드가 한다(원칙 1) — 「LLM이 매긴 점수」가 객관처럼 보이는 것을 막는다.
- 측정 도구(유형표·채점 프롬프트·모델)가 다른 기록은 기본적으로 섞어 집계하지 않는다(원칙 1, ADR 0012) — 버전이 다른 측정의 합산을 막는다.
- 입력 원문은 정규화 없이 저장하고, 지킬 수 있는 규칙은 프롬프트 대신 코드(`coach/verify.py`)로 검증한다(원칙 2 A~F) — 틀린 입력을 맞는 쪽으로 읽어 버리는 것을 막는다.
- 답 전체를 보이는 고정 few-shot은 넣지 않고, 흔들림은 n회(기본 3) 다수결로 다룬다(원칙 3) — 주제·유형 쏠림을 막는다.
- 프롬프트·유형표·기록 형식을 바꾸면 `PROMPT_VERSION`·`TAXONOMY_VERSION`·`SCHEMA_VERSION`을 올리고, 평가 세트와 대비쌍은 겹치지 않게 한다(원칙 3) — 기록 비교와 누수를 지킨다.
- LLM 호출은 `coach/llm.py`에만, 일본어 지식은 `coach/lang_ja.py`에만 둔다(구조) — 제공자·언어 교체 지점을 하나로.
- `data/`의 jsonl은 추가만 한다. 시도 기록은 고치지 않고, 「최신」은 줄 순서가 아니라 내용으로 정한다(원칙 5·구조) — 기록 변조와 백업 합치기 오류를 막는다.
- 학습 기능(고쳐 쓰기·약점 겨냥·표현 참고·대비)은 집계에서 뺀다. 새 학습 기능은 「측정을 오염시키나」부터 묻는다(원칙 6).
- 동기부여 기능은 기본 꺼짐, 할당량·점수 목표를 강제하지 않는다(원칙 7).
- 이 프로젝트 폴더 밖은 읽지 않는다(예외는 `CLAUDE.local.md`). 다른 곳의 글은 그쪽에서 개인·업무 정보를 가린 뒤 가져온다(개인정보).
- 범위 밖(음성 입력·정기 시험·복습 스케줄러·로그인·배포)은 README 「다음 단계」에만 둔다 — 범위가 조용히 넓어지는 것을 막는다.
- 주요 작업 변동은 지시가 없어도 같은 턴에 `docs/adr/`에 기록하고 색인·state.md를 함께 고친다(사용자 상시 지시 2026-09-30, 기록 대상은 `docs/PRINCIPLES.md` 끝 절).
- README는 원본 `README_KR.md`를 먼저 고치고 `README.md`(영)·`README_JP.md`(일)와 맨 위 동기화 날짜를 맞춘다(ADR 0018).

## 명령
- 실행: `.venv\Scripts\streamlit run app.py` (이 PC 에서만 접속됨, `.streamlit/config.toml`)
- 폰에서 쓰기: `.venv\Scripts\python -m tools.run_mobile` (`.env` 에 `COACH_PASSCODE` 필요, 집·사설망에서만)
- 테스트: `.venv\Scripts\python -m pytest -q`
- 실험: `.venv\Scripts\python -m experiments.repro` / 시연 예시: `.venv\Scripts\python -m experiments.build_samples`
