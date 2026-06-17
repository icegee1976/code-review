# `code-review` Skill — 交接檔（Handoff）

> 給接手迭代的下一個 Claude（或人類）。讀完這份就知道目前進度、做了什麼決策、下一步該往哪。

**最後更新**：2026-06-04
**目前狀態**：v1.0 初版完成並打包成 `.skill`，**尚未做正式 eval 測試**
**使用者**：Frank (`icegee@gmail.com`)，繁體中文母語

---

## 一、Skill 一句話定位

「以世界頂尖程式設計思維，對任何類型的程式碼或軟體進行 6 大面向的繁體中文深度審視，輸出結構化的改善建議報告——特別針對 vibe coding（AI 輔助寫程式）的隱藏風險。」

**設計藍本**：使用者既有的 `web-design-review` skill（也是繁中、多面向、報告模板化）。code-review 是它的程式碼版本對等物。

---

## 二、檔案與路徑

所有檔案都在使用者的 outputs 資料夾下：

```
outputs/
├── code-review.skill                          # 打包好的安裝檔 (50KB)
├── HANDOFF.md                                  # 本檔
└── code-review/                                # 原始 skill 資料夾
    ├── SKILL.md                                # 110 行，主入口
    ├── assets/
    │   ├── report-template.md                  # 195 行，報告固定結構
    │   └── scoring-rubric.md                   # 98 行，P0/P1/P2 分級準則
    └── references/
        ├── correctness-performance.md          # 95 行
        ├── architecture-maintainability.md     # 101 行（含 vibe coding 章節）
        ├── readability-aesthetics.md           # 94 行
        ├── interface-operability.md            # 117 行（API/CLI/UI/Library）
        ├── security-privacy.md                 # 134 行（OWASP Top 10 對照）
        └── testing-reliability.md              # 111 行
```

**Windows 完整路徑**前綴：`C:\Users\user\AppData\Roaming\Claude\local-agent-mode-sessions\fbb53c6d-0be0-4fa4-8539-86221c0ddc24\931d0c8f-d52a-4c0b-9f2f-b94263806fe9\local_6d7d56a4-d064-420c-920f-0b253cbac586\outputs\`

**Linux 對應路徑**（沙箱內）：`/sessions/wizardly-intelligent-turing/mnt/outputs/`（注意：每次 session 的中段識別碼會變）

**skill-creator 工具路徑**：`/sessions/wizardly-intelligent-turing/mnt/.claude/skills/skill-creator/`，打包指令：

```bash
cd /sessions/.../skill-creator && \
python -m scripts.package_skill <skill-folder-absolute-path> <output-dir>
```

注意 `package_skill.py` 必須以 module 形式從 skill-creator 目錄執行（`python -m scripts.package_skill`），且 output dir 不能落在 read-only mount 上。

---

## 三、與使用者達成的關鍵共識

使用者用 AskUserQuestion 明確選了：

| 問題 | 使用者選擇 |
|---|---|
| 審視面向涵蓋多廣 | **6 大面向**（推薦選項） |
| 語言處理 | 繁中 + 英文術語並存，**艱深英文術語要加白話解釋** |
| 是否打包 | **要**，打包成 `.skill` 檔 |

第 2 點是重要約束——所有 reference 檔在首次出現 N+1 query / TOCTOU / OWASP / ReDoS / Hyrum's Law / IDOR / SSRF 等專有名詞時都加了括號白話解釋。下次迭代若新增術語要遵守同樣慣例。

---

## 四、6 大面向（最終定案）

順序、命名、英文檔名都已固定，下次迭代不要隨意改：

1. **正確性與執行效能**（`correctness-performance.md`）— bug、邊界條件、Big-O、I/O、並行、資源管理、scaling
2. **架構、模組性與 Vibe Coding 可維護性**（`architecture-maintainability.md`）— 模組邊界、耦合、**vibe coding 專屬陷阱**、命名約定、變更性、12-factor、過度／不足設計
3. **可讀性、命名與程式美感**（`readability-aesthetics.md`）— 命名、函式品質、控制流、註解、排版、型別表達、一致性
4. **介面與操作性（API/CLI/UI）**（`interface-operability.md`）— 含 Library API、HTTP REST/GraphQL/gRPC、CLI、GUI、文件
5. **安全性與隱私**（`security-privacy.md`）— OWASP Top 10 對照、authn/authz、密碼學、secrets、依賴、錯誤洩漏、logging、deserialization
6. **測試、可觀測性與可靠性**（`testing-reliability.md`）— 測試金字塔、可測試性、property-based / fuzz、錯誤處理、observability 三支柱、部署發布

---

## 五、設計決策與權衡（給下一個你的判斷依據）

這些決策都是有意做的，**改之前先想想為什麼當時這樣設計**：

1. **「6 大面向 vs 5 大面向」**：使用者要求 6。為了讓報告與 web-design-review 的 5 評分表稍有區隔，特別保留可讀性／命名為獨立面向。**不要試圖塞回 5**。

2. **「Vibe Coding 放在第 2 面向而非獨立」**：因為它本質是維護性問題，不是獨立維度。SKILL.md 與 report-template.md 都明確要求在 §3.2 重點標出 AI 生成程式碼的檢查清單。**如果未來想拆出獨立 vibe coding 章節，需同步改三處：SKILL.md Step 3、報告模板 §3.2、`architecture-maintainability.md`**。

3. **「白話解釋只在首次出現時加」**：避免報告冗長。下次迭代若擴充新 reference 章節要遵守同樣紀律。

4. **「五種角色而非單一」**：SKILL.md 的「核心心法」要 Claude 同時扮演架構師／效能工程師／安全研究員／DX 設計師／程式碼考古學家。這個多重身份是刻意設計來避免單面向偏見的。**修改角色清單前請審慎，這影響整體語氣**。

5. **「三層思維（使用者／維護者／大師）」**：刻意對應 web-design-review 的三層（使用者／經營者／設計史）。維持這個對稱讓使用者熟悉感最大。

6. **「P0/P1/P2 三級」**：直接沿用 web-design-review 的分級。**不要改成 5 級或 critical/high/medium/low**——使用者已習慣這套標籤。

7. **「報告模板嚴格固定」**：與 web-design-review 一樣，模板非常結構化（執行摘要 → 整體評分 → 詳細審視 → 行動清單 → 驗證工具 → 範圍限制 → 下一步）。這是使用者偏好。

8. **「片段 < 50 行可省略表格」**：模板末尾的「撰寫注意事項」明確允許這種彈性。不要為了 5 行 code snippet 也撐出完整表格。

9. **「五步驟流程」**：確認情境 → 蒐集事實 → 六面向審視 → 嚴重度分級 → 撰寫報告。**Step 1 的「五項情境問題」**（程式類型／技術棧／生命週期／目標使用者／是否 AI 生成）是審視品質的關鍵，不要簡化。

---

## 六、品質準則（已寫進 SKILL.md，列在這方便對照）

下次迭代要保持 skill 對這 7 條品質準則的執行：

1. 具體、可執行、可量化（給數字、給 before/after code）
2. 指出為什麼，不只是要什麼（連結回大師原則或工程目標）
3. 承認設計權衡（每個建議要附 trade-off）
4. 提供參考案例（CPython、Stripe、Stripe SDK、Linux kernel 等）
5. 不過度 flatter 也不過度 harsh（先肯定再批評）
6. 避免空話詞（「clean」「elegant」「Pythonic」要落到具體行為）
7. 白話解釋艱深術語（首次出現必加括號中文）

---

## 七、**尚未做的事**（下一個迭代的優先工作）

### A. eval 測試（最重要）

按 skill-creator 流程：

1. 寫 3–5 個 realistic test prompts（涵蓋不同情境）：
   - 一段明顯有問題的 Python script（SQL injection + 命名差 + 無測試）
   - 一份結構不錯但 over-engineered 的 TypeScript class
   - 一段 AI 生成的 React component（混合風格 + 只測 happy path）
   - 一個 Go HTTP handler（正確性 OK 但 observability 缺）
   - 一個短 code snippet（< 30 行）測試「省略表格」邏輯能否觸發
2. 用 subagent 平行跑 with-skill vs baseline
3. 用 `eval-viewer/generate_review.py --static` 產出 HTML 給使用者看
4. 蒐集 feedback，迭代

存放位置：`outputs/code-review-workspace/iteration-1/`

### B. 描述優化（trigger optimization）

跑 skill-creator 的 `run_loop.py` 優化 description 的觸發率。當前 description 已經很「pushy」（列了 10+ 觸發句型），但實測前不知道有沒有 over-trigger 或 under-trigger。

### C. 可能需要的補強

如果 eval 顯示 Claude 在某些情境下表現不穩，這些方向可能值得擴充：

- **語言專屬反模式 cheat sheet**：references/ 下加 `language-specific/` 子目錄，每個語言一份（Python 的 mutable default args、Go 的 nil interface 比較、JS 的 `==` 與 NaN…）。但要小心 SKILL.md 不要被撐爆，可用 progressive disclosure（按需讀取）。
- **PR diff 專屬流程**：目前 SKILL.md 有提到但只一句。若使用者主要用途是 PR review，可獨立一份 `references/pr-review-mode.md`。
- **效能基準資料**：在 correctness-performance.md 加更多「典型操作的 ballpark 時間數字」（網路 round-trip、SSD random read、L1 cache hit 等 Jeff Dean 名單）。

### D. 候選但**不要做**的事

- ❌ 不要拆成多個 skills（一個 skill 對應一個面向）——使用者明確要單一 skill。
- ❌ 不要把 references/ 內容 inline 回 SKILL.md——progressive disclosure 是刻意設計，讓主檔輕量、Claude 按需展開。
- ❌ 不要把報告改成 JSON / YAML 輸出——使用者要可讀的繁中報告。
- ❌ 不要把分級系統複雜化（加權分、CVSS 風格）——三級已經夠。

---

## 八、已知小瑕疵 / 未驗證項

| 項目 | 狀態 | 建議 |
|---|---|---|
| `present_files` 抓不到 outputs 路徑 | 環境限制 | 改用 computer:// 連結提供（已做） |
| 沒跑過 quantitative eval | 未測 | 下次迭代必做 |
| Reference 之間是否有重複內容 | 未審 | 可跑一輪自我審視，看 readability 與 architecture-maintainability 的「命名」段有無冗餘 |
| 沒實際裝進 Claude 測觸發 | 未測 | 使用者裝完後請他試幾句模糊問句確認觸發 |
| skill-creator 的 description 優化沒跑 | 未做 | 跑 `run_loop.py` 自動優化 |
| 沒驗證 vibe coding 章節對 AI 生成的程式碼真的有用 | 未測 | eval test set 中加一個「明顯是 LLM 寫的」的範本 |

---

## 九、快速指令備忘

**重新打包**（修改原始檔後）：
```bash
cd /sessions/wizardly-intelligent-turing/mnt/.claude/skills/skill-creator
python -m scripts.package_skill \
    /sessions/wizardly-intelligent-turing/mnt/outputs/code-review \
    /sessions/wizardly-intelligent-turing/mnt/outputs/
```

**驗證 skill 結構**：
```bash
cd /sessions/wizardly-intelligent-turing/mnt/.claude/skills/skill-creator
python -m scripts.quick_validate /sessions/wizardly-intelligent-turing/mnt/outputs/code-review
```

**檢查行數與 reference 路徑連動**：
```bash
cd /sessions/wizardly-intelligent-turing/mnt/outputs/code-review
wc -l SKILL.md references/*.md assets/*.md
grep -o "references/[a-z-]*\.md\|assets/[a-z-]*\.md" SKILL.md | sort -u
```

---

## 十、給接手者的最後一句話

這個 skill 的靈魂在於**「世界級審視的尺度」**——不是把 lint 規則列一遍，而是真的引用 Carmack / Ousterhout / Linus / Hickey / Knuth 的視角。請保留 references 裡那些大師引用與哲學段落，那是把這個 skill 與普通 code review 工具拉開差距的關鍵。

同時也保留「**承認看不到就承認**」的紀律——不要為了讓報告看起來權威而硬掰沒根據的批評。使用者明確說過這點。

迭代愉快。

— 上一任 Claude（claude-opus-4-7），2026-06-04

---

# 📌 更新：第二棒迭代（2026-06-04，claude-opus-4-8）

> 上一棒留下「v1.0 已打包、尚未 eval」。本棒完成了 eval、修了唯一的真問題、重新打包。**目前狀態：v1.1，已 eval、已驗證、已重打包。**

## 這一棒做了什麼

### 1. 修正資料夾結構（必要）
交接時 `SKILL.md` 散在專案根目錄，`assets/`、`references/` 卻在 `code-review/` 子資料夾，**不是合法的 skill 結構、無法打包**。已把 `SKILL.md` 移回 `code-review/` 內，與 assets/references 並列。打包前先確認舊 `.skill` 與散落檔內容逐位元一致（無分歧）。舊檔備份為 `code-review.skill.v1-backup`。

### 2. 跑了第一輪 eval（5 題 × with-skill vs baseline）
- 測試題（`code-review-workspace/inputs/`）：SQLi Flask、過度設計 TS、AI 生成 React、缺可觀測性的 Go handler、13 行短片段。
- 因沙箱 `claude -p` 未登入，改用 subagent（sonnet）平行跑；capture 透過 subagent 回傳訊息（**注意：平行 subagent 的檔案寫入不會留在主 session 的掛載，只能靠回傳訊息取回**）。
- 結果（`code-review-workspace/iteration-1/`，量化見 `benchmark.json`、診斷見 `EVAL-FINDINGS.md`）：
  - with-skill 平均 **0.93**、baseline **0.77**（+0.16）；with-skill 在 5 題中 **4 題 100%**。
  - skill 的穩定加值：白話術語、vibe coding 檢查清單、誠實標「資料不足」、建議分級、嚴重度克制（eval-1 比 baseline 更克制）。

### 3. 修了唯一的真問題：短片段被套重型模板
- **eval-4（13 行函式）是唯一 with-skill(0.67) 輸給 baseline(0.83) 的題**：skill 對小函式仍套完整評分表＋六面向＋行動清單，產出 ~290 行報告，把唯一重點埋掉；baseline 反而自然精簡。
- 根因：「< 50 行可省略表格」原本只藏在 `report-template.md` 結尾、措辭是「可以省略」（可選）。
- **修正（2 處）**：
  1. `SKILL.md` Step 5 改為「**先決定報告規模，再撰寫報告**」——三段式（精簡／標準／完整），把規模決策前置、寫清楚「為什麼」，並點明「baseline 對小片段反而更剛好，精簡模式要守住這個下限」。
  2. `report-template.md` 開頭新增「**先選擇報告規模（動筆前必看）**」區塊；結尾那條可選註腳改為指回開頭的硬規則。
- **iteration-2 驗證**（`code-review-workspace/iteration-2/`）：重跑 eval-4，模型開頭即判定「13 行→精簡模式」，輸出約 15–50 行段落式、仍抓到 O(n³)＋Set 改法＋防禦輸入、仍標 P0/P1/P2、省掉評分表。✅ 修好。

### 4. 自我審視 references（無需改動）
- handoff §八 點名的「readability vs architecture 的『命名』重疊」**是刻意分工**：architecture 檔已明寫「命名也屬可讀性章節，但架構層級命名列在這裡」並交叉引用。屬正常分層，不動。
- 白話術語在六檔分布良好、首次出現皆有註解（eval 報告也一致呈現）。不動。

### 5. 描述觸發（本輪不改 description）
- `claude -p` 未登入無法跑 `run_loop.py`；改人工分析 20 題（`code-review-workspace/trigger-eval.json`、結論 `description-review.md`）。
- 結論：should-trigger 10/10 涵蓋；少數近義陷阱（解釋程式／複雜度知識題／純架構文件 review）由 SKILL body 的「何時不觸發」緩衝。skill-creator 指出 under-trigger 才是主要風險，描述 pushy 是對的 → **不改**。`trigger-eval.json` 已備好供日後自動優化。

## 刻意「沒做」的事（遵守使用者「只做必要修改、不要為改而改」）
- ❌ 沒加語言專屬 cheat sheet／PR 模式／效能數字表（§7C）——eval 顯示現有 references 已能產出語言專屬、量化的審視，無實證缺口。
- ❌ 沒動嚴重度分級系統——eval 顯示克制度良好。
- ❌ 沒重寫 description——無實測過觸證據。

## 環境雷區（給下一棒）
- **沙箱 `claude -p` 未登入** → `run_eval.py` / `run_loop.py` / `improve_description.py` 都不能跑，請改用 subagent。
- **掛載檔案系統有同步陷阱**：對「已存在檔案」用檔案工具 Edit/Write 後，bash 掛載可能看到**舊的截斷版本**（快取分歧，尤其在混用 bash `mv` 與檔案工具之後）。本棒最後是用 **bash heredoc 直接覆寫** SKILL.md / report-template.md，確保 bash 視圖正確後再打包。**打包前務必 unzip 出來逐檔驗 UTF-8 與結尾**（本棒已驗，全部 OK）。
- 掛載上**無法刪除**檔案（rm 會靜默失敗），但可 rename/mv。專案根目錄有幾個測試殘留檔（AGENTTEST_*、SYNCTEST_*）刪不掉，無害，可忽略或日後清。

## 下一棒可做
1. 在有 `claude -p` 授權的環境跑 `run_loop.py` 自動優化 description（eval set 已備）。
2. 擴大 eval 題庫（多語言、更多 PR diff 情境），每 config 跑 3 次取平均以看變異。
3. 若想要 HTML 檢視器：`generate_review.py --static`（本棒因 autonomous 迭代、改交付精簡的 `EVAL-FINDINGS.md` + `benchmark.json`）。

---

# 📌 更新：吸收 ponytail（2026-06-04，第三輪）

評估了 [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)（13.6k★ 的 aggressive-simplicity / YAGNI skill），判定其核心對 code-review 是**真實補強**並已吸收（以 code-review 自己的語氣重寫，未複製其 MIT 文字）。

**吸收內容**：
- `references/architecture-maintainability.md` 新增 **§9 簡化階梯（Simplicity Ladder）**：把抽象的 YAGNI 變成可逐項核對的程序（這功能需要存在嗎 → 標準庫 → 平台原生 → 既有依賴 → 一行 → 才自寫最小實作）；含「懶得對但不懶得安全」四條紅線（輸入驗證／資料遺失／安全性／無障礙不因精簡而省）；以及「往減法審視 + 升級路徑（upgrade path）」框架。同步把 §審視框架 的「八個維度」更新為「九個維度」。
- `SKILL.md` 特別提醒新增一條指引並指回上述 reference。

**為何做**：code-review 原本有 YAGNI/過度設計，但缺「可逐項核對的階梯 / 往減法看 / 升級路徑 / 四條紅線」這些**操作化工具**。它們直接強化 vibe coding（AI 傾向多寫）的審視一致性。

**驗證**（`code-review-workspace/iteration-3/`）：用「reinvent the wheel」片段（手刻 formatPrice/isEmpty/getQueryParam）測試 → ✅ 明確點名簡化階梯、建議改用 `Intl.NumberFormat`／`Object.keys().length===0`／`URL`+`URLSearchParams`（~35 行刪到 <15）、給升級路徑、且守住紅線（把 NaN 輸入驗證列為「要補」而非「可省」）。

**沒吸收的**（與 review skill 無關）：ponytail 的 `ponytail:` 程式碼註解慣例、debt ledger、commands/hooks、多 agent harness——那些是給「寫程式碼」用的，不屬「審視」skill。

skill 已重新打包（含 §9）。
