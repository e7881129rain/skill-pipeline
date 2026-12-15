---
name: skill-creator
description: >-
  當需要建立新 AI Skill（mode=create）、重構修剪既有冗長 Skill/Prompt（mode=prune），
  或審查現有 SKILL.md 規範合規性（mode=audit）時調用。
  不適用於一般日常對話或非 Skill 架構之文章寫作。
---

# Skill Creator & Pruner

## 1. 輸入參數 (Parameters)
* `mode`: `[create | prune | audit]`（**`MUST`** 指定，預設 `create`）
* `target_input`: 需求描述（`create`）或原始檔案內容（`prune`/`audit`）（**`MUST`**）
* `risk_level`: `[high | medium | low]`（**`SHOULD`** 指定，預設 `medium`）
* `keep_examples`: `boolean`（預設 `false`；若為 `true`，**`MUST`** 抽離至 `references/`）

## 2. 執行流程 (Execution Loop)

### Step 1: 冗余修剪與語意壓縮 (Pruning & Guidance Words)
* **`MUST`** 刪除所有客套話、角色設定廢話（如 "As an expert..."）與模型已知常識。
* **`SHOULD`** 使用高語意密度專有名詞（如 `TDD`、`DDD`、`AST`、`ubiquitous language`、`shotgun surgery`）取代長篇解釋。
* **`MUST`** 使用 **RFC2119** 標註所有規則強度（`MUST`、`MUST NOT`、`SHOULD`、`MAY`）。

### Step 2: 結構解耦 (Progressive Disclosure)
* **`MUST`** 將主檔 `SKILL.md` 控制在 **50 行以內**，僅保留核心控制邏輯與觸發邊界。
* **`MUST`** 將超過 15 行的範本、檢查表或範例抽離至 `references/{topic}.md`，確定性腳本抽離至 `scripts/{name}.py`，並於主檔標註隨需加載條件。
* **`SHOULD`** 在建立或審查時讀取 `references/skill-template.md` 作為結構基準。

### Step 3: 風險分級與自主性設定 (Graduated Autonomy)
* **High Risk (`Low Autonomy`)**：涉及 DB 變更、檔案刪除、部署。**`MUST`** 強制加入預檢腳本與 `Human-in-the-loop` 人工確認斷點。
* **Medium Risk (`Medium Autonomy`)**：產出規格、報告、程式碼重構。**`MUST`** 鎖定固定輸出 Template 與必填欄位。
* **Low Risk (`High Autonomy`)**：發想、UX 探索。僅給定目標與評估原則，授權模型自由推理。

## 3. 完成標準 (Definition of Done)
- [ ] 1. YAML `description` 已明確界定「適用觸發時機」與「不適用邊界」。
- [ ] 2. `SKILL.md` 主檔 ≤ 50 行，所有贅字已清除且規則皆標註 RFC2119 強度。
- [ ] 3. 長篇範本或範例已成功解耦至 `references/`（若無則略過）。
- [ ] 4. 已依 `risk_level` 配置對應的自主性限制或人類確認點，並包含客觀 DoD。
