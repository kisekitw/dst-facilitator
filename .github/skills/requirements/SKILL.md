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
Persona / Goal: <persona> / <user goal>
Source stories: <story names and numbers>

| Activity (kite) | A1 <activity> | A1 <activity> | A2 <activity> | A2 <activity> |
|---|---|---|---|---|
| Backbone steps | B1 <step> | B2 <step> | B3 <step> | B4 <step> |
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

## User story map diagram (Mermaid)

The layout follows Jeff Patton's story map ([The New User Story Backlog is a Map](https://jpattonassociates.com/the-new-backlog/)): persona and goal on top, then activities, then steps as the backbone, then tasks grouped into slices.

Color legend:

| Color | Meaning |
|---|---|
| Green | User goal |
| Blue | Activities |
| Pink | Backbone steps |
| Yellow | User tasks / stories |
| Dashed grey bands | Release slices |
| Amber | Human gate |

Limitation: Mermaid auto-layout may not align tasks exactly under their step, so every label keeps its trace ID (e.g., `S1-2`).

```mermaid
flowchart TB
  U(["👤 &lt;persona&gt;"]) --- G["💎 &lt;user goal&gt;"]

  subgraph A1["Activity: &lt;kite activity 1&gt;"]
    direction LR
    B1["B1 &lt;step&gt;<br/>S1-1"] --> B2["B2 &lt;step&gt;<br/>S1-2"]
  end
  subgraph A2["Activity: &lt;kite activity 2&gt;"]
    direction LR
    B3["B3 &lt;step&gt;<br/>S1-3"] --> B4["B4 &lt;step&gt;<br/>S1-4"]
  end
  G --> A1 --> A2

  subgraph SL1["┄┄ Slice 1 · walking skeleton ┄┄"]
    direction LR
    US1["US-1 (S1-1)"] ~~~ US3["US-3 (S1-2)"] ~~~ US5["US-5 (S1-3)"] ~~~ US7["US-7 (S1-4)"]
  end
  subgraph SL2["┄┄ Slice 2 · thicken B1+B2 ┄┄"]
    direction LR
    US2["US-2 (S2-1)"] ~~~ US4["US-4 (S1-2)"]
  end
  subgraph SL3["┄┄ Slice 3 · thicken B3+B4 ┄┄"]
    direction LR
    US6["US-6 (A:S1-3)"] ~~~ US8["US-8 (S1-4)"]
  end
  A1 & A2 ~~~ SL1 ~~~ SL2 ~~~ SL3

  GATE{{"⏸ Suggest merge / removal · wait for human confirmation"}}
  SL3 -.-> GATE

  classDef goal fill:#e3f5df,stroke:#7bb36e,color:#1a3d14
  classDef persona fill:#eef4fb,stroke:#7b9cc4
  classDef step fill:#f9cfd9,stroke:#c46a80,color:#4a1020
  classDef task fill:#fdf3a6,stroke:#c9b23c,color:#3d3300
  classDef gate fill:#fde68a,stroke:#b45309,color:#5a2a00
  class U persona
  class G goal
  class B1,B2,B3,B4 step
  class US1,US2,US3,US4,US5,US6,US7,US8 task
  class GATE gate
  style A1 fill:#cfe3fb,stroke:#5b8bd0
  style A2 fill:#cfe3fb,stroke:#5b8bd0
  style SL1 fill:#f7f7f7,stroke:#999,stroke-dasharray:6 4
  style SL2 fill:#f7f7f7,stroke:#999,stroke-dasharray:6 4
  style SL3 fill:#f7f7f7,stroke:#999,stroke-dasharray:6 4
```
