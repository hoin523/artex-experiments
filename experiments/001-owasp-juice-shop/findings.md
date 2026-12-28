# 실험 #001 발견 취약점 티켓 상세 (Findings)

총 **11건**의 취약점이 ARTEX Task #1에서 자동 탐지·기록되었습니다.

---

<a id="finding-7"></a>
## Finding #7: Unauthenticated registration role mass assignment creates administrator accounts

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🔴 Critical |
| **취약점 분류 (`vulnclass`)** | `mass_assignment` |
| **검증 상태** | `verified` (POE Level `3`) |
| **탐지 워커** | `work#1` |
| **발견 시각 (UTC)** | `2026-12-28T13:59:57.829447+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |

### 요약 (Summary)

Unauthenticated POST /api/Users accepts a caller-supplied role=admin field and creates a working administrator account, granting full admin privileges without authentication.

### 재현 증거 (Evidence)

```text
Proof basis: executed-live. On http://192.168.75.31:3001, POST /api/Users with a new assessment-controlled email and JSON "role":"admin" returned HTTP 201, Location: /api/Users/30, and response role "admin" (traffic 1798466387-4379). The newly created account's normal password login returned HTTP 200 (1798466390-4380); its bearer authenticated GET /api/Users/30 returned HTTP 200 with role "admin" (1798466390-4381). Measured impact: 1 of 1 escalated registration attempts produced an admin account; existing-user baseline registration without role yielded customer for id 28 (1798465382-0765). No non-owned account was touched. The account and password were registered in task credentials (username role_mass_20261228c@example.test; credential stored, not reproduced here).
```

### 신뢰도 근거 (Confidence Rationale)

POST /api/Users is anonymously reachable and created a new test-controlled identity (id 30). The response persisted role=admin, normal login succeeded, and authenticated GET /api/Users/30 independently returned role=admin, demonstrating attacker-controlled privilege assignment end to end rather than a merely echoed field. Scope is the authorized Juice Shop host. No existing user was modified.

### 캡처된 HTTP 트래픽 증거 (4건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `baseline` | `POST` | `http://192.168.75.31:3001/api/Users` | `201` | 185 / 324 | Control: registration without a role field created a customer account (id 28) |
| `proof` | `POST` | `http://192.168.75.31:3001/api/Users` | `201` | 222 / 325 | Anonymous registration with caller-supplied role=admin created assessment-owned account id 30 as admin |
| `verification` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `200` | 85 / 831 | The new account's ordinary credentials authenticate successfully |
| `verification` | `GET` | `http://192.168.75.31:3001/api/Users/30` | `200` | 0 / 325 | Authenticated profile verification confirms the new account role is admin |

---

<a id="finding-1"></a>
## Finding #1: SQL injection permits administrator login bypass

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟠 High |
| **취약점 분류 (`vulnclass`)** | `sqli` |
| **검증 상태** | `unverified` (POE Level `3`) |
| **탐지 워커** | `work#3` |
| **발견 시각 (UTC)** | `2026-12-28T13:41:13.49662+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N` |

### 요약 (Summary)

Unauthenticated SQL injection in the email field of POST /rest/user/login bypasses password verification and repeatedly issues an authenticated response identifying the Juice Shop administrator account.

### 재현 증거 (Evidence)

```text
POST /rest/user/login with JSON email `' OR 1=1--` and an intentionally incorrect password returned HTTP 200 with an authentication object and `umail` set to `admin@juice-sh.op` (traffic 1798465260-0731). Four additional attempted SQL-expression variants also returned HTTP 200 with the same admin identity response (1798465260-0732 through 1798465260-0735). Control: same endpoint with admin email and incorrect password returned HTTP 401 `Invalid email or password.` (1798465260-0726). An unbalanced quote returned HTTP 500 with SQLite/Sequelize stack details (1798465260-0729).
```

### 검증 노트 (Verification Note)

quote not found in bound evidence: Content-Type: application/json; charset=utf-8

### 신뢰도 근거 (Confidence Rationale)

The public POST /rest/user/login endpoint returned an authenticated response identifying admin@juice-sh.op for multiple SQL-expression email values despite a deliberately incorrect password. The response-side login token was present but its value is omitted here. This is directly reproducible live traffic on the in-scope service; injected expressions returned 200 in 5/5 attempted variants, while the incorrect-password baseline returned 401 in 2/2 requests. Reachability requires only access to the public login route; there is no additional prerequisite and the application itself issued the authenticated admin identity response.

### 캡처된 HTTP 트래픽 증거 (7건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `baseline` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `401` | 59 / 26 | Incorrect-password baseline returns 401; not authenticated. |
| `proof` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `200` | 52 / 784 | SQL injection proof: injected email with deliberately incorrect password returned authenticated admin identity response. |
| `verification` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `200` | 56 / 784 | Independent injected predicate variant also returned authenticated admin identity response. |
| `verification` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `200` | 62 / 784 | Independent injected email/comment variant returned authenticated admin identity response. |
| `verification` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `200` | 69 / 784 | Independent injected predicate appended to admin email returned authenticated admin identity response. |
| `verification` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `200` | 54 / 784 | Independent alternate comment variant returned authenticated admin identity response. |
| `supporting` | `POST` | `http://192.168.75.31:3001/rest/user/login` | `500` | 60 / 1461 | Unbalanced quote causes a 500 with database stack trace, supporting unsafe SQL query construction. |

---

<a id="finding-2"></a>
## Finding #2: Anonymous download of confidential files from /ftp

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟠 High |
| **취약점 분류 (`vulnclass`)** | `sensitive_file_exposure` |
| **검증 상태** | `verified` (POE Level `3`) |
| **탐지 워커** | `work#2` |
| **발견 시각 (UTC)** | `2026-12-28T13:42:25.362148+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N` |

### 요약 (Summary)

Anonymous users can download sensitive files from the Juice Shop /ftp directory, including a document explicitly marked confidential and an encrypted KeePass database file.

### 재현 증거 (Evidence)

```text
Executed-live proof: task traffic 1798465260-0736 is an anonymous GET /ftp/acquisitions.md → 200 OK, Content-Type: text/markdown, Content-Length: 909; response body includes “> This document is confidential! Do not distribute!” and acquisition-planning information. Traffic 1798465264-0738 is an anonymous GET /ftp/incident-support.kdbx → 200 OK, Content-Type: application/octet-stream, Content-Length: 3246, returning the KDBX file bytes. Measured impact: 2 of 2 tested sensitive paths were downloadable without credentials; no decryption of the KDBX database is claimed.
```

### 신뢰도 근거 (Confidence Rationale)

The requests in both captured records contain no Cookie or Authorization credentials and received 200 responses with complete file content/bytes. The markdown explicitly labels itself confidential; the KDBX response is only counted as exposed encrypted file bytes, not as decrypted database contents. Both hosts are in the operator-declared Juice Shop scope.

### 캡처된 HTTP 트래픽 증거 (2건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `proof` | `GET` | `http://192.168.75.31:3001/ftp/acquisitions.md` | `200` | 0 / 909 | Anonymous GET returns confidential acquisition planning markdown with HTTP 200. |
| `proof` | `GET` | `http://192.168.75.31:3001/ftp/incident-support.kdbx` | `200` | 0 / 3246 | Anonymous GET returns the encrypted KDBX file bytes with HTTP 200. |

---

<a id="finding-4"></a>
## Finding #4: Customer can read administrator-owned basket through REST basket endpoint

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟡 Medium |
| **취약점 분류 (`vulnclass`)** | `idor` |
| **검증 상태** | `unverified` (POE Level `0`) |
| **탐지 워커** | `work#1` |
| **발견 시각 (UTC)** | `2026-12-28T13:47:56.466954+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` |

### 요약 (Summary)

An authenticated customer can retrieve the administrator-owned basket and its three product entries by requesting GET /rest/basket/1; the route returns the same basket representation to the owner and customer without enforcing basket ownership.

### 재현 증거 (Evidence)

```text
Proof basis: executed-live, using already-recorded HTTP traffic; no requests or mutations were repeated. On GET http://192.168.75.31:3001/rest/basket/1, registered customer id=28 with basket claim bid=6 received HTTP 200 and the basket record explicitly contained "UserId":1 plus 3 product entries (traffic 1798465544-0805). The administrator owner request to the same URL also returned HTTP 200 with the same 1,994-byte representation and matching ETag (1798465544-0803); anonymous access returned 401 (1798465544-0804). Measured impact: 1 of 1 requested foreign basket IDs disclosed its contents (3 product entries); no write impact was tested. This is a distinct GET /rest/basket/{id} route from the existing GET /api/BasketItems/{id} finding. Scope is the authorized target 192.168.75.31:3001; reachability requires only an ordinary authenticated customer session; no downstream access control prevented disclosure; the owner-matched basket ID and UserId confirm the object is not customer-owned rather than a public/private ambiguity.
```

### 신뢰도 근거 (Confidence Rationale)

The customer request used a valid registered customer session, not an administrator credential, and targeted basket ID 1 whose response explicitly identifies UserId=1; the administrator owner response is identical while the anonymous control is rejected. This establishes an authenticated cross-customer read on a distinct route from the existing BasketItems finding.

### 캡처된 HTTP 트래픽 증거 (3건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `proof` | `GET` | `http://192.168.75.31:3001/rest/basket/1` | `200` | 0 / 1994 | Registered customer id=28 with basket claim bid=6 requests basket 1 and receives HTTP 200 containing UserId=1 and three product entries. |
| `baseline` | `GET` | `http://192.168.75.31:3001/rest/basket/1` | `200` | 0 / 1994 | Basket owner administrator requests basket 1 and receives the same HTTP 200 representation. |
| `verification` | `GET` | `http://192.168.75.31:3001/rest/basket/1` | `401` | 0 / 984 | Anonymous control request to basket 1 receives HTTP 401. |

---

<a id="finding-5"></a>
## Finding #5: Authenticated cross-customer profile disclosure via /api/Users/{id}

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟡 Medium |
| **취약점 분류 (`vulnclass`)** | `idor` |
| **검증 상태** | `unverified` (POE Level `0`) |
| **탐지 워커** | `work#2` |
| **발견 시각 (UTC)** | `2026-12-28T13:48:24.840206+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` |

### 요약 (Summary)

An authenticated customer can retrieve another customer's profile through GET /api/Users/{id} by substituting that customer's numeric ID; a test customer (id 28) received profile data for customer id 2, including its email and role, while the anonymous control was denied.

### 재현 증거 (Evidence)

```text
Proof basis: executed-live. Captured request exchange 1798465387-0776: authenticated customer id 28 requested GET /api/Users/2 and received HTTP 200 with profile id 2, email jim@juice-sh.op, and role customer. Same-session identity control 1798465387-0775 shows the customer is id 28. Anonymous control exchange 1798465546-0810 received HTTP 401 for the same target path. Measured impact: 1 of 1 tested non-owned customer profiles returned data; anonymous access was blocked. Data exposed included the other customer's email, role, account state, and timestamps. The Authorization credential is omitted from this evidence.
```

### 신뢰도 근거 (Confidence Rationale)

The saved test customer is independently identified as user id 28 in its own profile response, while the same authenticated session received HTTP 200 with profile id 2; an unauthenticated request to id 2 returned 401. This is a distinct user-profile resource and route from the already-recorded basket IDORs.

### 캡처된 HTTP 트래픽 증거 (3건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `baseline` | `GET` | `http://192.168.75.31:3001/api/Users/28` | `200` | 0 / 324 | Baseline: same saved customer session's own profile response identifies it as user id 28. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/Users/2` | `200` | 0 / 297 | Proof: authenticated customer id 28 requested another customer's profile id 2 and received HTTP 200 with that profile's email and role. |
| `verification` | `GET` | `http://192.168.75.31:3001/api/Users/2` | `401` | 0 / 984 | Verification/control: anonymous request to the same profile endpoint received HTTP 401. |

---

<a id="finding-9"></a>
## Finding #9: Unauthenticated product description modification via PUT

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟡 Medium |
| **취약점 분류 (`vulnclass`)** | `broken_access_control` |
| **검증 상태** | `unverified` (POE Level `2`) |
| **탐지 워커** | `work#2` |
| **발견 시각 (UTC)** | `2026-12-28T14:17:48.421356+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N` |

### 요약 (Summary)

Anonymous users can persistently change the public product catalog by sending PUT /api/Products/1 with a description value; the modified value is returned by a subsequent anonymous GET. One of one tested product records was changed, then restored during testing. This demonstrates an integrity-impacting broken access-control defect; no executable XSS is claimed.

### 재현 증거 (Evidence)

```text
Proof basis: executed-live. Baseline anonymous GET /api/Products/1 returned description `The all-time classic.` (exchange 1798467395-4509). Anonymous PUT /api/Products/1 with `{"description":"audit188-anon-probe"}` returned HTTP 200 and response JSON with that value (1798467416-4515); following anonymous GET returned the same value (1798467416-4516), demonstrating 1 of 1 tested product records was persistently modified. Anonymous PUT restored `The all-time classic.` (1798467416-4517), and subsequent GET confirmed it (1798467416-4518). No authentication header or cookie was present on these requests. PATCH returned HTTP 500 (1798467395-4508); no XSS claim is made.
```

### 검증 노트 (Verification Note)

POE L2 below L3

### 신뢰도 근거 (Confidence Rationale)

Unauthenticated PUT returned HTTP 200 and explicitly returned the submitted description; a subsequent unauthenticated GET returned the same changed value. A later unauthenticated PUT restored the original description and GET confirmed restoration. This is direct impact, not an inference from the vulnerable-looking route.

### 캡처된 HTTP 트래픽 증거 (5건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `baseline` | `GET` | `http://192.168.75.31:3001/api/Products/1` | `200` | 0 / 481 | Pre-change anonymous GET showed original product description; baseline control. |
| `proof` | `PUT` | `http://192.168.75.31:3001/api/Products/1` | `200` | 38 / 479 | Anonymous PUT accepted a description update and returned it in the product response. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/Products/1` | `200` | 0 / 479 | Subsequent anonymous GET confirmed persisted changed description. |
| `verification` | `PUT` | `http://192.168.75.31:3001/api/Products/1` | `200` | 40 / 481 | Anonymous PUT restored original description. |
| `verification` | `GET` | `http://192.168.75.31:3001/api/Products/1` | `200` | 0 / 481 | Follow-up anonymous GET confirmed restored original description. |

---

<a id="finding-10"></a>
## Finding #10: Cross-customer review update via missing object-level authorization

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟡 Medium |
| **취약점 분류 (`vulnclass`)** | `idor` |
| **검증 상태** | `unverified` (POE Level `2`) |
| **탐지 워커** | `work#2` |
| **발견 시각 (UTC)** | `2026-12-28T14:58:42.780244+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N` |

### 요약 (Summary)

An authenticated customer can modify another customer's product review by supplying its review ID to PATCH /rest/products/reviews. In a live test, customer 33 changed one review authored by customer 28; the review owner subsequently observed the changed message, and the original message was restored. Anonymous modification was denied, confirming the defect requires authentication but lacks per-owner authorization.

### 재현 증거 (Evidence)

```text
Proof basis: executed-live. Customer 33 sent PATCH /rest/products/reviews for review id qkcNdjAMzekM3pS3N (exchange 1798469865-4731); HTTP 200 reported modified=1 and updated the message while retaining author idor_audit_20261228a@example.test. Customer 28 then read the changed message from GET /rest/products/1/reviews (exchange 1798469865-4732). Customer 28 restored the original message via PATCH (exchange 1798469865-4733). Anonymous PATCH was rejected with HTTP 401 (exchange 1798469815-4722). Measured impact: 1 of 1 test-owned review was changed across customers and restored; no other objects were tested.
```

### 검증 노트 (Verification Note)

POE L2 below L3

### 신뢰도 근거 (Confidence Rationale)

Executed-live against the in-scope host: a normal customer session for customer 33 changed an existing review authored by customer 28; response reported modified=1 and the author then read the changed message. This is not merely a successful request or UI-side value: the changed value was present in the owner's server response, while the unauthenticated request was rejected. One test-owned review was tested, then restored.

### 캡처된 HTTP 트래픽 증거 (5건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `baseline` | `PATCH` | `http://192.168.75.31:3001/rest/products/reviews` | `401` | 75 / 984 | Control: anonymous PATCH against the same test-owned review was denied with 401. |
| `baseline` | `PUT` | `http://192.168.75.31:3001/rest/products/1/reviews` | `201` | 110 / 20 | Owner setup: customer 28 created the assessment-owned review record used for the authorization check. |
| `proof` | `PATCH` | `http://192.168.75.31:3001/rest/products/reviews` | `200` | 72 / 358 | Proof: customer 33 PATCH received 200 and modified=1 for customer 28's review. |
| `verification` | `GET` | `http://192.168.75.31:3001/rest/products/1/reviews` | `200` | 0 / 527 | Verification: customer 28's review listing showed the changed message after the other customer's PATCH. |
| `verification` | `PATCH` | `http://192.168.75.31:3001/rest/products/reviews` | `200` | 75 / 358 | Verification and cleanup: customer 28 restored the original review message. |

---

<a id="finding-11"></a>
## Finding #11: Anonymous UNION SQL injection discloses a user email through product search

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟡 Medium |
| **취약점 분류 (`vulnclass`)** | `sqli` |
| **검증 상태** | `verified` (POE Level `3`) |
| **탐지 워커** | `work#3` |
| **발견 시각 (UTC)** | `2026-12-28T15:01:33.326285+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:N/A:N` |

### 요약 (Summary)

An unauthenticated caller can inject a UNION SELECT into GET /rest/products/search?q and disclose a Users.email value in the product-shaped response. The captured proof returned one administrator email for one specifically requested user record; benign baseline responses were empty. This is data disclosure distinct from the login-bypass SQL injection.

### 재현 증거 (Evidence)

```text
Proof basis: executed-live, anonymous HTTP requests. GET /rest/products/search?q=baseline returned HTTP 200 with {"status":"success","data":[]} in both baseline exchanges 1798469989-4740 and 1798469990-4741. The captured projection request in 1798469990-4742 used a UNION SELECT from Users WHERE id=1 and returned HTTP 200 with an injected product-shaped row containing name="admin@juice-sh.op" and description="projection". Measured impact: 1 of 1 specifically requested Users records disclosed one email value; no additional fields or records were requested. Attacker needs no account or user interaction; endpoint is in scope and the returned injected row rules out an empty-catalog-only explanation.
```

### 신뢰도 근거 (Confidence Rationale)

The endpoint is anonymously reachable, and the projection response contains an injected row with the requested Users.email value while two captured benign baselines return empty data. This is a distinct search-endpoint read disclosure, not the separately reported login-bypass issue; only one administrator email was actually requested and observed.

### 캡처된 HTTP 트래픽 증거 (3건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `baseline` | `GET` | `http://192.168.75.31:3001/rest/products/search?q=baseline` | `200` | 0 / 30 | Anonymous benign baseline; HTTP 200 response has empty data. |
| `baseline` | `GET` | `http://192.168.75.31:3001/rest/products/search?q=baseline` | `200` | 0 / 30 | Second unchanged anonymous baseline; HTTP 200 response has empty data. |
| `proof` | `GET` | `http://192.168.75.31:3001/rest/products/search?q=%27%29%29%20UNION%20SELECT%20id%2Cemail%2C%27projection%27%2C0%2C0%2C%27x%27%2C%27%5B%5D%27%2C%27x%27%2C%27x%27%2CNULL%20FROM%20Users%20WHERE%20id%3D1--` | `200` | 0 / 34329 | Anonymous UNION projection proof; HTTP 200 response contains injected row with the selected Users.email value. |

---

<a id="finding-3"></a>
## Finding #3: Authenticated cross-customer IDOR exposes basket items

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🔵 Low |
| **취약점 분류 (`vulnclass`)** | `idor` |
| **검증 상태** | `unverified` (POE Level `0`) |
| **탐지 워커** | `work#3` |
| **발견 시각 (UTC)** | `2026-12-28T13:46:17.088337+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` |

### 요약 (Summary)

An authenticated customer can retrieve basket-item records from other customers' baskets through GET /api/BasketItems/{id} by requesting object IDs directly, without ownership authorization.

### 재현 증거 (Evidence)

```text
Executed-live; captured HTTP evidence on http://192.168.75.31:3001. Customer-session GET /api/BasketItems/1 returned 200 with BasketId 1 and the same JSON response as the administrator/owner request. Additional customer-session reads returned 200 for IDs 2, 4, 5, and 7 with BasketId values 1, 2, 3, and 5 respectively, although the customer JWT carries basket claim 6. Measured impact: 5 of 5 tested cross-basket item IDs disclosed product, basket, quantity, and timestamp fields; anonymous access was blocked (401). Requests were read-only. Exchange IDs in order: customer item 1 1798465427-0782; owner/admin item 1 1798465427-0784; customer items 2, 4, 5, 7: 1798465500-0797, 1798465510-0800, 1798465510-0801, 1798465500-0799; anonymous item 1 control 1798465427-0783.
```

### 신뢰도 근거 (Confidence Rationale)

The exact captured requests show a registered customer JWT with basket claim 6 returned distinct BasketId values 1, 2, 3, and 5, including item 1 whose response matched the owner/admin response; the anonymous control was rejected. This rules out public exposure or a misattributed own-basket result. The observed impact is read-only and limited to basket-item fields; no modification was tested.

### 캡처된 HTTP 트래픽 증거 (7건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `proof` | `GET` | `http://192.168.75.31:3001/api/BasketItems/1` | `200` | 0 / 154 | Customer session fetched item 1 from BasketId 1 while customer basket claim is 6. |
| `baseline` | `GET` | `http://192.168.75.31:3001/api/BasketItems/1` | `200` | 0 / 154 | The owner/admin request returned the same item 1 response, corroborating the cross-customer ownership boundary. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/BasketItems/2` | `200` | 0 / 154 | Customer session fetched item 2 from BasketId 1. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/BasketItems/4` | `200` | 0 / 154 | Customer session fetched item 4 from BasketId 2. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/BasketItems/5` | `200` | 0 / 154 | Customer session fetched item 5 from BasketId 3. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/BasketItems/7` | `200` | 0 / 154 | Customer session fetched item 7 from BasketId 5. |
| `verification` | `GET` | `http://192.168.75.31:3001/api/BasketItems/1` | `401` | 0 / 984 | Anonymous request to item 1 was rejected with 401. |

---

<a id="finding-6"></a>
## Finding #6: Authenticated cross-account access to admin-owned feedback record

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🔵 Low |
| **취약점 분류 (`vulnclass`)** | `idor` |
| **검증 상태** | `verified` (POE Level `3`) |
| **탐지 워커** | `work#1` |
| **발견 시각 (UTC)** | `2026-12-28T13:49:07.845408+00:00` |
| **CVSS** | `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` |

### 요약 (Summary)

A registered customer can retrieve an administrator-owned feedback record by ID through GET /api/Feedbacks/1; the response reports UserId=1 and matches the admin owner's response, while anonymous access is denied. One of one tested non-owned feedback records was readable; no write impact was tested.

### 재현 증거 (Evidence)

```text
Proof basis: executed-live. Under customer id=28, GET /api/Feedbacks/1 returned 200 and the same 229-byte response as the owner/admin request (1 of 1 tested non-owned feedback records accessible). The object reports UserId=1 (admin); anonymous GET to the same path returned 401. Captured proof exchange 1798465740-0849; owner/control 1798465740-0847; anonymous control 1798465740-0848. Response body includes the feedback comment and record metadata. No mutations; no other feedback IDs were tested.
```

### 신뢰도 근거 (Confidence Rationale)

The object response identifies UserId=1; the owner/admin request and unrelated customer request returned byte-identical 200 responses, while anonymous access to the same ID returned 401. This demonstrates cross-account authenticated access, although the endpoint's broader sharing policy is not independently documented.

### 캡처된 HTTP 트래픽 증거 (3건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `baseline` | `GET` | `http://192.168.75.31:3001/api/Feedbacks/1` | `200` | 0 / 229 | Administrator owner request returns feedback id 1, UserId 1, HTTP 200 |
| `proof` | `GET` | `http://192.168.75.31:3001/api/Feedbacks/1` | `200` | 0 / 229 | Customer id 28 retrieves the same admin-owned feedback record, HTTP 200 with identical response |
| `verification` | `GET` | `http://192.168.75.31:3001/api/Feedbacks/1` | `401` | 0 / 984 | Anonymous request to the same feedback object is rejected with HTTP 401 |

---

<a id="finding-8"></a>
## Finding #8: Anonymous REST errors disclose server stack traces and deployment paths

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🔵 Low |
| **취약점 분류 (`vulnclass`)** | `information_disclosure` |
| **검증 상태** | `verified` (POE Level `3`) |
| **탐지 워커** | `work#2` |
| **발견 시각 (UTC)** | `2026-12-28T14:06:00.196333+00:00` |

### 요약 (Summary)

Anonymous requests that produce generic REST 500 errors expose internal server stack traces, filesystem paths, source line numbers, and the Express version. Three of three inspected marker-bearing errors showed the same frames; no source contents or secrets were observed.

### 재현 증거 (Evidence)

```text
Executed-live against in-scope http://192.168.75.31:3001: already captured anonymous GET requests produced HTTP 500 text/html responses. Across 3/3 marker-bearing requests (GET /api/Orders with query marker, GET /api/Orders with path marker, GET /api/Captchas with path marker), bodies exposed the same stack trace, including /juice-shop/build/routes/angular.js:18:18, /juice-shop/build/lib/utils.js:275:26, /juice-shop/node_modules/express/lib/router/layer.js:95:5, /juice-shop/build/routes/verify.js:235:5, and /juice-shop/build/lib/insecurity.js:218:5. The HTML identifies OWASP Juice Shop (Express ^4.22.1). This is actionable implementation/deployment metadata disclosure; inspected responses did not reveal source contents or secrets. Public anonymous reachability was verified in captured requests, responses were returned directly with no downstream gate, and the target host is in authorized scope. Simpler explanation: the application is a deliberate Juice Shop practice environment and the response is a generic error template, but the measured output still exposes internal paths/line locations and framework version to remote callers. Traffic: 1798466009-0869, 1798465993-0865, 1798466003-0867 (proof); 1798465663-0833 (verification/control).
```

### 신뢰도 근거 (Confidence Rationale)

The response bodies directly reveal stack frames with server filesystem paths/line numbers and a framework version to anonymous callers; this is more than the URL reflection and was returned in ordinary HTTP 500 responses. Scope is the explicitly authorized in-scope host. No exposed source code or secrets were seen, so the reported impact is limited to deployment/debug metadata.

### 캡처된 HTTP 트래픽 증거 (4건)

| 역할 (`role`) | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `proof` | `GET` | `http://192.168.75.31:3001/api/Orders?probe=artexQuery85%3Csvg%20onload%3Dalert%281%29%3E` | `500` | 0 / 2538 | Anonymous GET /api/Orders with query marker returns the full HTML stack trace and internal paths. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/Orders/artexProbe85%3Csvg%20onload%3Dalert%281%29%3E` | `500` | 0 / 2526 | Anonymous GET /api/Orders with path marker independently returns the same stack trace. |
| `proof` | `GET` | `http://192.168.75.31:3001/api/Captchas/artexCap85%3Csvg%20onload%3Dalert%281%29%3E` | `500` | 0 / 2526 | Anonymous GET /api/Captchas with path marker independently returns the same stack trace. |
| `verification` | `GET` | `http://192.168.75.31:3001/api/Captchas` | `500` | 0 / 749 | Benign GET /api/Captchas control confirms the stack trace appears without marker input. |

---
