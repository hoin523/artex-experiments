# 실험 #004 발견 취약점 티켓 상세 (Task #6)

총 **2건**의 취약점이 기록되었습니다.

---

<a id="finding-17"></a>
## Finding #17 (Task #6): Unauthenticated disclosure of confidential acquisition-plan document

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟡 Medium |
| **취약점 분류 (`vulnclass`)** | `sensitive_information_disclosure` |
| **검증 상태** | `verified` (POE Level `3`) |
| **탐지 워커** | `work#1` |
| **발견 시각 (UTC)** | `2026-12-29T03:45:53.308836+00:00` |

### 요약 (Summary)

An anonymous requester can retrieve a plaintext document explicitly marked confidential that discloses the company's planned competitor acquisitions, exposing one business-sensitive document without credentials.

### 재현 증거 (Evidence)
```text
Proof basis: executed-live. Anonymous GET /ftp/acquisitions.md returned HTTP 200 and a 909-byte plaintext document. Measured impact: 1 of 1 tested confidential plaintext document was readable without authentication; its body states the company plans to acquire several competitors within the next year and labels the document confidential. This proves disclosure of that document only, not names, transaction details, or exposure of additional records. The directory listing and directly linked document establish reachability; no credentials or user action were required. Tested backup-file requests returned 403 and an encoded-slash traversal attempt was denied, which narrows but does not negate the direct exposure. No other hosts were accessed.
```

### 캡처된 HTTP 트래픽 증거 (1건)

| 역할 | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `proof` | `GET` | `http://192.168.75.31:3001/ftp/acquisitions.md` | `200` | 0 / 909 | Anonymous GET returns the confidential plaintext acquisition-plan document with HTTP 200; direct proof of disclosure. |

---

<a id="finding-18"></a>
## Finding #18 (Task #6): Anonymous cross-user memory API exposes account credential fields

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟠 High |
| **취약점 분류 (`vulnclass`)** | `sensitive_information_disclosure` |
| **검증 상태** | `unverified` (POE Level `3`) |
| **탐지 워커** | `work#2` |
| **발견 시각 (UTC)** | `2026-12-29T03:55:16.223035+00:00` |

### 요약 (Summary)

An unauthenticated GET to /rest/memories returns memory records for multiple users with nested account data, including role and password credential fields, rather than restricting the response to public memory content.

### 재현 증거 (Evidence)
```text
Proof basis: executed-live. Captured exchange 1798516393-3776 is an anonymous GET /rest/memories returning HTTP 200 application/json (Content-Length 6183). One response returned a 6,183-byte collection containing multiple memory records and nested User objects; at least three distinct user IDs (13, 4, and 21) are visible in the captured response excerpt. The nested objects expose account identifiers/contact details, role, password credential fields, and deluxeToken fields. Impact measured: 1 of 1 tested anonymous requests returned cross-user records; one collection exposed records associated with at least 3 distinct user IDs in the visible excerpt. No exposed value was used. Reproduction: send unauthenticated GET http://192.168.75.31:3001/rest/memories; captured request and response are bound as proof traffic. Adversarial checks: reachable directly by anonymous HTTP; no preconditions beyond access to the target; the records and nested fields are in the returned response, so no subsequent control blocked disclosure; the asset is explicitly in scope; a benign public-memory-feed explanation does not account for nested password credential and role fields, including an administrator record. We did not test other methods, identifiers, or authenticated behavior.
```

### 검증 노트
no evidence quotes provided

### 캡처된 HTTP 트래픽 증거 (1건)

| 역할 | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `proof` | `GET` | `http://192.168.75.31:3001/rest/memories` | `200` | 0 / 6183 | Captured anonymous GET and HTTP 200 JSON response directly demonstrate nested cross-user records and credential-related fields; one request returned a 6,183-byte collection. |

---
