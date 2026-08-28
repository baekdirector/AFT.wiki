ai advanced


이 저장소의 CLAUDE.md와 PLAN.md를 먼저 읽어. 아직 코드는 쓰지 말고, HANDOFF_PROMPT.md의 Phase A 기준으로 1페이지 갭 분석(있는 것 / 없는 것 / 충돌 지점)과 **Phase A 착수 계획(건드릴 파일 목록)**을 먼저 제시해. 내가 승인하면 그때부터 한 Phase씩, 각 단계 pytest 초록불에서만 다음으로 진행해.

1. md 파일 3개는 어디에 두나 — 전부 리포 루트

clone한 AFT 저장소의 최상단(루트), 즉 app.py·wsgi.py·requirements.txt와 같은 위치에 3개를 나란히 둡니다.


3. Claude Code 챗에 붙여넣을 첫 메시지

이 저장소의 CLAUDE.md와 PLAN.md를 먼저 읽어.
아직 코드는 쓰지 마.

먼저 HANDOFF_PROMPT.md 기준으로 아래를 제시해:
1) 1페이지 갭 분석 — 지금 있는 것 / 없는 것 / 계획과 충돌하는 지점
2) Phase A0(60척 조회 타임아웃 즉시 개선)와 Phase A(파서 안정화)의
   착수 계획과 건드릴 파일 목록

내가 승인하면 그때부터 한 Phase씩 진행하고,
각 단계는 pytest 초록불에서만 다음으로 넘어가.
파괴적 변경 전에는 반드시 나에게 먼저 물어봐.


