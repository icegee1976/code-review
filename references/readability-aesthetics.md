# 可讀性、命名與程式美感審視指引

本檔指導 Claude 審視程式碼**作為文字產品**的品質。Donald Knuth 在《Literate Programming》中說：「程式碼是寫給人看的，順便給機器執行。」可讀性差的程式碼，bug 修不完、新人帶不動、自己半年後也看不懂。

## 審視框架

依以下七個維度評估。

### 1. 命名（Naming）— 最重要的可讀性決定因素

**Phil Karlton 名言：「電腦科學只有兩件難事：cache invalidation 和 naming things。」** 命名爛，後面再多註解也救不回來。

- **準確性（Accuracy）**：名字是否準確描述這個東西做什麼／是什麼？`getData()` 是反例（什麼資料？哪來的？同步還是非同步？）；`fetchUserProfileById(userId)` 才達標。
- **長度與內容資訊比**：名字長度應與作用域成正比。迴圈索引 `i`／`j` 在 3 行內可接受；跨檔案使用的變數名 `u` / `tmp` / `data2` 是災難。
- **避免雜訊詞**：`Manager` / `Helper` / `Util` / `Handler` 這類詞名通常代表「我不知道這個東西該叫什麼」。能更具體就更具體：`UserAuthenticator` 而非 `UserManager`。
- **動詞 vs 名詞**：函式用動詞（`calculateTax`、`sendEmail`）；變數／類別用名詞（`taxRate`、`EmailDispatcher`）。布林值用 is/has/should（`isReady`、`hasPermission`）。
- **避免否定式**：`if (!isInvalid)` 比 `if (isValid)` 難讀。命名時主動避免雙重否定。
- **領域語言一致**：業務說「會員」就叫 `member` 不要叫 `user`；業務說「結帳」就叫 `checkout` 不要叫 `purchase`。
- **不要縮寫**：`usrCnt`、`tmpRslt`、`procDataFn`。除非是領域共識（如 `URL`、`HTTP`、`id`）。
- **避免類型後綴**：`userList`、`userMap`、`userArray` 把實作細節洩漏到名字裡，改實作就要改名。直接 `users` 通常更好。
- **跨層概念對齊**：UI 叫「文章」、API 叫 `post`、DB 叫 `articles`，三層名字不對應，每次 onboarding 都要解釋。

### 2. 函式品質（Function Quality）

- **長度**：超過 30 行的函式通常隱藏多個責任。Linus Torvalds 在 kernel coding style 寫過：「If you need more than 3 levels of indentation, you're screwed anyway, and should fix your program.」
- **參數數量**：超過 3 個參數通常代表應該包成 object／struct／options。布林參數尤其差（`createUser(name, email, true, false, true)` 鬼才看得懂）。
- **單一抽象層級**：一個函式裡同時出現 high-level（`calculateTax`）與 low-level（位元運算、字串拼接）操作，閱讀時要不斷上下切換思維。
- **副作用透明度**：函式名是否反映副作用？`getCurrentUser()` 看起來像 pure read，若它順便更新 cache 或寫 log，請改名 `loadAndCacheCurrentUser()` 或拆成兩個。
- **早回傳（Early Return / Guard Clauses）**：先處理錯誤情況、無效輸入、不適用情境，主流程留在最外層。比 nested if/else 好讀很多。
- **回傳值的明確性**：避免「有時回 string、有時回 null、有時回 array、有時 throw」這種多型回傳。

### 3. 控制流可讀性（Control Flow Readability）

- **巢狀深度**：超過 3 層 `if`／`for` 巢狀通常該重構。提取函式或反轉條件（guard clause）。
- **複雜布林表達式**：`if (a && (b || c) && !d)` 應該命名中間結果：`const isEligibleForRefund = a && (b || c) && !d`。
- **else 的必要性**：早回傳後 else 通常多餘。`if (!user) return null; else { ... }` 寫成 `if (!user) return null; ...` 更清爽。
- **switch / match 的窮盡性**：是否處理了所有 case？TypeScript 的 `never` 型別、Rust 的 exhaustive match、Scala 的 sealed trait 都是工具。
- **goto-like flow**：用 exception 做控制流、用 break 跳多層、用 label——能避則避。

### 4. 註解品質（Comment Quality）

- **「為什麼」優於「做什麼」**：好註解解釋意圖、決策、權衡（「這裡用 LRU 而非 LFU 是因為 access pattern 偏向時間局部性」）；爛註解重述程式碼（`// increment i by 1`）。
- **TODO / FIXME / HACK 的紀律**：TODO 應附作者或 issue 編號（`// TODO(@frank): 等 v2 API 上線後改用`）；無主的 TODO 是垃圾。
- **過時註解**：註解和程式碼說的不同件事——是常見問題，尤其是 AI 改了程式碼但沒同步註解。
- **API 文件註解**：對外函式應有 docstring 描述參數、回傳、可能的錯誤、使用範例（Rust 的 `/// ` doctest、Python 的 docstring、JSDoc 都是工具）。
- **誇張與情緒**：`// HACK: 不知道為什麼但這樣就 work，不要動！`——可愛但壞。寫清楚為什麼、何時可以改。

### 5. 程式排版美感（Code Aesthetics）

雖然 formatter 應該自動化，但仍有幾項人為決定：

- **空白行的節奏**：函式內用空白行分區（先準備、再處理、最後回傳）讓視覺結構與邏輯結構對齊。
- **變數宣告的位置**：用到時才宣告，而非全部 hoisted 到開頭。
- **import 的整潔**：分組（標準庫／第三方／專案內），按字母排序，無未使用的 import。多數 IDE 與 formatter 可自動處理。
- **長度控制**：每行 80–120 字元為宜（依專案約定）。長行通常代表表達式應拆解或變數該命名。
- **trailing whitespace、混 tab/space**：應由 formatter 與 lint 處理；若仍存在代表 CI lint 沒設好。

### 6. 資料結構表達（Data Structure Expression）

- **型別表達意圖**：用型別系統表達不變量。例如 `NonEmptyArray<User>`、`PositiveInt`、`Email`（newtype）勝過 `Array<User>` + runtime 檢查。
- **Make illegal states unrepresentable**：用 sum type / discriminated union 排除「不該存在的狀態」。例如 `type Result = { ok: true, value: T } | { ok: false, error: E }` 勝過 `{ value?: T, error?: E }`。
- **避免 boolean explosion**：5 個 boolean 旗標 = 32 種狀態，多半是無效的。改用 enum / state machine。

### 7. 一致性（Consistency）

世界級程式碼最大的特徵是**一致性**。即使某個風格不是最優，**全 codebase 一致**比「某些檔案最佳化、某些檔案隨便」好。

- **命名約定**：camelCase / snake_case / PascalCase 在語言內一致。
- **錯誤處理風格**：統一是 throw exception、回 Result type、回 [err, value] tuple、還是 callback `(err, data)`。混用會讓呼叫端不知如何接。
- **檔案組織**：是按 feature 分還是按 layer 分？一致就好。
- **格式化工具**：是否有 Prettier / Black / gofmt / rustfmt？是否在 CI 強制？

## 大師級原則對照清單

- **Knuth《Literate Programming》**：程式是寫給人看的文學作品。
- **Robert Martin《Clean Code》**：函式應該短、命名應該描述意圖、註解應該解釋為什麼。（Clean Code 有許多原則被批評過於僵化，使用時取其精神，不要照搬。）
- **Kent Beck 的「四個簡單設計原則」**：通過所有測試、揭示意圖（intention-revealing）、無重複、最少元素。
- **Linus 的 kernel coding style**：函式短、巢狀淺、命名直接、註解只在必要時出現。
- **Python 之禪（Zen of Python）**：「Readability counts.」「There should be one-- and preferably only one --obvious way to do it.」

## 常見反模式

- **單字命名**：`x`、`y`、`d`、`o` 在非數學／非簡短作用域出現。
- **缺乏 semantic 結構**：一整個 200 行函式無空行、無分區。
- **複製註解**：每個函式上方都有 `// This function does ...` 但內容是程式碼的英文翻譯。
- **死掉的 commented-out code**：`// const oldImpl = ...` 留了 6 個月。版本控制是用來幹嘛的？
- **不一致縮排**：一份檔案裡 2 spaces 和 4 spaces 混用。
- **無意義的型別斷言**：`as any`、`@ts-ignore` 滿天飛——犧牲所有型別安全。

## 給審視者的提醒

- **可讀性是主觀但有客觀指標**——行數、巢狀深度、循環複雜度（cyclomatic complexity）、函式參數數量都是可量化的代理指標。
- **不要把個人風格偏好當成原則**——「我喜歡 tabs」不是審視意見。「這個專案 mixed tabs and spaces 導致 diff 雜訊」才是。
- **找出一份檔案中的「最美段落」也指出來**——好的 code review 會肯定優秀寫法，不只挑毛病。世界級工程師看到漂亮的小函式會 explicitly 讚美一下。
