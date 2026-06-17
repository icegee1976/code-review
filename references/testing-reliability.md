# 測試、可觀測性與可靠性審視指引

本檔指導 Claude 審視程式的「能否安心改、能否安心上線、上線後能否看見發生什麼」。在現代軟體工程中，這個面向比「程式有沒有 bug」更能決定團隊推進速度。**沒測試的程式碼不是 stable，只是不曾被改動過**——一改就壞。

## 審視框架

依以下七個維度審視。

### 1. 測試覆蓋的廣度與深度（Test Coverage）

不只看數字，要看**測什麼、怎麼測**：

- **測試金字塔（Test Pyramid）**：unit test 多、integration test 中等、end-to-end（E2E）少。倒金字塔（大量 E2E、少量 unit）通常代表測試慢、難維護、CI 經常 flaky（時好時壞）。
- **覆蓋率數字陷阱**：90% line coverage 不等於 90% 行為覆蓋。一個只跑過函式但沒檢查回傳值的測試「有 coverage 沒 assertion」。看 branch coverage 比 line coverage 更有意義。
- **happy path vs 邊界**：每個函式是否有測試 null／空輸入／極大輸入／錯誤情境？AI 生成的測試最容易只測 happy path。
- **關鍵路徑優先**：付款、登入、核心業務邏輯、資料寫入是「測試 ROI 最高」的地方；UI animation 細節 ROI 較低。
- **測試命名**：`test_user_creation()` 不夠好；`test_create_user_with_duplicate_email_returns_409()` 才達標。命名應描述「在什麼條件下、應該發生什麼」。

### 2. 測試品質（Test Quality）

爛測試比沒測試更糟——它們會在重構時阻礙你，且製造「綠燈幻覺」。

- **每個測試只測一件事**：一個 test function 跑完應該能說「我驗證了 X」一句話。一個測試裡 assert 10 件不相關的事，第一個 assert 失敗後其餘看不到結果。
- **AAA 結構**：Arrange、Act、Assert（準備、執行、斷言）。三個區塊清楚分隔，閱讀時眼睛知道往哪看。
- **無共享可變狀態**：測試之間不應共用可變狀態。一個測試的執行不應影響另一個。`beforeEach` reset、tear down DB、資料庫 transaction rollback 都是工具。
- **無神祕等待（No Magic Sleep）**：`sleep(2000)` 是 flaky test 的主要來源。改用顯式同步（poll、condition variable、event）。
- **避免測試 implementation detail**：測「這個函式有呼叫 mock object 三次」比測「最終結果是 X」脆弱。重構時 implementation 變了，但行為沒變，測試卻壞。
- **Test smell**：超長 setup、複雜的 mock chain、隨機 `if` 在測試裡、`try/catch` 裡 silently 失敗、`expect(true).toBe(true)`——通通是壞味道。
- **測試 fixture 與 factory**：複雜物件創建是否有共用 factory（如 `factory_boy`、`fishery`、`testing-library`）？避免每個測試 setup 都長得不一樣。
- **快照測試（Snapshot Testing）**：謹慎使用。每次 UI 改動就 update snapshot 等於沒測試。

### 3. 可測試性（Testability）

可測試性是**設計品質**的代理指標：難測的程式幾乎都有設計問題。

- **依賴注入**：時鐘、隨機、network、IO、DB 是否能被 mock／替換？硬編碼 `Date.now()`、`Math.random()`、`fetch()` 在業務邏輯中等於不可測。
- **純函式優先**：無副作用、相同輸入相同輸出的純函式最好測。盡量把業務邏輯抽成純函式，IO 留在外殼。
- **避免靜態 / global state**：`UserService.getInstance()`（singleton）讓測試難以隔離。
- **避免超大 setup**：要測一個函式得先建 50 個假 user、3 個假 order、2 個假 product——通常代表函式耦合太多。
- **時間相關邏輯的可控性**：用 fake timer（Jest `useFakeTimers`、Sinon、freezegun）測試 timeout、debounce、cron。
- **隨機相關邏輯**：注入 RNG（亂數產生器）允許測試 deterministic（決定性的，每次跑結果一樣）。

### 4. 屬性測試與模糊測試（Property-based & Fuzz Testing）

對需要高可靠性的核心邏輯，傳統 example-based 測試不夠：

- **Property-based testing**：給 invariant，框架幫你產生大量輸入。例如 `reverse(reverse(x)) === x`、`sort(x).length === x.length`。工具：Hypothesis（Python）、fast-check（JS）、QuickCheck（Haskell）。
- **Fuzz testing**：給 parser／decoder／處理外部資料的程式塞隨機輸入找 crash。Go 1.18+ 內建 `go test -fuzz`、AFL／libFuzzer 適用 C/C++、jazzer 適用 Java／JVM。
- **Mutation testing**：自動修改程式碼（mutation）看測試會不會抓到。如果測試對 mutation 沒反應，代表測試弱。工具：Stryker、mutmut。

### 5. 錯誤處理與容錯（Error Handling & Fault Tolerance）

- **錯誤處理一致性**：用 throw／回 Result／回 [err, value] tuple／callback `(err, data)` 哪一種？混用會讓呼叫端不知如何接。**整個 codebase 應一致**。
- **不要吞錯誤**：`try/catch (e) { /* nothing */ }` 是地雷。至少 log，最好 rethrow 或用領域錯誤包裝。
- **錯誤類型化**：`throw new Error('something')` 太粗。應該有 domain-specific error class（`PaymentDeclinedError`、`UserNotFoundError`），呼叫端能區分處理。
- **重試策略（Retry）**：哪些操作可重試？只有 idempotent（冪等，多次執行結果相同）操作可安全重試。重試需 exponential backoff（指數退避，重試間隔逐漸加大）+ jitter（隨機抖動，避免所有 client 同步重試）+ 上限。
- **斷路器（Circuit Breaker）**：依賴服務連續失敗時，暫時跳過呼叫直接回 fallback，給依賴喘息空間。
- **超時（Timeout）**：每個外部呼叫都該有 timeout。沒設 timeout 的呼叫等於可能永遠 hang。
- **graceful degradation**：依賴掛了能不能降級服務（例如 cache miss 時回較舊版本而非掛掉）？
- **graceful shutdown**：收到 SIGTERM 時是否完成 in-flight requests 才退出？K8s rolling deploy 的關鍵。

### 6. 可觀測性（Observability）— Three Pillars

**Logs、Metrics、Traces** 是現代分散式系統的三大支柱。

- **Structured Logging**：log 是 JSON／key-value，欄位固定（`level`、`timestamp`、`request_id`、`user_id`、`event`），方便聚合查詢。`console.log("user X did Y at " + ...)` 自由文字 log 在大規模查詢上幾乎無用。
- **Log level 紀律**：DEBUG（開發）／INFO（業務事件）／WARN（可疑但可恢復）／ERROR（需要關注的失敗）／FATAL（即將崩潰）。Production log 等級通常設 INFO 以上。
- **不要 log 過多**：log 是有成本的（CPU、磁碟、第三方 SaaS 收費）。每筆 request 一行核心 log 通常夠；不要每進一個函式就 log。
- **Metrics**：counter（計次）、gauge（瞬時值）、histogram（分布）。RED method（Rate、Errors、Duration）涵蓋 service 監控；USE method（Utilization、Saturation、Errors）涵蓋資源監控。
- **Distributed Tracing**：跨 service 的 request flow 是否能追？OpenTelemetry 是業界標準。trace ID 是否從 entry 一路傳到 DB？
- **可關聯性（Correlation）**：log line、metric event、trace span 之間是否有共同 ID 可串起來（通常是 request_id 或 trace_id）？
- **告警設計**：alert 是否 actionable（收到能採取行動）？noisy alert 會讓人類麻木。symptom-based 比 cause-based 好（「P99 latency > 2s」優於「DB CPU > 80%」）。
- **SLO（Service Level Objective）／SLI（Service Level Indicator）**：是否定義了「成功的服務長什麼樣子」？例如「99.9% 的 request 在 200ms 內回應」。
- **錯誤預算（Error Budget）**：基於 SLO 計算可接受的失敗量，作為「該求穩還是該推新功能」的決策依據。

### 7. 部署與發布（Deployment & Release）

- **CI／CD pipeline**：每次 commit 是否跑 lint、test、build、security scan？
- **環境一致性**：dev / staging / prod 是否相同 image？環境差異越大，「在我電腦會跑」的問題越嚴重。
- **資料庫 migration 策略**：是否能 zero-downtime 部署？schema change 與 code change 是否能分階段（先加欄位、再 deploy 用新欄位的 code、最後刪舊欄位）？
- **特性旗標（Feature Flags）**：高風險變更是否能 progressive rollout（先 1% → 10% → 100%）？是否能即時關閉？
- **金絲雀部署（Canary Deployment）**：新版本先給少量流量，看 metrics 正常再全部切換。
- **回滾能力（Rollback）**：壞了能多快回到上一版？
- **健康檢查（Health Check）**：`/healthz`、`/readyz` 端點是否區分 liveness（程序還活著）vs readiness（準備好接 traffic）？

## 大師級原則對照清單

- **Google SRE Book**：SLO、error budget、blameless postmortem、toil reduction。
- **Kent Beck《Test-Driven Development》**：red-green-refactor 不是教條，但「先寫測試」會強迫你思考介面。
- **Martin Fowler《Patterns of Enterprise Application Architecture》**：對 testable design 的貢獻深遠。
- **Charity Majors〈Observability〉**：observability 不只是有 dashboard，而是能 debug 你「沒預期過」的問題。
- **Nora Jones / Casey Rosenthal《Chaos Engineering》**：主動注入故障驗證系統韌性。

## 常見反模式

- **flaky test**：時好時壞的測試。比沒測試還糟，因為它腐蝕對 CI 的信任。常見原因：時序依賴、共享狀態、外部依賴未 mock。
- **commented-out test**：被 skip 或註解掉的測試是死掉的測試。要嘛修好要嘛刪掉。
- **無 assertion 的測試**：只 call 函式不檢查結果。
- **mock 一切**：把所有東西 mock 後測試變成在驗證 mock 設定，沒驗證真實行為。
- **整合測試打 prod DB**：測試應用獨立 DB（test container、in-memory SQLite）。
- **「我們之後會補測試」**：六個月後永遠不會補。
- **無法 reproduce 的 bug 報告**：沒有 log／trace／metric 就找不到原因。
- **「在我電腦會跑」**：依賴本機環境差異而非 reproducible build。

## 給審視者的提醒

- **不要要求「100% coverage」**——這會讓人寫垃圾測試湊數。改要求「關鍵路徑必測 + 邊界必測 + 已知 bug 必有 regression test」。
- **針對 vibe coding 程式碼**：AI 寫的測試常見「測試了 mock 而非真實邏輯」「只測 happy path」「assertion 太弱（`expect(result).toBeTruthy()` 而沒檢查具體內容）」。逐一審視。
- **Observability 的審視要連結成本**——log 全開、trace 全採樣會花錢。建議要分等級：core path 全採樣、其他 sample。
- **測試品質比測試數量重要 10 倍**——一個寫得好的關鍵路徑測試，勝過 100 個只跑沒驗的弱測試。
- **承認看不到 production**：審視時你看不到 prod metrics、incident history、on-call burden。給的建議要說明假設（「假設這是 user-facing service，建議加 SLO」）。
