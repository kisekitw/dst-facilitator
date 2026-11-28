---
name: requirements
description: Breaks domain stories down into kite- and sea-level requirements (user stories) with the five-step recipe and rules R1–R8 (request/reply merge, decision tags [AGENT]/[USER]/[OPEN], source tags such as S1-1), and organizes them into a user story map with a Mermaid template. Use when deriving requirements or a story map from domain stories, or when reviewing either.
---

# From Domain Stories to Requirements and a Story Map

Source: Hofer & Schwentner, *Domain Storytelling* (2021), "A Recipe for Breaking Down a Domain Story".
Assumptions: one team supports one business process within a bounded context and has access to domain experts.

## The five steps

1. **Model from the most important scenario:** Build a medium- to fine-grained domain story, starting with the most important scenario (usually the happy path). PURE and DIGITALIZED TO-BE stories both work.
2. **Kite-level requirements form the backbone:** For **every activity** in the story, ask whether the new system should support it. If so, write one **kite-level** requirement for it; a request and its reply that together achieve one actor goal share one requirement (R7). These requirements become the backbone of the backlog.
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
| R2 | Each backbone column is a kite-level requirement tied to an activity the system should support (or to a request and its reply merged under R7). |
| R3 | Exceptions, errors, and edge cases are recorded as annotations, not mixed into happy path sentences. |
| R4 | Each new sentence maps to exactly one requirement (an R7 merge maps its request and reply to one shared requirement); every requirement cites its source sentence numbers. |
| R5 | Each story sits under one backbone column; the backbone runs left to right in time order. |
| R6 | At step 5, after presenting the map and merge/removal suggestions, the agent stopped to wait for human confirmation. |
| R7 | Merge a request activity and its reply into one kite-level requirement (one backbone step and its user story) when together they achieve the actor's goal. The backbone lists user goals, not individual activities, so merge or split sentences accordingly. Example: US-1 查詢某時段可用的會議室 = S1-1 (員工 查詢 可用會議室) + S1-2 (預約系統 提供 可用會議室清單 給 員工). Source: Hofer & Schwentner, *Domain Storytelling* (Addison-Wesley), Chapter 11 "Working with Requirements", section "A Recipe for Breaking Down a Domain Story"; in the Alphorn example (Fig. 11.2 to 11.4), "Customer asks for offer" and "Salesperson offers contract for car" are condensed into one kite-level requirement, "offer contract". |
| R8 | Every decision or open question is tagged with its source: `[AGENT]` (the agent inferred it), `[USER]` (discussed and confirmed with the user), or `[OPEN]` (raised with the user, who doesn't know or hasn't decided; list it as an open issue). Applies to every artifact (domain story annotations and assumptions included) and to decisions such as whether a missing story (e.g. cancel booking) should be supported. An assumption not yet asked is `[AGENT]`. |

## User story map template

```markdown
# User story map: <process name>
Persona / Goal: <persona> / <user goal>
Source stories: <story names and numbers>

| Backbone (kite) | K1 <backbone activity> | K1 <backbone activity> | K2 <backbone activity> | K2 <backbone activity> |
|---|---|---|---|---|
| Steps | B1 <step> | B2 <step> | B3 <step> | B4 <step> |
| Source sentences | S1-1 | S1-2, S1-3 | S1-4 | S1-5 |
| Stories (sea) | US-1 <…> (S1-1) | US-3 <…> (S1-2) | US-5 <…> (S1-4) | US-7 <…> (S1-5) |
| | US-2 <…> (S2-1) | US-4 <…> (S1-3) | US-6 <…> (A:S1-4) | |
| Slice 1: Walking Skeleton · goal: <one-line business goal inferred from its stories> | | | | |
| Slice 2 · goal: <…> | | | | |

## Backbone merge / removal suggestions
- Merge B2 + B3: <reason> (S1-2, S1-3, S1-4)
- Remove B4: <reason, e.g., this activity doesn't need system support>

## Open questions
- [OPEN] <decisions the user needs to make>  ← stop here and wait for confirmation
```
`S<story>-<sentence>` = story number - sentence number (the circled number); `A:S<story>-<sentence>` = an annotation on that sentence; add `a`, `b`, … when one sentence has several (`A:S1-4a`, `A:S1-4b`). Tag every decision or open question `[AGENT]`, `[USER]`, or `[OPEN]` (R8).

Each slice's goal is written by the facilitator, inferred from that slice's stories, and is never left blank.

## User story map diagram (Mermaid)

The layout follows Jeff Patton's story map ([The New User Story Backlog is a Map](https://jpattonassociates.com/the-new-backlog/)): persona and goal on top; the blue backbone row (kite-level groups); pink steps beneath it as columns; yellow stories under each step, grouped into slices; and one green box per slice on the right holding the slice name and its goal. There are no dashed slice lines, no human-gate box, and no arrows.

Colour legend:

| Colour | Meaning |
|---|---|
| Green | User goal and slice name/goal boxes |
| Blue | Backbone |
| Pink | Steps |
| Yellow | User stories |

`block-beta` places each story exactly under its step.

```mermaid
block-beta
  columns 13
  U["👤 User / persona"]:2 G["💎 User goal"]:2 space:9

  A1["Backbone 1"]:3 A2["Backbone 2"]:4 A3["Backbone 3"]:4 space:2
  s1["Step"] s2["Step"] s3["Step"] s4["Step"] s5["Step"] s6["Step"] s7["Step"] s8["Step"] s9["Step"] s10["Step"] s11["Step"] space:2

  block:Slice1:11
    columns 11
    a1["US"] a2["US"] a3["US"] a4["US"] a5["US"] a6["US"] a7["US"] a8["US"] a9["US"] a10["US"] a11["US"]
    b1["US"] b2["US"] b3["US"] b4["US"] b5["US"] b6["US"] b7["US"] b8["US"] b9["US"] b10["US"] b11["US"]
  end
  R1["📄 Release Slice 1: Walking Skeleton<br/><br/>🎯 Goal: &lt;one simple business<br/>transaction runs end to end&gt;"]:2

  block:Slice2:11
    columns 11
    c1["US"] c2["US"] c3["US"] c4["US"] c5["US"] c6["US"] c7["US"] c8["US"] c9["US"] c10["US"] c11["US"]
    d1["US"] d2["US"] space d4["US"] d5["US"] space:2 d8["US"] d9["US"] space d11["US"]
  end
  R2["📄 Release Slice 2<br/><br/>🎯 Goal: &lt;business outcome<br/>this slice delivers&gt;"]:2

  classDef persona fill:#eef4fb,stroke:#7b9cc4,color:#1d3557
  classDef goal fill:#e3f5df,stroke:#7bb36e,color:#1a3d14
  classDef act fill:#cfe3fb,stroke:#5b8bd0,color:#10305c
  classDef step fill:#f9cfd9,stroke:#c46a80,color:#4a1020
  classDef task fill:#fdf3a6,stroke:#c9b23c,color:#3d3300
  classDef doc fill:#e3f5df,stroke:#7bb36e,color:#1a3d14
  class U persona
  class G goal
  class A1,A2,A3 act
  class s1,s2,s3,s4,s5,s6,s7,s8,s9,s10,s11 step
  class a1,a2,a3,a4,a5,a6,a7,a8,a9,a10,a11,b1,b2,b3,b4,b5,b6,b7,b8,b9,b10,b11,c1,c2,c3,c4,c5,c6,c7,c8,c9,c10,c11,d1,d2,d4,d5,d8,d9,d11 task
  class R1,R2 doc

  style Slice1 fill:#ffffff,stroke:#ffffff
  style Slice2 fill:#ffffff,stroke:#ffffff
```
