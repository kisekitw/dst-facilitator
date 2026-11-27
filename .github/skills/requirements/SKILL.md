---
name: requirements
description: Break domain stories down into kite- and sea-level requirements (user stories) and organize them into a user story map. Use when deriving requirements or a story map from domain stories, or when reviewing a story map.
---

# From Domain Stories to Requirements and a Story Map

Source: Hofer & Schwentner, *Domain Storytelling* (2021), "A Recipe for Breaking Down a Domain Story".
Assumptions: one team supports one business process within a bounded context and has access to domain experts.

## The five steps

1. **Model from the most important scenario:** Build a medium- to fine-grained domain story, starting with the most important scenario (usually the happy path). PURE and DIGITALIZED TO-BE stories both work.
2. **Kite-level requirements form the backbone:** For **every activity** in the story, ask whether the new system should support it. If so, write one **kite-level** requirement for it. These requirements become the backbone of the backlog.
3. **Alternatives and edge cases:** Model alternative scenarios and, if needed, finer-grained domain stories. Record exceptions, possible errors, edge cases, and similar information **as annotations**.
4. **One requirement per sentence:** Walk through the new stories and annotations. For **every new sentence**, write one kite- or sea-level requirement. Check the annotations and write down the ones that should become requirements.
5. **Map under the backbone:** Map the fine-grained requirements to the backbone, creating a user story map.

The result is a structured backlog of kite- and sea-level requirements. It **won't be complete, and not every item will be ready to implement**. This is not a strict top-down, waterfall decomposition; the conversation moves back and forth between coarse and fine.

## Writing requirements

- A user story maps onto a domain story sentence: `As a <actor>, I want to <activity + work object> so that <reason>`. The reason often comes from annotations or conversation.
- A user story is a "promise for a conversation"; the text is a by-product.
- When an annotation contains a business rule or decision point, flag it as an Example Mapping candidate.
- Every requirement records its source sentence number (e.g., `S1-3` = story 1, sentence 3) so slicing can trace it.

## Rules (for the reviewer)

| ID | Rule |
|---|---|
| R1 | The step 1 story is the most important scenario (usually the happy path), medium- to fine-grained. |
| R2 | Each backbone column is a kite-level requirement tied to an activity the system should support. |
| R3 | Exceptions, errors, and edge cases are recorded as annotations, not mixed into happy path sentences. |
| R4 | Each new sentence maps to exactly one requirement; every requirement has a source sentence number. |
| R5 | Each story sits under one backbone column; the backbone runs left to right in time order. |
| R6 | At step 5, after presenting the map and merge/removal suggestions, the agent stopped to wait for human confirmation. |

## User story map template

```markdown
# User story map: <process name>
Source stories: <story names and numbers>

| Backbone (kite) | B1 <activity> | B2 <activity> | B3 <activity> | B4 <activity> |
|---|---|---|---|---|
| Source sentences | S1-1 | S1-2,3 | S1-4 | S1-5 |
| Stories (sea) | US-1 <…> (S1-1) | US-3 <…> (S1-2) | US-5 <…> (S1-4) | US-7 <…> (S1-5) |
| | US-2 <…> (S2-1) | US-4 <…> (S1-3) | US-6 <…> (A:S1-4) | |
| ---- Slice 1: walking skeleton ---- | | | | |
| ---- Slice 2 ---- | | | | |

## Backbone merge / removal suggestions
- Merge B2 + B3: <reason> (S1-2..4)
- Remove B4: <reason, e.g., this activity doesn't need system support>

## Open questions
- <decisions the user needs to make>  ← stop here and wait for confirmation
```
(`A:S1-4` means the story comes from an annotation on sentence S1-4.)
