# 新一代 SKILL.md 標準結構範本 (Reference Template)

> 當 `skill-creator` 執行 `create` 或 `prune` 模式時，依此結構輸出目標 `SKILL.md`：

```markdown
---
name: <skill-name-slug>
description: >-
  當需要<具體觸發動作與解決的問題>時調用。
  不適用於<明確排除的相近情境>。
---

# <Skill Title>

## 1. 輸入參數與前置條件
* **`MUST`** `target`: <必填輸入說明>
* **`SHOULD`** 讀取 `references/<checklist>.md`（僅在<特定條件>時加載）。

## 2. 執行步驟 (Execution Steps)
### Phase 1: <階段名稱> (<High | Medium | Low> Autonomy)
1. **`MUST`** <核心控制動作 1>
2. **`SHOULD`** <建議動作 2>

### Phase 2: <高風險確認或驗證> (Low Autonomy)
1. **`MUST`** 執行確定性檢查：`python3 scripts/validate.py`
2. 若涉及不可逆異動，**`MUST`** 暫停並等待人類明確確認後再執行。

## 3. 完成標準 (Definition of Done)
- [ ] 1. <具體產出物或驗證狀態 1>
- [ ] 2. <所有 MUST 規範皆已滿足>
- [ ] 3. <無未處理之阻塞錯誤>
```
