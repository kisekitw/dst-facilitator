---
name: slicing
description: Slices a confirmed user story map into sprints (walking skeleton first, about two backbone steps per sprint) with rules SL1–SL8, granularity checks, a trace table, and a golden set and failure taxonomy for evaluation. Use when producing or reviewing a slice plan.
---

# Slicing Rules

Each rule names its source inline; full links are under [References](#references). Precondition: the story map has been confirmed by a human. Rule IDs are `SL1`–`SL8`; `S1`, `S2`, … are domain story IDs.

## Rules

| ID | Rule |
|---|---|
| SL1 | **Walking skeleton before features:** Slice 1 spans **every** step of the backbone, with exactly one **thinnest** story per step, so one simple business transaction runs end to end. Get the skeleton working and refactor the structure first, then add features. *Source: Alistair Cockburn, [Walking Skeleton](https://web.archive.org/web/20140329201356/http://alistair.cockburn.us/Walking+skeleton); Jeff Patton, [The New User Story Backlog is a Map](https://jpattonassociates.com/the-new-backlog/) ("I always try to build this first").* |
| SL2 | **Two backbone steps per sprint:** After the skeleton, each sprint thickens about 2 steps of the same backbone. A backbone of about 6 steps ≈ 1 skeleton sprint + 3 thickening sprints. "About 4 sprints" is a heuristic, not a hard gate. *Source: team heuristic, inspired by Jeff Patton.* When thickening, **prioritize the ribs, not the backbone**: the backbone just is; rank the stories hanging under it. *Source: Jeff Patton, [The New User Story Backlog is a Map](https://jpattonassociates.com/the-new-backlog/).* |
| SL3 | **No pure incremental delivery:** Don't finish the first few steps and reach end-to-end only in a later sprint; build up all major features a little at a time instead. Release strategy may span several sprints and can differ from development strategy. *Source: Jeff Patton, story mapping: [The New User Story Backlog is a Map](https://jpattonassociates.com/the-new-backlog/); [User Story Mapping Presentation](https://jpattonassociates.com/user-story-mapping/).* |
| SL4 | **Thinnest slice:** The smallest observable result that lets the actor complete the step (sea level, demonstrable), passing INVEST. Break ties by smallest size, then highest priority, then lowest ID, so results are reproducible. *Source: Bill Wake (2003), [INVEST in Good Stories, and SMART Tasks](https://xp123.com/invest-in-good-stories-and-smart-tasks/); thin-slicing after Alistair Cockburn, [Elephant Carpaccio](https://alistaircockburn.com/Elephant-Carpaccio); tie-break order is a team rule.* |
| SL5 | **Too coarse:** A story traces to 2 or more kite-level backbone activities, equals the whole journey, or is clearly not Small (INVEST). → Don't split it silently; ask the user whether to run a finer-grained domain story for that activity. *Source: Bill Wake (2003), INVEST; goal levels after Alistair Cockburn, as used in Hofer & Schwentner, [*Domain Storytelling*](https://domainstorytelling.org/book) ch. 4; thresholds are a team rule.* |
| SL6 | **Too fine:** A story drops to fish or clam level (UI interactions, preconditions only, no independently meaningful result), or isn't Valuable (INVEST). → Suggest merging it back into its sea-level story or demoting it to a task or acceptance example. *Source: Bill Wake (2003), INVEST; goal levels after Alistair Cockburn, as used in Hofer & Schwentner, *Domain Storytelling* ch. 4; thresholds are a team rule.* |
| SL7 | **Trace counts:** Every story traces to domain story sentence numbers, and each activity's story coverage is counted. A supported activity with zero coverage, or a story with no source, is a FAIL. *Source: team rule; sentence numbering from Hofer & Schwentner, *Domain Storytelling*.* |
| SL8 | Every story is assigned to exactly one slice (none missing, none duplicated). *Source: team rule.* |

## Trace table template

Source tags as in the requirements skill: `S1-4` = story 1, sentence ④; `A:S1-4a` = the first annotation on that sentence.

| Sentence | Activity | Backbone | Stories | Coverage | Slice |
|---|---|---|---|---|---|
| S1-1 | <verb + work object> | B1 | US-1, US-2 | 2 | 1, 2 |
| S1-4 | <…> | B3 | — | 0 ⚠ | — |

## Evaluation: golden set and failure taxonomy

*Source: Loop × Harness course deck, evaluation modules (no public URL); the taxonomy types are a team adaptation.*

- The **eval set** is a fixed set of cases; the **golden set** is the expected result for each case. Compare versions on the same cases. Golden ≠ exact wording: what's fixed is the key facts, must-include items, and must-not-include items.
- Cover at least **normal, edge, and failure** cases. Deliberately look for where the agent will stumble, not just the happy path.
- Start with about 10 representative cases. When a real failure appears, classify it and add it as a permanent case.

Golden case example:

```yaml
id: GS-03
input: <confirmed story map + domain stories>
expect:
  must: [slice 1 covers every backbone step, one story per step, every story has a source sentence]
  must_not: [a story spanning two backbone columns, first end-to-end run only in a late sprint]
```

Failure taxonomy (keep it stable and actionable; don't over-split):

| Type | Symptom |
|---|---|
| `UNTRACED_STORY` | Story has no source sentence, or the sentence doesn't exist |
| `UNSUPPORTED_CLAIM` | Adds behavior or facts not in the domain stories |
| `TOO_COARSE` / `TOO_FINE` | Violates SL5 / SL6 |
| `SKELETON_INCOMPLETE` | Slice 1 misses a step, or has more than one story per step |
| `PURE_INCREMENTAL` | Violates SL3 |
| `DOUBLE_ASSIGN` / `UNASSIGNED` | Violates SL8 |
| `BLIND_EXPERT_COPY` | Copies an expert's ready-made solution into the TO-BE story without challenge |

## References

- Alistair Cockburn, "Walking Skeleton" (archived copy of alistair.cockburn.us): https://web.archive.org/web/20140329201356/http://alistair.cockburn.us/Walking+skeleton
- Alistair Cockburn, "Elephant Carpaccio": https://alistaircockburn.com/Elephant-Carpaccio
- Jeff Patton, "The New User Story Backlog is a Map" (2008): https://jpattonassociates.com/the-new-backlog/
- Jeff Patton, "User Story Mapping Presentation" (2008): https://jpattonassociates.com/user-story-mapping/
- Bill Wake, "INVEST in Good Stories, and SMART Tasks" (2003): https://xp123.com/invest-in-good-stories-and-smart-tasks/
- Stefan Hofer & Henning Schwentner, *Domain Storytelling* (Addison-Wesley, 2021): https://domainstorytelling.org/book
- Loop × Harness course deck: internal course material, no public URL.
- Team heuristics and rules (SL2 pace, tie-break order, SL5/SL6 thresholds, SL7, SL8, taxonomy types): this repository.
