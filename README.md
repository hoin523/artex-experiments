# ARTEX 자율 침투 테스트 실험 기록 (`artex-experiments`)

[ARTEX](https://github.com/BaaRai/ARTEX) (한국어 UI 버전: [hoin523/artex-ko](https://github.com/hoin523/artex-ko))를 로컬 취약점 실습 환경에 적용해 본 **실험 기록, 발견 취약점(티켓), 스코어보드, 캡처 트래픽 메타데이터, 프롬프트 및 개선 인사이트**를 아카이빙하는 저장소입니다.

> ⚠️ **윤리 및 보안 안내**: 본 저장소의 모든 실험은 로컬 Docker 컨테이너 내부에 격리된 합법적 공식 취약점 연습 앱(OWASP Juice Shop 등)만을 대상으로 수행되었으며, API 키·토큰·비밀번호 등 민감 정보는 모두 제거되었습니다.

---

## 실험 목록

| # | 날짜 | 타겟 | 모델 | 소요 시간 | 발견 티켓 (Findings) | 스코어보드 | 토큰 소모 (캐시 포함) | 상세 보고서 |
|---|---|---|---|---|---|---|---|---|
| **001** | 2026-12-28 | OWASP Juice Shop (`:3001`) | `gpt-6-luna` | 2시간 17분 | **11건** (🔴1 🟠2 🟡5 🔵3) | **9 / 118** (8%) | 167,826,622 in (91.49% cache) / 2,183,781 out | [001-owasp-juice-shop](experiments/001-owasp-juice-shop/README.md) |
| **002** | 2026-12-29 | OWASP Juice Shop (`:3001`) | `gpt-6-luna` | 진행 스냅샷 (2/4 Goal met) | **2건** (🟡2 · ★3 `Database Schema` 신규) | **10 / 118** (+1) | 54,679,094 in (90.3% cache, 유효 11,083,058) / 839,182 out | [002-owasp-juice-shop-v2](experiments/002-owasp-juice-shop-v2/README.md) |

---

## 저장소 구조

```text
artex-experiments/
├── README.md
└── experiments/
    └── 001-owasp-juice-shop/
        ├── README.md                   # 실험 #001 종합 보고서
        ├── findings.md                 # 발견된 취약점 티켓 11건 전체 상세 + HTTP 트래픽 증거
        ├── scoreboard.md               # OWASP Juice Shop 118개 챌린지 스코어보드 분석
        ├── prompts.md                  # 입력 프롬프트, 플래너 분해 인텐트, 에이전트 프롬프트
        ├── lessons-and-next-goal.md    # 엔진 코드 분석 기반 인사이트 & 다음 실험용 Goal 설계
        ├── screenshots/                # Juice Shop 스코어보드 실제 캡처
        └── data/                       # 정제된 원본 JSON 데이터 (민감 정보 제외)
```

---

## 가이드 & 다음 진행 예정

* 📘 **[GOAL_GUIDE.md](GOAL_GUIDE.md)** — ARTEX 엔진 코드 분석 기반 **Goal 작성 공식 & 목적별 프롬프트 템플릿**
* 🎫 **[다음 진행 예정 티켓 (Issues)](https://github.com/hoin523/artex-experiments/issues)** — 실험 #002 계획 (세분화 Goal · 브라우저 XSS · 필터 우회 · 토큰 예산 가드)
