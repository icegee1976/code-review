# 架構、模組性與 Vibe Coding 可維護性審視指引

本檔指導 Claude 如何審視程式的**結構**——這段程式 6 個月後還能改嗎？新人能讀嗎？AI 寫的部分是否藏了地雷？這個面向是**程式碼長期價值的真正決定因素**：bug 可以修，慢可以調快，但結構爛要重寫整個系統。

## 審視框架

依以下九個維度評估。每個維度至少給出一個具體觀察。

### 1. 模組邊界與職責（Module Boundaries & Responsibilities）

- **單一職責原則（SRP, Single Responsibility Principle）**：每個模組／類別／函式是否只有一個改動的理由？把「處理 HTTP 解析、業務邏輯、寫資料庫、寄 email」全塞在一個 controller 裡是經典反模式。
- **John Ousterhout 的「深模組（Deep Module）」**：好模組的介面要小、實作可大（介面薄、功能強）；壞模組是介面大、實作薄（一堆 getter/setter 但沒做什麼）。**檢查每個模組的對外介面長度與內部複雜度的比例**。
- **抽象洩漏（Leaky Abstraction）**：模組對外宣稱抽象出某個概念（例如「Storage」），但呼叫端必須知道它底下是 S3／Postgres／檔案系統才能用對。
- **依賴方向（Dependency Direction）**：是否從外圍指向核心？UI 不該被 business logic 依賴；business logic 不該知道 HTTP framework；database driver 不該滲透到 use case 層。Clean Architecture／Hexagonal Architecture 的核心。

### 2. 耦合與內聚（Coupling & Cohesion）

- **耦合（Coupling）**：模組間的相依強度。理想是「高內聚、低耦合」。檢查：A 改一行需要連帶改 B、C、D 嗎？
- **隱性耦合（Implicit Coupling）**：兩個模組透過共享 global state、共享 DB schema column、共享檔名約定耦合。這種耦合最難追，因為編譯器看不到。
- **內聚（Cohesion）**：模組內的元素是否屬於一起？常見問題是「util.js」「helpers.py」這種 catch-all 檔案——名字含糊代表內聚低。
- **時序耦合（Temporal Coupling）**：必須照特定順序呼叫的 API（先 `init()` 再 `setX()` 再 `commit()`），呼叫端忘了順序就出錯。能 builder pattern 或 fluent API 包起來就包。

### 3. Vibe Coding 健康度（AI 輔助生成程式碼的常見陷阱）

當使用者表明這段程式碼是用 LLM 協助寫成（vibe coding），**特別重點審視這一節**。AI 生成的程式碼有專屬反模式：

- **幻覺式 API 呼叫（Hallucinated APIs）**：呼叫了實際上不存在的函式或屬性、import 了不存在的套件、用了某 library 早期版本的 API（已被廢棄）。**逐一驗證所有外部呼叫的真實性**。
- **混合風格與不一致**：同一個 codebase 中同時出現 `getUserById` 與 `fetch_user`；同檔案裡 `async/await` 與 `.then()` 並用；錯誤處理一下用 try/catch 一下回傳 `[err, result]` tuple。
- **過度抽象（Over-engineering）**：用 factory + abstract base class + dependency injection 包裝一個只用一次的 50 行邏輯。AI 容易在簡單問題上套教科書 pattern。
- **複製貼上式擴充**：AI 被請求加新功能時常複製整段邏輯改一兩處變數，而非抽出共用。檢查相似度高的鄰近函式。
- **只覆蓋 happy path**：邊界條件、錯誤處理、null 檢查經常缺漏。AI 生成的程式碼測試 happy path 看起來很好，邊角條件全是地雷。
- **註解和程式碼說的不同件事**：AI 生成註解後又改了程式碼但忘了同步註解；或註解只是把程式碼用英文重講一次（沒附加價值）。
- **配置 / 機密混進程式**：API key、DB connection string 直接寫死；應該是 env var 的東西被 hardcoded。
- **過時的最佳實踐**：用 `var` 而非 `const/let`；用 `componentWillMount`；用 `axios` 但專案其他地方用 `fetch`。AI 訓練資料含過時內容。
- **錯誤的依賴選擇**：引入過大的 library 處理小問題（用 lodash 只為了 `_.isEmpty`、用 moment.js 只為了格式化日期），增加打包體積與安全風險。
- **沒考慮專案約定**：忽略既有 lint rules、不使用既有的 logger／error type／config helper，而是另起爐灶。

**審視時可以這樣 prompt 自己**：「假裝我是這個專案唯一的維護者，AI 走了，這段程式留給我，我能放心修改嗎？」

### 4. 命名與約定（Naming & Conventions）

雖然命名也屬於可讀性章節，但**架構層級的命名問題**列在這裡：

- **層級命名一致性**：`UserController` / `UserService` / `UserRepository` 是經典三層；混雜 `UserHandler` / `UserManager` / `UserDAL` 會讓新人迷惑。
- **領域語言（Domain Language / Ubiquitous Language）**：程式裡出現的名詞是否與業務／PM／設計討論時用的詞一致？業務說「會員」程式叫 `Customer`、業務說「訂單」程式叫 `Transaction`，溝通成本會永遠存在。
- **跨模組命名衝突**：兩個地方都有 `User` 但意義不同（一個是登入帳號、一個是業務上的客戶），需要 namespacing。

### 5. 變更性（Changeability）

- **改動的局部性（Locality of Change）**：加一個欄位需要改幾個檔案？改一個業務規則需要動哪些層？改動波及面越大，架構越脆弱。
- **「Shotgun Surgery」反模式**：每次需求變更都要散彈式改動 10 個檔案。代表抽象拉錯。
- **「Divergent Change」反模式**：同一個檔案因為兩個不相關的需求都需要改它。代表單一職責被破壞。
- **死代碼（Dead Code）**：不再被呼叫的函式、永遠為 false 的分支、註解掉的舊版本。每行死代碼都是新人 onboarding 時的認知負擔。

### 6. 設定、環境與 12-Factor

- **配置與程式分離**：環境差異（dev／staging／prod）是用 env var 還是 hardcode？依 12-factor App 原則應透過 env var 注入。
- **機密管理**：是否有 secret 出現在 repo？`.env` 是否在 `.gitignore`？是否有 secret rotation（金鑰輪替）的方式？
- **可重現性**：別的工程師 clone 下來能跑嗎？有沒有 `Dockerfile`／`docker-compose.yml`／`Makefile`／README 的 setup 段落？
- **部署單元**：單一 binary／單一 image／多 service？每個邊界是否合理？

### 7. 演化與棄用策略（Evolution & Deprecation）

- **API 版本策略**：是否有版本化？是否有 deprecation timeline？沒有 deprecation 機制的 public API 等於凍結。
- **資料庫 schema 演化**：是否用 migration 工具（Alembic、Prisma Migrate、Flyway）？migration 是否可逆？
- **特性旗標（Feature Flags）**：高風險變更是否能 progressive rollout 而非一次切換？
- **向後相容性（Backward Compatibility）**：對函式庫／API，每一個改動是否評估了破壞使用者程式的可能？

### 8. 過度設計 vs 設計不足（Over- vs Under-engineering）

審視結構時最容易犯的兩個極端：

- **過度設計**：為「未來可能的需求」而抽象。三個地方還沒重複就提早 DRY、未來可能換 DB 所以包了 repository pattern、未來可能要 i18n 所以已經 wrap 了所有字串。**YAGNI 原則（You Aren't Gonna Need It）**。
- **設計不足**：核心邏輯散落在 controller 中、業務規則寫死在 SQL 裡、明明會有第二種 payment provider 但已經把 Stripe 的 quirk 漏到全棧。

審視原則：**抽象的值由「目前的明確需求」與「過去三次相似改動」決定，不由「想像中的未來」決定**。

### 9. 簡化階梯：審視「這段程式碼是否該存在」（Simplicity Ladder）

過度設計的反面不只是「少抽象一點」，而是先問「這段程式碼需不需要存在」。審視每一段（新增或既有的）實作時，依序往下檢查，停在第一個成立的階梯；若作者跳過上層階梯直接自己造輪子，那就是可簡化的明確訊號：

1. **這功能需要存在嗎？** 需求是真實的還是想像的？不需要就刪（YAGNI）。
2. **標準庫做得到嗎？**（Python `itertools`／`collections`、JS `Intl`／陣列方法、Go stdlib…）
3. **語言或平台原生功能做得到嗎？**（`<input type="date">` 勝過自寫 date picker；CSS `:has()` 勝過 JS 模擬；SQL `LIMIT` 勝過應用層分頁）
4. **既有的依賴做得到嗎？** 引入「新」套件前，先確認現有依賴是否已能解。
5. **一行能解嗎？** 能就一行。
6. **以上皆否，才輪到自寫——而且只寫「剛好可動」的最小量。**

這個階梯把抽象的 YAGNI 變成可逐項核對的程序。最常見的可簡化訊號：為了小功能引入大型 library（用 lodash 只為 `_.isEmpty`、用 moment.js 只為格式化日期）、自寫一個語言／平台已內建的東西、為「想像中的將來」預留三層抽象。AI 輔助生成的程式碼尤其常跳過上層階梯（傾向「多寫」而非「先找現成的」），這一節對 vibe coding 特別有效。

**懶得對，但不懶得安全**：簡化有四條紅線，永遠不在刀口上——(1) 信任邊界的輸入驗證、(2) 資料遺失的處理、(3) 安全性、(4) 無障礙（A11y）。要刪的是「多餘的聰明」，不是「必要的嚴謹」；看到有人以「精簡」為名省掉這四項，要當成問題指出，而非優點。

**審視要往「減法」看**：多數 code review 只問「少了什麼要補」；高水準的審視同時問「多了什麼可刪」。把「可刪除／可用更簡單方式取代」的項目當成具體建議列出（通常 P1／P2），並附上**升級路徑（upgrade path，若將來真的需要，從這個簡化版本怎麼長回完整版）**。明確的升級路徑能讓使用者敢於現在就刪。

## 大師級原則對照清單

- **Ousterhout《A Philosophy of Software Design》**：複雜度由 dependency 與 obscurity（晦澀）兩個來源產生；好設計是「讓事情變得明顯」。
- **Robert Martin《Clean Architecture》**：穩定的東西在內，易變的東西在外。
- **Rich Hickey〈Simple Made Easy〉**：Simple（不複雜）≠ Easy（熟悉）。簡單是「沒有交織」（unbraided），不是「方便寫」。檢查抽象是否真的把概念分開。
- **Sandi Metz**：「重複比錯誤抽象（wrong abstraction）便宜得多」。寧可暫時重複，也不要硬抽象成錯的形狀。
- **DDD（Domain-Driven Design）**：bounded context（有界上下文）是模組邊界的天然候選。

## 常見反模式（Anti-patterns）

- **God Object / God Module**：一個檔案／類別包山包海，幾百行甚至幾千行。
- **Anemic Domain Model**：所有 domain object 只有 getter/setter，邏輯都跑到 service 裡——把 OOP 當成 struct 用。
- **Singleton 濫用**：用 Singleton 當 global state 的遮羞布；測試極難 isolate。
- **Configuration in Code**：硬把環境差異寫進 if/else（`if (process.env.NODE_ENV === 'production') { ... }` 撒滿全 codebase）。
- **Magic Numbers / Strings**：`if (status === 3)` 的 3 是什麼？應命名為 `STATUS_APPROVED`。
- **Stringly-typed**：用 string 表達應該有型別的概念，例如 `parseAndDoEverything(json: string)`。
- **無循環依賴檢查**：A import B、B import C、C import A——很多語言不阻止，但會讓重構與測試很痛苦。

## 給審視者的提醒

- **架構問題比 syntax 問題重要 10 倍**——但也最難一行一行指出來。盡量用「箭頭圖」「依賴矩陣」的概念描述，而不是讀程式碼吐感想。
- **不要無限拆分**——拆得太細的微服務、太多層的抽象，本身就是問題。問：「這個邊界是否對應一個獨立改變的理由？」
- **vibe coding 的批評要溫和但具體**——指出 AI 生成程式碼的問題時，避免一概而論「AI 寫的就是不好」。請逐項指出：哪一行、為什麼是問題、怎麼改更穩。
- **架構建議要附「下一步」**——不要只說「應該重構成 hexagonal architecture」。要說「先把 `userController` 中的 DB 查詢抽到 `userRepository`，這一步改 50 行可以不動測試。完成後再評估是否需要進一步分層」。
