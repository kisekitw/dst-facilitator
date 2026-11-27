---
name: slicing
description: 把已確認的 User Story Map 切成 sprint 切片（walking skeleton 優先、每 sprint 兩個 backbone 步驟），含粒度檢查、追溯計數與評測用 golden set / failure taxonomy。產出或審查切片計畫時使用。
---

# 切片規則

依據：Patton（story map、walking skeleton、prioritize the ribs not the backbone）、Cockburn（Walking Skeleton、Elephant Carpaccio）、Wake INVEST (2003)、Domain Storytelling ch4 / ch11 的粒度層級、Loop × Harness 課程投影片（3-2、4-2）。前提：map 已經人工確認。

## 規則

| ID | 規則 |
|---|---|
| S1 | **Walking skeleton 先於功能 (Cockburn, Patton)：** Slice 1 橫跨該 backbone 的**所有**步驟，每步恰好一張**最薄**的 story，端到端可走完一筆簡單業務交易。先打通骨架、整理結構（refactor before features），再加厚。 |
| S2 | **每 sprint 一條 backbone 的兩個步驟：** skeleton 之後，每個 sprint 加厚同一條 backbone 的約 2 個步驟。約 6 步的 backbone ≈ 1 個 skeleton sprint + 3 個加厚 sprint；「約 4 sprint」是啟發式，不是硬門檻。 |
| S3 | **禁止純增量：** 不能把前幾步做完、到後面 sprint 才第一次端到端（Patton：只增量不迭代接近瀑布）。發布策略可以跨多個 sprint，與開發策略分開。 |
| S4 | **最薄切片定義：** 讓 actor 完成該步驟的最小可觀察結果（sea 層級、可示範），通過 INVEST；同分時取 size 最小 → priority 高 → ID 小，結果可重現。 |
| S5 | **太粗：** 一張 story 追溯到 ≥ 2 個 kite 層級 backbone 活動，或等於整段旅程，或明顯不 Small（INVEST）。→ 不自行拆，問使用者是否對該活動再做更細的領域故事。 |
| S6 | **太細：** 落到 fish / clam 層級（UI 操作、只剩前置條件、沒有可獨立有意義的結果），或不 Valuable（INVEST）。→ 建議併回所屬 sea 層級 story 或降為任務 / 驗收例子。 |
| S7 | **追溯計數：** 每張 story 必須追溯到領域故事句子編號；統計每個 activity 被幾張 story 覆蓋。覆蓋 0 的「要支援」activity、或無來源的 story，皆為 FAIL。 |
| S8 | 每張 story 恰好指派到一個 slice（無遺漏、無重複）。 |

## 追溯計數表模板

| 句子 | Activity | Backbone | Stories | 覆蓋數 | Slice |
|---|---|---|---|---|---|
| S1-1 | <動詞 + 工作物件> | B1 | US-1, US-2 | 2 | 1, 2 |
| S1-4 | <…> | B3 | — | 0 ⚠ | — |

## 評測：Golden Set 與 Failure Taxonomy（Loop × Harness 3-2、4-2）

- **Eval Set** 是固定題目，**Golden Set** 是每題的期待結果；比較版本時要考同一組題。Golden ≠ 逐字相同：固定的是關鍵事實、必含項與不得出現項。
- Eval Set 至少涵蓋 **normal / edge / failure** 三種情境，刻意找會跌倒的地方，不只測 happy path。
- 起步約 10 題的小型代表題；真實失敗出現後，分類並補成永久考題。

Golden case 範例：

```yaml
id: GS-03
input: <已確認的 story map + 領域故事>
expect:
  must: [slice1 覆蓋所有 backbone 步驟, 每步一張 story, 每張 story 有來源句子]
  must_not: [一張 story 跨兩個 backbone 欄位, 後期才第一次端到端]
```

Failure taxonomy（先求穩定、可行動，不要分太細）：

| Type | 症狀 |
|---|---|
| `UNTRACED_STORY` | story 沒有來源句子或句子不存在 |
| `UNSUPPORTED_CLAIM` | 加入領域故事沒有的行為或事實 |
| `TOO_COARSE` / `TOO_FINE` | 違反 S5 / S6 |
| `SKELETON_INCOMPLETE` | Slice 1 沒覆蓋所有步驟，或一步多張 |
| `PURE_INCREMENTAL` | 違反 S3 |
| `DOUBLE_ASSIGN` / `UNASSIGNED` | 違反 S8 |
| `BLIND_EXPERT_COPY` | 照抄專家的現成解法為 TO-BE，未提出質疑（ch11 Limitations） |
