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
- **날짜 선택 시 물때/조석 표시** (서해 기준): 물때(N물), 만조/간조 시각·조위
  — 출처는 **국립해양조사원(KHOA) 조석예보 오픈API** (바다타임 스크래핑 아님)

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

## 3b. 코드 안정성 원칙 (생성되는 코드가 지킬 규칙)

> 목표: "돌아가긴 하는데 왜 되는지 모르는" 코드를 만들지 않는다.
> 아래 원칙은 하네스와 함께 코드 품질의 하한선이다.

1. **파싱과 I/O를 분리한다.** 파서 함수는 `parse(html) -> list[Slot]` 처럼 **순수 함수**로 짠다.
   네트워크 요청은 파서 바깥(fetcher)에서만. → 파서를 fixture로 100% 테스트 가능.
2. **실패는 격리한다(fail-soft).** 배 한 척 파싱 실패가 전체 수집을 멈추지 않는다.
   실패는 `UNKNOWN`/`BLOCKED`로 기록하고 다음으로 넘어간다.
3. **네트워크는 방어적으로.** timeout(예: 10s), 재시도 3회 + 지수 백오프,
   식별 가능한 User-Agent(연락처 포함), 요청 간 지연(원본 배려).
4. **결정론적 출력.** 같은 fixture는 항상 같은 결과. 순서 정렬 고정, 시간 의존 로직 배제.
5. **타입 명시.** `dataclass` + 타입힌트. `Slot`/`Tide`/`Status`는 스키마를 코드로 강제.
6. **시크릿은 코드에 두지 않는다.** API 키·VAPID·봇 토큰은 환경변수/Actions Secret.
7. **구조화 로깅.** 어느 배·날짜·플랫폼에서 무엇이 실패했는지 남긴다(디버깅·회귀 추적).
8. **작게 커밋, 하네스 초록불에서만 병합.** 테스트 실패 상태로 다음 Phase 진행 금지.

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

### 상태 판정 규칙 (sunsang24) — 애매함 제거
파서가 텍스트를 Status로 매핑하는 우선순위. 위에서부터 먼저 매칭되는 것을 채택한다.

| 순위 | 원문 신호 | Status | remaining / total |
|---|---|---|---|
| 1 | `점검일` | MAINTENANCE | null |
| 2 | `기상악화` | WEATHER | null |
| 3 | `오픈일 미정` / 낚시점 행(어종:출조안내 등) | NOT_OPEN (낚시점 행은 제외) | null |
| 4 | `예약마감 N명 예약/N명` | FULL | 0 / N |
| 5 | `남은자리 N명 예약/M명` | OPEN | N / (N+M) |
| 6 | `남은자리 N명` (예약수 없음) | OPEN | N / null |
| 7 | 위 어디에도 안 맞음 | UNKNOWN | null |

- `바로예약`/`대기하기` 링크상태는 **보조 신호**로만 쓴다(대기하기=만석 가능성). 자리 숫자가 우선.
- thefishing은 별도 규칙: `r_x_(\d+)\.gif` → remaining(0=FULL), `icon_fix_*` → MAINTENANCE.

---

## 4b. 물때 / 조석 (KHOA 오픈API)

### 4b.1 출처와 원칙
- **출처: 국립해양조사원(KHOA) 조석예보 오픈API** (공공데이터포털, dataset 15038991).
  - 제공 항목: 관측소ID·관측소명·좌표, 고/저조 구분, 예측 극치시간(만조/간조 시각), 극치값(조위 cm).
  - 이용 조건: 공공데이터포털 회원가입 + 활용신청(무료·자동승인), API 키 필요.
- **바다타임 등 2차 사이트는 긁지 않는다.** (KHOA 라이선스 데이터의 재복제 + 구조 종속 리스크)
- 물때/조석은 **날짜+관측소 기준 결정론적 데이터**이므로 캐싱이 잘 된다 (한 번 받으면 재사용).

### 4b.2 "물때(N물)" 유도 — 하드코딩 금지
- KHOA API는 만조/간조 시각·조위는 주지만 **물때 이름(N물/사리/조금)은 주지 않는다.**
- 물때는 **음력 날짜 → 물때** 매핑으로 유도한다. 단:
  - **서해/남해 규칙이 다르다** (실측: 2026-08-27 → 서해 6물 / 남해(여수) 7물).
  - 사용자 요구가 **"서해 기준"** 이므로 **서해 규칙에 앵커링**한다.
  - 매핑은 기억/추정 공식이 아니라 **KHOA·바다타임의 알려진 값으로 하네스 검증**한 lookup table로 확정한다.
- 참고: 낚시배 스케줄 페이지에도 날짜별 물때가 이미 표기됨 → **교차검증용 보조 근거**로 활용 가능.

### 4b.3 정규화 Tide 스키마
```json
{
  "station_id": "DT_0001",
  "station_name": "인천",
  "date": "2026-08-29",
  "lunar": "7.17",
  "mulddae_west": "8물",
  "high_tides": [
    {"time": "02:06", "level_cm": 317},
    {"time": "14:13", "level_cm": 286}
  ],
  "low_tides": [
    {"time": "07:52", "level_cm": 68},
    {"time": "19:52", "level_cm": 35}
  ],
  "source": "KHOA"
}
```

### 4b.4 관측소 매핑 (결정됨 → §10 D5)
- **1차: 서해 단일 참조 관측소로 통일** (예: 인천). 지역별 매핑은 이후 확장.
- 근거: **물때(N물)는 서해 연안 전체가 사실상 동일**하므로 단일 관측소로도 정확하다.
  만조/간조 "시각·조위"만 위치에 따라 다르므로, 1차에서는 서해 대표값으로 근사하고
  UI에 "서해(인천) 기준"임을 명시한다.
- 확장(Phase 5+): `station` 테이블에 지역별 KHOA 관측소를 채워 배의 지역에 맞는 시각·조위를 제공.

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
tide        (station_id, date, lunar, mulddae_west,
             high_tides_json, low_tides_json, fetched_at)         # KHOA 조석 캐시
station     (id, khoa_station_id, name, lat, lon, region)         # 항구↔관측소 매핑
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

### Phase T — 물때/조석 (KHOA API) — Phase 1과 병행 가능
- [ ] 공공데이터포털 API 키 발급 (조석예보 dataset 15038991 활용신청)
- [ ] `tide/khoa.py`: 관측소+날짜 → 만조/간조 시각·조위 정규화
- [ ] `tide/mulddae.py`: 음력→물때(서해) lookup table
- [ ] fixture: KHOA API JSON 응답 저장 + `expected.json` (알려진 물때 값 포함)
- [ ] `tests/test_tide.py`: API 응답 파싱 + 물때 매핑 검증(서해 known값 대조)
- [ ] 항구↔관측소 매핑 정책 확정 (단일 서해 참조 vs 지역별) — §8 R8
- **완료 기준**: 대표 날짜의 만조/간조·물때가 KHOA/바다타임 값과 일치(하네스 통과)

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
| R7 | 물때 음력→N물 매핑(서해/남해 상이) | 물때 정확도 | 서해 규칙 앵커, lookup table을 known값으로 하네스 검증 |
| R8 | 항구↔KHOA 관측소 매핑 범위 | 조석 시각/조위 정확도 | **결정됨(D5)**: 1차 서해 단일(인천) → 이후 지역별 확장 |
| R9 | KHOA 관측소 코드/API 파라미터 확인 | Phase T 착수 | 활용신청 후 관측소 목록 API로 서해 대표 코드 확정 |

---

## 9. MVP 완료 정의 (Definition of Done)

이 4가지가 되면 "쓸 수 있는 최소 서비스"로 본다:
1. 서해권 배 하나를 감시 등록하고, 자리가 나면 **실제로 알림이 온다** (Web Push 또는 텔레그램).
2. 알림에 **날짜·배·남은자리·원문 링크**가 담겨 있다.
3. 날짜를 보면 **서해 물때 + 만조/간조**가 함께 보인다.
4. GitHub Actions가 **사람 개입 없이** 주기적으로 돌고, 모든 하네스 테스트가 초록불이다.

---

## 10. 결정 로그 (Decision Log)

| ID | 결정 | 근거 |
|---|---|---|
| D1 | 방식 = 서버 스크래핑 + 스케줄 캐싱 + 플랫폼 어댑터 | iframe/CORS 불가, 원본 API 없음 |
| D2 | 스크래퍼/알림 ↔ 웹 UI **분리**, GitHub Actions cron | Render 슬립 회피, 비용 $0 |
| D3 | 백엔드 = Python(FastAPI/requests/BS4), 저장 = SQLite 시작 | 지인용 취미 규모, 운영 편의 |
| D4 | 알림 = **Web Push 기본 + 텔레그램 보조** | 사용자층 안드로이드 위주 |
| D5 | 물때/조석 = **KHOA 오픈API**, 1차 **서해 단일(인천)** 참조 | 공식·무료·안정, 물때는 연안 공통 |
| D6 | 물때 이름은 **음력→물때 lookup(서해)**, 하네스 검증 | 서해/남해 규칙 상이, 하드코딩 금지 |
| D7 | 진행 방식 = **테스트 하네스 중심**, fixture 우선 | "안정적인 코드" 목표 |

---

## 11. 다음 행동

- 계획서는 이번 다듬기로 착수 가능한 상태가 되었다.
- 착수 순서: **Phase 0(하네스 골격 + fixture 캡처 도구)** → **Phase 1(파서) / Phase T(물때) 병행**.
- Phase 0의 첫 산출물: `adapters/base.py`(Slot/Status/Adapter), `tools/capture_fixture.py`,
  빈 `pytest`가 도는 리포 뼈대. 이후 사용자가 로컬에서 4개 대표 사이트 fixture를 캡처한다.
- 착수 전 사용자 준비물: (a) 공공데이터포털 회원가입 + 조석예보 활용신청(무료),
  (b) 텔레그램 봇 토큰 발급(BotFather), (c) 리포 호스팅(GitHub) 여부 확인.

---

## 부록 A. 용어 / 물때 글로서리
- **물때**: 조석 주기를 낚시 문화에서 부르는 이름. 서해는 N물(예: 6물)·사리·조금 체계.
- **사리(대조)**: 조차가 가장 큰 시기(음력 보름/그믐 전후). **조금(소조)**: 조차가 가장 작은 시기.
- **만조(고조)**: 해수면이 가장 높은 때. **간조(저조)**: 가장 낮은 때. 조위는 cm.
- **월령**: 달의 나이(음력 근사). 물때 유도의 기준.
- **한객기·대객기·무시**: 조금~사리 전환 구간의 물때 이름(사이트별 표기 편차 있음).
- ※ 같은 날짜라도 **서해/남해 물때 숫자가 다를 수 있음**(실측 확인). 본 서비스는 서해 기준.
