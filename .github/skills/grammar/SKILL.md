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
