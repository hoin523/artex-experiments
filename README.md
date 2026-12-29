# ARTEX 자율 침투 테스트 실험 기록 (`artex-experiments`)

[ARTEX](https://github.com/BaaRai/ARTEX) (한국어 UI 버전: [hoin523/artex-ko](https://github.com/hoin523/artex-ko))를 로컬 취약점 실습 환경(OWASP Juice Shop)에 적용해 **프롬프트 구조 · 토큰 예산 제어 · 모델 비교**에 따른 탐지율과 비용 효율을 실측 기록하는 아카이브입니다.

> ⚠️ **윤리 및 보안 안내**: 본 저장소의 모든 실험은 로컬 Docker 컨테이너 내부에 격리된 합법적 공식 취약점 연습 앱(OWASP Juice Shop)만을 대상으로 수행되었으며, API 키·토큰·비밀번호 등 민감 정보는 모두 제거되었습니다.

---

## 누적 성과 요약 (2026-12-28 ~ 2026-12-29 · 총 10개 Task)

* **총 발견 취약점 티켓 (Findings)**: **19건** (🔴 Critical 3 · 🟠 High 5 · 🟡 Medium 8 · 🔵 Low 3)
* **OWASP Juice Shop 누적 스코어보드**: **`12 / 118`** (`10.2%` — 12/28 `9개` → 12/29 `+3개` 신규 해결: `Database Schema`, `Forged Feedback`, `Exposed Metrics`)
* **최고 비용 효율 실험**: **실험 #003 (`CRITICAL/HIGH` 집중 프롬프트)** — Task당 **2~6분 · ~$0.09**로 🔴 Critical(`verified · POE 4`) 증명 (실험 #001 대비 약 **1/18 비용**)

---

## 전체 실험 비교표

| 실험 | 날짜 | Task ID | 전략 / 변수 | 모델 | 결과 | 발견 티켓 | 유효 토큰 (`cache×0.1`) / 추정 비용 | 상세 |
|---|---|---|---|---|---|---|---|---|
| **#001** | 12-28 | `#1` | 단일 넓은 Goal · 예산 무제한 · 워커 3 | `gpt-6-luna` | `done` (2h 17m) | **11건** (🔴1 🟠2 🟡5 🔵3) · `9/118` | 31,323,915 (**~$3.00** 실측) | [001](experiments/001-owasp-juice-shop/README.md) |
| **#002** | 12-29 | `#2`, `#3` | 4개 세분화 Goal · `cache×0.1` · 15M 상한 | `gpt-6-luna` | `timeout` (2/4 Goal met) | **2건** (🟡2 · ★3 `Database Schema` 신규) | 15,676,034 (~$1.49) | [002](experiments/002-owasp-juice-shop-v2/README.md) |
| **#003** | 12-29 | `#4`, `#5` | **CRITICAL/HIGH 집중 · 조사 담당 관점** | `gpt-6-luna` | **`done` (6m / 2.5m)** | **3건** (🔴2 🟠1 · POE 4 verified) | **1,788,918 (~$0.17)** | [003](experiments/003-critical-high-focus/README.md) |
| **#004** | 12-29 | `#6` | 장기 심화 탐색 (88 intents) | `gpt-6-luna` | `timeout` (46m) | **2건** (🟠1 🟡1 · `/rest/memories` 첫 발견) | 14,372,717 (~$1.37) | [004](experiments/004-deep-exploration/README.md) |
| **#005** | 12-29 | `#7`~`#10` | `claude-opus-5-5` 단독 vs 멀티 체인 비교 | `claude-opus-5-5` + `gpt-6-luna` | `#8 done` (7m) · `#7/#9/#10 failed` | **1건** (🟠1 verified `/rest/memories`) · **`12/118`** | 2,810,855 | [005](experiments/005-opus-comparison/README.md) |

---

## 핵심 결론 (5개 실험 종합)

1. **프롬프트에 심각도 기준(`CRITICAL/HIGH 집중`)을 명시하면 비용이 1/18로 줄어든다**: 실험 #003은 2~6분($0.09) 만에 Critical 취약점(POE 4)을 증명하고 종료.
2. **예산 제어 시 `ARTEX_BUDGET_CACHE_FACTOR=0.1` 필수**: 프롬프트 캐시 적중률이 90%+이므로 가중치 1.0(기본값)에서는 조기 종료되며, `0.1` 적용 시 실제 API 과금과 비례하게 안정적 제어가 가능함.
3. **브라우저 기반 XSS는 워커 실행 환경(Browser MCP / Playwright)이 핵심 병목**: 프롬프트로 브라우저 검증을 요구해도 샌드박스 워커에 브라우저 런타임이 비활성화돼 있으면 DOM XSS 검증 단계가 막힘.
4. **모델 호환성 및 멀티 체인 Failover 확인**: `claude-opus-5-5` 단독 실행은 `output_tokens=0`으로 Goal 분해 단계에서 실패했으나, `gpt-6-luna`를 1순위로 둔 체인(Task #8)은 정상 완료됨.

---

## 가이드 & 저장소 구조

* 📘 **[GOAL_GUIDE.md](GOAL_GUIDE.md)** — ARTEX 엔진 코드 분석 기반 **Goal 작성 공식 & 목적별 프롬프트 템플릿**
* 🎫 **[Issues](https://github.com/hoin523/artex-experiments/issues)** — 실험 계획 및 결과 추적

```text
artex-experiments/
├── README.md
├── GOAL_GUIDE.md
└── experiments/
    ├── 001-owasp-juice-shop/       # Task #1 (단일 넓은 Goal · 11 Findings · 9/118)
    ├── 002-owasp-juice-shop-v2/    # Task #2, #3 (4 Goal 분해 · Database Schema 신규)
    ├── 003-critical-high-focus/    # Task #4, #5 (CRITICAL/HIGH 집중 · 2~6분 · ~$0.09)
    ├── 004-deep-exploration/       # Task #6 (46분 심화 탐색 · /rest/memories 노출)
    └── 005-opus-comparison/        # Task #7~#10 (Opus vs Luna 비교 · 최종 12/118)
```
