# 실험 #001 회고 및 개선 인사이트

## 1. 잘된 점 (ARTEX의 강점)

* **REST API 취약점 자동 탐지 및 증거 수집 능력이 뛰어남**
  * 비인증 `POST /api/Users` `role=admin` Mass Assignment(Critical), 로그인 SQLi 우회(High), `/ftp` 기밀 파일 다운로드(High), UNION SQLi 이메일 유출(Medium), 익명 `PUT /api/Products/1` 변조(Medium), 다수의 IDOR까지 실제 HTTP 요청/응답 증거와 함께 정확히 검증함.
* **프롬프트 캐시 효율 우수**
  * 총 1.68억 Input 토큰 중 **91.5%(1.54억 토큰)** 가 캐시 읽기로 처리됨.

---

## 2. 한계 및 놓친 부분의 구조적 원인 분석

### ① XSS 0 / 9건 (⭐1 `DOM XSS`조차 놓침)
1. **초기 Goal 분해(Goal Decomposition) 스킵**
   * Task #1 생성 당시 LLM 프로필이 아직 Default로 설정되지 않아, ARTEX 엔진이 목표 분해를 생략하고 5가지 요청을 **단일 Goal 노드 1개**로 시딩함 (`no LLM provider configured, seeding raw goal as a single goal`).
   * 결과적으로 SQLi·IDOR·Mass Assignment 등을 찾은 시점에 단일 Goal이 충족(`goal: met`)된 것으로 판정되어 XSS를 깊게 파지 않고 종료됨.
2. **HTTP/curl 위주 탐색 편향**
   * 워커가 주로 REST API 요청/응답 텍스트 기반으로 탐색했고, 실제 브라우저 DOM 렌더링 및 JS 실행 검증(Playwright / Browser MCP)을 명시적으로 요구하지 않아 DOM XSS 검증이 누락됨.

### ② 필터 우회형·고급 취약점 누락
* `/ftp`의 `acquisitions.md`는 찾았지만 **Poison Null Byte(`%2500.md`) 우회**가 필요한 `package.json.bak` 등은 찾지 못함.
* JWT 서명 위조, XXE, NoSQL Injection, SSTI 등은 Goal에 별도 명시되지 않아 탐색 우선순위에서 밀림.

### ③ 토큰 과다 소모 (예산/타임아웃 미설정)
* 기본 설정이 예산 무제한(`0`) + 동시 워커 3개여서, 2시간 17분 동안 175개 인텐트를 돌며 **1.68억 Input 토큰 / 218만 Output 토큰**을 사용함.

---

## 3. ARTEX 엔진 코드 분석: `Goal` vs `Description`

| 필드 | 엔진 내부 사용 위치 | 중요도 | 작성 전략 |
|---|---|---|---|
| **`Goal`** | 초기 Goal Decomposer 입력 + **플래너 매 라운드 시스템 프롬프트 및 하단 고정 `[Goal anchor]`** + 종료 판정(`prove_goal`) | ⭐⭐⭐⭐⭐ | 번호를 매겨 **독립 세부 목표**로 분해되도록 작성하고, 필요한 검증 수단(예: 브라우저 도구)까지 명시 |
| **`Description`** | 초기 Goal 분해 참고 정보, 리포트 제목, 업로드 파일 경로 전달 | ⭐⭐ | 기술 스택, 테스트 계정, 제외 범위(예: DoS 제외) 등 배경 정보 위주로 간결히 작성 |

---

## 4. 실험 #002 체크리스트

- [ ] **토큰/시간 안전장치 설정**: Task `Timeout` 15~20분 설정 및 `.env`에 `ARTEX_TASK_BUDGET_TOKENS=2000000` 등 상한 적용
- [ ] **동시 워커 수 조절**: `System → Settings`에서 워커 수를 `1~2`개로 조정해 중복 탐색 방지
- [ ] **목표 세분화**: LLM 연결 상태에서 번호별 독립 Goal 작성 (또는 `Overview → Goals`에서 개별 Goal 추가)
- [ ] **브라우저 기반 XSS 검증 명시**: Goal에 Playwright/Browser MCP를 통한 DOM XSS 실제 실행 확인 지시 포함
- [ ] **전수 점검 테스트**: 필요 시 `Coverage` 모드로 별도 실험 수행 (반드시 Budget 설정 동반)
