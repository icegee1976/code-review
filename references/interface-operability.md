# 介面與操作性審視指引（API／CLI／UI／Library）

本檔指導 Claude 審視程式碼的「介面層」——即外部使用者（人類或程式）與這份程式互動的接觸面。**好介面讓使用者掉進成功之坑（pit of success），壞介面到處是地雷（pit of failure）**。

審視前先確認介面類型，每種類型適用的維度略有不同：

- **Library／SDK 公開 API**：適用 §1、§2、§3、§7
- **HTTP REST／GraphQL／gRPC API**：適用 §1、§4、§7
- **CLI 工具**：適用 §1、§5、§7
- **GUI／前端 UI**：適用 §1、§6、§7
- **內部模組介面**：適用 §1、§2

## 審視框架

### 1. 介面通用原則（Universal Interface Principles）

無論是哪種介面，以下原則普世適用：

- **Principle of Least Surprise（最少驚訝原則）**：介面行為應符合使用者基於既有知識的合理預期。`length` 不該觸發網路請求；`save()` 不該回傳 `void` 而後台執行（讓人不知道何時 commit）。
- **Hyrum's Law**：「With a sufficient number of users of an API, all observable behaviors of your system will be depended on by somebody.」凡是能被觀察的行為都會被依賴——所以介面要刻意設計 contract，不要讓 implementation detail 洩漏。
- **完整性 vs 一致性**：寧可一致地少做一些事（5 個 well-designed 端點），也不要不一致地涵蓋更多（30 個風格各異的端點）。
- **錯誤訊息是介面的一部分**：使用者第一次出錯時看到的訊息，決定他對這個工具的觀感。錯誤訊息應該說明：發生了什麼、可能的原因、建議的下一步。
- **預設值的選擇**：80% 使用者用預設值就能達成目標。預設值就是真正的介面。
- **可發現性（Discoverability）**：使用者能不能光靠 IDE autocomplete／`--help`／GraphQL introspection／OpenAPI 找到他要的功能？

### 2. Library / SDK API 設計

- **單一進入點**：是否有清楚的「從這裡開始」？例如 `import stripe` 後 `stripe.charges.create(...)` 一目了然。
- **Builder / Fluent vs Plain Function**：複雜配置適合 builder（`new QueryBuilder().where(...).limit(10).build()`），簡單操作不要硬包裝。
- **必填 vs 選填參數**：必填用位置參數或 required object key；選填用 options object 並提供合理預設。
- **回傳值的可發現性**：回傳的 object 是否帶有 type information 讓 IDE 提示？回傳 `any` 的 SDK 等於沒寫 type。
- **錯誤類型**：是否有 dedicated error type（`stripe.AuthenticationError` vs 一般 `Error`）讓呼叫端能 catch 特定錯誤？
- **同步 vs 非同步**：選擇要一致——一個 SDK 內所有 IO 操作要嘛全 sync 要嘛全 async，不要混。
- **批次 API**：常見操作是否提供批次版本（`createUsers([...])`）避免 N 次呼叫？
- **不要洩漏 implementation detail**：SDK 內部用 axios，不該讓使用者看到 axios 物件；用 EventEmitter 不該讓使用者必須記得 remove listener 否則洩漏。
- **版本演進**：是否清楚標示 stable / experimental？是否有 changelog？
- **無聲修改的禁忌**：minor version 不該破壞 API。Semver 精神是合約。

### 3. 函式介面細節（Function Signatures）

- **參數順序**：固定的東西在前（subject），可變的在後（modifier）。`replace(text, oldStr, newStr)` 中 `text` 應在前。Boolean flag 通常該在最後或變成 options。
- **回傳值的設計**：成功與失敗用同一個 channel？throw 還是回 Result？對 IO 操作建議 Result/Either，對純運算 throw 也可。
- **不要 return null/undefined 表達多種意義**：「沒找到」「錯誤」「未授權」應該是不同的 return 形式或錯誤型別，不要全擠進 null。
- **避免「魔法字串」參數**：`fetchData('user', 'GET', true)` 比 `fetchUser({ withCache: true })` 難讀。
- **不變性 by default**：傳入的參數是否被 mutated？mutating 是常見驚訝來源。

### 4. HTTP API 設計（REST / GraphQL / gRPC）

- **資源化 vs 動詞化**：REST 風格用 noun + HTTP method；明顯不是 CRUD 的操作（`POST /transfers/123/refund`）反而清楚。**不要硬把所有動作塞進 CRUD**。
- **URL 命名**：複數 noun（`/users` 不是 `/user`）、kebab-case（`/user-profiles` 不是 `/userProfiles`）、避免動詞（除非真的是 action endpoint）。
- **HTTP 狀態碼正確使用**：200 / 201 / 204 / 400 / 401 / 403 / 404 / 409 / 422 / 429 / 500 / 503 各有意義。把所有錯誤都回 200 + `{ error: ... }` 是業餘做法。
- **錯誤訊息結構化**：建議使用 RFC 7807 的 Problem Details 格式（`{ type, title, status, detail, instance }`）。錯誤回傳要有 `code`（給程式判斷）+ `message`（給人看）。
- **分頁設計**：cursor-based 比 offset-based 在大量資料下穩定（offset 在資料變動時會跳行或重複）。
- **過濾、排序、欄位選擇**：是否提供 `?fields=`、`?sort=`、`?filter=` 統一 query 規範？
- **Idempotency（冪等性）**：POST 應接受 `Idempotency-Key` header 讓 client 可安全重試。
- **Rate limit 與 throttle**：是否回傳 `X-RateLimit-Remaining`、`Retry-After`？
- **CORS、auth header、content type**：基本但常被忽略。
- **API 版本化策略**：URL（`/v1/...`）、header（`Accept: application/vnd.x.v1+json`）、query string（`?version=1`）擇一並一致。
- **GraphQL 特有**：N+1 問題（DataLoader 是必備）、欄位授權細粒度、是否啟用 introspection（生產環境需評估安全性）、深度限制與複雜度限制以防 DoS。

### 5. CLI 工具設計

- **`--help` 是第一印象**：清楚分區（USAGE、COMMANDS、OPTIONS、EXAMPLES）。範例至少 3 個。
- **POSIX-style flags**：`-v` short、`--verbose` long、`--no-color` 取消預設行為。長 flag 應自我解釋。
- **退出碼（Exit Code）**：0 = 成功，非 0 = 失敗，不同失敗類型用不同數字（1 = 一般錯誤、2 = 用法錯誤、126 = 沒權限…）。
- **stdin / stdout / stderr 紀律**：log 與診斷訊息走 stderr，主要輸出走 stdout，讓使用者能 pipe。
- **彩色輸出**：彩色提升可讀性，但要尊重 `NO_COLOR` 環境變數與 `--no-color` flag，並偵測 stdout 是否為 TTY（管道輸出時自動關閉顏色）。
- **進度顯示**：長時間操作要有 progress bar 或 spinner，並在非 TTY 時自動降級為簡單文字。
- **互動性**：危險操作（`rm`、`drop`、`reset`）需確認；可用 `--yes` / `-y` 跳過。提供 `--dry-run` 預覽。
- **設定檔**：環境變數 → 設定檔 → CLI flag 的優先順序要清楚。
- **可組合性（Composability）**：遵循 UNIX 哲學「Do one thing well」並可被 pipe 串起。
- **錯誤訊息**：「`config.json: line 5, expected string but got number`」勝過「`Invalid configuration`」。

### 6. GUI / 前端 UI 程式碼

針對前端／UI 程式碼的程式層審視（視覺設計請改用 `web-design-review` skill）：

- **元件 API 設計**：props 的型別、必填與選填、預設值、controlled vs uncontrolled。
- **無障礙（A11y）**：semantic HTML、ARIA attributes、鍵盤可達、screen reader 友善。
- **可重用性**：元件耦合到特定 context 嗎？能否在另一頁直接用？
- **狀態管理**：local state、lifted state、context、global store 的選擇是否合理？避免「一切都丟 redux」或「prop drilling 到 6 層」。
- **副作用管理**：`useEffect` 的 dependency array 是否完整？effect 的 cleanup 是否正確？
- **效能**：不必要的 re-render、未 memoize 的昂貴計算、巨大 list 沒虛擬化（virtualization）。
- **錯誤邊界（Error Boundary）**：UI 中是否有 error boundary 防止整頁崩潰？
- **載入與空狀態**：是否處理 loading／empty／error／success 四種狀態，而非只寫 happy path？
- **表單**：validation 時機（onChange vs onBlur vs onSubmit）、錯誤訊息位置、無障礙 label。

### 7. 文件與範例（Documentation & Examples）

- **README 起步指引**：5 分鐘內能 install + 跑出第一個成功範例嗎？
- **API reference**：每個 public function/method 是否有描述、參數、回傳、錯誤、範例？
- **常見任務食譜（Cookbook）**：對使用者最常見的 5–10 個任務是否有「就這樣做」範例？
- **錯誤訊息搭配文件**：錯誤訊息是否能引導使用者去看 docs？例如 `Error: invalid signature. See https://docs/...#signature`。
- **changelog 與 migration guide**：版本升級時的 breaking change 是否有清楚的遷移指引？
- **內部 contributor 文件**：如何 setup dev env、執行測試、提交 PR？

## 大師級原則對照清單

- **Joshua Bloch《How to Design a Good API and Why it Matters》**：API 一旦發布就難以改變；先 prototype 多種設計再 commit。
- **Eric Raymond《The Art of UNIX Programming》**：規則 of silence、規則 of simplicity、規則 of composition。
- **Don Norman《The Design of Everyday Things》**：affordance 與 signifier 同樣適用於程式介面。

## 常見反模式

- **「god method」signature**：`process(data, options, callback, isDebug, retryCount = 3)` 一字排開 5+ 參數。
- **stringly-typed enum**：用 string literal 當枚舉但沒型別約束。
- **靜默失敗（Silent Failure）**：失敗時什麼都沒回傳，呼叫端以為成功。
- **不對稱命名**：`addUser` 但 `removePerson`、`getX` 但 `fetchY`、`open` 但沒有對稱的 `close`。
- **錯誤訊息對使用者沒幫助**：`Error: something went wrong`、`undefined is not a function`、`code 42`。
- **參數順序在相似函式間不一致**：`copyFile(src, dst)` 但 `renameFile(dst, src)`，呼叫端永遠出 bug。

## 給審視者的提醒

- **介面審視時請假裝你是初次使用者**——能在不看內部程式碼的情況下用對嗎？
- **錯誤訊息的審視要當作功能審視**——不要只挑「正常路徑」。
- **不要建議改名或改 signature 卻不提 migration 成本**——對 public API 來說，每次改名都是使用者的痛。
- **針對 vibe coding 程式碼**：AI 容易產生「介面看似漂亮但不一致」的問題（每個函式 signature 風格略有不同），審視時抽幾個對外函式並排比較。
