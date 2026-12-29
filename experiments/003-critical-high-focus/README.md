# 실험 #003: CRITICAL/HIGH 집중 프롬프트 초고속 검증 (Task #4 · #5)

> **실행 일시**: 2026-12-29 11:00 ~ 12:33 (KST)  
> **구성 작업**: Task #4 (`#003`, **6분 13초 `done`**) · Task #5 (`#003-resume`, **2분 34초 `done`**)  
> **사용 모델**: `gpt-6-luna` · 동시 워커 2개 · `ARTEX_BUDGET_CACHE_FACTOR=0.1`

---

## 1. 실험 목적 & 핵심 변화

**"조사 담당 관점 + CRITICAL/HIGH 심각도 기준 명시"** 프롬프트로 바꿨을 때, 저심각도 잡음(Low/Info)을 줄이고 **가장 치명적인 취약점을 얼마나 빠르고 싸게 증명하는지** 검증했습니다.

---

## 2. 핵심 결과 요약

* **Task #4 (`#003`)**: **6분 13초 만에 `done`** — 인텐트 5개 완료, 유효 토큰 **917,060 (약 $0.09)** → **🔴 Critical (`Finding #14 · verified · POE 4`)** 즉시 증명!
* **Task #5 (`#003-resume`)**: **2분 34초 만에 `done`** — 인텐트 4개 완료, 유효 토큰 **871,858 (약 $0.08)** → **🔴 Critical (`Finding #15`) + 🟠 High (`Finding #16 · verified`)** 2건 증명!
* **합계**: 총 호출 **249회** · 입력 **9,119,947** (캐시 90.7%) · 유효 토큰 **1,788,918** (**약 $0.17 — 실험 #001 대비 약 1/18 비용!**)

---

## 3. 발견된 취약점 티켓 (3건)

| ID | Task | 심각도 | 분류 | 검증 상태 | 티켓 제목 |
|---|---|---|---|---|---|
| #14 | Task #4 | 🔴 Critical | `sql_injection` | `verified` (POE 4) | [SQL injection in login bypasses authentication and issues administrator JWT](findings.md#finding-14) |
| #15 | Task #5 | 🔴 Critical | `sql_injection` | `unverified` (POE 3) | [Unauthenticated SQL injection authentication bypass to administrator](findings.md#finding-15) |
| #16 | Task #5 | 🟠 High | `sql_injection` | `verified` (POE 3) | [Unauthenticated SQL injection in product search exposes user credential data](findings.md#finding-16) |

---

## 4. 인사이트
* 프롬프트에 **심각도 판단 기준(CRITICAL/HIGH 집중)** 을 명확히 주자, 에이전트가 주변 정찰에 토큰을 낭비하지 않고 **2~6분 만에 최고 심각도(POE 4) 취약점을 직격해 `done`으로 깔끔히 종료**했습니다.
* 비용 대비 고위험 취약점 확보 효율이 **전체 실험 중 압도적 1위**였습니다 (~$0.09/run).

* 상세 티켓: [findings.md](findings.md) · 사용 프롬프트: [prompts.md](prompts.md)
