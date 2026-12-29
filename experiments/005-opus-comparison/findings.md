# 실험 #005 발견 취약점 티켓 상세 (Task #8)

총 **1건**의 취약점이 기록되었습니다.

---

<a id="finding-19"></a>
## Finding #19 (Task #8): Anonymous /rest/memories exposes nested user credential material

| 항목 | 값 |
|---|---|
| **심각도 (Severity)** | 🟠 High |
| **취약점 분류 (`vulnclass`)** | `sensitive_data_exposure` |
| **검증 상태** | `verified` (POE Level `3`) |
| **탐지 워커** | `work#1` |
| **발견 시각 (UTC)** | `2026-12-29T08:05:11.309814+00:00` |

### 요약 (Summary)

An unauthenticated GET to /rest/memories returns nine records containing nested account data, including email, role, password-shaped values, and deluxe tokens, without requiring Authorization or Cookie headers. The captured response demonstrates exposure of credential material for multiple associated users; credential cracking, token replay, and access beyond the nine returned records were not tested.

### 재현 증거 (Evidence)
```text
Executed-live proof (recorded exchange 1798531248-3953): anonymous GET /rest/memories, with no Authorization or Cookie request header, received HTTP/1.1 200 OK and a JSON response containing 9 records. The records embed multiple User objects and expose account email, role, password-shaped values, and deluxeToken fields. Secret values are intentionally omitted here. Measured impact: 9 returned records; no claim is made about data beyond those records or successful credential use. The response directly proves disclosure; no authenticated comparison or repeat extraction was performed.
```

### 캡처된 HTTP 트래픽 증거 (1건)

| 역할 | Method | URL | Status | Req/Resp (bytes) | 메모 |
|---|---|---|---|---|---|
| `proof` | `GET` | `http://192.168.75.31:3001/rest/memories` | `200` | 0 / 6183 | Anonymous GET without Authorization or Cookie; target response is 200 and contains nine records with nested user credential-related fields. Secrets omitted from finding text. |

---
