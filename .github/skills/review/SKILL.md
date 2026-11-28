---
name: review
description: "Defines the rubric-scored, closed-loop review of facilitator artifacts (domain story, requirements, story map, slice plan) and the cross-artifact system check: hard gates, 1–5 dimensions, an 85 threshold, the Evaluator Output contract, targeted correction, regression checks, and a 5-round stop policy. Use when reviewing an artifact or running the review loop."
---

# Review: Rubrics, Scoring, and the Closed Loop

The reviewer **scores**; the facilitator **revises**. This skill defines what the reviewer scores against (one rubric per artifact), how a score becomes a verdict, the fixed output contract, and the loop the facilitator runs around it.

*Source: Loop × Harness course deck (Standard Card / Definition of Done; 2-2 Targeted Correction; 3-1 Self-Review vs Evaluation; 3-2 Eval Set and Golden Set; 3-3 Rubric; 3-4 Responsibility Separation; 4-1 and 4-5 Retry Budget and Stop Policy; 5-3 System-level Evaluation). The rubric dimensions are built from the rules in the [grammar](../grammar/SKILL.md), [requirements](../requirements/SKILL.md), and [slicing](../slicing/SKILL.md) skills.*

## Principles

- **Generator ≠ Evaluator.** The facilitator produces an artifact; the reviewer only judges it and never rewrites it. *(Loop × Harness course deck, 3-4.)*
- **Clean context.** The reviewer sees only: the candidate artifact, its inputs (the user's answers and the approved upstream artifacts), the rubric below, and the previous round's Evaluator Output (for the delta). It does **not** see the facilitator's reasoning or justifications. *(3-4.)*
- **Evidence, not just a score.** Every dimension score and every gate result cites evidence: a source tag (`S1-3`, `A:S1-4a`; legend in the requirements skill), backbone column, step, story ID, slice, or diagram line. A score without evidence is invalid. *(3-1.)*
- **Checklist = floor, rubric = gradient.** Hard gates decide whether an artifact can ship at all; rubric dimensions say how good it is. A high average never hides a failed gate. *(3-3.)*
- **Local PASS ≠ system PASS.** Each artifact passing on its own is not enough; the artifacts must also agree with each other. *(5-3.)*

## Scoring

Each dimension is scored **1–5** using the anchors in its rubric (anchors are given for 1, 3, and 5; 2 and 4 sit between them). Each dimension has a weight `w` (1 = supporting, 2 = normal, 3 = core).

```
total = 100 × Σ(w × score) / (5 × Σw)        rounded to 1 decimal
```

- Full marks: **total = 100**, meaning every dimension scores 5 and every hard gate passes.
- **Artifact PASS** = no hard gate failed **AND** no dimension below 3 **AND** total ≥ **85**.
- **Why 85:** it requires a weighted average of at least 4.25 / 5, so an artifact where every dimension is merely "usable with gaps" (all 4s = 80) gets another round, while one or two non-core 4s still pass.
- The dimension floor (no score below 3) stops a single broken dimension from being averaged away. *(3-3: "total score hides incidents".)*
- Any failed hard gate makes the verdict FAIL regardless of the total.

**R8 (decision source):** Every decision or open question is tagged `[AGENT]` (the agent inferred it), `[USER]` (discussed and confirmed with the user), or `[OPEN]` (raised with the user, who doesn't know or hasn't decided; list it as an open issue). An untagged decision, or an `[AGENT]` inference presented as a `[USER]` decision, is a finding, scored under DS-D4, RQ-D2, SM-D1, or SP-D5 for the artifact under review. *(Defined in requirements R8.)*

## Rubric: domain story (`DS`, v1)

Applies to the sentence table and its Mermaid diagram (grammar G1–G12 and the diagram rules). The sentence table is the source of truth.

| Dim | Name | Rules | w | 1 | 3 | 5 |
|---|---|---|---|---|---|---|
| DS-D1 | Actors | G1, G2 | 2 | Actors are personal names or vague ("someone"); an actor is split across several icons | Roles are used, but one label is ambiguous or inconsistent | Every actor is a clear role or system, one icon each, all activities start from it |
| DS-D2 | Activities, work objects, labels | G3, G4 | 2 | Activities are nouns or missing; work objects are vague ("data", "stuff"); unlabelled elements | Mostly domain verbs and concrete work objects; one or two weak labels | Every activity is a domain verb, every work object a concrete domain noun, and every element is labelled |
| DS-D3 | Sentence structure and numbering | G5, G6 | 3 | Several sentences don't read "who does what with what (with whom)", or numbering is out of order | Readable, but one sentence is awkward or a parallel number is unjustified | Every sentence reads aloud as subject–verb–object (with whom); numbers in order; shared numbers only for declared parallel work or collaboration |
| DS-D4 | Annotations | G7, R8 | 1 | No setting annotation; variations or rules buried in sentences | Setting present; some assumptions or variations not annotated, or an assumption lacks its R8 tag | Whole-story setting plus annotations for terms, assumptions, variations, and `[EM candidate]` rules |
| DS-D5 | Granularity and length | G8, G9 | 2 | Mixed levels or UI steps ("clicks button"); far over 20 sentences | One level dominates, with one or two off-level sentences; or slightly over 20 | One consistent level throughout; about 20 sentences or fewer |
| DS-D6 | Continuity | G10 | 3 | Work objects appear from nowhere; steps don't connect | One small gap, flagged as an assumption or open question | Every work object has an origin and every sentence follows from the previous ones |
| DS-D7 | One scenario, no conditionals | G5, book ch. 2–3 | 2 | "If/else" branches or several scenarios mixed into one story | One alternative leaks in as a sentence instead of a separate story or annotation | One scenario per story; important alternatives are separate stories, small ones are annotations |
| DS-D8 | Diagram style | diagram rules, G11, G12 | 2 | Diagram is hard to read; loopbacks or request/response arrow pairs; work objects reused across sentences; title missing; meaningful colour used with no legend (G12) | Correct but cluttered; a receiver arrow uses a label that isn't a fitting preposition; or the title omits the story ID, scenario, or scope | Verb-only activity labels (`② borrow`); one work-object node per use; receiver arrows labelled with a fitting preposition (`to`, `from`, `with`, `in`); no loopbacks or request/response pairs; title names story ID, scenario, and scope; meaningful colour (if used) has a legend; an alternative story highlights what differs from the reference story |

Hard gates (each FAIL fails the artifact):

| Gate | Fails when |
|---|---|
| DS-HG1 | A sentence lacks an actor, an activity, or a work object (G5). |
| DS-HG2 | An actor appears as more than one node, or a sentence number is reused outside declared parallel work or collaboration (G2, G6). |
| DS-HG3 | The diagram contradicts the sentence table (a sentence missing, or a different actor, verb, or work object). |
| DS-HG4 | An activity arrow label contains an actor or work-object name (the work object is modelled as part of the activity). |
| DS-HG5 | A receiver arrow carries a sentence number. (In collaboration, the two actors' **activity** arrows share a number and verb; that is allowed.) |
| DS-HG6 | A sentence or annotation states a domain fact that is not in the user's answers and is not marked as an assumption (`[AGENT]`, R8). |

## Rubric: requirements (`RQ`, v1)

Applies to the kite- and sea-level requirements from steps 1–4 of the requirements skill (R1–R5, R7, R8); R6 is checked on the step 5 output (RQ-HG3).

| Dim | Name | Rules | w | 1 | 3 | 5 |
|---|---|---|---|---|---|---|
| RQ-D1 | Starting scenario | R1 | 1 | Step 1 story is an edge case or coarse overview | Important scenario, but granularity is uneven | Most important scenario (usually the happy path), medium to fine grained |
| RQ-D2 | Backbone validity | R2, R7, R8 | 2 | Backbone columns are features or UI screens, not activities | Mostly kite-level activities; one column isn't confirmed as system-supported | Every column is a kite-level requirement for an activity (or an R7 request + reply pair) the user confirmed the system should support |
| RQ-D3 | Exceptions as annotations | R3 | 1 | Errors and edge cases mixed into happy-path sentences | Most recorded as annotations; one leaks into the happy path | All exceptions, errors, and edge cases are annotations, and those that matter became requirements |
| RQ-D4 | Sentence-to-requirement mapping | R4 | 3 | Many sentences unmapped or mapped to several requirements | Each mapped sentence has one requirement, but a few new sentences are missing | Every new sentence maps to exactly one requirement (R7 merges share one), and every requirement cites valid sources |
| RQ-D5 | Story wording | Writing requirements | 1 | Stories lack actor, activity, or reason | Format followed; reasons generic | `As a <actor>, I want to <activity + work object> so that <reason>`, actor and wording taken from the story, reason from annotations or conversation |
| RQ-D6 | Placement and order | R5 | 2 | Stories float or sit under several columns; backbone out of time order | Placement right; one column out of order | Each story under exactly one column; backbone left to right in time order |

| Gate | Fails when |
|---|---|
| RQ-HG1 | A requirement has no source sentence, or cites a sentence that doesn't exist (R4). |
| RQ-HG2 | A story sits under no column or under two columns (R5). |
| RQ-HG3 | The step 5 output does not end by stopping for explicit human confirmation with the open questions listed (R6). |

## Rubric: story map (`SM`, v1)

Applies to the user story map table and its `block-beta` diagram (template, colour legend, map diagram rules, R7, and R8 in the requirements skill).

| Dim | Name | Rules | w | 1 | 3 | 5 |
|---|---|---|---|---|---|---|
| SM-D1 | Template completeness | map template, R8 | 2 | Several template sections missing | All sections present; merge/removal suggestions lack reasons or sentence numbers; or a decision is untagged | Persona/goal, source stories, Backbone, Steps, source sentences, stories, slice rows, merge/removal suggestions (reason + sentence numbers), open questions tagged `[AGENT]` / `[USER]` / `[OPEN]` |
| SM-D2 | Backbone and Steps | map template, R2, R5, R7 | 3 | Blue row holds steps or stories; steps not in time order | Rows correct; one step lacks source sentences or sits under the wrong backbone | Blue row = Backbone (kite groups); pink row = Steps in time order, each with source sentences; a request and its reply are one step and one story when they achieve one actor goal (R7) |
| SM-D3 | Story placement | map template, R5 | 2 | Stories not under steps or not grouped into slices | Placement right; slice grouping unclear in one place | Every yellow story under exactly one step and in exactly one slice row |
| SM-D4 | Slice boxes | map template | 1 | Slice boxes missing | Boxes present; a goal is generic | One green box per slice with its name and a specific goal inferred from its stories |
| SM-D5 | Legend and diagram | map diagram rules | 2 | Colours wrong; dashed slice lines, a human-gate box, or arrows | Legend right; minor layout drift | Green/blue/pink/yellow legend matches; `block-beta`; stories sit under their step; no dashed lines, gate box, or arrows |

| Gate | Fails when |
|---|---|
| SM-HG1 | A slice goal is blank. |
| SM-HG2 | The diagram does not render, or contradicts the table (a story under a different step, a missing step). |
| SM-HG3 | A step has no source sentence. |

**R7 (merge):** Merge a request activity and its reply into one kite-level requirement (one backbone step and its user story) when together they achieve the actor's goal. The backbone lists user goals, not individual activities, so merge or split sentences accordingly. Example: US-1 查詢某時段可用的會議室 = S1-1 (員工 查詢 可用會議室) + S1-2 (預約系統 提供 可用會議室清單 給 員工). *Source: Hofer & Schwentner, Domain Storytelling (Addison-Wesley), Chapter 11 "Working with Requirements", section "A Recipe for Breaking Down a Domain Story"; in the Alphorn example (Fig. 11.2 to 11.4), "Customer asks for offer" and "Salesperson offers contract for car" are condensed into one kite-level requirement, "offer contract".*

## Rubric: slice plan (`SP`, v1)

Applies to the slice plan and trace table (slicing SL1–SL8).

| Dim | Name | Rules | w | 1 | 3 | 5 |
|---|---|---|---|---|---|---|
| SP-D1 | Walking skeleton | SL1 | 3 | Slice 1 is a feature set, not end to end | Slice 1 spans every step, but some chosen stories aren't the thinnest | Slice 1 spans every step with exactly one thinnest story each; one business transaction runs end to end |
| SP-D2 | Pacing and rib priority | SL2 | 1 | Thickening has no pattern | About 2 steps per sprint, priority unexplained | About 2 steps per sprint; stories under each step ranked (ribs, not backbone) |
| SP-D3 | No pure incremental delivery | SL3 | 2 | End to end only reached in a late sprint | End to end in sprint 1, but later sprints finish steps one by one | Every sprint grows all major features a little |
| SP-D4 | Thinnest slice | SL4 | 2 | Stories aren't independently demonstrable | Mostly thin; tie-break order not applied | Each is the smallest observable result passing INVEST; ties broken by size, priority, ID |
| SP-D5 | Granularity | SL5, SL6, R8 | 2 | Stories span backbone activities or drop to UI level, silently | One too-coarse or too-fine story, flagged with a question | No story spans two kite activities or drops below sea level; flagged ones have a user question |
| SP-D6 | Traceability and coverage | SL7 | 3 | Trace table missing | Trace table present; counts wrong in one row | Every story traces to sentences; every supported activity's coverage is counted and above 0 |

| Gate | Fails when |
|---|---|
| SP-HG1 | Slice 1 misses a backbone step (SL1). |
| SP-HG2 | A story has no source, or a supported activity has zero coverage (SL7). |
| SP-HG3 | A story is unassigned or in two slices (SL8). |
| SP-HG4 | The slice plan was produced before the user confirmed the map. |

## System check (`SYS`)

Run once the slice-plan loop stops with PASS, on the latest approved version of every artifact; each SYS run counts as one round of the Phase C budget. *(Loop × Harness course deck, 5-3.)* System PASS requires every artifact's latest verdict to be PASS **and** all of these:

| Check | Passes when |
|---|---|
| SYS-X1 | Every story's source sentence exists in an approved domain story. |
| SYS-X2 | Every system-supported activity appears as a backbone step, and every step traces back to an activity. |
| SYS-X3 | Every story in the map appears in exactly one slice, and every story in the slice plan appears in the map. |
| SYS-X4 | Each diagram matches its table (domain story, story map). |
| SYS-X5 | Each step consumed only approved artifacts (no drafts, rejected, or old versions). *(4-5: Approved-only handoff.)* |

A failed check names the artifact to revise; that artifact re-enters its loop. In its Evaluator Output, SYS lists SYS-X1 to SYS-X5 under `hard_gates` and sets `dimensions`, `total`, and `threshold` to `null`.

## Evaluator Output contract

The reviewer returns exactly this block per artifact, every round. Fields are fixed so rounds can be compared; in round 1, `prev` and `delta` are `null`. *(3-4: fixed Evaluator Output; verdict = gate + rubric.)*

```yaml
review:
  iteration: 2/5
  artifact: domain-story        # domain-story | requirements | story-map | slice-plan | system
  version: v2
  rubric: DS v1
  dimensions:
    - {id: DS-D3, score: 5, prev: 4, evidence: "S1-1 to S1-9 read as subject-verb-object"}
    - {id: DS-D6, score: 3, prev: 3, evidence: "S1-3 records the borrower, but no sentence says how the member identifies themselves"}
  hard_gates:
    - {id: DS-HG4, result: PASS, evidence: "All arrow labels are number + verb"}
    - {id: DS-HG5, result: PASS, evidence: "Receiver arrows carry 'to'/'from' only"}
  total: 88.2
  threshold: 85
  verdict: PASS                 # PASS | FAIL
  delta:
    total: +6.4
    improved: [DS-D3]
    regressed: []               # any entry here is a REGRESSION finding
  findings:
    - id: F-1
      rule: G10
      dimension: DS-D6
      location: "S1-3"
      evidence: "Borrower identity appears without a prior sentence"
      error: "Plot hole: member identification is missing"
      action: "Ask the user how the member identifies at the desk; add the answer as a sentence, or keep it as an assumption annotation tagged [OPEN] if the user is unsure"
      owner: user               # facilitator = form fix; user = needs a domain fact
```

Each finding is a correction order: **Error → Action**, with the rule, location, and evidence. "Try again" is not an action. *(2-2.)*

## The closed loop

```mermaid
flowchart TD
  G["Facilitator produces artifact vN"] --> R["Reviewer scores it<br/>(rubric + hard gates)"]
  R --> F{"All artifacts<br/>score 100?"}
  F -- yes --> D["Stop: full marks<br/>deliver"]
  F -- no --> P{"All PASS and<br/>no gain vs last round?"}
  P -- yes --> D2["Stop: no progress<br/>deliver PASS version"]
  P -- no --> L{"Round 5<br/>reached?"}
  L -- yes --> H["Hard stop: best version,<br/>open findings, escalate to human"]
  L -- no --> C["Facilitator fixes flagged parts only<br/>(owner=user: ask the user first)"]
  C --> G
```

Copy this checklist for each review gate and tick it off every round:

```
- [ ] Send the reviewer the artifact, its inputs, and the previous Evaluator Output
- [ ] Check stop rules 1–3 in order
- [ ] Fix flagged locations only; ask the user about owner: user findings
- [ ] Re-review as version N+1; restore any regression
- [ ] Add the round to the iteration log
```

1. **Round 1:** the facilitator sends the artifact (plus its inputs) to the reviewer.
2. **On findings:** the facilitator applies **targeted correction**: it changes only the locations named in findings, following each Error → Action, and keeps everything that passed unchanged. No full rewrite. *(2-2.)* Findings with `owner: user` need a domain fact: the facilitator asks the user and never invents the answer; the loop waits for the answer.
3. **Re-review** the revised artifact as version N+1 in the next round, passing the previous Evaluator Output for the delta.
4. **Regression check:** a dimension that scored higher in the previous round must not drop, and a gate that passed must not fail. A drop is a `REGRESSION` finding; the facilitator restores the previous text of the affected part and tries a narrower fix. The round still counts.

### Stop rules (checked in this order after every round)

| # | Rule | Outcome |
|---|---|---|
| 1 | Every artifact in scope scores **100** (all dimensions 5, all gates PASS) | **Stop: full marks.** This can happen in round 1 or 2; no more rounds. |
| 2 | Every artifact **PASSES** the threshold, and this round's totals did not improve on the previous round's (no artifact gained) | **Stop: no progress.** Deliver the PASS version; list the remaining sub-5 findings as optional polish. |
| 3 | Round **5** reached and rules 1–2 not met | **Hard stop.** Deliver the best version, the remaining findings, and an escalation to the human. Do not start a sixth round. *(4-1, 4-5: retry budget, stop policy.)* |
| 4 | Otherwise | Revise flagged parts and run the next round. |

- A PASS that isn't full marks still gets another round, as long as the next round improves the score (rule 2 stops it as soon as it doesn't).
- **Best version** = the highest total among versions with no failed hard gate; if every version fails a gate, the one with the fewest failed gates, then the highest total.
- The budget is **5 rounds per review gate** (Phase A per story, Phase B step 5, Phase C slice plan with the system check). Waiting for a user's answer does not consume a round.
- Only an artifact that passed (**approved**) is handed to the next phase. *(4-5: Approved-only handoff.)* Existing human gates stay: a passing map still stops at step 5 for the user's explicit confirmation.

### Iteration log

The facilitator keeps one row per artifact per round and shows it with the final result:

| Round | Artifact | Version | Total | Gates failed | Verdict | Δ total | Findings fixed / open | Decision |
|---|---|---|---|---|---|---|---|---|
| 1 | domain-story | v1 | 81.8 | DS-HG4 | FAIL | — | 0 / 3 | revise |
| 2 | domain-story | v2 | 94.5 | — | PASS | +12.7 | 2 / 1 | revise |
| 3 | domain-story | v3 | 94.5 | — | PASS | 0.0 | 0 / 1 (owner: user) | stop: no progress |

## Calibration and versioning

- Rubrics are versioned (`DS v1`, …). When two reviews of the same artifact differ by more than one point on a dimension, sharpen that dimension's anchors and bump the version. *(3-3: calibration.)*
- Keep 1/3/5 calibration examples next to the golden set in the [slicing](../slicing/SKILL.md) evaluation section; when a real failure appears, add it as a permanent case and re-run the eval set to catch regressions. *(3-2.)*

## References

- Stefan Hofer & Henning Schwentner, *Domain Storytelling* (Addison-Wesley, 2021): https://domainstorytelling.org/book
- Loop × Harness course deck: internal course material, no public URL.
- Rubric dimensions, weights, the 85 threshold, the dimension floor, and the stop order: this repository.
