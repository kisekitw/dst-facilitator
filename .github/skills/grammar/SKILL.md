---
name: grammar
description: Domain Storytelling 圖像語言文法（actor、work object、activity、句子、編號、annotation）與領域故事表模板。訪談建模或審查領域故事時使用。
---

# Domain Storytelling 文法 (ch2)

依據：Hofer & Schwentner,《Domain Storytelling》(2021) ch2，範圍因子見 ch4。

## 規則

| ID | 規則 | 出處 |
|---|---|---|
| G1 | **Actor** 是故事中的主動角色（人、群組、軟體系統），以**角色或職能**命名（例如「收銀員」），不用人名。 | ch2 |
| G2 | 每個 actor 在一個故事中**只出現一次**；所有與它相關的 activity 都從同一個 actor 圖示出發。 | ch2 |
| G3 | **Work object** 是 actor 操作的東西（文件、資訊、實物），**可重複出現**；媒介改變時可換圖示。 | ch2 |
| G4 | **Activity** 以**動詞**表示（箭頭），描述 actor 對 work object 做的事。 | ch2 |
| G5 | 每句讀作「**誰 做什麼 對什麼（和 / 給 誰）**」：Actor → Activity → Work object（→ 另一個 Actor）。 | ch2 |
| G6 | 每句依發生順序**編號**；平行發生的句子可共用同一編號，但**少用**。 | ch2 |
| G7 | **Annotation** 補充說明領域用語、假設、變體或值得注意的事；可附在元素、句子或整個故事上。整個故事的 annotation（情境、前提）特別重要。 | ch2 |
| G8 | 整個故事保持**一致粒度**；出現「customer clicks button」這類 UI 操作代表太細。 | ch4 |
| G9 | 故事長度約 **≤ 20 句**；過長就拆故事或檢查粒度。 | ch5 |
| G10 | 句子之間不能有 **plot holes**（工作物件憑空出現、前後接不起來）。 | ch6 |

## 領域故事表模板

```markdown
# 領域故事：<故事名稱>

## Scope (ch4)
- Granularity：<粗 / 中 / 細>（goal level：cloud / kite / sea / fish / clam）
- Point in time：<AS-IS | TO-BE>
- Domain purity：<PURE | DIGITALIZED>
- 情境（whole-story annotation）：<這個故事在什麼情況下發生>

## 句子
| No. | Actor | Activity | Work object | With/To | Annotation |
|---|---|---|---|---|---|
| 1 | <角色> | <動詞> | <工作物件> | <另一角色或系統> | <可選> |
| 2 | | | | | |

## Annotations
- [句 n] <領域用語說明 / 小變體 / 例外 / edge case>
- [EM候選] <看到的商業規則或 decision point>

## Assumptions
- <尚未確認、需要向使用者確認的假設>
```
