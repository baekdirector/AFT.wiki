# 낚시배 자리 알림 서비스 — 개발 계획서 (PLAN.md)

> 목표: 등록된 낚시배의 특정 날짜 예약 현황을 **주기적으로 자동 확인**하고,
> 자리가 나거나 상태가 바뀌면 **알림(Web Push / 텔레그램)** 을 보내는 서비스.
> 사용자가 매번 접속하지 않아도 되도록 "당김(pull) → 밀기(push)" 로 전환한다.

---

## 0. 문서의 사용법

- 이 문서는 **하네스(test harness) 중심**으로 작성되었다. 각 단계의 "완료"는
  느낌이 아니라 **하네스 통과 여부**로 판정한다.
- 각 Phase는 순서대로 쌓인다. 앞 Phase의 완료 기준을 통과하지 못하면 다음으로 넘어가지 않는다.
- 새 변형(사이트/모듈 버전)이 발견되면 코드를 고치기 전에 **fixture부터 추가**한다.

---

## 1. 범위 (Scope)

### 포함
- 지역·항구별 배 등록 (※ 기존 서비스에 63척 등록 완료 — 재사용)
- 사용자가 `(배, 날짜, 조건)` 을 **감시 등록**
- 감시 대상만 주기적으로 스크래핑
- 상태 변화 감지 후 **알림 발송** (Web Push 기본 + 텔레그램 보조)

### 제외 (당분간)
- 실제 예약/결제 (원본 사이트로 링크만 넘긴다 — ToS 안전)
- 카카오 알림톡 (사업자 채널·비용 필요)
- iOS 전용 최적화 (사용자층이 안드로이드 위주)

---

## 2. 아키텍처

핵심 원칙: **긁는 부분(스크래퍼+알림) 과 화면(웹 UI) 을 분리한다.**

```
[GitHub Actions cron] --30~60분마다--> run_scrape.py
      |                                      |
      | (감시 등록된 (배,날짜)만 수집)         v
      |                              adapters(파서) --> 정규화 Slot
      |                                      |
      |                              snapshot diff (이전 vs 현재)
      |                                      | (의미있는 변화)
      |                                      v
      |                              notify: Web Push / Telegram
      v
   [DB]  <----- 읽기 -----  [Render 웹 UI] (잠들어도 무방)
```

- **웹 UI (Render)**: 배 목록/등록, 감시 등록 화면, 알림 구독 설정. **잠들어도 됨.**
- **스크래퍼+알림**: GitHub Actions cron으로 독립 실행. Render 슬립과 무관. 비용 $0.
- **DB**: 취미 규모는 SQLite로 시작. 커지면 Postgres(Neon/Supabase 무료)로 이전.
  - GitHub Actions에서 쓰려면 (a) 호스팅 Postgres 무료 티어 사용, 또는
    (b) SQLite 파일을 아티팩트/리포에 커밋하는 방식 중 택1 (Phase 4에서 확정).

### 스택
- 언어: **Python** (백엔드/스크래퍼/스케줄러 공통)
- 파서: `requests` + `BeautifulSoup4`
- 웹: 기존 서비스 유지 (FastAPI/Flask 등 현행 그대로)
- 알림: `pywebpush`(VAPID) + 텔레그램 Bot API(`requests`)
- 테스트: `pytest`

---

## 3. 안정화 전략 — 테스트 하네스 (이 프로젝트의 심장)

### 3.1 원리
1. 각 사이트 변형의 **실제 HTML 응답**을 파일로 저장한다 → `fixtures/`
2. 그 fixture에 대해 **기대하는 정규화 출력**을 JSON으로 만든다 → `*.expected.json`
3. 테스트가 `adapter(fixture) == expected.json` 을 자동 비교한다.
4. 코드를 고치거나 사이트가 바뀌면 이 비교가 **회귀를 즉시 잡는다.**

### 3.2 디렉터리 구조

```
fishing-notify/
├── adapters/
│   ├── base.py            # Adapter 인터페이스, Slot 데이터클래스, Status enum
│   ├── sunsang24.py
│   └── thefishing.py      # v5.1 / v5.2_seat1 변형을 내부 분기
├── fixtures/
│   ├── sunsang24/
│   │   ├── redhunter_202608.html
│   │   ├── redhunter_202608.expected.json
│   │   ├── teamf_202608.html          # 예약마감/오픈일미정/낚시점행 포함
│   │   └── teamf_202608.expected.json
│   ├── thefishing_v51/
│   │   ├── shinmyungho_20260827.html  # r_x_NN.gif 자리 인코딩
│   │   └── shinmyungho_20260827.expected.json
│   └── thefishing_v52/
│       ├── khan_20260827.html         # icon_fix_1.gif (정비일)
│       └── khan_20260827.expected.json
├── core/
│   ├── normalize.py       # Slot 정규화 공통 규칙
│   ├── snapshot.py        # 이전/현재 비교(diff) 로직
│   └── notify/
│       ├── webpush.py
│       └── telegram.py
├── scheduler/
│   └── run_scrape.py      # GitHub Actions 진입점
├── tests/
│   ├── test_parsers.py    # fixture ↔ expected.json 비교
│   └── test_snapshot.py   # diff 로직 단위 테스트
├── tools/
│   └── capture_fixture.py # 실제 사이트 HTML을 fixtures/로 저장하는 도구
└── .github/workflows/
    └── scrape.yml         # cron
```

### 3.3 하네스 운영 규칙
- **fixture 없는 파서 코드 변경 금지.** 변경 전에 그 변형을 대표하는 fixture가 있어야 한다.
- fixture 캡처는 `tools/capture_fixture.py` 로 한다 (원본 HTML 그대로 저장, 마크다운 변환 X).
- `expected.json` 은 사람이 눈으로 확인 후 커밋한다 (골든 파일).
- 사이트 구조 변경으로 테스트가 깨지면 → 원인 확인 후 fixture/expected를 **의도적으로** 갱신.

---

## 4. 파서 변형 카탈로그 (실측 기반)

> 이 표가 곧 fixture 체크리스트다. 새 변형 발견 시 여기에 행을 추가한다.

| 플랫폼 | 모듈/식별 | URL 패턴 | 자리/상태 표기 | fixture |
|---|---|---|---|---|
| sunsang24 | `/ship/schedule_fleet` | `.../schedule_fleet/YYYYMM` (월) | 텍스트: `남은자리 N명`, `남은자리 N명 예약/M명`, `예약마감 N명 예약/N명`, `점검일`, `기상악화`, `오픈일 미정`; 링크상태 `바로예약`/`대기하기` | redhunter, teamf |
| thefishing v5.1 | `reservation_boat_v5.1` | `?mid=bk&year=&month=&day=&mode=list` (일) | 이미지 파일명 `r_x_NN.gif` (잔여석), `r_x_0.gif`=만석; 입금자/입금대기/대기자 목록 | shinmyungho |
| thefishing v5.2 | `reservation_boat_v5.2_seat1` | 위와 동일 | 정비일 `icon_fix_1.gif` + "배 점검으로…"; **열린 날 자리 인코딩 미확인(TODO)** | khan |
| (차단) | robots.txt disallow | — | 봇 접근 거부 (예: 명성호) | 별도 처리 |

### 정규화 상태 enum (플랫폼 공통)
```
OPEN         자리 있음 (remaining > 0)
FULL         만석 / 예약마감 / 예약완료
MAINTENANCE  점검일 / 배정비일
WEATHER      기상악화
NOT_OPEN     오픈일 미정 (아직 예약 안 열림)
BLOCKED      스크래핑 차단 (robots 등)
UNKNOWN      파싱 실패 / 미분류
```

### 정규화 Slot 스키마
```json
{
  "boat_name": "레드헌터(22인승)",
  "date": "2026-08-29",
  "status": "OPEN",
  "remaining": 6,
  "total": 20,
  "fish_type": "문어",
  "departure_time": "02:30 ~ 12:00",
  "source_url": "https://redhunter.sunsang24.com/ship/schedule_fleet/202608",
  "raw": "남은자리 6명 예약/14명"
}
```

---

## 5. 데이터 모델 (DB)

```
boat        (id, region, port, name, url, platform, notes)       # 기존 63척
subscriber  (id, name, webpush_sub_json, telegram_chat_id, created_at)
watch       (id, subscriber_id, boat_id, target_date,
             condition, active, created_at)
             # condition 예: SEAT_OPEN(자리 1↑), STATUS_CHANGE, FISH_IS(어종)
snapshot    (boat_id, date, status, remaining, total, fish_type,
             departure_time, checked_at)                          # 최신 상태 1행
notification(id, watch_id, sent_at, channel, payload, result)     # 발송 이력/중복방지
```

핵심: `snapshot` 이 있어야 **이전과 비교**가 가능하고, `notification` 이력으로 **중복 알림을 방지**한다.

---

## 6. 알림 정책

- **의미 있는 전환에만** 발송한다 (예: `FULL/MAINTENANCE → OPEN`, `remaining 0 → >0`).
- 같은 `(watch, 전환)` 은 한 번만. 상태가 원복 후 다시 열리면 재발송.
- 채널: **Web Push 기본** (VAPID, 서비스워커) + **텔레그램 보조** (봇 chat_id).
- 발송 실패 시 재시도 & `notification.result` 에 기록.
- 원문 링크를 함께 담아 실제 예약은 원본 사이트에서 하도록 유도.

---

## 7. 단계별 실행 계획 (Phased Checklist)

### Phase 0 — 뼈대 & 하네스 골격
- [ ] 리포 구조 생성 (§3.2)
- [ ] `adapters/base.py`: `Slot`, `Status`, `Adapter` 인터페이스
- [ ] `pytest` 셋업, 빈 테스트가 돌아가는 것 확인
- [ ] `tools/capture_fixture.py`: URL → `fixtures/.../*.html` 저장
- **완료 기준**: `pytest` 실행 성공(0 tests OK), fixture 캡처 도구로 파일 1개 저장 성공

### Phase 1 — 파서 어댑터 (최우선/최고 리스크)
- [ ] fixture 캡처: redhunter, teamf, shinmyungho, khan (각 실제 HTML)
- [ ] `sunsang24.py`: 월 페이지 파싱 → Slot 리스트 (상태 어휘 §4 전부 처리, 낚시점행 제외)
- [ ] `thefishing.py`: 모듈 버전 감지 후 v5.1(`r_x_NN.gif`) / v5.2 분기
- [ ] khan **열린 날** fixture 확보해 v5.2 자리 인코딩 확정 (TODO 해소)
- [ ] robots 차단 사이트 → `BLOCKED` 로 우아하게 처리
- [ ] 각 fixture의 `expected.json` 작성
- [ ] `tests/test_parsers.py`: fixture ↔ expected 자동 비교
- **완료 기준**: 모든 fixture 테스트 통과. 새 변형 추가 시 fixture+expected만으로 커버됨.

### Phase 2 — 스냅샷 & 상태변화 감지
- [ ] `snapshot.py`: 이전 snapshot vs 현재 Slot diff → 전환 이벤트 산출
- [ ] 중복 방지 규칙 구현 (§6)
- [ ] `tests/test_snapshot.py`: 전환 케이스 단위 테스트(만석→자리남 등)
- **완료 기준**: 대표 전환 시나리오가 테스트로 검증됨

### Phase 3 — 감시 등록 & 알림 발송
- [ ] `watch`/`subscriber` DB + 등록 로직
- [ ] `notify/webpush.py` (VAPID 키 발급, 구독 저장, 발송)
- [ ] `notify/telegram.py` (봇 토큰, chat_id 등록, 발송)
- [ ] 감시 등록된 `(배,날짜)` 만 스크랩 대상으로 수집하는 로직
- **완료 기준**: 테스트 기기에서 실제 Web Push/텔레그램 수신 확인

### Phase 4 — 상시화 배포 (GitHub Actions)
- [ ] `scheduler/run_scrape.py`: 수집→파싱→diff→알림 파이프라인 통합
- [ ] `.github/workflows/scrape.yml`: cron(30~60분), 시크릿(VAPID/봇토큰/DB)
- [ ] DB 영속화 방식 확정 (호스팅 Postgres vs 파일 커밋)
- **완료 기준**: 사람이 손대지 않아도 주기적으로 돌고 알림이 나감

### Phase 5 — 웹 UI 통합
- [ ] 기존 Render 앱에 "감시 등록/해제" 화면 추가
- [ ] Web Push 구독 버튼 + 서비스워커
- [ ] 텔레그램 연동 안내(봇 /start → chat_id 매핑)
- **완료 기준**: UI에서 감시 등록 → 실제 알림까지 end-to-end 동작

---

## 8. 리스크 & 미해결 항목 (Open Questions)

| # | 항목 | 영향 | 대응 |
|---|---|---|---|
| R1 | khan(v5.2) **열린 날** 자리 인코딩 미확인 | 파서 정확도 | Phase 1에서 열린 날 fixture 확보 후 확정 |
| R2 | robots 차단 사이트(명성호 등) | 일부 배 수집 불가 | `BLOCKED` 표기, 사용자에 원문 링크만 제공 / 별도 협의 |
| R3 | 사이트 구조/모듈 버전 변경 | 파서 깨짐 | 하네스가 회귀 감지 → fixture 갱신으로 대응 |
| R4 | ToS "무단 사용 금지" 문구 | 법적/관계 리스크 | 저빈도 수집, User-Agent 신원 표기, 예약은 원본으로 유도, 가능시 선사 사전 양해 |
| R5 | DB 영속화(무료 티어) | 배포 방식 | Phase 4에서 Neon/Supabase vs 파일커밋 택1 |
| R6 | Web Push iOS 제약 | 일부 사용자 | 안드로이드 위주라 영향 적음 + 텔레그램 보조로 커버 |

---

## 9. 다음 행동

Phase 0 → Phase 1 순으로 진행한다.
가장 먼저 할 일은 **하네스 골격 + fixture 캡처 도구**를 만들고,
4개 대표 사이트(redhunter/teamf/shinmyungho/khan)의 실제 HTML을 fixture로 확보하는 것.
그 위에서 파서를 얹고 `expected.json` 으로 고정한다.
