# 正確性與執行效能審視指引

本檔指導 Claude 如何以世界頂尖工程師（如 John Carmack、Jeff Dean）的眼光審視程式的**正確性**與**執行效能**。順序很重要：**先正確，再效能**。一個算得快但答錯的程式毫無價值。

## 審視框架

依以下七個維度逐一評估，每個維度至少給出一個具體觀察。

### 1. 正確性核心（Correctness Core）

任何效能討論之前，先回答：「這段程式在所有合理輸入下都會給出正確答案嗎？」

- **邊界條件（Edge Cases）**：空輸入、單一元素、極大輸入、Unicode／emoji、null／undefined、零、負數、極大值（`Number.MAX_SAFE_INTEGER`、`INT_MAX` 溢位）、極小值、空白字元、NaN、Infinity、時區邊界、閏年、閏秒、夏令時切換。逐一在心中跑過。
- **錯誤處理路徑（Error Paths）**：每一個可能失敗的操作（網路、檔案、parse、計算）是否被處理？被吞掉的例外是定時炸彈。`try/except` 後直接 `pass` 或只 `console.error` 後繼續執行，幾乎都是 P0。
- **不變量（Invariants）**：函式宣稱在執行前後維持哪些不變量？檢查是否真的維持。例如：「這個 list 永遠保持排序」「user 物件永遠有 email」「balance 永遠 >= 0」。
- **競態條件（Race Conditions）**：有共享狀態的併發程式中，每一個 read-modify-write 序列是否有適當的 lock 或原子操作？最常見的 bug：counter 用 `count = count + 1` 而非 `count.increment()` 或 atomic CAS。
- **TOCTOU**：Time-Of-Check to Time-Of-Use（檢查時與使用時之間有時間差，期間狀態可能改變）。例如先 `if file.exists():` 再 `open(file)`——中間檔案可能被刪。
- **整數溢位／精度**：JavaScript 的 `Number` 在 2^53 以上開始失準（`Number.MAX_SAFE_INTEGER`）；金額用 float 計算（`0.1 + 0.2 !== 0.3`）；除法後沒處理小數位。

**參考框架**：Tony Hoare《Hints on Programming Language Design》、John Ousterhout《A Philosophy of Software Design》第 7 章「Different Layer Different Abstraction」。

### 2. 演算法複雜度（Algorithmic Complexity）

- **Big-O 分析（演算法時間複雜度的數學標記法）**：每一個迴圈、遞迴、巢狀資料結構操作是 O(?)？最容易出問題的是「外層 list、內層 list.includes」這類 O(n²) 的不知不覺退化。
- **資料結構選擇**：用 array 做頻繁 lookup（O(n)）是常見錯誤，改 Map / Set 變 O(1)。`Linus 名言：Bad programmers worry about the code. Good programmers worry about data structures and their relationships.`
- **N+1 query problem**：每處理一筆主資料就觸發一次子查詢，累積成上百次資料庫 round-trip（往返）的反模式。在 ORM（物件關聯映射框架，如 Django ORM、Sequelize、Prisma）中尤其常見。改用 eager loading（一次預先載入關聯）或 batch query。
- **不必要的工作（Unnecessary Work）**：在迴圈內做 invariant 計算（每次都呼叫一樣參數的純函式）、重複 parse 同一個 JSON、每次呼叫都 sort 已排序的 list。
- **演算法選擇**：對於正在審視的問題，是否選了已知最佳演算法？線性掃排序好的資料而不用 binary search、用 bubble sort 排序大量資料、用 string concatenation 在迴圈裡組長字串（在某些語言是 O(n²)）。

### 3. 效能熱點（Performance Hot Paths）

- **真正的瓶頸是哪裡？** Carmack 第一原則：**先量測，再優化**。但審視時你看不到 profiler，所以要指出「這段最值得 profile」。通常是：迴圈內的 IO、序列化／反序列化、網路呼叫、加密、regex 編譯。
- **記憶體配置（Memory Allocation）**：在熱迴圈裡 `new` / `malloc` / 建 array／concat string 都是常見效能殺手。常用解法：物件池（object pool）、buffer 重用、預分配。
- **快取與 memoization**：把昂貴函式的結果快取起來避免重算的技巧。注意快取的 invalidation（失效時機）——快取失效是電腦科學兩大難題之一。
- **批次處理（Batching）**：100 個 1ms 的 API 呼叫可能比 1 個 50ms 的批次呼叫慢 50 倍。能 batch 的不要逐筆。
- **延遲計算（Lazy Evaluation）**：對只在某些分支才用到的昂貴計算，是否延後到真的要用時？JavaScript 的 getter、Python 的 generator、SQL 的 `LIMIT` 都是工具。
- **指令的 cache locality（CPU 快取局部性）**：在 Rust／C++／Go 等貼近硬體的場景中，linked list 的 cache miss 可能讓它比 array 慢 100 倍——即使 Big-O 一樣。

### 4. 並行與非同步正確性（Concurrency & Async Correctness）

- **async/await 的陷阱**：JavaScript／Python 中常見「忘記 await」（promise 沒被等待，錯誤被靜悄悄吞掉）、「在 forEach 裡 await」（forEach 不等待，併發失控）。
- **共享可變狀態**：兩個 goroutine／thread 同時改一個 map 而沒上鎖，幾乎一定是 P0。
- **背壓（Backpressure）**：生產者快過消費者時，記憶體會無限堆積。Stream 處理一定要檢查 backpressure 機制。
- **Deadlock & Livelock**：兩個 lock 以不同順序被取得；有時是 lock 自己，有時是 DB transaction 鎖住自己等待自己。
- **取消與超時（Cancellation & Timeout）**：每一個外部呼叫是否有 timeout？沒有 timeout 的 `fetch()` 在使用者網路掛掉時會吊死整個 request。Go 用 `context.Context`、Node 用 `AbortController`、Python 用 `asyncio.wait_for`。

### 5. 資源管理（Resource Management）

- **檔案、socket、DB 連線**：是否確實關閉？未 close 的 file handle 在長時間運行的 service 中會耗光 file descriptor。Python 用 `with`、JavaScript 用 try/finally 或 `using`、Java 用 try-with-resources、Go 用 `defer`。
- **連線池（Connection Pool）**：每次請求都建新的 DB 連線是大忌；應使用連線池並設定合理的 max size。
- **記憶體洩漏**：JavaScript 中 closure 抓住大物件、event listener 沒移除、setInterval 沒 clear 都會洩漏。Python／Go 雖有 GC 但也會因為 cyclic reference 或 goroutine 卡住而洩漏。

### 6. I/O 與序列化（I/O & Serialization）

- **同步 I/O 在熱路徑**：`fs.readFileSync` 在 web request handler 裡會卡住 event loop——Node.js 圈最常見的效能屠夫。
- **過大的 payload**：API 回傳完整 user 物件但前端只用 name 和 avatar——浪費頻寬與序列化時間。考慮 GraphQL 或在 REST 加 `?fields=` 過濾。
- **JSON 解析在迴圈裡**：尤其是同一個 schema 的 JSON 重複 parse，可考慮用 schema-aware 的高速 parser（如 simdjson、Pydantic v2 的 Rust core）。
- **壓縮**：服務端有沒有開 gzip／brotli？對 text-heavy API 影響可達 5–10x。

### 7. 大規模考量（Scaling Considerations）

審視時要把「現在 1k user vs 未來 1M user」的對比放在心裡：

- **無狀態（Statelessness）**：app server 是否真的無狀態（不依賴 in-memory state）？依賴 in-process cache 的設計在水平擴展時會失敗。
- **資料庫成為瓶頸**：是否所有路徑最終都打 primary DB？read replica（讀取副本）有沒有用上？hot row（總是被更新的同一筆 row）會成為單點瓶頸。
- **冷啟動（Cold Start）**：serverless function 第一次呼叫的延遲；做大量 import 與初始化會在每次冷啟動都付一次代價。
- **重試風暴（Retry Storm）**：依賴的 service 一掛掉，所有 client 同步重試會把它打得永遠起不來。需 exponential backoff（指數退避）+ jitter（隨機抖動）+ circuit breaker（斷路器，連續失敗後直接拒絕請求一段時間）。

## 大師級原則對照清單

審視時同時對照：

- **Knuth**：「Premature optimization is the root of all evil—但前提是已先量測」。**完整版**經常被斷章取義：他真正的意思是「在非熱點上做小幅優化」，不是「不要管效能」。
- **Carmack**：「明顯的程式碼比聰明的程式碼好；好的資料結構勝過花俏演算法」。
- **Linus**：「If you have the right data structures, the algorithms will mostly be obvious」。
- **Hoare**：「There are two ways of constructing a software design: One way is to make it so simple that there are obviously no deficiencies, and the other way is to make it so complicated that there are no obvious deficiencies.」
- **Brendan Gregg（USE method）**：對每個資源檢查 Utilization、Saturation、Errors。

## 常見反模式（Anti-patterns）

以下是各語言／生態圈常見的正確性與效能問題，可直接對照：

- **Promise.all 忘了錯誤處理**：一個 promise 失敗會讓全部失敗，且其他 promise 結果遺失。需要 `Promise.allSettled` 或個別 catch。
- **`for...in` 用在 array**：JavaScript 的 `for...in` 會遍歷可列舉屬性（含 prototype），不該用在陣列。
- **Python 預設參數可變**（`def foo(x=[])`）：所有呼叫共用同一個 list，bug 滿天飛。
- **Java 的 `==` 比較字串**：比較 reference 而非內容，要用 `.equals()`。
- **Go 的 `for ... range` 變數重用**：閉包抓到的是同一個變數，迴圈結束後值都是最後一個（Go 1.22 前）。
- **SQL 用字串拼接帶入參數**：既是效能問題（query plan cache 失效），也是安全性問題（SQL injection）。
- **資料庫事務裡發 HTTP**：transaction 在 HTTP 來回時持續 hold lock，連帶其他 query 全部塞車。

## 給審視者的提醒

- **量測前的效能斷言要保守**：「這裡可能有效能問題」優於「這裡有效能問題」，除非你能粗略估算。給數字時用「約」「預估」。
- **正確性問題優先於效能** ——一個算得很快的錯答案毫無價值。先把所有正確性問題列清楚，再進效能。
- **承認 trade-off**：cache 加快讀取但讓資料一致性變難；批次提高 throughput 但增加單筆 latency。每一個建議都要明說取捨。
