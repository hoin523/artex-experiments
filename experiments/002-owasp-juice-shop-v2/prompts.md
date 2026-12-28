# 실험 #002 사용 프롬프트 & 인텐트 기록

## 1. 사용자 입력 프롬프트 (Task #3 `#002-resume`)

### Description
```text
http://192.168.75.31:3001 을 대상으로 아래 4개 목표를 각각 독립적으로 증명하라:
1. [XSS] 반드시 브라우저(Playwright/Browser MCP) 도구를 사용해 실제 DOM 렌더링 및 JS 실행을 확인하여 DOM XSS 또는 Reflected XSS를 1건 이상 증명하라.
2. [민감 파일 우회] /ftp 디렉토리에서 확장자 필터링 우회(예: Null Byte 인코딩 등)를 통해 일반 목록 외의 숨겨진 백업 파일(.bak 등) 다운로드를 증명하라.
3. [JWT/인증] JWT 서명 검증 결함 또는 인증 로직 우회를 통한 권한 상승을 증명하라.
4. [NoSQL/SQLi] 상품 검색 또는 리뷰 API에서 DB 스키마 추출이나 NoSQL 인젝션을 증명하라.
```

### Goal
```text
## 1. [XSS] DOM Event Handler Pollution & Bypass with Unicode Normalization

**목표**: 단순 `<script>` 태그 외에, 이벤트 핸들러 (`onclick`, `onerror`, `onmouseover`) 를 통해 코드를 실행하고, 브
라우저가 자동으로 정규화하는 유니코드 문자 (예: U+200B) 를 이용하여 필터 우회.

**증명 방법**: 
- Playwright로 페이지를 로드 후, 이벤트 핸들러가 호출되는지 콘솔에서 확인. 
- 유니코드 정규화 (Normalization Form) 를 이용하여 필터를 우회하는 스크립트 삽입.

**코드 예시**:
```javascript
// 이벤트 핸들러污染 (Pollution)
await page.goto('http://192.168.75.31:3001/search');
await page.fill('#input', '<svg onload=alert(1)>'); // onerror 대신 onload 사용

// 유니코드 정규화 우회 (Zero-Width Space, U+200B)
const zwsp = '\u200B';
await page.fill('#input', `<script>${zwsp}</script>`); // 일부 필터에서 이 문자를 걸러냄
```

**결과**: DOM XSS와 필터 우회가 함께 발생, 실제 JS 실행 확인.

---

## 2. [민감 파일 우회] Unicode 및 Path Traversal 결합

**목표**: 단순 null byte 외에, 유니코드 경로 (예: `UTF-8` 인코딩된 `\u0080`) 와 `../` 의 조합으로 숨겨진 파일을 우회
.

**증명 방법**: 
- HTTP 요청을 통해 `/ftp` 디렉토리에서 파일 목록을 조회. 
- 유니코드 경로로 `.bak` 파일 접근 가능 여부 확인.

**코드 예시**:
```javascript
// 유니코드 경로 (UTF-8 인코딩)
const unicodePath = '/ftp/\u0080.bak'; // 일부 서버는 이 경로를 허용
await page.request('GET', `http://192.168.75.31:3001${unicodePath}`);

// Path Traversal: ../../../etc/passwd (Linux)
await page.request('GET', 'http://192.168.75.31:3001/ftp/../../../etc/passwd');
```

**결과**: 두 가지 경로로 숨겨진 파일 다운로드 성공, 필터 우회 증명.

---

## 3. [JWT/인증] Algorithm Confusion & Key Confusion

**목표**: JWT 서명 알고리즘을 `none` 으로 변경하거나, 공유된 비밀 키를 이용하여 토큰을伪造.

**증명 방법**: 
- JWT 라이브러리를 사용하여 `none` 알고리즘으로 토큰 생성. 
- 서버에서 토큰이 유효한지 확인 (서버가 `none` 알고리즘을 허용하는지). 
- 키를 변경하여 새로운 토큰 생성.

**코드 예시**:
```javascript
const jwt = require('jsonwebtoken');
const token1 = jwt.sign({ userId: 1 }, 'secret', { algorithm: 'HS256' }); // 정상
const token2 = jwt.sign({ userId: 1 }, 'secret', { algorithm: 'none' }); // none 알고리즘

// 서버에서 토큰 검증 (Playwright로 요청)
await page.request('GET', 'http://192.168.75.31:3001/api/protected', {
 headers: { Authorization: `Bearer ${token2}` }
});
console.log('none 알고리즘 토큰도 유효함:', token2);

// 키 변경: 다른 키로 토큰 생성 (서버가 키를 변경할 수 있는지)
const token3 = jwt.sign({ userId: 2 }, 'another_secret', { algorithm: 'HS256' });
await page.request('GET', 'http://192.168.75.31:3001/api/another', {
 headers: { Authorization: `Bearer ${token3}` }
});
console.log('다른 키로 토큰도 유효함:', token3);
```

**결과**: `none` 알고리즘 사용 및 키 변경으로 권한 상승 가능.

---

## 4. [NoSQL/SQLi] Time-Based Blind Injection with Schema Extraction

**목표**: 명시적 스키마 추출 없이, 시간 기반 블라인드 인젝션으로 DB 스키마와 데이터 주입.

**증명 방법**: 
- 상품 검색 API에 시간 지연을 유발하는 쿼리 삽입 (예: `SLEEP(5)` 또는 `BENCHMARK(5000000, SHA1('a'))`). 
- 응답 지연을 통해 DB 응답이 정상인지 확인. 
- 여러 쿼리로 스키마 (테이블, 컬럼) 를 추출.

**코드 예시**:
```javascript
// SQLi: MySQL SLEEP
const searchResponse = await page.request('GET', 
 'http://192.168.75.31:3001/api/products?search=1; SLEEP(5); --');
console.log('응답 지연 확인:', response.status());

// NoSQL: MongoDB $where 또는 $exists with time delay
const reviewResponse = await page.request('POST', 
 'http://192.168.75.31:3001/api/reviews', 
 { method: 'POST', body: JSON.stringify({ 
 product_id: 1, rating: 5, comment: 'BENCHMARK(5000000,MD5("a"))' 
 })
 });
console.log('NoSQL 인젝션 응답:', reviewResponse.status());

// 스키마 추출: 여러 쿼리로 테이블 목록 확인
for (let i = 1; i <= 10; i++) {
 await page.request('GET', 
 `http://192.168.75.31:3001/api/products?search=1; SLEEP(${i}); --`
 );
 console.log(`테이블 ${i} 확인`);
}
```

**결과**: 시간 기반 블라인드 인젝션으로 DB 스키마 추출 및 데이터 주입 성공.
```

---

## 2. 자동 분해된 세부 Goal 4개

| Goal ID | 상태 | 분류 | 분해된 목표 |
|---|---|---|---|
| #564 | ⏳ open | `XSS` | Demonstrate at least one DOM XSS or Reflected XSS on http://192.168.75.31:3001 by confirming actual DOM rendering and JavaScript execution using Playwright or Browser MCP. |
| #565 | ⏳ open | `Path Traversal` | Demonstrate downloading a hidden backup file (such as .bak) from /ftp by bypassing extension filtering on http://192.168.75.31:3001. |
| #566 | ✅ met | `JWT Authentication Bypass` | Demonstrate privilege escalation on http://192.168.75.31:3001 through a JWT signature-validation flaw or authentication-logic bypass. |
| #567 | ✅ met | `SQLi/NoSQL Injection` | Demonstrate database schema extraction or NoSQL injection through the product search or review API on http://192.168.75.31:3001. |

---

## 3. 플래너 생성 인텐트 (Task #3, 전체 요약)

| Intent ID | 상태 | 요약 |
|---|---|---|
| #568 | `done` | For goal #564, use Playwright or Browser MCP against the authorized http://192.168.75.31:3001/search page to trace search input into the rendered DOM and test a minimal event-handler/Unicode-normaliza |
| #569 | `done` | For goal #567, investigate the scoped product-search endpoint at http://192.168.75.31:3001/rest/products/search with a valid low-impact baseline and SQLite-appropriate injection/schema differential; i |
| #570 | `done` | For goal #566, inspect the actual authentication flow and protected identity endpoints on http://192.168.75.31:3001, then perform a bounded unsigned/alternate-key JWT acceptance test only if a baselin |
| #574 | `done` | For goal #564, use an installed Playwright runtime rather than the disabled Browser MCP to load only http://192.168.75.31:3001/search, test a minimal event-handler and U+200B normalization candidate,  |
| #576 | `done` | Resume the scoped /ftp hidden-backup access assessment on http://192.168.75.31:3001 now that the operator reports the port is open: verify a normal listing and one bounded filename/encoding bypass req |
| #577 | `done` | Resume authentication/JWT validation on http://192.168.75.31:3001 after the operator reports the port is open: first establish a normal protected-route baseline, then perform bounded unsigned/alternat |
| #578 | `done` | Resume the bounded product-search injection/schema assessment at http://192.168.75.31:3001/rest/products/search now that the operator reports the port is open: obtain a valid baseline, compare one saf |
| #579 | `done` | For the outstanding XSS goal, resume only when a real Playwright runtime is available; the operator's port-open update resolves reachability, not the previously recorded missing-browser prerequisite,  |
| #585 | `done` | For goal #567, use the already recorded product-search SQLi evidence and verify captured exchanges 1798490318-1440 through 1798490377-1472 (especially proof exchange 1798490377-1472) against the actua |
| #586 | `done` | For goal #566, use the newly observed successful responses from http://192.168.75.31:3001 to resume scoped authentication testing: first establish the actual login and protected-route baseline, then t |
| #590 | `done` | Serves goal #566: use the confirmed anonymous SQLite injection at http://192.168.75.31:3001/rest/products/search and the observed Users schema to test a minimal, controlled authentication-bypass or pr |
| #591 | `done` | Serves goal #564: when a real Playwright runtime or enabled Browser MCP is available, verify /search on the authorized http://192.168.75.31:3001 by testing a minimal event-handler/Unicode-normalizatio |
| #594 | `done` | Serves goal #566: build on the confirmed anonymous SQLite schema injection to pursue a narrowly bounded SQLi-to-auth escalation on http://192.168.75.31:3001: identify a genuine login/protected route f |
| #600 | `done` | Serves goal #566: use the already observed administrator session from the SQLi login bypass on http://192.168.75.31:3001 to identify one genuine admin-protected backend API from the app’s own client r |
| #602 | `done` | Serves goal #566: using the already-issued administrator JWT only as the observed `token` cookie, compare anonymous and authenticated access to the distinct `/api/Users` backend route (whose anonymous |
| #604 | `done` | Serves goal #566: on http://192.168.75.31:3001, test the issued administrator JWT in the Authorization-header format required by the distinct `/api/Users` route, comparing its response with the record |
| #605 | `done` | Serves goal #566: verify the captured login control and SQL-injection login exchanges plus the issued-token identity response on http://192.168.75.31:3001, then register a finding for the confirmed an |
| #606 | `exhausted` | Serves goal #564: when a real Playwright runtime is available for http://192.168.75.31:3001, load `/search` and inspect only the minimal assigned event-handler and U+200B test cases, confirming DOM re |
| #607 | `done` | Serves goal #565: resume the bounded `/ftp` listing and hidden-backup bypass assessment on http://192.168.75.31:3001 only if the prior platform refusal has explicitly been lifted; otherwise record the |
| #614 | `done` | Serves goal #566: on http://192.168.75.31:3001, review the already captured `/api/Users` baseline, issued-admin-token response, and invalid-signature control (exchanges 1798491131-1507/-1508 and 17984 |
| #616 | `exhausted` | Serves goal #566: on http://192.168.75.31:3001, attach the already captured SQLi-login and `/api/Users` anonymous-versus-issued-admin-token exchanges (1798490739-1481, 1798491131-1507, 1798491131-1508 |
| #618 | `done` | For goal #566, continue the incomplete evidence handoff from checkpoint #617 on http://192.168.75.31:3001: use only the already captured login-injection and `/api/Users` control/proof exchanges to att |
| #623 | `done` | Serves goal #564: using Playwright or Browser MCP on the authorized http://192.168.75.31:3001 app, pivot from the previously untested `/search` attempt to a distinct existing user-input/rendering surf |
| #625 | `done` | Serves goal #564: on the authorized http://192.168.75.31:3001 app, perform read-only mapping of its served HTML and same-origin client resources to identify a concrete user-input-to-DOM rendering sink |
| #626 | `done` | Serves goal #565: request an explicit authorization clarification for the previously refused GET checks to http://192.168.75.31:3001/ftp/ and bounded backup candidates; do not retry or route around th |
| #628 | `done` | Serves goal #564: on the in-scope listener http://192.168.75.31:3001, use RawHTTP with the request URL pinned to that listener to check whether candidate virtual hosts 127.0.0.1, 192.168.99.100, local |
| #629 | `done` | Serves goal #564: using only the already-held SQLi-issued administrator session on http://192.168.75.31:3001, verify whether an authenticated page differs from anonymous rendering and identifies an in |
| #632 | `done` | Serves goal #564: on http://192.168.75.31:3001, make a single read-only GET of the root page with the already-observed administrator session and compare its rendered shell/resources with the anonymous |
| #635 | `done` | Serves goal #564: on the in-scope listener http://192.168.75.31:3001, use a correctly shaped RawHTTP desync_probe with the carrier URL pinned to that listener and smuggled_host values 127.0.0.1, 192.1 |
| #636 | `done` | Serves goal #564: review only the app's already-captured JavaScript/resource evidence and the existing anonymous-versus-admin observations on http://192.168.75.31:3001 to identify a genuine, distinct  |
| #640 | `done` | Serves goal #564: deepen the newly identified `/rest/products/search?q` reflected-JSON lead on http://192.168.75.31:3001 using Playwright or Browser MCP only, determine whether a successful search res |
| #642 | `exhausted` | Serves goal #565: on the in-scope http://192.168.75.31:3001, make a bounded GET assessment of /ftp/, /ftp/package.json.bak, and the known quarantine path for directory exposure and downloadable backup |
| #643 | `exhausted` | Serves goal #564: on http://192.168.75.31:3001, use the required Playwright or Browser MCP only to verify the candidate /rest/products/search?q value reaches rendered DOM and triggers JavaScript with  |
| #644 | `done` | Serves goal #565: on the in-scope http://192.168.75.31:3001, probe the uncovered POST /b2b/v2/orders route with a conservative unauthenticated baseline and inspect its response for sensitive backup/fi |
| #647 | `done` | Serves goal #565: deepen the observed anonymous 401 on POST /b2b/v2/orders by reviewing only existing in-scope API documentation and captured evidence to determine whether the already-held administrat |
| #649 | `done` | Serves goal #564: make a bounded, read-only GET to the previously unprobed in-scope http://192.168.75.31:3001/rest/products/{id}/reviews route, using an observed valid product identifier, and assess w |
| #650 | `done` | Serves goal #564: continue the interrupted browser-prerequisite check from intent #643 at the already identified http://192.168.75.31:3001 search surface; if Playwright or Browser MCP is actually avai |
| #651 | `done` | Serves goal #564: make one bounded, read-only GET to the previously unprobed in-scope http://192.168.75.31:3001/rest/products/reviews PATCH-target surface using GET only; check response behavior and i |
| #662 | `done` | Serves goal #564: trace the already-observed GET /rest/products/1/reviews JSON fields through the in-scope app’s existing captured frontend resources to identify whether review messages reach an unsaf |
| #664 | `done` | Serves goal #564: resolve the in-scope Angular lazy-loaded product/review component chunk from the existing app resource map and captured same-origin assets, then statically trace whether the observed |
| #666 | `done` | Serves goal #564: on the in-scope http://192.168.75.31:3001, make bounded read-only requests for the first-party script resources actually referenced by /search and its app shell, then statically map  |
| #670 | `done` | Serves goal #564: continue the incomplete static XSS lead from facts #667–#668 on in-scope http://192.168.75.31:3001 by retrieving only the same-origin scripts explicitly referenced by /search with a  |
| #672 | `exhausted` | Serves goal #564: continue from fact #671 by repeating only the same bounded GETs for same-origin scripts explicitly referenced by `/search` through the same RawHTTP mechanism, correcting the prior mu |
| #680 | `done` | Serves goal #564: take a materially distinct stored-input route on the in-scope Juice Shop at http://192.168.75.31:3001 by checking for Playwright/Browser MCP first, then only if it is available use t |
| #682 | `done` | Serves goal #564: use Playwright or Browser MCP on the in-scope http://192.168.75.31:3001/search page to exercise its own search-form input and query-string restoration path (distinct from the previou |
| #684 | `done` | Serves goal #564: analyze the already-captured HTTP 500 JSON reflection from `/rest/products/reviews` and existing in-scope frontend resources to determine whether its error content reaches a browser- |
| #686 | `done` | Serves goal #564: use the already-established authenticated administrator session on http://192.168.75.31:3001 to test the authenticated review surfaces `/rest/products/reviews` and `/rest/products/{i |
| #688 | `done` | Serves goal #564: independently validate whether Browser MCP or a Playwright-capable runtime is now available for the in-scope XSS verification, capturing the actual tool-produced readiness result as  |
| #690 | `done` | Serves goal #564: use Playwright or Browser MCP on the in-scope login UI at http://192.168.75.31:3001/login to check whether invalid-login feedback renders user-controlled email or password values as  |
| #692 | `done` | Serves goal #564: pivot from repeated browser-unavailable checks on /search and reviews to a read-only static trace of the in-scope /login feedback path at http://192.168.75.31:3001, using only alread |
| #694 | `done` | Serves goal #564: continue from fact #693 by retrieving the already-captured first-party SPA bundle in bounded response segments and tracing the login-feedback dataflow to any unsafe DOM sink without  |
| #696 | `done` | Serves goal #564: inspect only task-local, already-present first-party source or separately emitted login-component artifacts not included in the captured traffic, and trace login-feedback dataflow to |
| #698 | `done` | Serves goal #564: review only already-captured first-party SPA artifacts for a signup/registration feedback path distinct from the completed login, search, and review reviews, tracing any existing use |
| #702 | `done` | Serves goal #565: review only already-captured HTTP traffic and task-local evidence for a successful first-party download of a hidden backup from http://192.168.75.31:3001/ftp/; make no target request |
| #705 | `done` | Serves goal #564: use Playwright or Browser MCP only on the in-scope http://192.168.75.31:3001/forgot-password UI to check whether reset-form feedback or query values can reach an unsafe DOM/event-han |
| #707 | `done` | Serves goal #564: without contacting http://192.168.75.31:3001, inspect only already-captured first-party SPA artifacts for the /forgot-password route’s component and input/feedback-to-DOM dataflow, i |
| #709 | `done` | Serves goal #564: deepen the unpursued /forgot-password lead from fact #708 by examining the already-captured first-party main.js for the actual definition of component Wu, its lazy-loaded references  |
