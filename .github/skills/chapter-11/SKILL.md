---
name: chapter-11
description: 第 11 章 recipe——把領域故事拆成 kite/sea 層級需求（user stories），再組成 User Story Map。從領域故事產出需求與 story map，或審查 story map 時使用。
---

# 從領域故事到需求與 Story Map (ch11)

依據：Hofer & Schwentner,《Domain Storytelling》(2021) ch11 “A Recipe for Breaking Down a Domain Story”。
前提：一個團隊在一個 bounded context 內支援一個業務流程，且能接觸 domain experts。(ch11)

## 五步驟（依書中原文整理）

1. **從最重要的情境建模：** 以中到細粒度（MEDIUM- to FINE-GRAINED）建立領域故事，從最重要的情境開始（通常是 happy path）。PURE 與 DIGITALIZED 的 TO-BE 故事都可以。
2. **Kite 層級需求形成 backbone：** 對故事中**每個 activity** 問「新系統要不要支援它？」。要支援的，就寫一條 **kite 層級**需求。這些需求成為 backlog 的 backbone。
3. **Alternatives 與 edge cases：** 建模替代情境，必要時再做更細的領域故事；例外、可能錯誤、edge cases 等資訊**記成 annotations**。
4. **一句一需求：** 走過新故事與 annotations，**每個新句子**寫一條 kite 或 sea 層級需求；檢查 annotations，該成為需求的也寫下來。
5. **掛到 backbone 下：** 把細粒度需求對應到 backbone，形成 User Story Map。

結果是有結構的 kite/sea 層級 backlog，**不會完整、也不是每條都可以馬上實作**。(ch11) 書中也強調這不是由上而下的瀑布式拆解，粗細之間會來回。(ch11)

## 寫法

- User story 對應領域故事句子：`As a <actor>, I want to <activity + work object> so that <reason>`；reason 常來自 annotations 或對話。(ch11)
- User story 是「promise for a conversation」，文字只是副產品。(ch11)
- Annotations 裡出現商業規則或 decision point → 標成 Example Mapping 候選。(ch11 Adapt the Recipe)
- 每條需求都必須記下來源句子編號（例如 `S1-3` = 故事 1 第 3 句），供 slicing 追溯。

## 規則（供 reviewer 檢查）

| ID | 規則 |
|---|---|
| C1 | 步驟 1 的故事是最重要的情境（通常 happy path），中到細粒度。 |
| C2 | backbone 每一欄是 kite 層級需求，且對應一個「要由系統支援」的 activity。 |
| C3 | 例外 / 錯誤 / edge cases 以 annotation 記錄，沒有混進 happy path 句子。 |
| C4 | 每個新句子恰好對應一條需求；需求都有來源句子編號。 |
| C5 | 每張 story 掛在一個 backbone 欄位下；backbone 由左到右依時間排列。 |
| C6 | 步驟 5 呈現 map 與合併 / 移除建議後，已停下等待人工確認。 |

## User Story Map 模板

```markdown
# User Story Map：<流程名稱>
來源故事：<故事名稱與編號>

| Backbone（kite） | B1 <活動> | B2 <活動> | B3 <活動> | B4 <活動> |
|---|---|---|---|---|
| 來源句 | S1-1 | S1-2,3 | S1-4 | S1-5 |
| Stories（sea） | US-1 <…> (S1-1) | US-3 <…> (S1-2) | US-5 <…> (S1-4) | US-7 <…> (S1-5) |
| | US-2 <…> (S2-1) | US-4 <…> (S1-3) | US-6 <…> (A:S1-4) | |
| ---- Slice 1：walking skeleton ---- | | | | |
| ---- Slice 2 ---- | | | | |

## Backbone 合併 / 移除建議
- 合併 B2 + B3：<理由>（S1-2..4）
- 移除 B4：<理由，例如此活動不需系統支援>

## 待確認
- <需要使用者決定的事項>  ← 停在這裡，等待確認
```
（`A:S1-4` 表示來自句 S1-4 的 annotation。）
