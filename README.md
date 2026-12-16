# AI Skill 產出與運維流水線：工具套件完整使用指南

本指南整合筆記本中的所有 Skill 核心規範、模板與工具，為您建構一套標準化的 **AI Skill 產出、品管與長期維護流水線 (Skill Engineering Pipeline)**。

---

## 一、 工具套件定位與職責地圖

| 工具檔案 | 架構角色 | 核心功能與貢獻 |
| :--- | :--- | :--- |
| **`s0_ai-core-skills-playbook-slim`** | **總指揮控制塔** *(Control Tower)* | 提供系統級行為準則與 `/grill-me`, `/to-spec`, `/review` 等 Slash Commands，負責前置意圖對齊與邊界釐清。 |
| **`s1-skill-creation-and-maintenance-slim`** | **Skill 製作與維護憲法** *(Metagovernance)* | 只留憲法層：3 大製作信號、EDD 盲測法、三大避坑與雙 Session 維護機制（27 行瘦身版；結構解耦、RFC2119、風險分級、DoD 等執行規範統一由 s3 定義，不重複）。 |
| **`s3_skill-template` & `s3_standar_SKILL`** | **自動化編譯與修剪引擎** *(Compiler & Pruner)* | 執行 Skill 的標準化建立與精練，支援 `create \| prune \| audit` 模式，強制 RFC2119 語法與 `SKILL.md` ≤ 50 行極致解耦。 |
| **`s2_PoF Reviewer` & `s2_PoF-templates`** | **品管驗收與 EDD 測試門閘** *(Quality Gate)* | 執行理解力驗收 (Proof of Understanding)，審查功能、取捨、失敗條件與學習點，產出 `pof-report.html` 與 PR 規格。 |
| **`quality-gate`** | **產出品質門閘** *(Taste + Evals)* | taste 定義退稿門檻（MUST/SHOULD 分級，MUST 違反即退稿），evals 提供 Pass/Fail 考卷（情境/Pass/Fail/判定方式）；交付前攔截、交付後覆盤，只做品質判定不搶產出。 |
| **`vibe-security-chat_SKILL`** | **實戰領域 Skill 標竿範例** *(Benchmark)* | 展示高風險與高複雜度領域 Skill 的實作範例，包含安全憲法、數據流追蹤、四階段互動護欄與 Human-in-the-loop 人工斷點。 |

---

## 二、 五階段執行流水線 (Execution Pipeline)

```
[階段 0: 需求對齊] ➔ [階段 1: EDD 盲測風控] ➔ [階段 2: 生產與極致解耦] ➔ [階段 3: PoF 驗收 + Quality Gate] ➔ [階段 4: 長期維護修剪]
  (s0 Playbook)         (s1 憲法 / vibe-sec)      (s3 Template/SKILL)      (s2 PoF / quality-gate)       (s3 Pruner / 雙 Session)
```

### 1. 階段 0：需求對齊與意圖捕捉
- **主要工具**：`s0_ai-core-skills-playbook-slim.md`
- **關鍵動作**：
  - 開啟新 Session，調用 `/grill-me` 進行多輪對話以挖出隱性需求與業務邊界。
  - 對照 `s1-skill-creation-and-maintenance-slim` 的 **三大信號**（高頻重複、獨有領域知識、高出錯成本），確認是否符合建立 Skill 的必要性。

### 2. 階段 1：EDD 盲測與風險評估
- **主要工具**：`s1-skill-creation-and-maintenance-slim.md` & `vibe-security-chat_SKILL.md`
- **關鍵動作**：
  - **Evaluation-Driven Development (EDD)**：不安裝 SOP，讓 AI 進行無指令盲測跑一次任務，記錄模型真實卡點與失敗缺口。
  - **風險分級授權 (Graduated Autonomy)**：
    - **High Risk**：涉及 DB 刪除/部署，設定預檢腳本與強制人工確認斷點 (Human-in-the-loop)。
    - **Medium Risk**：涉及報告或 Code 重構，設定固定範本與必填欄位。
    - **Low Risk**：發想與 UX 探討，給予原則後授權模型自由推理。

### 3. 階段 2：標準化生產與極致解耦
- **主要工具**：`s3_standar_SKILL.md` & `s3_skill-template.md`
- **關鍵動作**：
  - 調用 `s3_standar_SKILL` (mode=create)，載入 `s3_skill-template` 結構。
  - **主檔極致瘦身**：`SKILL.md` 主檔控制在 **50 行以內**。
  - **規則強度標註**：採用 RFC2119 關鍵字（`MUST`, `MUST NOT`, `SHOULD`, `MAY`）。
  - **漸進式解耦**：長範例外抽至 `references/`，確定性邏輯寫成可執行腳本置於 `scripts/`。

### 4. 階段 3：品管驗收與交付沉澱
- **主要工具**：`s2_PoF Reviewer_p1.md` & `s2_PoF-templates_p2.md`
- **關鍵動作**：
  - 開啟 `s2_PoF Reviewer` 對話，針對完成的 Skill 或其執行產出進行 4 大維度質詢（功能邊界、架構取捨、失敗臨界點、經驗沉澱）。
  - 自動編譯並產出單一檔案 `pof-report.html` 與一鍵複製的 GitHub PR / Commit 敘述。
  - **`quality-gate` 產出自檢**：Skill 上線後每次產出（報告、通知、提醒）交付前，逐條對照 taste 退稿門檻、逐題跑 evals 考卷；MUST 級違反即退稿，Fail 只給最小修正並只重跑 Fail 題，不重寫整份。

### 5. 階段 4：長期維護與雙 Session 重構
- **主要工具**：`s3_standar_SKILL.md` (mode=prune | audit) & `s1-skill-creation-and-maintenance-slim.md`
- **關鍵動作**：
  - **維護時機**：底層模型升級時（移除舊補丁），或工作流執行後的覆盤反饋。
  - **雙 Session 重構法**：Session A 負責維護規範標準，Session B 跑真實執行紀錄，跨 Session 評估並回修 Skill。
  - **三大重構動作**：刪除冗餘資訊、重整結構、外抽龐大參考資料至 `references/`。
  - **`quality-gate` 考卷維護**：新錯誤被糾正時一案一條補進 evals（Fail 樣態）或 taste（新門檻）；規格變更時同步更新考卷，避免靜默過時；門檻只增不刪會膨脹，定期修剪。

---

## 三、 系統整合與自動化建議

1. **擴充 `s0 Playbook` 快捷指令**：
   - `/make-skill`：自動串接意圖對齊 ➔ EDD 盲測 ➔ 呼叫 `s3_standar_SKILL` 產出瘦身 `SKILL.md`。
   - `/prune-skill`：自動載入 `s3_standar_SKILL` (mode=prune) 執行冗餘清理與模組外抽。
   - `/quality-gate`：交付前對產出跑 taste 門檻＋evals 考卷自檢（mode=pre 攔截／mode=post 覆盤）。
2. **標準化 Definition of Done (DoD)**：
   - 在每個新 Skill 結尾加入通用 DoD 核取清單，將 PoF 理解驗收與安全斷點納入必填指標。

---

> 版本註記（2026-12-16）：s1 已瘦身為 `s1-skill-creation-and-maintenance-slim.md`（75→27 行），刪除與 s3 重複的結構解耦、RFC2119、風險分級、DoD 段落；執行規範以 s3 為唯一來源。原版 `s1-skill-creation-and-maintenance-v2.md` 保留備查。
> 版本註記（2026-12-16 續）：新增 `quality-gate`（taste 退稿門檻＋evals Pass/Fail 考卷），補上 AI-Agent-System-Builder 的 evals/taste 兩缺口；定位為階段 3 驗收與日常產出自檢，與 s2 PoF 分工（PoF 驗理解、quality-gate 驗產出）。
