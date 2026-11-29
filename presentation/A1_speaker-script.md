# Part A — Requirements and specification · speaker script

**Presenter:** ZUO Qian (Member A) · **Deck:** `A1_requirements-and-specification.pptx` (7 slides, ≈ 6–7 minutes)
**PDF:** `A1_requirements-and-specification.pdf`  ·  **Style:** title + one-line subtitle + three cards + bottom timeline

The same text is stored in the Notes pane of each slide. Every number below comes from
`docs/req/requirements.yaml` and its validators; nothing here claims team adoption.

---

## Slide 1 — Section page (~20 s)

> My part of the project is requirements and specification. Concretely: turning the team's
> improvement ideas into a requirement set that someone other than me can test — each item
> either passes or fails.
>
> One warning up front, because it matters for how you read the rest: what I show is my
> **proposed** set. The registry is `proposed_for_adoption` and the adoption record is still
> unsigned.

---

## Slide 2 — What we set out to improve (~70 s)

> The starting point is TradingAgents v0.7.1, which the team extends into a portfolio-aware
> research system: an optional portfolio enters a run only after explicit confirmation.
>
> Inside, it is still the same graph — four analysts, a bull/bear debate, a research manager, a
> trader, a risk discussion, a portfolio manager — producing a five-tier rating for a ticker on a
> date.
>
> It works. What it does not do is tell you when a run may be trusted, what it cost, or what
> exactly it looked at.
>
> So the goal was not to change the research strategy. It was to make the process trustworthy and
> checkable, in four areas: run outcome and evidence traceability, data honesty, output integrity,
> and governance. Each of those four became a group of requirement entries.
>
> The timeline is how I scoped the set: a dated change-log rule on 7 November, the rebaseline on
> v0.7.1 on the 10th, 25 entries after team review on the 12th, the final 36 on the 22nd, and the
> reconciled snapshot on team main on the 25th. Team division of work is on the shared slide that
> E presents, so I do not repeat it here.

## Slide 3 — How an idea became a requirement (~80 s)

> Requirements did not start as requirements. They started as meeting notes and review comments —
> box one. For example: "the system should tell me if data is missing." That is a wish; nothing
> in it can fail.
>
> To get from box one to box two I write the idea as a statement plus a fit criterion in the
> fixed form *given* the test harness, *when* this happens, *then* that assertion with a
> threshold. If I cannot write a test that can pass and can fail, it stays a proposal.
>
> Box three is the registry entry: an ID, a type, a MoSCoW priority, a status, and a statement of
> what the baseline already does versus what is still to build.
>
> The four checks at the bottom are the gate for every entry: testable, thresholded, prioritised
> and evidenced. A threshold written as "should be good" is not a criterion — every threshold in
> the registry is a count, a 0/0 rule, or a named parameter.

---

## Slide 4 — What a requirement looks like (~80 s)

> Here is one example end to end, REQ-TA-RUN-001, because every other rule leans on it.
>
> On the left, the wish: "if something goes wrong, the run should tell me what happened." The
> user might understand it, but we cannot test it — and a crash tells nothing.
>
> In the middle, the statement: every run ends with a run record; the outcome is COMPLETED or
> INCOMPLETE; an incomplete run names exactly one stop reason from a closed set of six — DATA,
> MODEL, BUDGET, INTERNAL_ERROR, PERSISTENCE_ERROR, INTERRUPTED; and the rating and the output
> check are separate fields.
>
> On the right, the fit criterion: given the offline fixture set, 100% of runs must produce a
> record that matches exactly one row of the validity table, zero completed runs may have an
> agent step with empty output, and every incomplete run has exactly one stop reason.
>
> That can be run tonight and it passes or fails. No judgement needed. If either side changes,
> it is a change-log entry.

---

## Slide 5 — Quality, cost and governance requirements (~60 s)

> The same shape covers the non-functional side. Reliability: no vendor or model failure may
> crash the run, and each run gets one immutable record named by its `run_id`.
>
> Cost is the one I would point at. The first version of the budget requirement was not
> provable. After Member B's reply it became: dispatch attempts ≤ successful reservations ≤
> CALL_CAP, where a reservation is single-use — one reservation authorises exactly one attempt.
> That is a bound a test can check.
>
> Security: retrieved text cannot change the policy or the check results; no keys or tokens in
> logs, reports, records or errors; the disclaimer comes first.
>
> And governance is written as requirements too, not as habits — the test plan is approved before
> implementation, prompt or model changes pass a semantic evaluation gate, the AI-use log must be
> updated, and the registry itself is validated against its schema by a blocking check.

---

## Slide 6 — Refined by review, not rewritten by whim (~60 s)

> The set was refined by dated review, not rewritten at a whim — and that includes a review that
> caught my own checking tooling.
>
> The code review on 10 November added the baseline-evidence column, and the team review on 12
> November cut the scope to research only. On 22 November I made the final-scope decision: 34 to
> 36 entries, because the course requires invariant entries.
>
> The 24 November independent review is the one I want to mention. It found that the six files had
> been published at the repository root instead of `docs/req/`, that the validator accepted four
> inputs it claimed to reject, and that a scope line cited a withdrawn GUI identifier. All of
> those are fixed, and they are recorded in the change log with their root causes.
>
> Three IDs were withdrawn rather than left vague — the GUI and two safety entries — and withdrawn
> IDs keep their numbers and are never reused.

## Slide 7 — Clear acceptance conditions, and an honest status (~60 s)

> Where this leaves us. There are 36 active entries: 23 Must, 11 Should, 2 Could. Ten are
> partially covered by the v0.7.1 baseline; 26 are proposed for this release.
>
> Acceptance is defined, not implied: 45 given/when/then criteria across the 36 entries, 19
> numbered cross-record rules on top of the JSON Schema, and 32 negative fixtures, each of which
> must fail for its stated reason — so that a green validation run means something.
>
> The validator today prints: 36 requirements, 3 withdrawn, 0 errors, 0 warnings.
>
> And the honest part: validating is not the same as being correct, and neither is being
> approved. The set is still `proposed_for_adoption` with an empty signature record, and some
> crosswalk rows with Member C are unconfirmed. I am handing over a proposed set with defined
> acceptance, not a signed one. Over to B on architecture and implementation.

---

## Timing and handover

| Slide | Budget | Cumulative |
|---|---|---|
| 1 | 0:20 | 0:20 |
| 2 | 1:10 | 1:30 |
| 3 | 1:20 | 2:50 |
| 4 | 1:20 | 4:10 |
| 5 | 1:00 | 5:10 |
| 6 | 1:00 | 6:10 |
| 7 | 1:00 | 7:10 |

If time is short, drop slide 5's general list and keep only COST-002 and GOV-002, then go
straight to slide 7.

## Likely questions

- **"Who approved this set?"** Nobody yet. It is `proposed_for_adoption`; the adoption record in
  §6 of `req-final-scope-A-2026-11-22.md` has empty signature boxes. A cannot sign on behalf of
  the team.
- **"Is 36 the final number?"** It is the number in `requirements.yaml` today, and it grew from
  34 because two course-mandated entry types (invariants, governance) had to be added.
- **"If the validator is green, are the requirements right?"** No. The validator checks the
  registry's structure and cross-record consistency; the 32 negative fixtures show it can fail.
  Whether a criterion measures the right thing remains a review question.
- **"How many rules does the validator have?"** 19 numbered cross-record rules plus the JSON
  Schema constraints. A's written report says "twenty-nine-rule validator" by counting schema and
  cross-record checks together; the slide uses the count that can be read off `validate.py`.
- **"How did you avoid inventing thresholds?"** Each threshold is either derived from the code
  (e.g. `CALL_CAP`), stated by a requirement owner (B, E), or marked `proposed` until it is.
