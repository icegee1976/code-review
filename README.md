# code-review

> 以世界頂尖程式設計思維，對任何類型的程式碼或軟體進行 **6 大面向**的繁體中文深度審視，輸出結構化的改善建議報告——特別針對 **vibe coding（AI 輔助寫程式）** 的隱藏風險。

這是一個 [Claude](https://claude.com) **Skill**。當你貼上程式碼片段、原始檔、Repo URL 或 PR 連結，並希望得到「code review／程式碼審視／重構建議／安全性檢查」時，Claude 會載入本 skill，扮演**資深架構師、效能工程師、安全研究員、DX 設計師、程式碼考古學家**五種角色，產出一份分級、可執行、附 before/after 的審視報告。

## 6 大審視面向

1. **正確性與執行效能** — bug、邊界條件、Big-O、I/O、並行、資源管理、scaling
2. **架構、模組性與 Vibe Coding 可維護性** — 模組邊界、耦合、**AI 生成程式碼專屬陷阱**、變更性、過度／不足設計
3. **可讀性、命名與程式美感** — 命名、函式品質、控制流、註解、型別表達、一致性
4. **介面與操作性（API／CLI／UI）** — Library API、HTTP REST/GraphQL/gRPC、CLI、GUI、文件
5. **安全性與隱私** — OWASP Top 10 對照、authn/authz、密碼學、secrets、依賴、錯誤洩漏、logging、deserialization
6. **測試、可觀測性與可靠性** — 測試金字塔、可測試性、property-based / fuzz、錯誤處理、observability 三支柱、部署發布

## 特色

- **嚴重度分級 P0／P1／P2**，並附工作量估算，讓你知道「先改哪個」。
- **報告規模隨輸入縮放**：小片段（< 50 行）走精簡段落模式，整個 repo 才用完整模板——不會把一個小函式撐成數百行報告。
- **白話解釋艱深術語**：首次出現的英文縮寫（N+1、TOCTOU、IDOR、SSRF、ReDoS…）都附中文白話。
- **vibe coding 專屬檢查**：幻覺式 API、混用風格、過度抽象、只測 happy path、複製貼上未抽共用…
- **誠實標註「資料不足」**，不為了顯得權威而硬掰沒根據的批評；也會先肯定好設計再批評。
- 引用 Carmack／Ousterhout／Knuth／Hickey／Linus／Metz 等大師視角，而非把 lint 規則列一遍。

## 安裝與使用

下載 [`code-review.skill`](./code-review.skill)，在支援 Skills 的 Claude 介面（Claude.ai／Claude Code／Cowork）安裝後，直接對 Claude 說：

> 幫我看一下這段程式碼有沒有問題、可以怎麼改進？

即可觸發。也可貼 Repo URL 或 PR 連結。

## 結構

```
.
├── SKILL.md                              # 主入口（觸發描述 + 五步驟流程 + 品質準則）
├── assets/
│   ├── report-template.md                # 報告固定結構（含報告規模分流）
│   └── scoring-rubric.md                 # P0/P1/P2 分級準則
├── references/                           # 六大面向的詳細審視指引（progressive disclosure，按需讀取）
│   ├── correctness-performance.md
│   ├── architecture-maintainability.md
│   ├── readability-aesthetics.md
│   ├── interface-operability.md
│   ├── security-privacy.md
│   └── testing-reliability.md
├── code-review.skill                     # 打包好的可安裝檔
├── HANDOFF.md                            # 開發交接紀錄（設計決策、eval、迭代史）
└── README.md
```

## 品質驗證

v1.1 經過一輪 eval（5 個情境 × with-skill vs 無 skill baseline）：with-skill 平均通過率 **0.93**、baseline **0.77**，5 題中 4 題滿分。詳見 `HANDOFF.md`。

## 授權與致謝

設計藍本為作者既有的 `web-design-review` skill（繁中、多面向、報告模板化），code-review 是其程式碼版本對等物。
