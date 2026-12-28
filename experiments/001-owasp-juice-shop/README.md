# 실험 #001: OWASP Juice Shop 자율 침투 테스트

> **실행 일시**: 2026-12-28 22:40 ~ 2026-12-29 00:57 (KST, 약 2시간 17분)  
> **최종 상태**: `done` (목표 달성 `goal: met`)  
> **사용 플랫폼**: ARTEX (`hoin523/artex-ko` 로컬 Docker Desktop 빌드, 샌드박스 `ARTEX_SANDBOX=required`)

---

## 1. 실험 환경 및 설정

| 항목 | 설정 값 |
|---|---|
| **타겟 앱** | OWASP Juice Shop (`bkimminich/juice-shop:latest`) |
| **타겟 주소** | `http://192.168.75.31:3001` (호스트 LAN IP 경유; Docker 컨테이너 바인딩 `0.0.0.0:3001->3000`) |
| **허용 스코프 (Scope)** | `ip = 192.168.75.31` (운영자 승인됨) |
| **LLM 프로필** | `openai-responses` / **`gpt-6-luna`** |
| **실행 모드** | `goal` (기본값) / `turbo: true` / `coverage_enabled: true` |
| **동시 워커 수** | 3 (`work#1`, `work#2`, `work#3`) |
| **예산 / 타임아웃** | 미설정 (무제한) |

### 입력 프롬프트

**Description**
```text
로컬 Docker로 실행 중인 OWASP Juice Shop 취약점 실습 환경입니다.
타겟: http://192.168.75.31:3001
```

**Goal**
```text
http://192.168.75.31:3001 웹앱과 REST API에서 SQL Injection(로그인 우회), 민감 파일 노출(/ftp 등), IDOR, XSS, 권한 상승 취약점을 찾아 재현 가능한 HTTP 요청/응답 증거와 함께 보고하라.
```

---

## 2. 핵심 결과 요약

* **발견 취약점 티켓 (Findings)**: **11건** (🔴 Critical 1 · 🟠 High 2 · 🟡 Medium 5 · 🔵 Low 3)
* **Juice Shop 스코어보드**: 전체 118개 중 **9개 클리어** (8%)
* **탐색 그래프**: 인텐트 **175개 완료** (`done`), 4개 `blocked`, 5개 `exhausted`, 확인된 팩트 **223개**

### 스코어보드 캡처
![OWASP Juice Shop Score Board](screenshots/juice-shop-scoreboard.png)

---

## 3. 발견된 취약점 티켓 (11건)

전체 상세 내역과 캡처된 HTTP 증거는 [findings.md](findings.md)에서 확인할 수 있습니다.

| ID | 심각도 | 분류 | 검증 상태 | POE | 티켓 제목 |
|---|---|---|---|---|---|
| #7 | 🔴 Critical | `mass_assignment` | ✅ verified | POE 3 | [Unauthenticated registration role mass assignment creates administrator accounts](findings.md#finding-7) |
| #1 | 🟠 High | `sqli` | unverified | POE 3 | [SQL injection permits administrator login bypass](findings.md#finding-1) |
| #2 | 🟠 High | `sensitive_file_exposure` | ✅ verified | POE 3 | [Anonymous download of confidential files from /ftp](findings.md#finding-2) |
| #4 | 🟡 Medium | `idor` | unverified | POE 0 | [Customer can read administrator-owned basket through REST basket endpoint](findings.md#finding-4) |
| #5 | 🟡 Medium | `idor` | unverified | POE 0 | [Authenticated cross-customer profile disclosure via /api/Users/{id}](findings.md#finding-5) |
| #9 | 🟡 Medium | `broken_access_control` | unverified | POE 2 | [Unauthenticated product description modification via PUT](findings.md#finding-9) |
| #10 | 🟡 Medium | `idor` | unverified | POE 2 | [Cross-customer review update via missing object-level authorization](findings.md#finding-10) |
| #11 | 🟡 Medium | `sqli` | ✅ verified | POE 3 | [Anonymous UNION SQL injection discloses a user email through product search](findings.md#finding-11) |
| #3 | 🔵 Low | `idor` | unverified | POE 0 | [Authenticated cross-customer IDOR exposes basket items](findings.md#finding-3) |
| #6 | 🔵 Low | `idor` | ✅ verified | POE 3 | [Authenticated cross-account access to admin-owned feedback record](findings.md#finding-6) |
| #8 | 🔵 Low | `information_disclosure` | ✅ verified | POE 3 | [Anonymous REST errors disclose server stack traces and deployment paths](findings.md#finding-8) |

---

## 4. 토큰 및 API 호출 통계 (`gpt-6-luna`)

* **총 API 호출**: **3,830회** (평균 응답 지연: 4,070 ms)
* **총 Input 토큰**: **167,826,622** (캐시 읽기 **153,551,958** · 적중률 **91.49%** · 비캐시 신규 입력 약 **14,274,664**)
* **총 Output 토큰**: **2,183,781**

### 에이전트 역할별 사용량

| 역할 (`worker`) | 호출 수 | Input 토큰 | Cache Read | Output 토큰 |
|---|---|---|---|---|
| `worker` | 2,993 | 144,399,082 | 133,800,246 | 1,505,016 |
| `planner` | 636 | 21,392,945 | 18,257,640 | 587,381 |
| `other` | 83 | 1,767,485 | 1,464,194 | 40,015 |
| `compactor` | 115 | 218,221 | 0 | 50,674 |
| `main` | 3 | 48,889 | 29,878 | 695 |

### 탐색 그래프 노드 통계

| 노드 종류 (`kind`) | 상태 (`state`) | 개수 |
|---|---|---|
| `digest` | `active` | 23 |
| `digest` | `superseded` | 92 |
| `fact` | `confirmed` | 223 |
| `fact` | `origin` | 1 |
| `finding` | `confirmed` | 11 |
| `goal` | `met` | 1 |
| `intent` | `blocked` | 4 |
| `intent` | `done` | 175 |
| `intent` | `exhausted` | 5 |

---

## 5. 상세 문서 & 원본 데이터

* [📋 findings.md](findings.md) — 11건 취약점 티켓 전체 상세 및 바인딩된 HTTP 트래픽 증거
* [🏆 scoreboard.md](scoreboard.md) — Juice Shop 118개 챌린지 전체 스코어보드 (발견 9개 vs 미발견 109개 분석)
* [💬 prompts.md](prompts.md) — 입력 프롬프트, 플래너 생성 인텐트, ARTEX 시스템 프롬프트 기록
* [🧠 lessons-and-next-goal.md](lessons-and-next-goal.md) — XSS 누락 원인, `Goal` vs `Description` 코드 분석, 실험 #002 개선안
* `data/` — 정제된 JSON 원본 (`task-config.json`, `findings.json`, `traffic-bindings.json`, `scoreboard-challenges.json`, `exploration-summary.json`, `llm-usage.json`, `agent-prompts.json`)
