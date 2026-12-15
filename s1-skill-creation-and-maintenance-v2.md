---
name: skill-creation-and-maintenance
description: >-
  當需要設計、建立、評估、重構與長期維護自訂 AI Agent Skill（包含執行 EDD 盲測、解決未觸發或品質不穩定問題、修剪冗長 Prompt）時調用。
  不適用於一般日常對話寫作、無特定流程規範的開放式聊天或非 Skill 架構之文章編修。
---

# Skill 製作與維護指南 (Skill Creation & Maintenance Guide)

## 1. 輸入參數與前置條件
* **`MUST`** 指定操作模式 `mode`: `[create | prune | audit]`（預設 `create`）。
* **`MUST`** 評估任務風險等級 `risk_level`: `[high | medium | low]`（預設 `medium`）。
* **`SHOULD`** 在設計範本或語法時，參考 `references/skill-template.md` 與 `references/pof-templates.md`。

---

## 2. 核心架構與漸進式披露 (Progressive Disclosure)
- **`MUST`** 採用三大元件結構：
  1. `SKILL.md`：**`MUST` 控制主檔 ≤ 50 行**，僅保留核心控制邏輯、規則強度標註與觸發邊界。
  2. `references/`：超過 15 行的範本、檢查表、術語表或參考範例，**`MUST`** 抽離至此。
  3. `scripts/`：確定性操作（如 API 呼叫、計算、格式化、語法驗證），**`MUST`** 外包至程式碼腳本。
- **漸進式披露三層載入**：
  - **L1 (Startup)**：載入 Name 與 Description（約 100 Tokens）。
  - **L2 (Triggered)**：觸發時動態載入 `SKILL.md`。
  - **L3 (On Demand)**：依需求動態讀取 `references/` 或執行 `scripts/`。

---

## 3. 製作時機與 EDD 測試流程

### 3.1 製作 Skill 的三大信號
1. **高頻重複**：同類型流程反覆出現。
2. **領域知識 (Domain Knowledge)**：包含獨有格式、團隊眉角與專案規範。
3. **高出錯成本**：需強制標準化品質與驗收標準。

### 3.2 產出路徑與 EDD 盲測 (Evaluation-Driven Development)
- **路徑 A（逆向工程）**：從成功的對話 Session 提煉可複用 Skill。
- **路徑 B（主動發起）**：以 PM 視角定義意圖與限制，由 Agent 建立框架。
- **EDD 盲測法**：**`MUST`** 先在無規範狀態下試跑任務，針對 Agent 的真實卡點與缺口（而非憑空腦補）精準補強防護與規則。

---

## 4. 撰寫規範、風控授權與避坑指南

### 4.1 風險分級與自主性授權 (Graduated Autonomy)
* **High Risk (Low Autonomy)**：涉及 DB 變更、刪除、部署。**`MUST`** 加入預檢腳本與 Human-in-the-loop 人工確認斷點。
* **Medium Risk (Medium Autonomy)**：產出規格、報告、重構。**`MUST`** 鎖定固定 Template 與必填欄位。
* **Low Risk (High Autonomy)**：發想、UX 探索。授權模型給定原則後自由推理。

### 4.2 規則強度與語意壓縮 (RFC2119 & Pruning)
* **`MUST`** 使用 **RFC2119** 標註所有規則強度（`MUST`、`MUST NOT`、`SHOULD`、`MAY`）。
* **`MUST`** 刪除所有客套話、角色設定廢話（如 "As an expert..."）與 LLM 基底常識。
* **`SHOULD`** 使用高語意密度專有名詞（如 TDD, DDD, Ubiquitous Language）取代長篇解釋。

### 4.3 三大避坑指南
1. **未自動觸發**：Name 用小寫橫線（如 `weekly-report`）；Description **`MUST`** 包含「做什麼」與「何時用」、第三人稱描述、加入自然對話觸發詞，並明確寫出「不適用邊界」。
2. **品質不穩定**：開放性任務提供「心法與原則」，保留推理彈性；客觀標準任務才寫硬性步驟。
3. **Context Rot (過長)**：主檔過長時引進 Subagent 執行獨立 QA 品管，或外抽 `references/`。

---

## 5. 長期維護與疊代機制
- **維護時機**：
  1. **底層模型升級時**：測試並移除過往為舊模型弱點所加的補丁。
  2. **工作流執行後覆盤**：執行後進行自我檢討，發現漏洞即刻修補。
- **重構三動作**：清理冗餘 ➔ 結構優化 ➔ 外抽模組。
- **雙 Session 優化法**：Session A（規範標準庫）對比 Session B（實戰執行紀錄），跨 Session 反饋優化。

---

## 6. 完成標準 (Definition of Done)
- [ ] 1. YAML Description 明確標註適用時機與明確排除邊界。
- [ ] 2. `SKILL.md` 主檔 ≤ 50 行，規則皆採用 RFC2119 標記。
- [ ] 3. 超過 15 行之範本/檢查表已解耦至 `references/`，確定性操作外包至 `scripts/`。
- [ ] 4. 已依 `risk_level` 配置對應的自主性限制（High Risk 包含 Human-in-the-loop 斷點）。
