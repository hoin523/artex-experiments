# 실험 #005: `claude-opus-5-5` 모델 비교 및 체인 Failover 테스트 (Task #7 ~ #10)

> **실행 일시**: 2026-12-29 16:57 ~ 17:06 (KST)  
> **대상 작업**: Task #7 (`#003-opus` · `failed`), Task #8 (`#003-resume-opus` · **`done` 7분 13초**), Task #9 (`opus` · `failed`), Task #10 (`보안검사` · `failed`)  
> **비교 모델**: `claude-opus-5-5` 단독 vs `gpt-6-luna` + `claude-opus-5-5` 멀티 체인

---

## 1. 핵심 결과: 왜 단독 Opus 3건은 실패하고 Task #8만 성공했는가?

| Task | 이름 | LLM 체인 순서 | 상태 | 소요 시간 | 원인 / 결과 |
|---|---|---|---|---|---|
| **#7** | `#003-opus` | `claude-opus-5-5` 단독 | ❌ `failed` | 2초 | `goal decomposition did not produce a structured set_goals tool call after retry` (`output_tokens = 0`) |
| **#8** | `#003-resume-opus` | `gpt-6-luna` → `claude-opus-5-5` | ✅ **`done`** | **7분 13초** | `gpt-6-luna`가 211회 호출로 **Finding #19 (`verified`, High)** 증명 완료 (`opus` 호출 13회는 모두 `output_tokens = 0` → `exhausted`) |
| **#9** | `opus` | `claude-opus-5-5` → `gpt-6-luna` | ❌ `failed` | 2초 | 초기 Goal Decomposer가 1순위 `claude-opus-5-5`에서 빈 응답(`output_tokens = 0`) 반환하며 실패 |
| **#10** | `보안검사` | `claude-opus-5-5` 단독 | ❌ `failed` | 2초 | 동일하게 Goal Decomposer에서 `set_goals` 툴 호출 미반환(`output_tokens = 0`)으로 실패 |

### 분석 인사이트
* `claude-opus-5-5` 프로필은 모든 22회 호출(Task #7~#10 합계)에서 **`output_tokens = 0`** 을 반환했습니다 (Anthropic API 안전 정책 거부 또는 API 형식/엔드포인트 설정 불일치).
* 반면 **Task #8**처럼 **`gpt-6-luna`를 1순위로 둔 멀티 체인**에서는, `claude-opus-5-5`에 배정된 워커 인텐트 13개가 모두 `exhausted`로 실패하더라도 `gpt-6-luna`가 나머지 탐색을 완주해 **7분 만에 `/rest/memories` 자격증명 노출(`Finding #19 · verified · High`)** 을 증명하고 작업을 정상 종료(`done`)했습니다.

---

## 2. 모델별 실측 토큰 사용량 (Task #7 ~ #10)

| Task | 모델 | 호출 수 | Input 토큰 | Cache Read | Output 토큰 | 유효 토큰 |
|---|---|---|---|---|---|---|
| Task #10 | `claude-opus-5-5` | 4 | 50,191 | 0 | 0 | 50,191 |
| Task #7 | `claude-opus-5-5` | 2 | 12,704 | 0 | 0 | 12,704 |
| Task #8 | `claude-opus-5-5` | 13 | 785,654 | 0 | 0 | 785,654 |
| Task #8 | `gpt-6-luna` | 211 | 9,224,162 | 8,266,914 | 142,194 | 1,926,133 |
| Task #9 | `claude-opus-5-5` | 3 | 36,173 | 0 | 0 | 36,173 |

---

## 3. 발견된 취약점 티켓 (1건)

| ID | Task | 심각도 | 분류 | 검증 상태 | 티켓 제목 |
|---|---|---|---|---|---|
| #19 | Task #8 | 🟠 High | `sensitive_data_exposure` | `verified` (POE 3) | [Anonymous /rest/memories exposes nested user credential material](findings.md#finding-19) |

---

## 4. 12/29 마감 기준 Juice Shop 최종 스코어보드 (`12 / 118`)

오늘 실험들을 통해 실험 #001(`9/118`) 대비 **3개 챌린지(`Exposed Metrics`, `Forged Feedback`, `Database Schema`)가 추가 해결**되었습니다.

![OWASP Juice Shop Final Score Board 12/118](screenshots/juice-shop-scoreboard.png)

* 상세 티켓: [findings.md](findings.md) · 스코어보드 전체: [scoreboard.md](scoreboard.md) · 프롬프트 기록: [prompts.md](prompts.md)
