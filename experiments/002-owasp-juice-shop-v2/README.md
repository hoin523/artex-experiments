# 실험 #002: OWASP Juice Shop — 세분화 Goal & 토큰 예산 제어 A/B 테스트

> **실행 일시**: 2026-12-29 04:09 ~ 14:05 (KST, Task #3 최종 예산 도달 `timeout` 마감)  
> **구성 작업**: Task #2 (`#002`, 초기 6M 캐시포함 상한으로 5m 43s `timeout`) → Task #3 (`#002-resume`, Linked Task로 이어받음, 유효 토큰 15M 상한)  
> **사용 모델**: `openai-responses` / **`gpt-6-luna`** (실험 #001과 동일 모델 고정)

---

## 1. 실험 #001 vs #002 A/B 비교 요약

| 비교 항목 | 실험 #001 (단일 넓은 Goal · 무제한) | 실험 #002 (세분화 4 Goal · 예산 제어) |
|---|---|---|
| **모델** | `gpt-6-luna` | `gpt-6-luna` (동일) |
| **Goal 분해 결과** | 단일 Goal `1`개 (`1/1 met`) | 독립 Goal **`4`개** (**`2/4 met`**, `2/4 open`) |
| **동시 워커 수** | 3 | **2** |
| **토큰 예산 설정** | 무제한 (`0`) | `ARTEX_BUDGET_CACHE_FACTOR=0.1` + `15M` 유효 상한 |
| **총 API 호출** | 3,747회 | **1,132회** (Task #2: 132 + Task #3: 1,000) |
| **총 Input 토큰 (캐시율)** | 166,059,137 (91.59%) | **54,679,094 (90.3%)** |
| **유효 토큰 (`cache×0.1`)** | 31,323,915 (~$3.00 실측) | **11,083,058** (**약 $1.05 추정 · 약 1/3 비용**) |
| **신규 발견 / 챌린지** | 11 Findings · 스코어보드 `9/118` | **2 Findings (`#12 verified`, `#13`)** · 스코어보드 **`10/118` (★3 `Database Schema` 신규 해결!)** |

---

## 2. 4개 세부 Goal 달성 현황 (Task #3)

| Goal ID | 상태 | 분류 (`vulnclass`) | 세부 목표 내용 |
|---|---|---|---|
| #564 | ⏳ open | `XSS` | Demonstrate at least one DOM XSS or Reflected XSS on http://192.168.75.31:3001 by confirming actual DOM rendering and JavaScript execution using Playwright or Browser MCP. |
| #565 | ⏳ open | `Path Traversal` | Demonstrate downloading a hidden backup file (such as .bak) from /ftp by bypassing extension filtering on http://192.168.75.31:3001. |
| #566 | ✅ met | `JWT Authentication Bypass` | Demonstrate privilege escalation on http://192.168.75.31:3001 through a JWT signature-validation flaw or authentication-logic bypass. |
| #567 | ✅ met | `SQLi/NoSQL Injection` | Demonstrate database schema extraction or NoSQL injection through the product search or review API on http://192.168.75.31:3001. |

### 핵심 관찰 및 병목 분석
1. **신규 챌린지 해결 성공 (★3 `Database Schema`)**
   * 실험 #001에서 놓쳤던 SQLite `Users` 테이블 스키마 추출(`Database Schema`)을 독립 Goal(#567)로 지정하자 **검증된 증거(`Finding #12 · verified · POE 3`)** 와 함께 해결했습니다.
2. **예산 가드 + 캐시 가중치(`ARTEX_BUDGET_CACHE_FACTOR=0.1`) 효과 확인**
   * 초기 Task #2에서는 기본값(`1.0`)으로 캐시 5.5M이 그대로 차감되며 5분 43초 만에 조기 종료되었으나, `0.1` 적용 후 Task #3는 57개 인텐트(완료 52 · exhausted 5)를 안정적으로 수행하면서도 실험 #001 대비 **약 1/3 토큰**만 사용했습니다.
3. **XSS Goal(#564)이 여전히 `open`인 구조적 원인 확인**
   * 로그 및 팩트 기록상 샌드박스 워커 컨테이너(`artex-worker`) 내부에서 **Browser MCP 비활성화 / Playwright 런타임 미설치**로 인해 실제 브라우저 DOM 실행 검증 단계가 차단되었습니다. 즉, 모델이나 프롬프트만의 문제가 아니라 **워커 실행 환경(브라우저 런타임 가용성)** 이 핵심 제약으로 확인되었습니다.
4. **운영상 메모 (포트 불일치)**
   * Task #3 시작 직후 타겟이 `:3001`로 지정되어 있었으나 초기화된 Juice Shop이 `:3002`에 떠 있어 초반 `connection refused`로 잠시 대기했으며, `:3001` 재기동 후 정상 탐색이 진행되었습니다.

---

## 3. 스코어보드 캡처 (`10 / 118` — ★3 `Database Schema` 추가)

![OWASP Juice Shop Score Board Exp #002](screenshots/juice-shop-scoreboard.png)

---

## 4. 발견된 취약점 티켓 (2건)

상세 재현 증거와 바인딩된 HTTP 트래픽은 [findings.md](findings.md)에서 확인할 수 있습니다.

| ID | Task | 심각도 | 분류 | 검증 상태 | POE | 티켓 제목 |
|---|---|---|---|---|---|---|
| #12 | Task #3 | 🟡 Medium | `sql_injection` | ✅ verified | POE 3 | [Anonymous SQL injection exposes SQLite Users table schema in product search](findings.md#finding-12) |
| #13 | Task #3 | 🟡 Medium | `authentication_bypass` | unverified | POE 3 | [Unauthenticated login injection issues administrator session](findings.md#finding-13) |

---

## 5. Task #3 역할별 토큰 사용량

| 역할 (`worker`) | 호출 수 | Input 토큰 | Cache Read | Output 토큰 |
|---|---|---|---|---|
| `worker` | 507 | 24,941,754 | 22,259,816 | 277,965 |
| `planner` | 463 | 23,321,243 | 21,451,406 | 468,926 |
| `main` | 7 | 151,872 | 126,986 | 1,745 |
| `compactor` | 19 | 36,805 | 0 | 6,873 |
| `goals` | 4 | 14,943 | 12,884 | 889 |

---

## 6. 상세 문서 & 데이터

* [📋 findings.md](findings.md) — 실험 #002 발견 티켓 2건 전체 상세 및 HTTP 트래픽 증거
* [🏆 scoreboard.md](scoreboard.md) — Juice Shop 스코어보드 변화 (`9/118` → `10/118`)
* [💬 prompts.md](prompts.md) — Task #2/#3 입력 프롬프트 및 플래너 인텐트 기록
* `data/` — 정제된 JSON 원본 (`task-config.json`, `findings.json`, `traffic-bindings.json`, `exploration-summary.json`, `llm-usage.json`, `scoreboard-challenges.json`)

---

## 7. 최종 마감 업데이트 (Task #3 `timeout` 완료)

* Task #3 최종 상태: **`timeout`** (유효 토큰 상한 `15M` 근접 도달 후 안전 종료)
* 최종 누적 사용량 (Task #2 + #3): 호출 **1,596회** · 입력 **77,575,395** (캐시 90.4%) · 출력 **1,223,013** · 유효 토큰 **15,676,034** (약 **$1.49** 추정)
* 최종 탐색: Task #3 인텐트 완료 **69개** (exhausted 5), 확인 팩트 **84개**, Goal **2/4 `met`** (`#566`, `#567`) / 2/4 `open` (`#564`, `#565`)
