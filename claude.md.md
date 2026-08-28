# CLAUDE.md — AFT (낚시배 자리 알림) 프로젝트 메모리

> 이 파일은 Claude Code가 세션 시작 시 자동으로 읽는 **상시 규칙**이다. 짧게 유지한다.
> 세부 설계는 `PLAN.md`, 단계별 실행은 `HANDOFF_PROMPT.md`를 각 Phase 시작 때 읽는다.

## 미션
기존 Flask 웹앱 **AFT**(낚시배 예약현황 조회)를 **"당김→밀기"** 로 개선한다:
사용자가 `(배, 날짜)`를 감시 등록 → 자리가 나거나 상태가 바뀌면 **Web Push·텔레그램 알림**.
**그린필드 아님.** 스크래핑·조석·PWA·pytest가 이미 있다. 기존 코드를 재사용/리팩터링하며 부족한 레이어를 얹는다.

## 불변 규칙 (어기면 되돌린다)
1. **하네스 우선**: 파서/조석 로직을 바꾸기 전에 그 변형의 fixture(실제 응답) + `*.expected.json` 골든을
   먼저 만든다. **fixture 없이 파싱 코드 변경 금지.**
2. **파싱/IO 분리**: 파서는 `parse(html) -> list[Slot]` 순수 함수. 네트워크는 fetcher로 격리.
3. **기존 보존(스트랭글러)**: 기존 라우트/화면/테스트를 깨지 말 것. 새 경로가 동등함을 테스트로 입증한
   뒤에만 교체한다.
4. **실패 격리**: 배 한 척 실패가 전체 수집을 멈추지 않게 → `UNKNOWN`/`BLOCKED` 기록 후 진행.
5. **작게, 초록불에서만**: 단계마다 `pytest` 통과 후 커밋. 실패 상태로 다음 단계 진행 금지.
6. **시크릿은 코드에 두지 않는다**: KHOA 키·VAPID·텔레그램 토큰·`DATABASE_URL`은 환경변수.
7. **계획 개념을 기존 `src/` 구조에 매핑**: 리포를 재구성하지 말 것.
   신규는 `src/services/adapters/`, `src/services/tide/`, `src/services/notify/`, `src/scheduler/` 하위에.

> 규칙은 문맥이 아니라 **테스트로 강제**한다. "완료" 보고 전에 항상 `pytest`로 초록불을 확인한다.

## 핵심 좌표 (헷갈리기 쉬운 지점)
- 예약 파서 모놀리식: `src/services/reservation_checker.py`의 `check_single_boat()`(~237–916행).
  네트워크와 파싱이 뒤엉켜 있음 → Phase A에서 파싱을 순수 함수로 추출한다.
- 상수/매핑: `src/config/constants.py` — `PORT_COORDINATES`는 향후 KHOA 관측소 매핑에 재사용,
  `BADA_PORT_IDS`는 현행 바다타임용.
- 조석 현행: 바다타임 스크래핑(`services/badatime_parser.py`) → `PLAN.md`대로 **KHOA API로 이관**,
  바다타임은 fallback으로 유지.
- 아직 없는 것(=핵심 작업): `Watch/Subscriber/Snapshot/Notification` 모델, Web Push/텔레그램,
  분리된 스케줄러, 상태변화 감지.
- 알려진 이슈: 60척 라이브 조회가 gunicorn 기본 30s timeout에 잘림(≈20척). 임시완화=Procfile
  타임아웃↑ + `STATUS_MAX_WORKERS`↑, 근본해결=스냅샷 DB 읽기(Phase B+D). 상세는 HANDOFF_PROMPT.md A0.


## 명령어
- 테스트: `pytest`
- 앱 실행: `python app.py`  (기본 SQLite `instance/boats.db`)
- 의존성: `pip install -r requirements.txt`

## 작업 프로토콜
1. 코드 전에 **1페이지 갭 분석**(있는 것/없는 것/충돌 지점)을 제시하고 Phase A 착수 계획을 승인받는다.
2. `HANDOFF_PROMPT.md`의 **Phase A→F** 순서로, 한 Phase씩 진행(Phase별 git 브랜치).
3. 파괴적 변경 전에는 질문한다.

## 사람이 제공 (환경변수)
KHOA 조석 API 키 · VAPID 키페어 · 텔레그램 봇 토큰 · (선택) `DATABASE_URL` · 식별 User-Agent(연락처 포함).
