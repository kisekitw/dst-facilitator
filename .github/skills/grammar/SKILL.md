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

Actors are round nodes, used once per story (G1, G2); work objects are boxes and may repeat as separate nodes (G3); each activity is an arrow labeled "<sentence no.> <verb>" (G4–G6); annotations are flag nodes joined with dotted links (G7).

The diagram is generated from the sentence table above; the table stays the source of truth.

```mermaid
flowchart LR
  %% Actors: one node per role, used once per story (G1, G2)
  A1(["👤 &lt;role A&gt;"])
  A2(["👤 &lt;role B&gt;"])
  S1(["🖥️ &lt;system&gt;"])

  %% Work objects: may repeat, so each use gets its own node (G3)
  W1["📄 &lt;work object 1&gt;"]
  W2["📄 &lt;work object 2&gt;"]
  W1b["📄 &lt;work object 1&gt;"]

  %% Sentences: who does what with what, to whom (G4, G5, G6)
  A1 -- "1 &lt;verb&gt;" --> W1 -- "1 to" --> A2
  A2 -- "2 &lt;verb&gt;" --> W2 -- "2 in" --> S1
  S1 -- "3 &lt;verb&gt;" --> W1b -- "3 to" --> A1

  %% Annotations: attach to a sentence or element (G7)
  N1>"Sentence 2: &lt;variation / edge case&gt;"]
  N1 -.- W2
  N0>"Setting: &lt;when and where&gt; · TO-BE · PURE · kite level"]
```
