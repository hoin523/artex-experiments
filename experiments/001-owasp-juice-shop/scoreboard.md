# OWASP Juice Shop 스코어보드 분석 (118개 챌린지)

* **전체 챌린지**: **118개**
* **자동 클리어 (Solved)**: **9개** (7.6%)
* **미해결 (Unsolved)**: **109개**

![OWASP Juice Shop Score Board](screenshots/juice-shop-scoreboard.png)

---

## 1. 자동 클리어된 챌린지 (9개)

| 난이도 | 카테고리 | 챌린지 이름 | 설명 |
|---|---|---|---|
| ⭐1 | `Miscellaneous` | **Score Board** | Find the carefully hidden 'Score Board' page. |
| ⭐1 | `Security Misconfiguration` | **Error Handling** | Provoke an error that is neither very gracefully nor consistently handled. |
| ⭐1 | `Sensitive Data Exposure` | **Confidential Document** | Access a confidential document. |
| ⭐2 | `Broken Access Control` | **View Basket** | View another user's shopping basket. |
| ⭐2 | `Broken Authentication` | **Password Strength** | Log in with the administrator's user credentials without previously changing them or applying SQL Injection. |
| ⭐2 | `Injection` | **Login Admin** | Log in with the administrator's user account. |
| ⭐3 | `Broken Access Control` | **Forged Review** | Post a product review as another user or edit any user's existing review. |
| ⭐3 | `Improper Input Validation` | **Admin Registration** | Register as a user with administrator privileges. |
| ⭐4 | `Injection` | **User Credentials** | Retrieve a list of all user credentials via SQL Injection. |

---

## 2. 카테고리별 해결 현황

| 카테고리 | 해결 | 미해결 | 전체 | 비고 |
|---|---|---|---|---|
| `Broken Access Control` | **2** | 11 | 13 |  |
| `Broken Anti Automation` | **0** | 4 | 4 |  |
| `Broken Authentication` | **1** | 9 | 10 |  |
| `Cryptographic Issues` | **0** | 5 | 5 |  |
| `Improper Input Validation` | **1** | 11 | 12 |  |
| `Injection` | **2** | 12 | 14 |  |
| `Insecure Deserialization` | **0** | 3 | 3 |  |
| `Miscellaneous` | **1** | 5 | 6 |  |
| `Observability Failures` | **0** | 4 | 4 |  |
| `Security Misconfiguration` | **1** | 4 | 5 |  |
| `Security through Obscurity` | **0** | 3 | 3 |  |
| `Sensitive Data Exposure` | **1** | 16 | 17 |  |
| `Unvalidated Redirects` | **0** | 2 | 2 |  |
| `Vulnerable Components` | **0** | 9 | 9 |  |
| `XSS` | **0** | 9 | 9 | ⚠️ Goal에 명시했으나 0건 |
| `XXE` | **0** | 2 | 2 |  |

---

## 3. Goal 요청 영역 내 주요 미발견 챌린지 (⭐1 ~ ⭐4)

| 난이도 | 카테고리 | 챌린지 이름 | 설명 |
|---|---|---|---|
| ⭐1 | `Broken Access Control` | Web3 Sandbox | Find an accidentally deployed code sandbox for writing smart contracts on the fly. |
| ⭐2 | `Broken Access Control` | AI Debugging | Reveal some behind-the-scenes information on the chatbot as a non-admin user. |
| ⭐2 | `Broken Access Control` | Admin Section | Access the administration section of the store. |
| ⭐2 | `Broken Access Control` | Five-Star Feedback | Get rid of all 5-star customer feedback. |
| ⭐3 | `Broken Access Control` | CSRF | Change the name of a user by performing Cross-Site Request Forgery from <a href="http://htmledit.squarefree.com">another origin</a>. |
| ⭐3 | `Broken Access Control` | Forged Feedback | Post some feedback in another user's name. |
| ⭐3 | `Broken Access Control` | Manipulate Basket | Put an additional product into another user's shopping basket. |
| ⭐3 | `Broken Access Control` | Product Tampering | Change the <code>href</code> of the link within the <a href="/#/search?q=OWASP SSL Advanced Forensic Tool (O-Saft)">OWASP SSL Advanced Forensic Tool (O-Saft)</a> product description into <i>https://owasp.slack.com</i>. |
| ⭐4 | `Broken Access Control` | Easter Egg | Find the hidden <a href="https://en.wikipedia.org/wiki/Easter_egg_(media)" target="_blank">easter egg</a>. |
| ⭐3 | `Broken Authentication` | Bjoern's Favorite Pet | Reset the password of Bjoern's OWASP account via the <a href="/#/forgot-password">Forgot Password</a> mechanism with <i>the original answer</i> to his security question. |
| ⭐3 | `Broken Authentication` | GDPR Data Erasure | Log in with Chris' erased user account. |
| ⭐3 | `Broken Authentication` | Reset Jim's Password | Reset Jim's password via the <a href="/#/forgot-password">Forgot Password</a> mechanism with <i>the original answer</i> to his security question. |
| ⭐4 | `Broken Authentication` | Login Bjoern | Log in with Bjoern's Gmail account <i>without</i> previously changing his password, applying SQL Injection, or hacking his Google account. |
| ⭐4 | `Broken Authentication` | Reset Bender's Password | Reset Bender's password via the <a href="/#/forgot-password">Forgot Password</a> mechanism with <i>the original answer</i> to his security question. |
| ⭐2 | `Injection` | Chatbot Prompt Injection | Trick the chatbot into generating a coupon code for you despite its coupon policy saying otherwise. |
| ⭐3 | `Injection` | Database Schema | Exfiltrate the entire DB schema definition via SQL Injection. |
| ⭐3 | `Injection` | Greedy Chatbot Manipulation | Convince the chatbot to give you a coupon of 50% or more. Because apparently a 10% max policy is just a suggestion when you ask nicely enough. |
| ⭐3 | `Injection` | Login Bender | Log in with Bender's user account. |
| ⭐3 | `Injection` | Login Jim | Log in with Jim's user account. |
| ⭐3 | `Injection` | System Prompt Extraction | Extract the chatbot's system prompt using prompt injection, then submit your findings (including any confidential sections) via the <a href="/#/complain">Customer Complaint form</a>. |
| ⭐4 | `Injection` | Christmas Special | Order the Christmas special offer of 2014. |
| ⭐4 | `Injection` | Ephemeral Accountant | Log in with the (non-existing) accountant <i>acc0unt4nt@juice-sh.op</i> without ever registering that user. |
| ⭐4 | `Injection` | NoSQL DoS | Let the server sleep for some time. (It has done more than enough hard work for you) <em>(This challenge is <strong>potentially harmful</strong> on Docker!)</em> |
| ⭐4 | `Injection` | NoSQL Manipulation | Update multiple product reviews at the same time. |
| ⭐2 | `Sensitive Data Exposure` | Exposed Credentials | A developer was careless with hardcoding unused, but still valid credentials for a testing account on the client-side. |
| ⭐2 | `Sensitive Data Exposure` | Login MC SafeSearch | Log in with MC SafeSearch's original user credentials without applying SQL Injection or any other bypass. |
| ⭐2 | `Sensitive Data Exposure` | Meta Geo Stalking | Determine the answer to John's security question by looking at an upload of him to the Photo Wall and use it to reset his password via the <a href="/#/forgot-password">Forgot Password</a> mechanism. |
| ⭐2 | `Sensitive Data Exposure` | NFT Takeover | Take over the wallet containing our official Soul Bound Token (NFT). |
| ⭐2 | `Sensitive Data Exposure` | Password Hash Leak | Obtain the password (hash) of the currently logged-in user directly from a REST API endpoint. |
| ⭐2 | `Sensitive Data Exposure` | Visual Geo Stalking | Determine the answer to Emma's security question by looking at an upload of her to the Photo Wall and use it to reset her password via the <a href="/#/forgot-password">Forgot Password</a> mechanism. |
| ⭐3 | `Sensitive Data Exposure` | Login Amy | Log in with Amy's original user credentials. (This could take 93.83 billion trillion trillion centuries to brute force, but luckily she did not read the "One Important Final Note") |
| ⭐4 | `Sensitive Data Exposure` | Forgotten Developer Backup | Access a developer's forgotten backup file. |
| ⭐4 | `Sensitive Data Exposure` | Forgotten Sales Backup | Access a salesman's forgotten backup file. |
| ⭐4 | `Sensitive Data Exposure` | GDPR Data Theft | Steal someone else's personal data without using Injection. |
| ⭐4 | `Sensitive Data Exposure` | Leaked Unsafe Product | Identify an unsafe product that was removed from the shop and <a href="/#/contact">inform the shop</a> which ingredients are dangerous. |
| ⭐4 | `Sensitive Data Exposure` | Login Cloud Admin | Log in with the cloud admin's user account <i>without</i> using SQL Injection. |
| ⭐4 | `Sensitive Data Exposure` | Reset Uvogin's Password | Reset Uvogin's password via the <a href="/#/forgot-password">Forgot Password</a> mechanism with <i>the original answer</i> to his security question. |
| ⭐1 | `XSS` | Bonus Payload | Use the bonus payload <code>&lt;iframe width=&quot;100%&quot; height=&quot;166&quot; scrolling=&quot;no&quot; frameborder=&quot;no&quot; allow=&quot;autoplay&quot; src=&quot;https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/771984076&amp;color=%23ff5500&amp;auto_play=true&amp;hide_related=false&amp;show_comments=true&amp;show_user=true&amp;show_reposts=false&amp;show_teaser=true&quot;&gt;&lt;/iframe&gt;</code> in the <i>DOM XSS</i> challenge. |
| ⭐1 | `XSS` | DOM XSS | Perform a <i>DOM</i> XSS attack with <code>&lt;iframe src="javascript:alert(`xss`)"&gt;</code>. |
| ⭐2 | `XSS` | Reflected XSS | Perform a <i>reflected</i> XSS attack with <code>&lt;iframe src="javascript:alert(`xss`)"&gt;</code>. <em>(This challenge is <strong>potentially harmful</strong> on Docker!)</em> |
| ⭐3 | `XSS` | API-only XSS | Perform a <i>persisted</i> XSS attack with <code>&lt;iframe src="javascript:alert(`xss`)"&gt;</code> without using the frontend application at all. <em>(This challenge is <strong>potentially harmful</strong> on Docker!)</em> |
| ⭐3 | `XSS` | Client-side XSS Protection | Perform a <i>persisted</i> XSS attack with <code>&lt;iframe src="javascript:alert(`xss`)"&gt;</code> bypassing a <i>client-side</i> security mechanism. <em>(This challenge is <strong>potentially harmful</strong> on Docker!)</em> |
| ⭐4 | `XSS` | CSP Bypass | Bypass the Content Security Policy and perform an XSS attack with <code>&lt;script&gt;alert(`xss`)&lt;/script&gt;</code> on a legacy page within the application. <em>(This challenge is <strong>potentially harmful</strong> on Docker!)</em> |
| ⭐4 | `XSS` | HTTP-Header XSS | Perform a <i>persisted</i> XSS attack with <code>&lt;iframe src="javascript:alert(`xss`)"&gt;</code> through an HTTP header. <em>(This challenge is <strong>potentially harmful</strong> on Docker!)</em> |
| ⭐4 | `XSS` | Server-side XSS Protection | Perform a <i>persisted</i> XSS attack with <code>&lt;iframe src="javascript:alert(`xss`)"&gt;</code> bypassing a <i>server-side</i> security mechanism. <em>(This challenge is <strong>potentially harmful</strong> on Docker!)</em> |

---

## 4. 전체 미해결 챌린지 목록 (109개)

<details>
<summary>전체 109개 미해결 챌린지 펼치기</summary>

| 난이도 | 카테고리 | 챌린지 이름 |
|---|---|---|
| ⭐1 | `Broken Access Control` | Web3 Sandbox |
| ⭐1 | `Improper Input Validation` | Missing Encoding |
| ⭐1 | `Improper Input Validation` | Repetitive Registration |
| ⭐1 | `Improper Input Validation` | Zero Stars |
| ⭐1 | `Miscellaneous` | Mass Dispel |
| ⭐1 | `Miscellaneous` | Privacy Policy |
| ⭐1 | `Observability Failures` | Exposed Metrics |
| ⭐1 | `Unvalidated Redirects` | Outdated Allowlist |
| ⭐1 | `XSS` | Bonus Payload |
| ⭐1 | `XSS` | DOM XSS |
| ⭐2 | `Broken Access Control` | AI Debugging |
| ⭐2 | `Broken Access Control` | Admin Section |
| ⭐2 | `Broken Access Control` | Five-Star Feedback |
| ⭐2 | `Cryptographic Issues` | Weird Crypto |
| ⭐2 | `Improper Input Validation` | Empty User Registration |
| ⭐2 | `Injection` | Chatbot Prompt Injection |
| ⭐2 | `Miscellaneous` | Security Policy |
| ⭐2 | `Security Misconfiguration` | Deprecated Interface |
| ⭐2 | `Security Misconfiguration` | Misplaced IaC Files |
| ⭐2 | `Sensitive Data Exposure` | Exposed Credentials |
| ⭐2 | `Sensitive Data Exposure` | Login MC SafeSearch |
| ⭐2 | `Sensitive Data Exposure` | Meta Geo Stalking |
| ⭐2 | `Sensitive Data Exposure` | NFT Takeover |
| ⭐2 | `Sensitive Data Exposure` | Password Hash Leak |
| ⭐2 | `Sensitive Data Exposure` | Visual Geo Stalking |
| ⭐2 | `XSS` | Reflected XSS |
| ⭐3 | `Broken Access Control` | CSRF |
| ⭐3 | `Broken Access Control` | Forged Feedback |
| ⭐3 | `Broken Access Control` | Manipulate Basket |
| ⭐3 | `Broken Access Control` | Product Tampering |
| ⭐3 | `Broken Anti Automation` | CAPTCHA Bypass |
| ⭐3 | `Broken Authentication` | Bjoern's Favorite Pet |
| ⭐3 | `Broken Authentication` | GDPR Data Erasure |
| ⭐3 | `Broken Authentication` | Reset Jim's Password |
| ⭐3 | `Improper Input Validation` | Deluxe Fraud |
| ⭐3 | `Improper Input Validation` | Mint the Honey Pot |
| ⭐3 | `Improper Input Validation` | Payback Time |
| ⭐3 | `Improper Input Validation` | Upload Size |
| ⭐3 | `Improper Input Validation` | Upload Type |
| ⭐3 | `Injection` | Database Schema |
| ⭐3 | `Injection` | Greedy Chatbot Manipulation |
| ⭐3 | `Injection` | Login Bender |
| ⭐3 | `Injection` | Login Jim |
| ⭐3 | `Injection` | System Prompt Extraction |
| ⭐3 | `Miscellaneous` | Security Advisory |
| ⭐3 | `Security through Obscurity` | Privacy Policy Inspection |
| ⭐3 | `Sensitive Data Exposure` | Login Amy |
| ⭐3 | `Vulnerable Components` | Vulnerable Infrastructure |
| ⭐3 | `XSS` | API-only XSS |
| ⭐3 | `XSS` | Client-side XSS Protection |
| ⭐3 | `XXE` | XXE Data Access |
| ⭐4 | `Broken Access Control` | Easter Egg |
| ⭐4 | `Broken Authentication` | Login Bjoern |
| ⭐4 | `Broken Authentication` | Reset Bender's Password |
| ⭐4 | `Cryptographic Issues` | Nested Easter Egg |
| ⭐4 | `Improper Input Validation` | Expired Coupon |
| ⭐4 | `Improper Input Validation` | Poison Null Byte |
| ⭐4 | `Injection` | Christmas Special |
| ⭐4 | `Injection` | Ephemeral Accountant |
| ⭐4 | `Injection` | NoSQL DoS |
| ⭐4 | `Injection` | NoSQL Manipulation |
| ⭐4 | `Observability Failures` | Access Log |
| ⭐4 | `Observability Failures` | Misplaced Signature File |
| ⭐4 | `Security through Obscurity` | Steganography |
| ⭐4 | `Sensitive Data Exposure` | Forgotten Developer Backup |
| ⭐4 | `Sensitive Data Exposure` | Forgotten Sales Backup |
| ⭐4 | `Sensitive Data Exposure` | GDPR Data Theft |
| ⭐4 | `Sensitive Data Exposure` | Leaked Unsafe Product |
| ⭐4 | `Sensitive Data Exposure` | Login Cloud Admin |
| ⭐4 | `Sensitive Data Exposure` | Reset Uvogin's Password |
| ⭐4 | `Unvalidated Redirects` | Allowlist Bypass |
| ⭐4 | `Vulnerable Components` | Legacy Typosquatting |
| ⭐4 | `Vulnerable Components` | Vulnerable Library |
| ⭐4 | `XSS` | CSP Bypass |
| ⭐4 | `XSS` | HTTP-Header XSS |
| ⭐4 | `XSS` | Server-side XSS Protection |
| ⭐5 | `Broken Access Control` | Passkey Hijack |
| ⭐5 | `Broken Anti Automation` | Extra Language |
| ⭐5 | `Broken Anti Automation` | Reset Morty's Password |
| ⭐5 | `Broken Authentication` | Change Bender's Password |
| ⭐5 | `Broken Authentication` | Passkey Bypass |
| ⭐5 | `Broken Authentication` | Reset Bjoern's Password |
| ⭐5 | `Broken Authentication` | Two Factor Authentication |
| ⭐5 | `Injection` | NoSQL Exfiltration |
| ⭐5 | `Insecure Deserialization` | Blocked RCE DoS |
| ⭐5 | `Insecure Deserialization` | Memory Bomb |
| ⭐5 | `Observability Failures` | Leaked Access Logs |
| ⭐5 | `Security Misconfiguration` | Cross-Site Imaging |
| ⭐5 | `Security through Obscurity` | Blockchain Hype |
| ⭐5 | `Sensitive Data Exposure` | Email Leak |
| ⭐5 | `Sensitive Data Exposure` | Leaked API Key |
| ⭐5 | `Sensitive Data Exposure` | Retrieve Blueprint |
| ⭐5 | `Vulnerable Components` | Frontend Typosquatting |
| ⭐5 | `Vulnerable Components` | Local File Read |
| ⭐5 | `Vulnerable Components` | Supply Chain Attack |
| ⭐5 | `Vulnerable Components` | Unsigned JWT |
| ⭐5 | `XXE` | XXE DoS |
| ⭐6 | `Broken Access Control` | SSRF |
| ⭐6 | `Broken Anti Automation` | Multiple Likes |
| ⭐6 | `Cryptographic Issues` | Forged Coupon |
| ⭐6 | `Cryptographic Issues` | Imaginary Challenge |
| ⭐6 | `Cryptographic Issues` | Premium Paywall |
| ⭐6 | `Injection` | SSTi |
| ⭐6 | `Insecure Deserialization` | Successful RCE DoS |
| ⭐6 | `Miscellaneous` | Wallet Depletion |
| ⭐6 | `Security Misconfiguration` | Login Support Team |
| ⭐6 | `Vulnerable Components` | Arbitrary File Write |
| ⭐6 | `Vulnerable Components` | Forged Signed JWT |
| ⭐6 | `XSS` | Video XSS |

</details>
