# 安全性與隱私審視指引

本檔指導 Claude 從程式碼層級審視安全性與隱私。**重要邊界宣告**：靜態程式碼審視不取代專業滲透測試（penetration test，模擬攻擊者實際試攻系統）與正式 security audit（資安稽核）。本面向能找出常見已知模式（OWASP Top 10、CWE Top 25），但無法保證所有漏洞被涵蓋。**審視時若資訊不足以判斷，請誠實標註「需進一步驗證」並說明該如何驗證**——硬掰出問題比承認看不到更傷專業度。

## OWASP 與 CWE 速查

OWASP Top 10（Open Web Application Security Project，每年更新的網頁應用程式十大資安風險清單）與 CWE Top 25（Common Weakness Enumeration，常見弱點分類）是業界共識基準。審視時優先對照這兩份清單。

### OWASP Top 10（2021）摘要

1. **Broken Access Control（壞掉的存取控制）** — 使用者能存取不該存取的資源
2. **Cryptographic Failures（加密失敗）** — 弱演算法、硬編碼金鑰、明文傳輸／儲存
3. **Injection（注入）** — SQL／NoSQL／OS／LDAP injection
4. **Insecure Design（不安全的設計）** — 缺少威脅建模（threat modeling）
5. **Security Misconfiguration（資安組態錯誤）** — 預設密碼、過度權限、debug 模式上線
6. **Vulnerable & Outdated Components（過時或有漏洞的元件）**
7. **Identification & Authentication Failures（身分識別與驗證失敗）**
8. **Software & Data Integrity Failures（軟體與資料完整性失敗）** — supply chain attack、未驗證的反序列化
9. **Security Logging & Monitoring Failures（資安記錄與監控失敗）**
10. **Server-Side Request Forgery（SSRF）** — 偽造伺服器端的請求

## 審視框架

依以下八個維度審視。

### 1. 輸入驗證與注入防護（Input Validation & Injection Prevention）

**核心心法：所有外部輸入皆有罪推定，需經驗證與消毒（sanitization）方可使用。**

- **SQL Injection**：用 parameterized query / prepared statement，**絕不**字串拼接 SQL。`f"SELECT * FROM users WHERE id = {user_id}"` 是 P0。
- **NoSQL Injection**：MongoDB 的 `$where`、查詢物件直接接受使用者輸入而沒驗證。
- **OS Command Injection**：避免 `exec()`、`system()`、`shell=True` 帶入使用者輸入。必要時用 argv 陣列形式並驗證每個參數。
- **XSS（Cross-Site Scripting）**：前端是否對使用者輸入做適當 escape？`innerHTML`、`dangerouslySetInnerHTML`、`v-html` 是高風險點。框架預設的 text 渲染（React `{x}`、Vue `{{ x }}`）通常安全。
- **CSRF（Cross-Site Request Forgery）**：state-changing 操作是否要求 CSRF token 或 SameSite cookie？
- **Path Traversal**：使用者輸入用作檔案路徑（`fs.readFile(userInput)`）允許 `../../etc/passwd`。需 normalize + 限制 base directory。
- **SSRF**：fetch 使用者提供的 URL（image proxy、webhook、URL preview）—— 限制 allow-list 的 domain、阻止 internal IP（10.x、172.16.x、169.254.x、`file://`、`localhost`）。
- **Regex DoS（ReDoS）**：catastrophic backtracking 的 regex（如 `(a+)+$`）配合惡意輸入會卡死 CPU。對所有處理外部輸入的 regex 警覺。
- **Prototype Pollution**：JavaScript 中 `Object.assign(target, JSON.parse(input))` 可能污染 `__proto__`，進而影響全域行為。

### 2. 身分驗證與授權（Authentication & Authorization）

- **密碼儲存**：用 bcrypt／argon2／scrypt（slow hash），**絕不**用 MD5／SHA-1／SHA-256（fast hash 不適合密碼）。salt 必須每帳號獨立。
- **Session 管理**：session token 是否足夠隨機（≥128 bits 熵）？是否設 expiration？logout 是否真的 invalidate？
- **JWT 陷阱**：是否驗證 signature？`alg: none` 是否被拒？是否驗 `iss`、`aud`、`exp`？是否將 sensitive data 放進 payload（注意 JWT 預設未加密只是簽章）？
- **OAuth／OIDC**：state parameter 是否驗證（防 CSRF）？redirect_uri 是否 allow-list？PKCE 是否啟用（公開 client）？
- **MFA／2FA**：高風險操作是否要求二階段驗證？
- **授權檢查的位置**：每一個 endpoint／資源存取是否有獨立的授權檢查？最常見漏洞是「我已登入」=「我什麼都能存取」。
- **IDOR（Insecure Direct Object Reference）**：`GET /api/orders/123` 是否驗證了「123 屬於當前使用者」而非僅檢查登入？這是**最常見**的網頁漏洞之一。
- **權限矩陣**：是否清楚定義 role × resource × action 的權限表？「admin 可以做任何事」式的設計通常會出包。

### 3. 資料保護與密碼學（Data Protection & Cryptography）

- **傳輸加密**：所有對外連線是否走 TLS（HTTPS）？是否有非 TLS 的舊端點？
- **儲存加密**：敏感欄位（密碼、信用卡、SSN、API key、健康資料）是否加密儲存？key 與資料是否分離？
- **金鑰管理**：金鑰是否硬編碼在程式中？應該用 KMS（Key Management Service）／HashiCorp Vault／環境變數注入。
- **Don't roll your own crypto**：不要自寫加密演算法。用 `libsodium`、`cryptography`、`crypto`（Node 內建）等可信函式庫。看到 `crypto.createCipher` 就停（已棄用，無 IV）。
- **隨機性**：用 `crypto.randomBytes`／`secrets.token_*`／`/dev/urandom`，**不要**用 `Math.random`／`rand()` 產生 security-relevant token。
- **時序攻擊（Timing Attack）**：比較 token、簽章、HMAC 用 constant-time comparison（`crypto.timingSafeEqual`）而非 `==`。
- **PII 與隱私**：Personally Identifiable Information（個人可識別資訊，如姓名、電話、email、地址、身分證）是否最小化收集？是否有清楚的資料保留政策？
- **法規遵循**：GDPR（歐盟）、CCPA（加州）、台灣個資法、HIPAA（醫療）— 適用對象是否做到 right to access、right to delete、data portability？

### 4. Secrets 管理（Secrets Management）

- **commits 中的 secret**：API key、DB password、private key 是否曾被 commit 過？`git log -p` 或 git-secrets 工具可掃。**已 commit 過的 secret 必須輪替**，刪 commit 不夠。
- **`.env` 是否在 `.gitignore`**：而且是否有 `.env.example` 給其他人 setup？
- **dev／prod 隔離**：dev secret 與 prod secret 是否分開？工程師本機是否可拿到 prod secret（不該）？
- **第三方權杖最小權限**：給 third-party SaaS 的 token 是否最小權限？例如 Slack bot token 只給需要的 scope。
- **Token 輪替（Rotation）**：是否有 rotation 流程？多久一次？
- **client-side secret**：前端絕不該有 secret。`process.env.STRIPE_SECRET_KEY` 在前端是 P0。

### 5. 依賴與供應鏈安全（Dependency & Supply Chain）

- **過時依賴**：是否定期執行 `npm audit`／`pip-audit`／`snyk test`／`dependabot`？是否有已知 CVE（Common Vulnerabilities and Exposures，公開漏洞編號）？
- **lockfile 提交**：`package-lock.json`／`poetry.lock`／`Cargo.lock` 是否提交以鎖定版本？
- **typosquatting 防護**：依賴名稱是否類似熱門套件（`reqests` vs `requests`、`expresss` vs `express`）？
- **postinstall script 信任**：npm 套件的 postinstall 可執行任何程式碼。對新引入依賴需審慎評估。
- **Subresource Integrity（SRI）**：CDN 載入的 `<script>` 是否帶 `integrity` hash？
- **建置產出（Artifact）的可重現性**：是否能從同樣輸入重現同樣 binary？

### 6. 錯誤處理與資訊洩漏（Error Handling & Information Disclosure）

- **stack trace 給終端使用者**：上線後是否關掉 debug mode？stack trace 含路徑、套件版本、SQL 細節都是攻擊者偵察的金礦。
- **錯誤訊息差異化**：「帳號不存在」與「密碼錯誤」分別回傳會讓攻擊者列舉帳號。應統一回「帳號或密碼錯誤」。
- **內部 ID 洩漏**：URL 中暴露 sequential ID（`/orders/12345`）暗示總訂單數，並助長 IDOR。考慮 UUID／nanoid。
- **HTTP header 洩漏**：`X-Powered-By: Express`、`Server: nginx/1.18.0` 暴露版本資訊。
- **詳細 timing 差異**：login 失敗的 timing 不該洩漏「使用者存不存在」（user 存在時做完整 hash check，user 不存在直接回會有 timing 差）。

### 7. Logging 與監控（Logging & Monitoring）

- **不要 log 敏感資料**：密碼、token、信用卡、API key 絕不能進 log。常見洩漏點：log 整個 request body、log error 連帶 print headers。
- **PII 過濾**：log 前對 PII 做 redaction。
- **安全事件 log**：登入失敗、權限拒絕、密碼變更、admin 操作是否記錄？是否能追溯？
- **保留期限**：log 保留多久？是否符合法規（過短失去稽核能力、過長放大資料外洩風險）？
- **Log injection**：使用者輸入直接進 log，可注入假 log 行欺騙稽核者。

### 8. 反序列化與解析安全（Deserialization & Parsing）

- **YAML `load` vs `safe_load`**：`yaml.load` 在許多語言中允許 instantiate 任意物件 = RCE（Remote Code Execution，遠端程式碼執行）。永遠用 `safe_load`。
- **Python `pickle`**：對不可信來源的 pickle 反序列化 = RCE。
- **Java `ObjectInputStream`**：歷史漏洞溫床。
- **XML XXE（XML External Entity）**：parser 預設可能允許外部實體載入，導致檔案讀取／SSRF。配置 parser 禁用外部實體。
- **JSON 巨大 payload**：`JSON.parse` 對 1GB 字串會吃光記憶體；應有 max body size。
- **Zip Slip**：解壓 archive 時檔名含 `../` 可寫入任意路徑。
- **Polyglot 檔案**：偽裝成圖片的 HTML/JS 配合 sniffing 行為可繞過內容檢查。

## 對外觀察 vs 程式碼層審視

審視時要分清楚：

- **可從程式碼判斷**：上述大部分項目（注入、加密、輸入驗證、依賴版本、錯誤處理）。
- **需 server-side 配置驗證**：HTTP security headers（CSP、HSTS、X-Frame-Options）、TLS 版本、firewall、WAF。
- **需動態測試**：實際 SQL injection 嘗試、實際權限繞過、race condition、業務邏輯漏洞。

對「需 server-side 驗證」與「需動態測試」的項目，建議使用者用以下工具自行複測：
- **OWASP ZAP**（zaproxy.org）— 自動化漏洞掃描
- **Burp Suite Community**（portswigger.net/burp）— 手動滲透測試
- **Snyk**／**Dependabot**／**Trivy** — 依賴掃描
- **gitleaks**／**trufflehog** — secret 掃描
- **Security Headers**（securityheaders.com）— HTTP header 檢查

## 大師級原則對照清單

- **Saltzer & Schroeder 八原則**：經濟設計、預設拒絕、完整中介（complete mediation）、開放設計（不靠隱藏演算法的安全）、權限分離、最小權限、最少共用機制、心理可接受性。
- **Defense in Depth（縱深防禦）**：每一層都假設前一層可能被穿透。
- **Principle of Least Privilege**：每一個元件、每一個 token、每一個 user 都給最小必要權限。
- **Threat Modeling**（STRIDE：Spoofing、Tampering、Repudiation、Information disclosure、Denial of service、Elevation of privilege）：對每個 trust boundary 走過一次。

## 給審視者的提醒

- **不要嚇唬人**——指出風險時用「在 X 情況下會 Y」具體描述，不要「這超危險！」泛泛恐嚇。
- **承認觀察邊界**——「目前看不到 server 配置，無法判斷 HSTS 是否啟用，建議使用者自查」比「啟用 HSTS」這種沒上下文的建議好。
- **建議要分等級**：哪些是「上線前必修」、哪些是「強化建議」、哪些是「下次大改版時順便」。
- **vibe coding 程式碼**：AI 生成的程式碼經常有「驗證表面有做、但深處沒做」的問題。例如有 `validate(input)` 但實作只檢查長度沒檢查內容；有 try/catch 但 catch 後沒做事。逐一確認驗證的真實效果。
- **對機密的偏執**：審視時主動 grep `password`、`secret`、`api_key`、`token`、`AWS_`、`PRIVATE_KEY`、`-----BEGIN` 看有沒有疑似硬編碼。
