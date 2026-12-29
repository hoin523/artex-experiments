# 실험 #004: 장기 심화 탐색 및 신규 API 표면 발견 (Task #6 `#004`)

> **실행 일시**: 2026-12-29 12:37 ~ 13:23 (KST, **45분 53초**)  
> **최종 상태**: `timeout` (유효 토큰 `15M` 예산 상한 도달 후 안전 종료)  
> **사용 모델**: `gpt-6-luna` · 동시 워커 2개

---

## 1. 핵심 결과 요약

* **탐색 규모**: 인텐트 완료 **88개** (exhausted 5), 확인 팩트 **110개**
* **토큰 사용량**: 호출 **1,605회** · 입력 **73,541,140** (캐시 91.0%) · 출력 **1,043,789** · 유효 토큰 **14,372,717** (약 **$1.37** 추정)
* **신규 발견 포인트**: 이전 실험(#001~#003)에서 다루지 못했던 **`/rest/memories` API의 타 사용자 계정 자격증명 필드 노출(`Finding #18 · High`)** 을 새롭게 발굴하고, 기밀 인수계획 문서 노출(`Finding #17 · verified`)을 재확인했습니다.

---

## 2. 발견된 취약점 티켓 (2건)

| ID | 심각도 | 분류 | 검증 상태 | 티켓 제목 |
|---|---|---|---|---|
| #17 | 🟡 Medium | `sensitive_information_disclosure` | `verified` (POE 3) | [Unauthenticated disclosure of confidential acquisition-plan document](findings.md#finding-17) |
| #18 | 🟠 High | `sensitive_information_disclosure` | `unverified` (POE 3) | [Anonymous cross-user memory API exposes account credential fields](findings.md#finding-18) |

* 상세 티켓: [findings.md](findings.md) · 사용 프롬프트: [prompts.md](prompts.md)
