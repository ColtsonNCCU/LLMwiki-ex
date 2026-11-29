---
name: presentation-loop
description: 國防大學政治作戰學院《復興崗學報》LLM Wiki 專題 HTML 簡報生成、多對話獨立審查與手術刀修復循環工作流。用於自動化產製《中共認知作戰發展與演變：從傳統心理戰到ＡＩ認知作戰》專業教學簡報，並執行嚴格的角色隔離三輪審核閉環。
---

# 專題 HTML 簡報生成與獨立審查修復循環技能規範 (Presentation Loop Skill)

本技能規範定義了如何將專案中的學術資產（`/wiki`、`/raw` 與 `/assets`）轉化為面向大學生的高水準專業 HTML 簡報，並透過**「多對話角色隔離（Multi-Conversation Role Isolation）」**與**「最多三輪審核修復閉環（Max 3-Round Linting Loop）」**確保簡報的技術無暇度、學術嚴謹性與視覺教學品質。

---

## 1. 核心規範與設計哲學

依據使用者明確指示，本工作流嚴格遵循以下三大核心鐵律：
1. **多對話角色完全隔離**：
   * **絕對禁止「自己生成、自己檢查」**。
   * 初稿生成、每輪審查、每輪修正均必須透過**全新獨立的子對話（Subagent Conversation）**執行，確保審查員具備無偏見（Zero-bias）的第三方客觀視角。
2. **三輪上限強行截斷保底**：
   * 檢查與修正循環**最多僅能執行 3 輪**（Round 1 ~ Round 3）。
   * 達到第 3 輪修正完成後，**必須立即跳過後續檢查直接交件**，防止無窮遞迴循環。
3. **分級零阻礙提前交件**：
   * 審查報告嚴格區分「重大阻礙（Critical / Major）」與「微小建議（Minor）」。
   * 若審查結果顯示 **Critical = 0 且 Major = 0**（無重大問題），**立即略過修正對話，直接結案交件**。

---

## 2. 角色分工與架構職責

```mermaid
flowchart TD
    Coord["協調者 (Coordinator / Main Agent)"]
    Gen["初稿生成對話 (Generator Subagent)"]
    Rev["獨立審查對話 (Reviewer Subagent - New Conv)"]
    Fix["獨立修正對話 (Fixer Subagent - New Conv)"]
    Deliver["最終交付 (presentation/index.html & audit_log.md)"]

    Coord -->|"1. 派發大綱與規格"| Gen
    Gen -->|"產出初版 HTML"| Coord
    
    subgraph Loop ["多對話審查與修正循環 (最多 3 輪)"]
        Coord -->|"2. 啟動全新對話派發審查"| Rev
        Rev -->|"輸出結構化審查報告"| Coord
        Coord -->{"判定門檻"}
        {"判定門檻"} -->|"Critical + Major == 0"| Deliver
        {"判定門檻"} -->|"Round == 3 上限已達"| Deliver
        {"判定門檻"} -->|"仍有重大問題 (Round < 3)"| Fix
        Fix -->|"手術刀精準修復"| Coord
        Coord -->|"進入下一輪全新審查"| Rev
    end

    Deliver -->|"追加歷程"| Log["更新 wiki/log.md"]
```

### 角色責任矩陣
* **Coordinator（主協調者）**：
  * 管理循環輪數變數（`current_round = 1`, `max_rounds = 3`）。
  * 負責呼叫 `invoke_subagent` 派發全新對話，收集報告並決策分支（通過交件 / 派發修復 / 達到上限直接交件）。
  * 彙整最終稽核報告並寫入 `presentation/audit_log.md` 及追加至 `wiki/log.md`。
* **Generator（生成對話）**：
  * 僅負責讀取 `/wiki`、`/assets` 與確認後之 19 頁大綱，產出初始 `presentation/index.html`。
* **Reviewer（獨立審查對話，每一輪全新實例）**：
  * 帶著乾淨的 context 啟動，獨立比對原始檔案、程式碼語法與圖片路徑，產出客觀、條列式的《審查稽核報告》。
* **Fixer（獨立修正對話，每一輪全新實例）**：
  * 帶著審查報告與當前 HTML 啟動，實施**手術刀精準修正（Surgical Fix）**，僅修改問題處，不得破壞整體架構。

---

## 3. 簡報技術與視覺規格

* **技術棧**：
  * **單一 HTML 整合檔案**：`presentation/index.html`。
  * **播放核心**：Reveal.js CDN (`reveal.js@5.1.0/dist/reveal.css`, `reveal.js@5.1.0/dist/reveal.js`)。
  * **樣式核心**：Tailwind CSS CDN (`https://cdn.tailwindcss.com`)。
  * **圖片素材引用**：一律採用相對路徑 `../assets/<filename>`（例如 `../assets/ROCA.png`、`../assets/pla_propaganda1.jpg`）。
  * **字體與相容性**：採用繁體中文無襯線系統字體棧（`PingFang TC`, `Microsoft JhengHei`, `Noto Sans TC`, sans-serif）。
* **視覺主題（沉穩學術研討風格）**：
  * **背景底色**：米灰 / 象牙白淺色系（`#f8fafc` / `#f1f5f9`）。
  * **主色調**：海軍藍 / 國防湛藍（`#1e3a8a` / `#172554`）。
  * **內文色**：高對比深石板灰（`#334155` / `#0f172a`）。
  * **強調色**：絳紅 / 警示磚紅（`#b91c1c`）與防衛金（`#d97706`）。
  * **版型布局**：卡片化區塊（Tailwind `bg-white shadow-sm border border-slate-200 rounded-xl p-6`），兼顧投影機高對比與長時間閱讀舒適度。
  * **字體大小標準**：**生成的簡報字體大小應在 24px 以上**（內文及各級內容文字皆需 $\ge 24\text{px}$，對應 Tailwind `text-2xl` 或自訂樣式 `text-[24px]` 以上），確保投影與課堂遠距展示之高易讀性，嚴禁使用過小字級。
  * **圖片內容相關性**：**簡報頁面使用之圖片應與該頁面內容切題且實質相關**（如引用之文獻案例、作戰架構圖、政宣傳單、AI 圖卡實證等），嚴禁任意使用無關之裝飾性配圖或圖文不符。

---

## 4. 四維審查指標與分級標準

審查 Agent 必須依據以下四個維度逐項檢驗：

| 審查維度 | 檢驗核心重點 | 違規等級定義 |
| :--- | :--- | :--- |
| **維度一：技術語法與運作** | 1. HTML/JS 語法閉合無誤，無自相矛盾的腳本<br>2. Reveal.js 鍵盤左右鍵、全螢幕（F鍵）與轉場功能完備<br>3. 無未定義變數或 Console 報錯潛在點 | **Critical**：頁面反白/無法切換<br>**Major**：快捷鍵失效/樣式未載入 |
| **維度二：視覺佈局與素材** | 1. `../assets/` 圖片路徑必須 100% 存在於硬碟中，無任何 404 破圖<br>2. **簡報頁面使用之圖片必須與該頁內容高度相關**，禁止無意義或不相干配圖<br>3. **生成的簡報字體大小應在 24px 以上**，確保投影高可讀性與課堂易讀度<br>4. 圖片設置適當寬高與防破版樣式（`max-h-[350px] object-contain`）<br>5. 投影片在 1920x1080 與筆電解析度下無內容文字溢出（Overflow）裁切 | **Critical**：主要展示圖片路徑錯誤破圖<br>**Major**：投影片文字超出螢幕裁切、**字體大小低於 24px**、**圖片與頁面內容無關（圖文不符）** |
| **維度三：學術文獻真確性** | 1. 精準對應《復興崗學報》文獻（86期孟繁宇、89期郭雪真、90期李承禹、118期陳津萍、128期林君潔與陳軍均）<br>2. 正確闡述核心概念（三戰、制腦權、NCW vs CNO、OODA 15分鐘壓縮、人機協作）<br>3. 嚴禁無中生有或捏造不存在的作者與期數 | **Critical**：論文作者/年份/核心理論完全捏造混淆<br>**Major**：概念定義與 Wiki 明顯不合 |
| **維度四：教學受眾適配性** | 1. 語言符合臺灣繁體中文規範（嚴格排除大陸用語）<br>2. 具備 2 處「課堂思辨互動模組」（Slide 8 概念診斷、Slide 14 真假視界）<br>3. 術語有清晰之「具體化、脈絡化」說明，適合大專院校學生理解 | **Major**：出現嚴重未在地化之簡體/大陸詞彙<br>**Minor**：標點符號不一致、文句修辭潤飾 |

### 通過判定邏輯
* **PASS（通過）**：`Critical == 0` 且 `Major == 0`。不論是否有 Minor 建議，一律判定通過，略過修正直接交件。
* **FAIL（需修正）**：`Critical > 0` 或 `Major > 0`。若目前輪數 `current_round < 3`，則生成《修正工單》交由獨立 Fixer 執行。
* **FORCED PASS（上限強行截斷）**：若 `current_round == 3`，即便仍有 Major 問題，亦立即終止循環直接交件，並將問題登錄於《未竟事項清單》。

---

## 5. 多對話執行流程手冊 (Step-by-Step SOP)

### 步驟 1：初稿生成 (Initialization)
1. Coordinator 呼叫 `invoke_subagent` 啟動 Generator：
   * 指派任務：依據確認後之 19 頁大綱，讀取 `/wiki` 內容與 `/assets` 圖片清單，撰寫完整的 `presentation/index.html`。
   * 要求：採用單檔結構、嵌入 Reveal.js + Tailwind CSS、學術海軍藍風格、**字體大小維持在 24px 以上**、**配圖必須切題且與頁面內容實質相關**。
2. Generator 完成後回報檔案路徑與頁數。
3. Coordinator 初始化變數：`current_round = 1`。

### 步驟 2：獨立審查 (Independent Review)
1. Coordinator 呼叫 `invoke_subagent` 啟動全新 Reviewer：
   * **關鍵設定**：必須是全新對話（TypeName: `research` 或 `self`，Prompt 注入完整審查規範與待測檔案路徑）。
   * 提示詞重點：
     > 「你是一位客觀獨立的簡報品質稽核員。請切換為零偏見視角，逐頁檢查 `presentation/index.html`。請親自驗證所有引用自 `../assets/` 的圖片是否真實存在於專案目錄中，檢查 HTML 標籤結構與 Reveal.js 初始化代碼，並比對 `/wiki` 中的學術事實。依據 Critical、Major、Minor 格式出具稽核報告，並給予【PASS】或【FAIL】結論。」
2. Reviewer 輸出審查報告，並包含以下標準 JSON 摘要區塊：
   ```json
   {
     "round": 1,
     "verdict": "FAIL",
     "critical_count": 0,
     "major_count": 2,
     "minor_count": 1,
     "summary": "投影片第 6 頁文字輕微溢出，第 12 頁 pla_propaganda2 副檔名拼寫有誤"
   }
   ```

### 步驟 3：門檻評估與分支決策 (Gatekeeping)
Coordinator 讀取 Reviewer 報告：
* **分支 A（通過）**：若 `verdict == "PASS"` 或 `critical_count == 0 && major_count == 0`：
  * 跳過 Fixer，直接進入【步驟 5：交件】。
* **分支 B（達到三輪上限）**：若 `current_round >= 3`：
  * 跳過 Fixer，強制進入【步驟 5：交件】，並標記為「滿三輪上限交付」。
* **分支 C（進入修復）**：若 `verdict == "FAIL"` 且 `current_round < 3`：
  * 進入【步驟 4：精準修復】。

### 步驟 4：精準修復 (Surgical Fix)
1. Coordinator 呼叫 `invoke_subagent` 啟動全新 Fixer：
   * 指派任務：閱讀 Reviewer 提出的具體瑕疵清單，對 `presentation/index.html` 執行局部精準修改。
   * 鐵律限制：嚴禁大幅重寫無關頁面，嚴禁更動整體架構，務求手術刀式最小化變更。
2. Fixer 完成修復並回報修改差異摘要。
3. Coordinator 更新狀態：`current_round = current_round + 1`，並返回【步驟 2】發起新一輪審查。

### 步驟 5：交件與雙日誌歸檔 (Delivery & Logging)
1. **生成稽核歷程日誌 (`presentation/audit_log.md`)**：
   * 記錄每輪審查的時間、審查員報告、修復紀錄與最終通過原因。
   * 若有未竟之 Minor 建議或第三輪截斷之遺留項目，具體列於《未竟事項與後續優化建議》章節。
2. **更新知識庫累積日誌 (`wiki/log.md`)**：
   * 依據 `AGENTS.md` 規範，於 `wiki/log.md` 末尾追加標準條目：
     ```markdown
     ## [YYYY-MM-DD] Presentation | 中共認知作戰發展與演變：從傳統心理戰到ＡＩ認知作戰
     - 產出檔案：[[presentation/index.html]]
     - 稽核紀錄：[[presentation/audit_log.md]] (共歷經 X 輪多對話獨立審核)
     - 涵蓋文獻：[[86_孟繁宇_論析輿論戰與戰爭之關係]], [[89_郭雪真_洪陸訓_中共心理戰的研發與戰備]], [[90_李承禹_中共網路作戰之戰略邏輯分析]], [[118_陳津萍_徐名敬_中共心理戰與認知域作戰發展之比較研究]], [[128_林君潔_反制中共認知作戰研究_AI即時生成宣傳圖卡之心戰應用]], [[128_陳軍均_生成式AI虛擬新聞主播在軍事媒體中的應用前景與探討]]
     ```
3. 向使用者匯報交付成果與瀏覽器觀看指引（雙擊開啟、快捷鍵操作說明）。

---

## 6. 子對話 Prompt 模板庫 (Subagent Prompts)

### 審查員 Subagent Prompt 模板
```text
Role: 簡報獨立審查員 (Presentation Quality Auditor)
Task: 針對 presentation/index.html 進行客觀、零偏見的四維全面稽核。
Review Scope:
1. 技術面：HTML/JS 結構有效性、Reveal.js 初始化設定（含 controls, slideNumber, hash, transition 等）。
2. 視覺與資產：檢查所有 <img src="..."> 標籤的路徑，並使用 read_file 或檔案確認工具核實該檔案是否存在於 ../assets/ 中；**核驗圖片是否與該頁主題內容切題相關（嚴禁圖文不符）**；**檢查全篇投影片內文與文字字體大小是否均在 24px 以上**；檢查排版是否有超出版面或文字溢出疑慮。
3. 知識庫吻合度：核對投影片提及之作者（孟繁宇、郭雪真/洪陸訓、李承禹、陳津萍/徐名敬、林君潔、陳軍均）與期數（86, 89, 90, 118, 128），以及三戰、制腦權等理論定義是否忠於 wiki/ 條目。
4. 教學與語言：確保全篇符合臺灣繁體中文用語，檢查是否包含 Slide 8 與 Slide 14 的課堂思辨模組。
Output:
請列出所有問題清單（分為 Critical, Major, Minor 三級），並在文末附上標準 JSON 判定區塊：
```json
{
  "round": [當前輪次],
  "verdict": "PASS" | "FAIL",
  "critical_count": 0,
  "major_count": 0,
  "minor_count": 0,
  "summary": "..."
}
```
```

### 修正員 Subagent Prompt 模板
```text
Role: 簡報手術刀修正工程師 (Surgical Presentation Fixer)
Task: 根據獨立審查員出具的審查報告，對 presentation/index.html 進行精準且最小化修正。
Rules:
1. 僅允許修改審查報告中明確點出的缺陷（例如修正特定圖片相對路徑、微調文字溢出樣式、修正筆誤名詞）。
2. 絕對禁止大規模重寫未受質疑的投影片頁面或變動 19 頁大綱之整體骨架。
3. 修改完畢後，簡要條列修正前後之程式碼對比與處置說明。
```
