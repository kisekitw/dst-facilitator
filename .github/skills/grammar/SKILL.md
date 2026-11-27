---
name: grammar
description: Domain Storytelling pictographic grammar (actors, work objects, activities, sentences, numbering, annotations) and a domain story template. Use when modeling or reviewing a domain story.
---

# Domain Storytelling Grammar

Source: Hofer & Schwentner, *Domain Storytelling* (2021).

## Rules

| ID | Rule |
|---|---|
| G1 | An **actor** is an active participant (person, group, or software system), labeled by **role or function** (e.g., "cashier"), not by personal name. |
| G2 | Each actor appears **only once** per story; all of its activities start from the same actor icon. |
| G3 | A **work object** is what actors work with (documents, information, physical things). Work objects **may appear many times** and may change icon when the medium changes. |
| G4 | An **activity** is a **verb** (an arrow) describing what an actor does with a work object. |
| G5 | Each sentence reads "**who does what with what (with / to whom)**": Actor → Activity → Work object (→ another Actor). |
| G6 | Sentences are **numbered** in order of occurrence. Parallel sentences may share a number, but use this **sparingly**. |
| G7 | **Annotations** explain domain terms, assumptions, variations, or anything noteworthy. They attach to an element, a sentence, or the whole story. Whole-story annotations (setting, preconditions) are especially important. |
| G8 | Keep a **consistent level of detail** throughout a story; UI interactions like "customer clicks button" mean you've gone too far. |
| G9 | Keep a story to about **20 sentences or fewer**; if longer, split it or check the granularity. |
| G10 | No **plot holes** between sentences (work objects appearing from nowhere, steps that don't connect). |

## Domain story template

```markdown
# Domain story: <story name>

## Scope
- Granularity: <coarse | medium | fine> (goal level: cloud / kite / sea / fish / clam)
- Point in time: <AS-IS | TO-BE>
- Domain purity: <PURE | DIGITALIZED>
- Setting (whole-story annotation): <when and where this story happens>

## Sentences
| No. | Actor | Activity | Work object | With/To | Annotation |
|---|---|---|---|---|---|
| 1 | <role> | <verb> | <work object> | <other role or system> | <optional> |
| 2 | | | | | |

## Annotations
- [Sentence n] <domain term / small variation / exception / edge case>
- [EM candidate] <business rule or decision point spotted>

## Assumptions
- <unconfirmed assumptions to check with the user>
```

## Domain story diagram (Mermaid)

Each sentence is drawn as subject, verb, object: the activity arrow starts at the **actor** node, carries **only the sentence number and the verb** (e.g. `② borrow`), and points to a **separate work-object node** (G4–G6). The actor and the work object are never written inside the arrow label. If the sentence has a receiver, a second arrow from the work object to that actor carries only a preposition (`to`, `from`, `in`) and no number, since each sentence is numbered once.

Actors are round nodes, used once per story (G1, G2); work objects are boxes, one node per use (G3); annotations are flag nodes joined with dotted links (G7); the whole-story setting annotation stands alone.

The diagram is generated from the sentence table above; the table stays the source of truth.

Example: ① Library system shows book list to Library member. ② Library member borrows book from Library system. ③ Library system records loan record. ④ Library system marks book.

```mermaid
flowchart LR
  %% Actors: one node per role, used once per story (G1, G2)
  R(["👤 Library member"])
  SYS(["🖥️ Library system"])

  %% Work objects: one node per use, may repeat (G3)
  W1["📄 book list"]
  W2["📕 book"]
  W3["📄 loan record"]
  W4["📕 book"]

  %% One sentence = actor -- "n verb" --> work object -- preposition --> receiver (G4-G6)
  SYS -- "① show" --> W1 -- "to" --> R
  R -- "② borrow" --> W2 -- "from" --> SYS
  SYS -- "③ record" --> W3
  SYS -- "④ mark" --> W4

  %% Annotations attach to a sentence or element (G7)
  N2>"② Only an available book can be borrowed"]
  N2 -.- W2
  N4>"④ book status: on loan"]
  N4 -.- W4
  N0>"Setting: library, TO-BE, PURE, kite level"]

  classDef actor fill:#eef4fb,stroke:#7b9cc4,color:#1d3557
  classDef wo fill:#fff7e0,stroke:#c9a23c,color:#3d3300
  classDef note fill:#f5f5f5,stroke:#999,color:#333
  class R,SYS actor
  class W1,W2,W3,W4 wo
  class N0,N2,N4 note
```
