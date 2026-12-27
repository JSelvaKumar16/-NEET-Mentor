# NEET Mentor 2028 — Technical design document

**Design for engineering and academic review · Revision 1.2 (v2.3) · 27 December 2026**  
**Baseline:** PRD v2.3, full Class XI and XII. **Delivery contract:** phases P01–P09 plus P02B, P03B and P06B, acceptance cases AC01–AC57 and AG01–AG08.  
[Architecture and decision record](NEET-2028-Architecture.md) · [PRD](NEET-2028-PRD.md) · [Implementation plan](NEET-2028-Implementation-Plan.md) · [Functional flow](NEET-2028-Functional-Flow.md) · [Logical architecture](NEET-2028-Logical-Architecture.md) · [Drawings](NEET-2028-Architecture-Views.pdf) · [Build prompts](NEET-2028-Prompts.md)

## 1. Implementation contract

A first release must preserve the history required to answer four questions: **What exactly was shown? What did the learner submit? What help had they received at that instant? Which rules and key produced the reported result?** Store those facts before deriving mastery, trends or next steps. An editor must also be able to account for every objective and for the rights, review and purpose of each available question family.

Use `apps/web/` for React, TypeScript, Vite and the AG-UI client adapter, `services/api/` for FastAPI routes, `services/worker/` for the worker and scheduling (LangGraph only if the P01 spike passes AG03, otherwise a plain durable job table, Architecture decision A10 as amended), and `neet/{domain,agents,adapters,contracts}/` for shared Python services. Store declarative, versioned prompts and evaluations in `prompts/` and `evals/`. Keep migrations in `alembic/`, reviewed source policy in `sources/` and lockfiles in the repository. Existing installations retain data through versioned migrations. Generate frontend command types from OpenAPI. Python owns all authoritative business commands.

**Interpretive decisions for review.** Practice commits an answer on **Check** or final **Submit set**. An editable test choice stays a draft until submission/deadline. An ink commitment can be immutable before that deadline. The 2026 marking profile determines marks independently of help history. Only a first eligible unassisted test or delayed review can produce independent evidence. In a strict paper rehearsal, recording an OMR sheet after time closed is a capture step. These decisions reconcile PRD §§5, 8, 9 and 10 and have explicit tests below.

## 2. Logical data model and invariants

Use opaque IDs and explicit revision IDs. Store UTC instants for persistence, an IANA time zone and a captured local date where calendar arithmetic matters. An example ID in an API payload is illustrative. All personal child tables carry an owner reference or a checked parent FK chain. Composite FKs enforce household coherence wherever a row references both household and learner. Published content may be shared within its permitted use. A private upload has a different namespace and cannot become a global bank record through an automatic import.

| Aggregate / representative relations | Required fields, relationships and constraints |
| --- | --- |
| Household, Membership, Learner, Consent | Principal, household, roles, assigned learner, consent purpose/provider/version/time/revocation, nickname, timezone. A reviewer grant is independent of family membership. Session resolves an authorised actor and selected learner. |
| SourceDocument, SourceRevision, SyllabusVersion, ExamProfileVersion | Authority, title, year, URL, page/bullet, reviewer, effective scope. Exam profiles have ordinary/compensatory timing, section cardinalities, optional-section selection rules for historical forms, marking version, medium, accommodations and administration. A 2028 target can reference an earlier adopted profile. |
| Unit, StatementVersion, Objective, ObjectiveMapping | Unit stable ID (PHY01–20, CHE01–20, BIO01–10), source scope and locator, depth/qualifier, named subcomponent, unresolved flag, mapping approval and stable objective ID. A split statement can require several objectives. Count the statement once. |
| SchoolEdition, Chapter, TopicPath, PathObjective, ObjectiveEdge | Edition/year/board, class, parent path and labelled edges such as prerequisite or application. School paths map many-to-many to objectives. Validate acyclic prerequisite edges, allow cross-links with different semantics and prevent dangling references. |
| SelectionRevision, ScopeSnapshot | Saved name, inclusion/exclusion paths, class filters, edition, revision, resolved objective IDs, syllabus version, capture time. A saved scope can evolve. A started activity keeps its snapshot. |
| LessonRevision, Scene, MapEdge, AssetRevision | Objective links, foundation/derivation/examples, scene states and control bounds, narration cues/transcript, alt data, map edges, print layout, exposure-family references, checked reading reference. Pin versions in study sessions. |
| Family, FamilyAlias, ItemRevision, ItemObjective, Option, InstructionalKey | Stable canonical family, four stable option IDs for a new MCQ, one scoring subject, primary objective, required secondary objectives and proof, pool eligibility, difficulty/basis, language, stem/figure, private key/rationales/hints. A historical key can have exceptional status. Preserve family lineage when merging aliases. |
| SourceUse, ReviewDecision, Publication, CalibrationReport | Rights scope and expiry, source class, administration/date, booklet, locale, item locator, option order, official key revision. Draft/independent review/publish/retire decisions reference actor and item version. Preserve author ID and reject self-approval of scored originals. Form reports reference exact versions and corpus. |
| Activity, Slot, ResponseDraft, HelpEvent, Attempt, FirstExposure | Type, mode, learner, scope, position, item revision/family, saved option, version, first choice or blank, attempt number, assistance timing, serving activity, initial exposure source, independent eligibility. Retry always has a new attempt ID and a parent attempt. |
| Blueprint, Preflight, FormRevision, FormSlot, SeriesReservation | Confirmed integer quotas, input/catalogue revision, eligibility/exposure epoch, candidate assignment, solver status, subject counts, ordered item versions, option-position map and profile/key version. Reservation uniqueness is per learner/series and canonical family. |
| Sitting, CaptureBatch, CaptureEntry, Dispute, ScoreRevision, ScoreLine | Deadline, mode, state, appeared flag, captured or saved answers, source, adjudication evidence, revision chain/reason, raw marks, max, status. A score line references slot, source answer and key revision. Distinct dispute types for marking and response capture. |
| EvidenceEvent, ObjectiveProjection, ReviewTask, PlanRevision, ExternalObservation | Learner, objective/family, scored fact and cause, eligibility reason, supersedes, introduction local date, due offset, actual delay, remedial link, period and track. External coaching records specify source/max without fabricating item attempts. |
| Paper, PageRevision, PaperEntry, StimulusRevision, SolutionRevision, ExportRevision | Owner, version, ordered page position, printed section/number/subpart, stable entry ID, page region, dependencies, transcription confidence and confirmation, input revision, solution provenance and state. Export manifest pins every entry and status. |
| Job, Outbox, IdempotencyRecord, Audit, DeletionRequest | Operation scope, request comparison value, receipt, lease owner/token/expiry, retry count, progress, input generation, cancellation and terminal timestamps. Logs link to entities through opaque IDs. Store only the minimum retained deletion markers needed for recovery. |
| EvaluatorSpec, FactRow, LabelRegistry, VerificationReceipt, GoldenItem, OracleCase, AuditRecord, TierPause | Restricted-grammar spec and revision, fact fields and review state, check classes, independence, audit status, eligible tiers, reviewer identity and pause reason. See §14. Receipts are append-only |
| Misconception, OptionMisconception, ErrorModeResult, MistakeHypothesis, DiagnosticProbe, ConfidenceTag, TimeObservation, NotebookEntry, RepeatedMistakeFlag | Hypotheses never touch marks or first pass. At most one probe per wrong attempt. Notebook and flag are rebuildable projections. See §15 |
| TeachingSession, StrategyAttempt, StylePreference, LevelSetting | State machine, rotation record, check family, confidence and result. Style shown only past thresholds. Level override persists. See §16 |
| SchedulerState, Card, CardReview, DailyLoad | Per-objective stability and difficulty, cold-start ladder, cards that require a source row, capped load. Original due dates never rewritten. See §17 |
| Template, SceneInstance, Shortcut, ShortcutVerification, WellbeingSettings, StudyPattern | Template and parameter schema with invariants, verified fast methods with Use when and Do not use when, wellbeing choices and aggregate patterns. See §§14.8, 18 |
| ConsentGrant, BackupReceipt, SpendReservation | Purpose, provider, data class and revocation. Encrypted off-host backup and verification. Reservation before dispatch. See §§14.7, 18 |
| DashboardProjection, NextAction | Rebuildable projections with denominators, small-sample suppression and a reason plus an evidence link per action. See §21 |

### Relational enforcement

| Invariant | Enforcement |
| --- | --- |
| One first commitment per learner/activity/slot | Unique first-pass row on activity + slot. Further attempts reference it. All writes validate ownership and slot membership. |
| At most one live strict test per learner | Unique partial index on learner for active timed/strict sittings. Starting a new one first finalises any expired one. Paper transcription waiting for a scan is separately guarded against viewing its key. |
| One original score per sitting, appendable revisions | Unique (sitting, revision number), single parent for each subsequent revision and atomic compare of current revision before appending. |
| No duplicate reviews or deliveries | Unique (learner, objective, introduction cycle, checkpoint) for the scheduled task. Retries have separate IDs. Unique job identity for operation, input version and output type. |
| Idempotent commands | Unique (actor, operation, idempotency key), compare canonical request, then return the original receipt or conflict on reuse with a different body. Handle expiry independently of stored receipts. |
| Publish immutable versions | Signed-off versions become read-only under domain rules, with new revisions for changes. Publication status/rights can block new deliveries without mutating the original snapshot. |
| Source identity and order | Distinguish exam/sitting/series/locale/printed number and, where applicable, section. Key on stable option ID. Map printed position using the exact form’s option order. |
| One confidence tag per first commit, Practice only | Unique (attempt) on `ConfidenceTag`. Reject on any sitting. Post-test notes are stored with `retrospective = true` and excluded from calibration. |
| Teaching loop is bounded | `StrategyAttempt` count per (session, objective) ≤5. A sixth write is rejected and the state becomes PARKED. Check family must differ from every earlier family in the session. |
| Off-host backup before a real learner | A learner row cannot be marked `real` until a verified `BackupReceipt` exists (§18). |
| Query performance | Index scope edges in both directions, usable publications by scope/source/pool, learner+canonical family, outstanding tasks by learner/due date, sitting+deadline, job state+lease expiry and paper+ordinal. Index projections by learner, track, objective and period. |

## 3. Contracts at the browser/API boundary

Use versioned JSON routes under `/api/v1`. The v2.3 routes are in §21. Client-selected learners and resources are checked against the authenticated actor on every request. Use server-generated timestamps and a request ID. Mutating POST commands accept an `Idempotency-Key`. Editable resources use `If-Match` or an equivalent explicit version for optimistic concurrency. Use cursor pagination for question catalogues, papers and histories. Stream large exports through protected downloads. The browser receives an explicit public view model for its role and mode.

| Method and path (prefix omitted) | Input → result | Important condition |
| --- | --- | --- |
| GET /profiles, GET /curriculum/tree | Adopted year, school edition, class, parent path → child nodes, availability and coverage | Retain unresolved statements in coverage. |
| POST /scopes/resolve, POST /selections | Selected paths, exclusions and filters → union, display paths, counts and immutable scope or saved revision | Empty scope returns actionable validation. A class change previews removals. |
| POST /study-sessions, POST /study-sessions/{id}/events | Frozen scope, budget and depth → plan. Scene step, prediction, bookmark or introduction → updated position | Retries preserve one event and original date. |
| GET /lessons/{revision}, GET /maps, POST /revision-packs | Approved scope/revision → lesson, labelled graph + outline, or PDF job | Lesson delivery records exposure to actually served teaching examples. |
| GET /questions, POST /practice-sets | Scope, source, grade, difficulty, mix, requested count → eligible summaries or concrete practice set | Catalogue previews exclude solutions. Enforce purpose pools and source rights. |
| PUT /activities/{id}/slots/{slot}/draft, POST /activities/{id}/slots/{slot}/commit | Choice ID or null, expected revision → accepted draft or frozen first result | Validate membership and mode. Exam drafts do not expose correctness. |
| POST /activities/{id}/slots/{slot}/help, POST /activities/{id}/slots/{slot}/retries | Hint/Coach/reveal acknowledgement, or parent attempt → next permitted teaching step or new spoiler-free retry | Recheck exam lock and commit assistance before releasing content. |
| POST /practice-sets/{id}/submit, GET /activities/{id}/review | Final choices → first-pass counts and review index | Review defaults to key-collapsed. Use an explicit reveal command for a solution. |
| POST /preflights, GET /preflights/{id}, POST /sittings | Blueprint + scope → verified assignment token, progress or shortage. Confirmation → active sitting | Never expose sealed item IDs in preflight. Validate token/current eligibility at issue. |
| POST /sittings/{id}/submit, GET /sittings/{id}/result | Close request → immutable receipt and original/current score | Duplicate submission returns original receipt. Unresolved paper capture returns pending/provisional. |
| POST /sittings/{id}/captures, PATCH /captures/{id}/entries/{entry}, POST /disputes | Code and paper evidence → capture batch. Confirmed reading or dispute → new adjudication | Capture review hides key and distinguishes capture from intended answer. |
| POST /papers, POST /papers/{id}/pages, PATCH /papers/{id}/entries/{entry} | Upload/mode → paper. Ordered sources → page batch. Confirmed text/crop → new entry revision | Ownership, consent, durable ordering and partial progress. |
| POST /papers/{id}/solve, POST /papers/{id}/exports, GET /jobs/{id}, GET /artifacts/{id} | Confirmed entries/mode → bounded job. Requested paper generation → immutable manifest and protected PDF when ready | Check generation and authorisation at publish and download. |
| GET /reviews/due, POST /reviews/{id}/start, GET /parent/weekly, POST /plans/{id}/accept | Date/learner or proposal revision → due work, two-item check, sourced facts or accepted weekly plan | Parents see permitted learners only. Show projection timestamp and local-date range. |
| POST /editor/revisions, POST /editor/reviews, POST /editor/publications | Draft, independent decision or scoped approval → versioned change | Rights, reviewer and academic prerequisites are verified server-side. |
| POST /editor/series/preflight, POST /editor/calibrations | Form-series constraints and reference manifest → validated assignments and evidence report | A software-only test cannot create an academic signature. |
| POST /household/exports, DELETE /papers/{id}, DELETE /learners/{id} | Authorised export or confirmed deletion → owner-scoped job/receipt | Revoke access immediately, clean up asynchronously and report completion or residuals. |

**Example contract for a mini test.** The following is the request body for a scoped preflight. The scope contains enough selected topics for integration. The two integrated items occupy positions among the ten.

```json
{
  "scopeSnapshotId": "scope_example_17",
  "examProfileId": "neet-ug-2026-standard",
  "mode": "mini_test",
  "count": 10,
  "difficultyCounts": {"Direct": 2, "Easy": 2, "Medium": 3, "Hard": 2, "Very Hard": 1},
  "integratedCount": 2,
  "source": "reviewed_original",
  "unseenOnly": true,
  "timeLimitMinutes": 15
}
```

A feasible reply contains an opaque preflight token, its expiry, counts by dimension and the exact scope/profile revisions. A proven shortage provides a machine-readable reason and alternatives for explicit learner acceptance.

```json
{
  "status": "infeasible",
  "code": "BLUEPRINT_SHORTAGE",
  "conflicts": [{"dimension": "difficulty", "value": "Very Hard", "requested": 1, "eligible": 0}],
  "alternatives": [{"action": "edit_difficulty_mix"}, {"action": "broaden_scope"}],
  "sittingCreated": false
}
```

**Failure semantics.** Use 401 for unauthenticated calls, 403 for known disallowed actions, and 404 where disclosing a private object would reveal another household. Use 409 for conflicting revisions, stale assignments, expired write windows, missing reveal acknowledgements or exam locks. A changed-resource response lets the learner reload safely. Use 422 for an invalid blueprint or invalid public input, 202 for pending asynchronous work, and a successful preflight response with `infeasible` for a valid, unsatisfiable blueprint. A transient provider or solver error includes a recoverable status and request ID. Never convert a provider outage into zero eligible questions.

## 4. Curriculum, learning and editorial workflow

**Resolve one selection.** Expand each chosen parent within the selected class and edition, subtract explicit exclusions within that branch, map paths to adopted objective IDs and take a distinct union. Retain the contributing paths for display. Removing a child from one included parent blocks that path. A second independently selected path may still include the shared objective. Explain that provenance in the preview and offer an explicit global removal when the student means “exclude everywhere”. Scope edits never mutate snapshots used by prior activities.

**Coverage is a four-way calculation.** Use all adopted, in-scope official statement IDs as the denominator, including entries awaiting reconciliation. For each statement resolve its required objective set. Mark mapped only after the complete requirement has approved links. Mark taught if all required objectives have approved teaching. Assessable if independent published families exist as specified. Learner-evidenced if each required objective has the qualifying evidence for the selected threshold. Publish the threshold, numerator, denominator and evidence tier. Report the same coverage stages for the AI-checked course with explicit tier filters. An unknown denominator is “reconciliation pending”. School-only and prerequisite concepts have their own status. Check the 50 unit IDs, 18 practical Physics entries and subcomponents, Chemistry practical groups, Biology correction, CHE07 cross-year strands and shared BIO03/BIO07 boundaries.

**Lessons.** A narrow scope opens its lesson. A broad scope groups objectives into resumable modules. An approved lesson pack contains explanations at selectable depth, prerequisite checks, two worked representations, cue/condition, misconception, transfer suggestion and retrieval. A scene record contains input domains, transitions, state values, accessible labels, narration cue/time and prediction-before-reveal behaviour. Render SVG/HTML and text from the same state. Validate capacitor invariants for a disconnected ideal device: fixed charge, falling capacitance as separation increases, rising potential and rising stored energy. User can navigate step/back, play/pause/replay or read the transcript. A graph projection merges common objectives and preserves labelled edges. Render separate groups for unrelated topics. A map node can start a narrower scope. Print A4 per selected topic/chapter and an indexed pack with overview for broad selections. Include bookmarked position, formula conditions, one distinction, a trap and three hidden-answer recall prompts.

**Publication.** The independently human-reviewed route below governs certification. Section 13 also defines automatic formative publication. Validate item family, type, locale, option uniqueness, key, rationale per option, three increasing hints, accessible figure, scope, difficulty basis and classification. Save an independent solution before revealing the author key to the reviewer. A disagreement returns to revision or adjudication. Editor reviews an exact revision, then publishes it. For PYQs require authentic stem/figure, original option order and final key matched to sitting/booklet/language, with display rights for the intended use. Check scope, rights expiry and retrievability at delivery. Retire a disputed original from new scored sittings while keeping the historical record. The ten examples in PRD §12 are original review samples. Use an isolated test profile for fixture decisions. Record exposure if shown to the learner.

**Curriculum upgrades.** A proposed year imports as an inactive source revision. Diff statements and rules. Classify add/remove/narrow/clarify/map-change. Show effects on lessons, items, existing forms and coverage denominator. For routine uncontested updates, the adoption service verifies official source identity, notice scope, reconciliation and regression fixtures before activating a version. Conflicting interpretations remain staged under the prior labelled profile until resolved by a definitive correction or a qualified review. Reuse stable objectives only where meaning is preserved. Record qualified equivalence for others. Pin existing sessions to old revisions. A historical replay reads its own order, optional sections, timings and keys. Reference an earlier profile while formal 2028 rules are pending.

## 5. Practice, tutor and eligibility

1. Resolve selected scope and source (original/PYQ/both), quotas, availability and prior exposure. For multiple topics or a whole subject, propose at least one genuine integrated family within the total when stock permits. An integrated item has at least two necessary objectives inside the selection and a recorded explanation of how each is needed. Interleaving spreads distinct items across branches. Surface shared cross-subject relationships without counting an item twice in subject totals.
2. When the stem is delivered, record exposure atomically with the delivery receipt. The current delivery stays eligible in its own session if there was no prior exposure. A refresh is the same delivery. A visible worked example, translation, PDF issue, Coach reveal or known external exposure affects subsequent first-seen claims. A preflight preview with counts alone discloses no item.
3. In Solve, persist the selected option as revisable draft. In Practice, **Check** commits the first response and returns feedback. **Hint** atomically increments a bounded level and returns only that step. A repeated request with the same idempotency key returns the same hint. Use server ordering to settle a hint/commit race. No final choice is highlighted. Coach before answer requires acknowledgement and marks the family solution-seen even if the learner subsequently selects the correct answer.
4. In Coach, return objective/conditions, givens and target, method selection, worked steps, units or biological distinctions, answer check, rationale per option, takeaway, concept map and hidden-answer transfer prompt. For canonical items use approved content or a validated rendering grounded in it. For new uploaded material label tutor-derived guidance, ask for missing information, and flag disagreements. **Check my work** identifies the first unsupported step. The model has no scoring, publication, permission or database tools.
5. On practice set submission commit only uncommitted slots. Blanks are explicit. Freeze the first-pass summary. Review filters support all, correct, wrong, skipped, hints, Coach and bookmarks. Open a retry with collapsed key. Opening the solution is a separate recorded action. Retrying creates another linked attempt. An ordinary practice answer, including a correct unaided one, remains practice evidence. A qualifying fresh test/review may later demonstrate independent mastery.
6. For PYQ teaching, preserve the official stem/order and key revision. Mark three hints, maps and Coach rationales as editorial additions. Missing rights, wrong language or unmatched booklet excludes an item from verified stock. Offer explicit filter changes when the stock is empty.

**Tutor adapter contract.** Request fields include action, authorised mode, source class, item/paper-entry revision, next allowed hint, confirmed problem and applicable approved context. The client never chooses the private prompt or key. Output is a validated structure with status, student message, referenced content IDs, optional next question and assistance kind. If output is malformed, stale or grounded in the wrong item, use approved local teaching material or return “needs review”. Recheck exam lock before delivering asynchronous results. Only minimum, consented input may leave the host. Keep per-job budget counters, timeout, cancellation and a bounded retry for transient failures. Model failure must preserve the student’s attempt and the private source.

## 6. Form assembly, sealed stock and calibration

**Boundary.** Direct, Easy, Medium, Hard and Very Hard are reviewed product labels. For a mini test accept 5/10/15 or a custom positive count, one level or a distribution, timed or untimed, sources and integrated count. Convert percentages to displayed whole counts before confirmation. For mutually exhaustive categories use largest remainder, with a stable documented tie order. For overlapping tags show exact integer targets independently. A historical replay uses its original form. New form construction is for original or explicitly custom sittings.

**Candidate set.** Query immutable versions by rights, review state, audit status (a full form accepts audited items only, §14), locale, purpose pool, selected objectives, current scope fit and exposure. Keep the relationship between each family and its eligible item versions. A version with expired rights cannot be substituted by an unapproved sibling. For teaching/private items with multiple revisions, enforce at most one version of a family per form and per fresh series. Resolve alias/translation merges before allocation.

**Implementation choice.** Run the pinned Python OR-Tools CP-SAT adapter in a bounded worker process. Pass only the integer problem and eligibility identifiers. The Python assessment service independently validates any returned assignment. Preflight and bulk series use the same constraints. [OR-Tools solver and status definitions](https://developers.google.com/optimization/cp/cp_solver)

| Constraint or result | Implementation |
| --- | --- |
| One position per selected item | Binary inclusion per form and candidate version, exact total and scoring-subject cardinality. Each item has exactly one scoring subject. |
| Distinct and disjoint | Sum across all versions/aliases of a family ≤1 over a fresh series. Exclude past exposures and incompatible reserves. Printed option order or translations do not create new families. |
| Exact blueprint | Sum eligible variables by difficulty/source and integrated flag to their target counts. A selected item may simultaneously satisfy numerical, graphical and integrated dimensions. Apply required coverage or explicitly agreed sampling for branches. |
| Proposed variation | Use secondary tie preferences for variety after satisfying all hard constraints. Store the selected ordered versions and option map so replay never requires reproducing a random solve. |
| Validated solution | Independently recompute all counts, rights, required-topic membership and family uniqueness from the returned IDs. FEASIBLE or OPTIMAL supports the specific verified assignment. |
| Shortage | Return a simple cardinality shortage when available. For incompatible combinations, a witnessed conflict or a proven infeasible solve explains why the current blueprint cannot be met. Suggest uncommitted alternatives. |
| Unknown/error | A time limit without solution/proof is unknown. An invalid model is an internal failure. Queue a bounded retry, adjust workload or show previously proved lower-bound availability. Do not display a speculative maximum. |
| Series capacity | Test requested K jointly. A feasible K proves “at least K”. To claim a maximum below K, prove larger feasible counts impossible or provide a valid upper bound meeting the verified assignment. |

**Race handling.** Solve outside the database write transaction against captured catalogue and exposure epochs. Preflight stores a short-lived candidate assignment server-side. On confirmation, take a short transaction, check current profile, rights, exact candidate eligibility, exposure and reservations. Either reserve/issue the whole form and assign one live sitting, or return stale-preflight and rebuild. Stop the write transaction before expensive rendering or solver work. Repeated start requests return the original sitting. A series reservation is distinct from exposure. Issue of a readable paper to the learner (including print handoff) creates exposure. Sealed forms awaiting issue stay unexposed.

**Operational inventory.** Six full 2026-profile forms require six separate assignments each containing 45 Physics, 45 Chemistry and 90 Biology. The 270/270/540 lower bounds exclude teaching, previously seen and unaudited stock. Subject distribution across Biology study tags is editorial unless verified for that form. Show verified lower bounds, shortages by constraint and the effect of a new exposure.

**Calibration report.** Pin source manifests by sitting/booklet, deduplicate alternate codes/translations, preserve overlapping re-exams, lawful use, syllabus compatibility and scope of each claim. Record expert estimates separately from observations. Under PRD §7, aim for at least three comparable independent administrations for distribution claims. Double-code at least 30 items per subject in the series and evaluate ≥85% agreement separately on primary objective and format. For four dimensions (grade, demand, format and visual dependence), flag a form share outside the observed range by more than max(5 percentage points, one item’s share of that subject). Preserve small denominators and reasons for exceptions. Only use provisional group item statistics at the proposed floor of 100 consented comparable first exposures per item. Flag unusual distractors, timing and item–rest performance for review. A signed calibration decision applies only to that form version. Without evidence label it reviewed practice or an engineering fixture as appropriate.

## 7. Sittings, first-pass scores, keys and corrections

```stateDiagram-v2
    [*] --> Active
    Active --> Finalising: Digital submit or deadline
    Active --> AwaitingCapture: Paper time closed
    AwaitingCapture --> CaptureReview: Sheet or manual responses received
    CaptureReview --> Provisional: Unresolved reading or key
    CaptureReview --> Finalising: Responses confirmed
    Provisional --> Finalising: Adjudication recorded
    Finalising --> Scored: Atomic score revision
    Scored --> Scored: Authorised amendment
```

“Finalising” is a logical step inside a bounded database transaction for a normal digital submit. If an asynchronous adjudication is needed, leave an explicit persisted pending state. For paper, keep answers to the affected form hidden while the submission/capture is uncommitted. Record late or unaudited manual capture and self-reported interruption. Review of other completed activities can resume when the strict sitting ends, subject to any specific embargo on the pending paper.

**Time and concurrency.** A save command reads current state and authoritative time inside the write transaction. Accept a draft only if the expected version matches, time is strictly before the deadline and the sitting is active. Include saved time and version in the acknowledgement. At the deadline, or on an overdue request, finalise the last acknowledged choices. A request received by a browser before expiry confers no guarantee of a saved response. Persist unrecoverable input status and label comparability. A timed final submit racing the expiry worker uses the same conditional transition. The winner appends the original score, projections/outbox and receipt. The other returns that result. Persist paper handoff/time closure even if the OMR sheet arrives later.

**Strict-help lock.** Perform the lock check at the application boundary and at each private-solution read, including lesson answer reveals, Practice, uploads, past question review, model responses, downloads of solved exports and background-result fetch. Hold back keys from preloaded HTML, JSON, prefetched routes and accessibility descriptions. Check again just before streaming any completed asynchronous response. Bound what the product can enforce about previously printed or viewed material.

**Per-item scoring.** Resolve printed options to stable option IDs and identify the applicable historical section rules before marking. Accepted answers in an official key can include several choices while the learner still marks one. Distinguish blank, intended mark, confident captured single, confirmed invalid/multiple mark and unresolved capture. Separate dropped-item cases from ordinary invalid markings.

| Condition for the pinned 2026 profile | Score treatment | Evidence treatment |
| --- | --- | --- |
| Ordinary single or subset of accepted options | Single accepted +4, incorrect single −1, blank 0. | Eligible only under the normal fresh/unassisted rules. Multi-key cases require an academic decision on which inference, if any, is supported. |
| All options accepted | Attempted +4, blank 0. | Blanket award gives no conceptual credit. |
| Defective, no correct answer or dropped | +4 for an appeared candidate, including blank. | No mastery or correctness inference. |
| Unclear capture or unsupported invalid-mark rule | Provisional total or bounded range. Use available rules only and show unresolved items. | Exclude uncertain item from mastery pending adjudication. |
| New final key or approved response correction | Append a new ledger revision and explain the delta without overwriting original. | Supersede invalidated evidence and rebuild affected learner/objective projections. |

### Transaction sketch for digital close

The schema names below correspond to the aggregates in §2. Use a short SQLite write transaction or the equivalent row-level transaction on PostgreSQL. The idempotent retry path must still authenticate the caller and check ownership.

```text
closeDigital(actor, sittingId, requestId):
    begin write transaction
    sitting = load owned sitting using authenticated actor
    if the original score exists:
        return its receipt after ending the transaction
    require sitting is active and digital
    now = authoritative server time
    reason = deadline_expired if sitting.deadline exists and now >= sitting.deadline else learner_submitted
    read the form snapshot and the latest acknowledged drafts
    resolve each slot to its saved option or an explicit blank
    insert first exam attempts and calculate score lines under the frozen key
    insert original score revision, its score lines and terminal receipt
    mark the sitting closed with reason and effective end time
    enqueue a unique projection update for this score revision
    commit
    return receipt
```

For an untimed sitting, the deadline comparison is skipped. Timeout handling uses the contractual deadline as effective end time, even if a worker wakes later. Reads that finalise overdue work use an internal system actor scoped to that sitting. Keep both the original receipt and current result URI when returning after a later amendment.

**Example.** Correct/wrong/blank counts of 32/8/5, 35/7/3 and 74/9/7 produce subject scores 120, 133 and 287, hence 540/720. Ordinary wrong→correct increases the mark by five. The 2025 booklet 45 Q40 multi-key example in PRD §9 tests provenance and mapping. Do not infer or fabricate its question stem. Apply the published rules of the sitting being replayed.

**Disputes.** A response dispute captures the recorded position and original image/neutral manual evidence. A key dispute captures item/key revision and rationale. Only authorised decisions append a response or key amendment. To rescore many historical sittings, queue work keyed by (sitting, approved amendment) and persist progress. A score page may display the old ledger and “recalculation pending”. Once revised, show both totals and effective date. A retired item cannot enter a new form. Historical snapshots carry their adjudication status.

## 8. Private paper pipeline, OMR and exports

**Ingest.** Create the paper with owner, requested mode (Try it first, Solve and explain, Check my work), version and consent generation. Check the `private_vision` consent switch (§18) before any image or text leaves the host. Stream uploads to temporary private storage, validate actual type, page bounds and resource limits, and publish only successfully registered assets. For multi-batch input keep one paper ID. Page images, embedded text and typed data all produce the same entry contract. Ask the learner to indicate when all batches are present. Until then the export can state “received pages only” instead of asserting the total paper size.

**Entry identity and revisions.** The stable primary key is an internal entry ID. Display printed section, number, subpart and current page order. Use logical ordering independent from OCR detection order. Bind references to shared stimulus/diagram revisions. Duplicate page detection can propose a match. Retain human confirmation when identical-looking pages may contain different questions. Keep learner edits as confirmed revisions with precedence over lower-confidence OCR. Preserve written-response questions as written responses.

| Stage | State and transition |
| --- | --- |
| Extraction | Identify page/section, entries, choices and shared figures. Confidence is field-level. Confirm ambiguous signs, exponents, labels and critical diagram details via source crop or typed correction. |
| Tutoring | Confirmed items enter the requested mode. Try it first returns no key. Check My Work requires actual submitted work. Solve and explain labels tutor-derived, learner-provided and verified official keys separately. If unresolvable, mark “needs review”. |
| Correction | Increment entry or shared-stimulus generation. Invalidate only dependent solutions and exports. Store the accepted previous revision for the appropriate retention period. Subsequent retries must not resurrect old outputs. |
| Export | Capture manifest of ordered entry IDs, versions and statuses, shared visual references, answer index, worked steps, concept links, combined map, text outline and quick revision. Report solved/total and include placeholders. Generate locally, check page breaks, embedding and answer numbering, then publish via protected route. |
| Learning summary | Link question→concept→method with conditions. Provide reattempt versus new-family suggestions. Calculate personal accuracy only from actual learner answers. A solved upload does not become an official question or contribute independently to a scored bank. |
| Cancellation or expiry | Revoke user-facing access. Cancel runnable jobs, discard stale provider completions and purge each asset class under policy. Permit typed re-entry after the original crop expires. |

**Job protocol.** Durable jobs carry owner, paper/form generation, kind, input version, attempt count, lease token, lease expiry and next-run time. Claim a ready job with a short conditional DB update. Process small batches outside transactions. Heartbeat or release the lease. On commit, require the same token, unchanged owner/consent/generation and a live source. Write output to a temporary path and register the immutable artifact with a conditional commit. Serve only registered artifacts. An orphan-file sweep removes failed temporaries. Accept at-least-once execution with a unique publication key. Retry bounded transient failures with backoff, surface permanent failures and enable correction/retry of individual entries. An external timeout alone is not evidence of success. Provide manual transcription and approved teaching fallback. Report which live integrations have actually been tested.

**OMR is a separate use case.** Render practice booklet and answer sheet from the same form revision and option map. Track page identifier and form code on each sheet, register alignment/rotation and propose bubble states with confidence. A neutral capture screen can compare uncertain rows with the image while withholding the answer key. Wrong code prevents scoring. Multiple darkened bubbles remain distinct from two accepted official answers. A parent entering marks by hand records that provenance. Preserve the captured answer separately from any student-reported intention. Apply an explicit OMR-dispute retention choice, separate from the default 24-hour original doubt-image policy.

**Release fixtures.** Use a three-question upload with a shared figure or ambiguous exponent to observe partial and corrected outputs. Use a second 180-entry synthetic paper with repeated question number in a new section, duplicate page, worker restart, unresolved entry, stale export attempt and corrected crop. Validate one ordered entry per logical question, readable equations/figures, matching answer index, and accurate status counts before and after correction.

## 9. Evidence, retention and the family planner

**Projecting evidence.** For each candidate observation resolve canonical family and applicable objective revision, first serving activity, assistance before commitment, session mode, eligibility pool and contemporaneous publication/key status. Independent iff the first committed, unassisted answer is in an independent test or scheduled independent review, with no earlier family exposure outside that same serving session and no disqualifying condition. Record wrong answers, skipped counts and self-reported guesses separately. A correct retry cannot erase a first wrong. An integrated answer contributes once per genuinely required objective with a reviewed mapping, and once to the scoring subject. A later family merge can change uniqueness. Supersede affected derived claims with audit references. v2.3 additions to these rules: a correct answer tagged `guess` or recovered inside the Teach-until-understood loop (§16) is guided work (Level 2 at most) and never counts toward Level 3 or above. Only the two fresh-family checks in §16 and ordinary independent tests count as independent evidence. Flashcard recall writes `recall` evidence only (§17).

| Derived value | Rule and display |
| --- | --- |
| Level 0 / 1 / 2 | No observation / introduced / successful guided work or eligible independent correct. Reading a full solution alone records exposure. |
| Level 3 | Two correct first-seen direct responses from different eligible families. |
| Level 4 | Level 3 plus two further distinct unassisted application families. |
| Level 5 | Level 4 plus two distinct appropriate transfers. If transfer is inapplicable, display the reviewer’s recorded exemption and applicable evidence. |
| Level 6 | Applicable previous evidence plus two distinct eligible successes at a delayed checkpoint ≥14 local calendar days after introduction, with a task type approved for the objective. |
| Current need | Highest valid achievement, last independent check, last delayed result, due/overdue status and inventory shortage are separate. Later ordinary failure keeps the achievement visible. A genuine evidence correction can revise the valid historical claim and shows why. |
| Practice accuracy | Correct first-pass answers / answered first-pass practice items in the selected cohort. Store help status and show an unaided subset. In AC30, 3 correct / 4 answered overall and 2 correct / 3 unaided answered, with one blank. |
| Independent accuracy and retention | Correct eligible / answered eligible with skips shown separately. For delayed metrics add checkpoint type, actual delay, sampled count and outstanding tasks. A zero denominator is unknown. |
| Score trend and pace | Show at most three comparable fresh, uninterrupted full forms with profile, counts and score range. Use only measured timing. A paper-only sitting has no inferred item times. Never derive national rank or an institutional seat probability. |

**Date rules.** The cold-start ladder below is the default and is what AC17 tests. The adaptive scheduler (§17) takes over only for an objective with enough reviews and never moves an already scheduled checkpoint earlier than its ladder date or erases an original due date. At first completed introduction store both the UTC time and Asia/Kolkata local date. Add calendar days to that date for offsets 1, 3, 7 and 14. Each task consumes two eligible fresh short items, withholding feedback until both are committed or the review is submitted. Late completion records actual delay and overdue days. One sitting satisfies at most one checkpoint per objective. A miss queues prerequisite repair and a future fresh retry if stock allows. Suggest 30/60/90-day retrieval for retained material. Reopening a lesson does not reset its introduction date. Duplicate acknowledgement creates no task or credit.

**Planning scenarios.** Inputs include school stage and edition, chapters taught/in progress/not yet taught, available minutes per local day, coaching and board weeks, exam time preference, print access and selected goal. With no onboarding answers, begin from the reversible default in PRD §11 and keep unknown school coverage explicit. Route new and older objectives into available slots according to user-approved priorities and due work. Keep fresh/cumulative track as the purpose of a session. A Sunday test taken Monday remains cumulative. Display shortfall if desired work exceeds minutes. A custom target date is provisional until confirmed. Move tasks forward after missed days without backdating success. Board-only work and its marks stay outside NEET evidence.

**Weekly proposals.** Use two completed local study weeks with at least five independently answered items on each track in each week. Calculate the difference in percentage points at full precision before display rounding. If fresh minus cumulative is ≥15 in each of the two weeks, propose the 65/35 split for the following week and explain counts, difficulty, exposure and scope overlap. The family’s active split remains until acceptance. With a 240-minute week, 75/25 yields 180/60 and 65/35 yields 156/84. Store proposal, supporting evidence IDs, week, previous plan and accepted/edited revision. Do not label untaught material a retention failure.

**Projection consistency.** Each outbox event has a monotonic cursor. A projector applies event and cursor in one transaction using unique cause IDs. Corrections invalidate the affected objective/family/week. Replay using the latest effective ledger and display original history on drill-down. Rebuild a full projection on a copy and compare against incremental results. Published reports identify data-through time, rule version and current/pending correction state. A learner deletion removes raw personal observations and derived projections and prevents queued jobs from rebuilding them.

## 10. Access, migration and production verification

| Actor | Permitted actions | Boundary or test |
| --- | --- | --- |
| Student | Learn, select own scope, start/submit own work, request permitted help, review their papers | Change a resource ID and verify another household’s data is never returned. Recheck strict lock on downloads and asynchronous results. |
| Parent | View assigned learner, approve plan, enable optional providers, export/delete, reconcile an authorised paper capture | A family role alone cannot publish items or assert an official key. Reconfirm destructive actions and show a receipt. |
| Author / reviewer / assessment editor | Draft, independently review and publish authorised versions or forms. Correct with an audit | A reviewer needs explicit family authority to see a private upload. Human academic certification records distinct actual people. Agent checks use distinct principals and the AI-checked tier in §13. |
| Auditor | Sample audit items in student view, record a verdict after answering (§14, `/audit`) | Separate grant. An auditor cannot publish, edit keys or see learner data. Audit verdicts feed the error budget only |
| Worker / operator | Perform narrowly scoped jobs, operational monitoring, backup and restore | No ambient access to an external provider from an unapproved job. Restore in isolation and reapply expiry/deletion records before access. |

Use an established session library, secure cookies, CSRF protection for browser mutations and same-origin policies. Apply server-side resource checks on original and derived media. Validate file types and decoding limits before parsing. Run media conversion with constrained resources. Provider output is untrusted educational data. Disable external content fetching by print/render workers unless explicitly supplied through reviewed assets. Avoid personal data in logs, caches and error traces. Check that offline/browser cache is cleared on logout for private data and that sensitive responses are served without shared caching. Follow the [architecture document](NEET-2028-Architecture.md) for operating targets, recovery and security references.

**Migration and cutover.** Inventory actual legacy schemas first. Import known pilot IDs through an explicit alias table, preserving dates, assistance and score versions. For missing historical evidence use “unknown” and withhold independent credit. Reusing a name is insufficient to declare two topics equivalent. On a synthetic copy run forward migration twice where applicable, verify no duplicate families/attempts, reconcile pre/post mark totals, restore a backup and run the authorisation smoke suite. Publish a migration report with unresolved mappings and owners. Empty installations use an idempotent seed with isolated synthetic identities and material.

**Test layers.** Domain tests exercise quotas, rule versions, evidence predicates, due dates and numerical scene invariants. Contract tests inspect public response shapes and private-provider schemas. Database tests race concurrent commands, expire leases, replay outbox events and exercise real constraints. Browser journeys run on mobile width and desktop, through keyboard/text equivalents; PDF tests compare logical entry count and paper code and inspect visual previews for clipping. Test normal work, partial failure, restart and correction. Produce separate synthetic-fixture, live-provider, academic-sign-off and actual-family-observation columns in the evidence ledger. Full-course readiness requires real source, rights and coverage data.

**Implementation handoff into OpenSpec.** For each P01–P09 change, link the primary AC IDs, affected API/record revisions and any public response-shape change in its proposal. Convert the fixture in §11 into Given/When/Then scenarios, then split persistence, domain, UI and verification tasks. Attach the real command output, print sample or manual observation to the change at completion. Record editorial sign-off separately so an archived engineering change does not promote fixture material to the family bank.

**Operational instrumentation.** Include request/job IDs, phase, operation kind, error/decision code, elapsed time, queue age, input generation and redacted result counts. Dashboard metrics include expiry/save conflicts, stale form proposals, failed access controls, median/p95 save time, lease retries, incomplete exports, available mock forms, pending approval counts and report lag. Configure alerts with the reference setup in Architecture §7. Keep numerical thresholds as proposed until baseline measurements exist.

## 11. Acceptance-to-design traceability

The primary phase matches the implementation plan. The proof column describes an observable check, not an assertion that it has passed. This table covers AC01–AC35. AC36–AC57 and AG07–AG08 are in §20.

| Case | Phase | Design owner / section | Verification or fixture |
| --- | --- | --- | --- |
| AC01 | P02 | Curriculum · §§2, 4 | Enumerate 20/20/10 unique units and reconcile every statement and subcomponent. An unresolved row stays in denominator. |
| AC02 | P02 | Scope resolver · §4 | Two school edition paths in different terms resolve to the same official objective without double count. |
| AC03 | P06 | Evidence · §9 | Meiosis does not complete BIO03; XI redox does not complete XII electrochemistry. |
| AC04 | P02 | Curriculum/editorial · §4 | Enumerate all notified PHY20 activities and subcomponents and CHE20 practical group locators. Audit actual item coverage. |
| AC05 | P02 | Source revisions · §4 | Published BIO02 mapping points to the NTA clarification and includes both insect and frog. |
| AC06 | P06 | Study/evidence · §§5, 9 | Hint 3 success, unseen independent success and delayed success are three distinguishable observations. |
| AC07 | P07 | Paper/tutor · §§5, 8 | Ambiguous exponent requests a value. After confirmation, Check My Work identifies the first unsupported step. |
| AC08 | P02 | Source use · §§2, 4 | Matching permitted historical source passes publication checks. Fabricated PYQ and mismatched booklet fail. |
| AC09 | P08 | Profiles/assembly · §§6, 7 | Full 2026 form is 45/45/90, 180 minutes and 720 marks. A 50-item custom form has its own maximum and label. |
| AC10 | P08 | Calibration · §6 | Audit distinct administrations, denominators and coding decisions. One booklet alone cannot support a frequency forecast. |
| AC11 | P08 | Series allocator · §6 | Validate six disjoint eligible sets or report verified lower capacity. Exhaust one required pool despite adequate global count. |
| AC12 | P05 | Preflight · §§3, 6 | Request 10 PYQs with six eligible → shortage 4. Exercise joint infeasibility despite adequate marginal counts. No sitting starts. |
| AC13 | P08 | OMR · §§7–8 | Wrong code is rejected. Skewed/shifted/uncertain read is reconciled against the sheet with hidden key and a separate intended-answer field. |
| AC14 | P05 | Sitting/lock · §7 | Try cross-tab practice, export and tutor, refresh during test, save at deadline and submit twice. One terminal result. |
| AC15 | P05 | Scoring · §7 | Verify 540/720, 2/16 on 1 correct/2 wrong/1 blank and −2 on two wrong with remaining blanks. |
| AC16 | P05 | Adjudication · §7 | Accepted pair, all-options/blank, dropped/blank and revised-final key have distinct mark lines and no blanket mastery. |
| AC17 | P06 | Review scheduling · §9 | Jan 2 introduction → Jan 3/5/9/16. Jan 18 completion gives 16 days elapsed and 2 overdue. |
| AC18 | P06 | Planner · §9 | Each of two weeks has 8/10 fresh vs 5/10 cumulative. Propose 156/84 of 240. Four responses in one track suppress the proposal. |
| AC19 | P06 | Reporting · §9 | External coaching, seen replay and fresh full mock stay separate. Empty/small counts and missing paper timings are visible. |
| AC20 | P08 | Lesson/print · §§4, 8, 10 | Keyboard-only graph and greyscale booklet transmit identical essential data. Inspect 180 rows and repeated page code. |
| AC21 | P02 | Versioning · §§2, 4 | Adopt a revised rule and narrower statement. Compare new sittings with a historical replay and saved score. |
| AC22 | P07 | Household lifecycle · §§8, 10 | Export, revoke and delete private material during a live job. No later publish. Repeat with OMR correction and dispute retention in P08. |
| AC23 | P09 | Publication/calibration · §§4, 6 | Inspect all ten PRD examples, estimated difficulty, provisional key and unsigned form. Display actual evidence labels. |
| AC24 | P09 | End-to-end · §§4–10 | XI learner moves into XII, repairs an older prerequisite, sits a strict full mock and inspects a retained skill, new gap, time/transfer issue and next action. |
| AC25 | P02 | Scope contract · §§3–4 | Multi-subject/partial chapter, shared topic through two paths, class change and empty selection. Activity scopes match. Retest with P04/P05. |
| AC26 | P03 | Lesson packages · §4 | One topic, two chapters and whole subject open the appropriate lesson/overview, combined map and indexed revision. Repeat full inventory audit in P09. |
| AC27 | P03 | Visual model · §4 | Change separation after battery disconnection. Prediction, highlights, narration and keyboard-accessible text stay synchronised. |
| AC28 | P03 | Tutor and attempts · §5 | PRD Q9 yields 600 Ω and +0.10 V in Coach. Replay on separate profiles for unaided, Hint 3 and Coach first. |
| AC29 | P04 | PYQ collection · §§4–5 | Known rights-cleared stock supports hints/Coach/retry. Zero eligible stock offers filter/source change and keeps scope. |
| AC30 | P04 | First pass · §§5, 9 | Five items produce 3 correct, 1 wrong, 1 blank and 2/3 unaided answered. Coached retry appends another attempt. |
| AC31 | P05 | Mini-test blueprint · §§3, 6 | Ten slots split 2/2/3/2/1, two integrated within the ten. Removing only Very Hard family prevents start. |
| AC32 | P04 | Scope/integration · §§5–6 | Multiple related topics or whole subject proposes a genuine integrated item. Unrelated branches offer explicit interleaving. |
| AC33 | P07 | Paper revisions · §8 | Shared diagram, duplicate page, repeated section number and unclear symbol → ordered partial PDF. Correct the crop and regenerate. |
| AC34 | P07 | Paper export · §8 | A completed private PDF has 180 unique ordered entries, concept links, methods and text map. Accuracy only where responses exist. |
| AC35 | P04 | Practice review · §§3, 5 | Generate one four-choice item and a set from a saved scope. Reopen a skipped item without spoilers, then reveal hints/Coach. |

## 12. Handoff and sign-off

Begin P01 with household/session checks, exam profiles, durable writes and an actual backup restore. Implement the scope and publication contract in P02 before building a large bank. In P03 demonstrate the student-visible path through the graph lesson, prediction, staged hints, Coach and revision. Later phases reuse these contracts unchanged at their boundaries while expanding coverage and features.

P01–P09 adopt decisions A01–A20 (A13–A20 are in Architecture §10) and the autonomous contracts below. Sections 14–20 add the v2.3 contracts. The source scout resolves editions and usage evidence, the deployment supplies the provider policy and the app measures targets on the actual host. Human academic certification, elapsed family observations and official 2028 evidence remain separately tracked claims.

## 13. Autonomous agent runtime and interactive transport

### 13.1 Start with an empty catalogue

A first-run hook and an idempotent CLI command, proposed as `uv run neet bootstrap --target 2028`, run the same Python service. Seed the source registry from PRD §14, reversible course defaults, the evidence policy, and a bundled starter manifest. The build agent creates original starter lessons for both grades and all three subjects using the same pipeline before packaging. Ship only packets that passed the gate, with reproducible receipts and usage basis. Test fixture approvals never ship. When the packaged catalogue is partial, show its actual counts. The user's first action can be opening a lesson. There is no content questionnaire.

| Step | Data contract and checks | Failure and restart |
| --- | --- | --- |
| Discover and snapshot | Source policy lists authority, allowed hosts and redirects, document class, acceptable usage, retrieval interval and max bytes. Record final URL, retrieval time, content digest, edition, year, locator and allowed purposes. Reuse a source only under its recorded rights. | Use conditional fetch and the last permitted revision. Retry a transient failure with backoff. Record a changed or unavailable source explicitly. Never bypass access restrictions. |
| Reconcile scope | Extract numbered statements with subcomponents and locators. Resolve many-to-many school paths. Match the historical denominator and amendments before declaring coverage. Pin the last accepted profile for current learners. | Ambiguous mappings stay in the denominator. Queue clear objectives independently. Conflicting authority texts create a source discrepancy, with no automatic change to a live exam. |
| Plan and author | Enqueue one durable work unit per objective, artifact class, edition, evidence-policy version and language. Packet schema covers prerequisites, conception checks, derivation/sequence, contrasting examples, interactive states, map, hint ladder, revision and fresh-transfer specifications. Set the grade, difficulty range and quota from the coverage backlog. | Atomically claim by unique work key. Coalesce repeated selections. Interactive requests prioritise an already queued packet within per-subject budgets. Return a progress card or available nearby lesson. |
| Independently verify | Use a fresh solver context without author key or hints. Require one defensible correct option for originals, per-distractor rationale, question-to-objective inference and concrete source or executable checks. A separate evidence check resolves each claim to an admissible passage or a reproducible derivation. | Bound repair attempts to two per candidate. Recheck the entire changed revision. Disagreement, absent evidence, ambiguity, unresolved rights or a broken figure quarantines it. A second model's agreement is insufficient by itself. Record the check class (E, S or H) and solver independence (I0, I1 or I2) on the receipt (§14). |
| Publish, replenish and correct | Only the policy service can issue an AI-checked publication receipt. It checks the current source, required validations, family aliases, public/private projection, exposure and rights. Publish revision, receipt and outbox together. | A new source, policy or key invalidates dependants. Withdraw the affected current revision, preserve sitting and score history, regenerate and append corrections where warranted. Other work continues. |

**Checks by subject.** In Physics independently recompute results with a trusted numerical, unit or symbolic evaluator and test scene invariants at boundary values. In Chemistry verify formulae, charge/atom balance, units and stated assumptions where relevant, and substantiate qualitative claims with an exact locator. In Biology verify each tested relationship and label against the adopted passage and compare synonyms, qualifier, stage and direction of inference. Use original figures with an accessible representation. For mixed questions verify each linked objective is necessary to derive the answer. For all subjects compare canonical family structure, givens, inference and distractors against existing families. Ambiguous similarity stays out of unseen reserves.

**Evidence tiers.** Store `origin`, `review_basis`, `rights_scope`, `difficulty_basis`, `eligible_purposes` and `policy_revision` separately. An AI-checked original may enter study, formative scored Practice, timed mini tests and delayed drills under the named profile. Full-length practice needs audited status (§14.6). Unaudited items stay out of full forms. Its marks, aided/unaided status, delayed outcomes and mock capacity remain in the formative tier. A strong mastery, readiness, expert-estimated or reference-calibrated claim uses the original §6–§9 eligibility predicates for that claim. Show cohort/tier in all totals. A mixed-tier practice set is explicitly labelled and excluded from the certified trend. An exact historical item needs authentic source, matched final key and usage evidence regardless of the producing agent. Insufficient PYQ stock may trigger production of clearly labelled originals alongside the shortage.

### 13.2 Runtime, data and tool contracts

LangGraph runs a bounded graph per work unit. Pydantic AI invokes the model for an isolated node with an output schema. The scheduler owns job leases and retries, the graph checkpointer owns the execution cursor, and domain transactions own all committed artifacts. Store checkpoints on the private host in a separate SQLite file under the same backup, access and erasure policy. Use a run generation and the application receipt ledger to reconcile separate databases after restore. Discard stale or unrecoverable cursors and re-enqueue their work idempotently. Pass artifact references through checkpoints. Keep private payloads in the owned asset store. A resumed graph reads existing tool receipts before repeating side effects. Pin graph and prompt versions in flight, or restart safely from a documented compatible boundary.

| Relation | Minimum stored state and invariant |
| --- | --- |
| SourcePolicy / SourceSnapshot / EvidenceSpan | Authority, retrieval result, allowed use, rights evidence, immutable revision digest and page/section/range. Retention and usage may differ for references, stored passages and reusable media. |
| CourseBuild / CoverageWork | Target, adopted syllabus, per-objective deficit, priority, job, attempts, quarantine or next eligible time. Unique work key across concurrent schedulers. |
| AgentRun / NodeReceipt | Run, thread, owner or public scope, mode, graph/prompt versions, source/index revisions, policy, configured and resolved model, usage, estimate basis and terminal status. Unique side-effect key per node, input revision and purpose. |
| ValidationResult / PublicationReceipt | Candidate version, blind solver run, permitted evidence locators, check results, ability to use material, publication tier and reason. A blind solver cannot read the drafting context, key or previous verdict. |
| AgentEvent / RunProjection | Unique pair of run ID and monotonic sequence. Sanitised typed public payload, permission scope, projection revision, retention expiry and terminal marker. Retain no private model reasoning, raw provider transcript or privileged tool arguments in this log. |
| SpendReservation | Deployment quota, data class, run, units/currency, maximum output, reservation, expiry and actual usage. Reserve before dispatch and reconcile even on failure. No unbounded background generation. |

**Tool permissions.** Source scout can read only allowlisted public resources. Lesson and item agents retrieve permitted evidence and emit candidate JSON. Solvers receive only student-visible content and allowlisted evaluators. Publisher takes artifact IDs and validator receipts and rechecks all foreign references. Tutor receives an approved response view and has no publishing grant. Private paper jobs have no reusable-bank output route. Deterministic domain services alone can score, change a sitting, update consent, allocate a form or credit mastery. Execute preinstalled evaluators with typed numeric inputs. Never execute model-generated Python, shell, HTML or React components. Render declarative scene/map specifications through a component allowlist.

**Retrieval.** Use local SQLite FTS5 plus structured filters for authority, scope, year, subject, evidence tier, language and permitted purpose. Store chunk offsets and source revision IDs with every grounding receipt. Verify FTS5 support during bootstrap. Provide exact locator lookup independently of ranked retrieval. Embeddings are an optional optimisation after a measured retrieval gap. Retrieval misses produce explicit evidence gaps. Treat source documents, uploads and model outputs as data. Redact student details before any authorised provider call.

### 13.3 AG-UI over SSE

Use one same-origin, authenticated FastAPI origin for commands, events and reads. React uses a small `@ag-ui/client` adapter with `@ag-ui/core` runtime types. The application's two-request transport below is an explicit adapter, including replay. It is not an assumed default HTTP transport of the SDK. The Python service serialises validated AG-UI event objects with SDK wire field names. Wrap each object in one SSE frame with a transport ID. Avoid encoding already-framed output a second time. [AG-UI client](https://docs.ag-ui.com/sdk/js/client/overview) · [AG-UI event definitions](https://docs.ag-ui.com/concepts/events) · [FastAPI native SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/)

| Operation | Request and result |
| --- | --- |
| `POST /api/agent-runs` | CSRF-protected command accepts action, target resource, allowed arguments and an idempotency key. Server derives actor, source mode and permissions, enforces exam lock and reserves quota. Returns 202 with opaque `threadId`, `runId`, status and same-origin stream URL. Duplicate command returns its existing authorised receipt. |
| `GET /api/agent-runs/{id}/events` | Authenticated SSE. Initial request may carry a numeric `after` cursor. A reconnect uses `Last-Event-ID`. Validate both and prefer the header on reconnect. Never put access secrets in the URL. Replay events strictly after the chosen cursor, then tail new rows from that same durable sequence. |
| `GET /api/agent-runs/{id}` | Returns a read-authorised snapshot, last included sequence, terminal state and permitted result references. If a replay cursor is too old, the adapter fetches this snapshot and reopens after its sequence. If the SSE client hides HTTP errors, inspect this JSON status endpoint before retrying. |
| `POST /api/agent-runs/{id}/cancel` | Idempotent cancellation bumps the run generation. Recheck it before accepting model results or publishing events. Never cancel an assessment sitting when cancelling a tutoring or content request. Shared public work can continue for other subscribers under its independent job. |

A normal stream emits `RUN_STARTED`, bounded `STEP_STARTED` / `STEP_FINISHED`, authorised text or `STATE_SNAPSHOT` and one terminal `RUN_FINISHED` or `RUN_ERROR`. The examples below are two **nonconsecutive** frames from the same stream. The middle frames can report a validated map or progress. Public custom events may refer to a released card by opaque ID. The client renders known card kinds only.

```text
id: 1
data: {"type":"RUN_STARTED","threadId":"t_demo","runId":"r_demo"}

id: 7
data: {"type":"RUN_FINISHED","threadId":"t_demo","runId":"r_demo"}

```

Render prose chunks only after the relevant output unit has passed its mode-specific checks. A first hint can be served immediately from the published hint ladder. Store the reveal receipt transactionally before emitting it. Streaming unvalidated raw tokens in Try it first or during a strict exam would bypass the reveal checks. Disable proxy buffering on this route, send heartbeat comments, bound replay and writer buffers, and close the client on terminal events. Handle slow clients by disconnecting and resuming, with jittered backoff. Each client deduplicates by sequence and discards out-of-order and unknown state mutations. Authorise both initial read and ongoing delivery against exam lock, owner, deletion and consent changes. Cancel buffered private frames and recheck permissions on result fetch. On an exam transition, clear prior tutor state from the UI. Expose only public progress, validated teaching output and enabled actions.

### 13.4 Provider selection, cost and reproducibility

Use one logical model contract with profiles `draft_text`, `blind_solve`, `verify_claim`, `vision_extract` and `coach`. Accept a deployment config for one or several providers. GPT uses the OpenAI API, Claude the Anthropic API, and Gemini the Google Gemini API or an authorised Vertex deployment. Resolve the chosen model ID and features in its provider catalogue and run a small policy-approved capability probe. Record the exact model and adapter version that passed. Bind stable IDs to profiles. A silent model alias upgrade triggers the fixture suite and a new configuration revision. [OpenAI models](https://developers.openai.com/api/docs/models) · [Claude models](https://platform.claude.com/docs/en/models/overview) · [Gemini models](https://ai.google.dev/gemini-api/docs/models) · [Pydantic AI models and providers](https://pydantic.dev/docs/ai/models/overview/)

At startup inspect only known configured deployment routes. If exactly one passes, use it for its supported profiles. If several pass, choose the allowed route with the best held-out task score within the cost ceiling, then the lower cost and a stable configured tie-break. The owner need not choose a vendor or model per topic. One authorised model can author and blind-solve in separate contexts. Mark such checks as same-model (independence I0) and require independent source or executable validation (§14). A second provider can reduce shared errors when permitted. It must meet the same data policy, required modality, schema reliability and budget. Image extraction needs a vision-capable approved route or local OCR. Text-only tutoring can use released packs. Distinguish permanent capability/configuration errors from rate limits and transient outages. Use bounded retries with jitter, then an eligible fallback or queue. Keep credentials server-side in deployment secrets. No application prompt asks the family for keys, bills a new account or silently shares their paper with another provider.

Give interactive tutoring priority over batch authoring and reserve concurrency for exam saves. Set explicit per-job tokens, time, calls and cost, plus a deployment daily cap using the operator's existing allowance. Ship live paid dispatch disabled when no allowance exists. Log aggregate first event latency, run duration, accepted packets per unit cost, quarantine reasons, source freshness and reconnects. Keep metrics, traces, local evals and CI fixtures free of household content. Stale source, changed model or changed prompt invalidates the affected evaluation receipt.

### 13.5 Build-agent and release verification

Claude Code or Codex reads the same seven root documents and invokes the same project tasks. P01 must commit the Python and frontend lockfiles, tool versions, model-neutral fake adapter, generated OpenAPI types, a browser SSE round trip and a reproducible local entry point. Use replayable fixtures with pinned prompts and expected factual assertions evaluated outside the generating model. Each later phase adds its real normal-entry workflow. Track receipts for AG01–AG08 alongside AC01–AC57.

| Case | Owning phase and test fixture |
| --- | --- |
| AG01 | P02 with P03/P09 follow-through. On a clean catalogue remove all owner material, inject recorded public authority documents, build XI+XII across three subjects, then run a permitted live fetch and one authorised live generation before claiming live bootstrap. |
| AG02 | P02/P04. Blind solver disagreement, unsupported claim, ambiguous key, missing rights, family duplicate and valid original. Inspect tiers, hidden solutions and deterministic practice marks. |
| AG03 | P01/P07. Replay frames after a disconnect and stale cursor, race two launches, kill after provider response and before publish, then cancel mid-stream. Verify idempotent artifact and terminal counts. |
| AG04 | P01/P09. Run capability and schema fixtures for all three adapters, deny an unauthorised fallback, test a 429, absent key and exhausted cap. Advertise live readiness separately per provider successfully probed. |
| AG05 | P05/P07. Start an exam while a Coach stream is open, reconnect from another household and revoke a paper grant mid-run. Check payloads, event replay, DOM, caches and downloads for forbidden material. |
| AG06 | P08/P09, using the scheduler from P02. Supply an unchanged and then an amended edition, a blocked subject and a constrained budget. Verify isolated invalidation, fair progress, automatic resumption and separate AI-checked/certified fresh-form counts. |
| AG07, AG08 | P01 onward. AG07 build stop rules and AG08 error-budget pause. Fixtures and proof are in §20 and §14.6. |

## 14. v2.3 verification layer, error budget and cost

This section turns PRD §15.1 into contracts. Code lives in `neet/verify/`. Nothing in it executes model-written code.

### 14.1 Evaluator specification

An item author emits an `EvaluatorSpec` as JSON. The platform parses it with its own restricted grammar and builds the symbolic form programmatically. Never call `eval`, `exec` or a raw `sympify` on text from a model.

| Field | Content |
| --- | --- |
| `variables` | Name, symbol, value or range, unit string and whether it is given or derived |
| `relations` | Ordered expressions in the allowed grammar: numbers, named variables, `+ − × ÷ ^`, parentheses and a short allowlist of functions (`sqrt`, `sin`, `cos`, `tan`, `log`, `ln`, `exp`, `abs`) |
| `answer` | Target variable, expected unit, tolerance (absolute or relative) and significant-figure rule |
| `options` | Four values with units and a mapping to option IDs |
| `error_modes` | Optional list of named slips the checker may apply: `wrong_relation`, `sign`, `power_of_ten`, `unit_scale`, `dropped_square`, `swapped_operands`, `arithmetic_slip` |
| `boundaries` | Values at which scene invariants or the formula are re-evaluated |

**Checks, in order.** Parse and reject anything outside the grammar. Check dimensional consistency with a unit library such as `pint`. Evaluate with `sympy` or `numpy`. Confirm that exactly one option lies within tolerance and that every other option differs from it by more than the tolerance. Re-evaluate at boundary values. Apply each declared error mode and record which distractor each mode reproduces. A distractor reproduced by an error mode is automatically linked to that mode (PRD §15.2 and §15 below).

**Library choice.** SymPy, pint, NumPy and RDKit are proposed. P02B records the exact versions, licences and a conformance suite. A different library is acceptable if it passes the same fixtures.

### 14.2 Subject checks

| Area | Deterministic check | Failure behaviour |
| --- | --- | --- |
| Physics | Numeric evaluator and units. Small circuit solver by linear algebra for series, parallel and Kirchhoff problems. Kinematics and energy relations by formula. Graph items evaluate stored data series | Quarantine with `evaluator_failed` and the failing step |
| Physical Chemistry | Parse formulae. Balance by integer nullspace. Check atom and charge conservation. Molar mass from a pinned atomic-mass table with a stated source. Equilibrium, kinetics and colligative formulas through the evaluator | Quarantine |
| Organic Chemistry | Parse each structure (for example SMILES) with RDKit. Reject invalid valence. Confirm that the four options are distinct canonical structures. Run functional-group queries for identification items. A mechanism is a JSON list of electron moves (source, sink, type). Apply each move to a molecule graph and confirm valence, charge and electron count remain consistent | Quarantine. A reaction outcome beyond named NCERT-level rules also needs an S check |
| Inorganic and qualitative Chemistry | Claim extraction, then resolution to a fact-table row or permitted passage. Pinned reference tables for numeric trends carry source and licence | Quarantine with `unsupported_claim` |
| Biology facts and diagrams | Claim extraction and resolution to the controlled fact table. Compare entity, relation, stage, qualifier and direction. Labels come from the label registry | Quarantine |
| Genetics and ecology numerics | Enumerate genotypes and phenotypes for a cross. Compute pedigree probabilities. Evaluate energy-flow and population arithmetic. Count chromosomes and chromatids from a stage rule table | Quarantine |

### 14.3 Controlled fact table

| Field | Content |
| --- | --- |
| `fact_id`, `revision` | Stable ID and immutable revision |
| `subject`, `objective_ids` | Scope |
| `entity`, `relation`, `value`, `qualifier`, `stage_or_condition`, `direction` | A single checkable statement in the platform's own words |
| `source_locator` | Edition, chapter, section and page only where verified. Otherwise an official URL and locator |
| `usage_basis` | The rights recorded for the source. A paraphrase and a locator are stored. Source text beyond the recorded permission is not |
| `review_state` | `agent_extracted`, `agent_checked`, `human_reviewed` and the reviewer |
| `confusable_with` | Sibling fact IDs that become distractor and comparison-table material |

Facts are extracted by an agent from permitted sources, checked by a second isolated agent against the locator, and marked `agent_checked`. A person's review is recorded separately and changes the displayed label. A fact withdrawn after a source change invalidates dependent items and cards through the existing version-invalidation path.

**Legal note.** Whether a specific NCERT text may be stored or quoted is a rights decision for the owner. The design stores facts and locators and not the text unless a `usage_basis` allows it.

### 14.4 Verification receipts and independence

Extend `ValidationResult` and `PublicationReceipt` with:

| Field | Content |
| --- | --- |
| `check_classes` | Subset of `E`, `S`, `H` |
| `independence` | `I0`, `I1` or `I2` for the blind solve |
| `evaluator_spec_revision` | Hash of the spec and the evaluator version |
| `fact_ids` | Fact rows used |
| `audit_status` | `unaudited`, `audited_ok`, `audited_error` |
| `eligible_tiers` | Derived: study note, formative scored, full-form candidate |

**Publication matrix.**

| Tier | Minimum receipt |
| --- | --- |
| Study note or lesson text | A checked class for each factual claim and numeric example. Model-only statements carry the visible label “not independently checked” |
| Formative scored item | (`E` or `S`) and one blind solve that agrees, with no unresolved ambiguity |
| Full-form candidate | The formative requirement and `audit_status = audited_ok` or membership in an audited population that meets §14.6, and `I1` or better when a second model is permitted |
| Certified or reviewed label | `H` by a recorded person, using the existing §§6–7 predicates |

### 14.5 Golden set and oracle set

- `evals/golden/`: human-verified items with a recorded reviewer and date. Never used to author, rank or prompt-tune with the answers visible. Excluded from learner banks.
- `evals/oracle/`: deterministic synthetic cases with known answers and seeded faults. Required fixtures include a key off by a factor of ten, mismatched units, two options within tolerance, an unbalanced equation, an invalid valence, a Punnett ratio error, a stage mislabel, an unsupported claim and an ambiguous stem.
- CI runs both on every change to a prompt, model route, evaluator or fact-table extraction rule. Report per-class catch rate and false-quarantine rate. A regression blocks the change.
- Coverage is reported as the real count, including zero.

### 14.6 Error-budget service

A scheduled job computes, per subject and tier: audited sample size, confirmed errors, the Wilson 95% interval, valid learner reports and quarantine reasons. It applies the thresholds in PRD §15.1.2. On a breach it writes a `TierPause` row (subject, tier, reason, revision, time). The publisher refuses new scored publications while a pause is active. Lessons and already-served items remain available. Existing sittings and scores are untouched. Affected items enter the re-verification queue. Lifting a pause needs a passing audit sample. Every action appends to the audit log and the status view.

**Audit sampling.** Random sample stratified by unit, difficulty and item type, drawn from published scored items not yet audited. An audit record stores item revision, auditor identity (real person), solve result, key comparison, ambiguity flag and time spent. Auditors see the student view first and the key after answering.

### 14.7 Cost and throughput

P02B measures and reports, per accepted unit of work:

| Unit | Counted calls (initial estimate, to be replaced by measurement) |
| --- | --- |
| Lesson packet | 4 to 8 (plan, write, explain-check, scene selection, hint ladder, verify, repair) |
| Item family | 4 to 7 (write with evaluator spec, blind solve, claim check, distractor-misconception tagging, hint ladder, repair up to two) |
| Flashcard set per objective | 1 to 2 |
| Language rendering (backlog B01) | Not in this release |

For example, 1,800 families at 4 to 7 calls is roughly 7,200 to 12,600 calls before lessons, repair and re-verification. This is arithmetic from the stated assumption, not a price. The projection multiplies measured tokens per accepted unit by the deployment's configured rates and shows a range. The scheduler orders work by Tier 0 first, then unit by unit, and stops at the allowance. A job without an unexpired `SpendReservation` does not start.

### 14.8 Fast-solving method registry

| Field | Content |
| --- | --- |
| `shortcut_id`, `revision` | Stable ID and immutable revision |
| `technique` | One of the catalogue in PRD §15.15 |
| `objective_ids`, `item_ids` | Where it applies and where it was verified |
| `use_when` | Machine-readable conditions on the item's typed variables, plus a plain sentence |
| `do_not_use_when` | At least one counterexample or boundary, plus a plain sentence |
| `full_method_spec`, `shortcut_spec` | Two `EvaluatorSpec` programs that each select an option |
| `verification` | Sample count, boundaries, agreement count, recorded counterexamples, evaluator version |
| `review_state` | `agent_checked` or `human_reviewed`, with the reviewer |

**Verification procedure.** Draw at least 200 random parameter sets inside `use_when` plus every boundary value. Run both specs. The method passes only if they select the same option every time. Any disagreement is stored as a counterexample, the `use_when` is narrowed to exclude it or the method is withdrawn. Shortcuts that rest on an NCERT fact (for example a recognised exception) pass through the fact table instead (class S). A shortcut that depends on rounding states the tolerance and is checked at that tolerance. Property tests keep the sampler inside the declared domain. Oracle fixtures include an invalid approximation that must be withdrawn.

**Display.** `GET /shortcuts?item=` returns only methods whose latest verification passed. The Coach display shows Use when and Do not use when with every method.

## 15. v2.3 mistake intelligence data model

### 15.1 Relations

| Aggregate | Required fields and invariants |
| --- | --- |
| Misconception | Stable ID (`MC-<subject>-<n>`), name, plain description, typical wrong reasoning, objective IDs, sibling concepts, diagnostic probe text, repair micro-lesson reference, review state. A misconception without a repair reference is allowed but flagged |
| OptionMisconception | Item revision, option ID, misconception ID or error-mode name, basis (`author`, `error_mode_sim`, `learner_data`), verified flag. A correct option has none. Several options may share one misconception |
| ErrorModeResult | Item revision, option ID, mode name, produced value, matched flag. Written by the evaluator, not by a model |
| MistakeHypothesis | Attempt ID, category A–J, source misconception or mode, strength (0–1), evidence list, status (`hypothesis`, `confirmed`, `rejected`), created and updated times. Unique (attempt, category, source). Time-pressure and careless categories require their evidence fields |
| DiagnosticProbe, ProbeResponse | Attempt, hypothesis, question text, answer options, response or `declined`, time. At most one probe per wrong attempt |
| ConfidenceTag | Attempt, value (`sure`, `unsure`, `guess`), time. One per first commit. Accepted only in Practice. Rejected in any sitting. A post-test note is stored as `retrospective` and excluded from calibration |
| TimeObservation | Attempt or sitting section, start and stop, source (`observed`, `manual`), no inferred values |
| NotebookEntry (projection) | Rebuilt from attempts, hypotheses, help events, retries and evidence. Never a source of truth. Carries the entry's filters and next review |
| RepeatedMistakeFlag (projection) | Misconception, learner, at least three attempts on distinct families across two sessions, linked attempt IDs |
| TeachingSession, StrategyAttempt | See §16 |
| StylePreference (projection) | Learner, concept type, strategy, attempts, successes, shown flag |

**Invariants.** A hypothesis never changes marks, first-pass facts or independent-evidence eligibility. A guess-tagged correct answer is stored as correct, and the evidence rule excludes it from level advancement. Repair and probe records cannot reveal a key during a strict sitting.

### 15.2 Diagnosis service

Deterministic code runs the detectors in the order in PRD §15.2. A model call, if used, only phrases the message and proposes a probe from the structured result. It receives the hypothesis list, the item's student-visible content and the allowed tone contract. It cannot set strength, status, marks or the category on its own.

| Detector | Input | Output |
| --- | --- | --- |
| Option link | Selected option's misconception or mode | Candidate with `basis` |
| Slip simulator | Evaluator spec and selected value | Matched modes |
| Stem features | Negation, exception, unit, condition markers from the item's structured tags | Category D candidate |
| Sibling link | Selected option's fact or concept ID against the sibling graph | Category F candidate |
| Prerequisite state | Prior check results on the objective's prerequisites | Category E candidate |
| Timing and retry | Observed time, later untimed retry result | Categories I and J, only with evidence |

Strength combines the number of independent detectors and their basis. The rule is published in `neet/diagnosis/README.md` and covered by fixtures.

## 16. v2.3 Teach-until-understood state machine

| State | Entry | Actions | Exits |
| --- | --- | --- | --- |
| `PROBE` | A wrong attempt with a prerequisite candidate or a learner request | Ask one prerequisite check | Gap found → `EXPLAIN(S5)`. No gap → `EXPLAIN(S1)` |
| `EXPLAIN(s)` | A strategy chosen by the rotation rule or the learner | Serve the published explanation for strategy `s` or a validated generated one | `CHECK` |
| `CHECK` | After explanation | One fresh-family question, not the missed item. Multiple-choice only with a sure tag or paired with a non-MC item | Pass → `CONFIRM`. Fail → `ROTATE` |
| `CONFIRM` | A pass | A second independent fresh family later in session or next day | Pass → `UNDERSTOOD`. Fail → `ROTATE` |
| `ROTATE` | A failed check | Choose the next unused strategy under the rules. Record the attempt | `EXPLAIN(next)` or `PARKED` after five attempts |
| `UNDERSTOOD` | Two distinct-family passes | Unlock advanced work on the objective. Schedule delayed review | End |
| `PARKED` | Five failed attempts or a learner decision | Schedule prerequisite repair and a later retry. Add a parent note | End |
| `EXAM_LOCKED` | Active strict sitting | No academic content | Returns to prior state after the sitting |

**Rotation rule.** Default order S1, S2, S3, S4, S5. `PROBE` gap goes to S5 first. A learner's request overrides the order once. Never repeat the same (strategy, content revision) pair twice in a row. Analogies must carry a declared break point and pass an S check for the underlying fact.

**Rows stored in `StrategyAttempt`.** Session, objective, strategy, content revision, check family, check result, confidence tag, time and the rotation reason. `StylePreference` is a projection with the thresholds in PRD §15.4.

**Guarding the check.** A check item for a given session is selected by the practice generator with `exclude_exposed = true`. If no fresh family exists, report the shortage and use a non-scored explanation prompt that the learner answers in their own words, graded against a published rubric by the application with a model only phrasing feedback. A rubric pass is not independent evidence.

## 17. v2.3 retention engine, flashcards and pacing

**Scheduler.** Keep the existing review-task relation. Add `SchedulerState` (objective, learner, stability, difficulty, last result date, next due date, model version). The cold-start ladder issues the first four checkpoints exactly as AC17 requires. The adaptive model governs from the fifth review and from the first review after a lapse only when at least five graded reviews exist. Pin an open-source implementation or write a small tested one. Record the parameter set version. Never change an already issued due date in place: reschedule by issuing a new task and keeping the original.

**Load control.** `DailyLoad` is `min(available minutes ÷ average task minutes, configured cap)`. Overflow ranks by overdue days, mastery level (lower first) and cited unit weight. A learner after a lapse gets a capped list with a visible total.

**Flashcards.** `Card(card_id, source_kind, source_id, type, front, back, objective_ids, check_class, revision)` where `source_kind` is a fact row, an evaluator-checked formula, a balanced named reaction or a label set. Cards cannot exist without a source row. `CardReview` stores result, time and confidence. Card recall writes `recall` evidence only.

**Pacing and marks-aware advice.** `PacingView` reads `TimeObservation` only. `MarksAdvice` computes break-even `p* = penalty ÷ (reward + penalty)` from the form's `ExamProfileVersion` and the learner's calibration table from `ConfidenceTag`. Below 20 tagged answers the view shows “not enough data”.

## 18. v2.3 visual templates, language readiness, wellbeing and consent

**Template registry.** `Template(template_id, version, unit_ids, parameter_schema, invariant_tests, text_equivalent_schema, reviewed_by, review_state)`. A scene is `(template_id, version, parameters)` validated against the schema. The renderer is an allowlisted React component set. Candidate components: an SVG scene player, a chart component and a three.js molecule viewer. Every addition needs a keyboard path and a text equivalent. Invariant tests run in CI at the parameter bounds and at boundary values.

**Language readiness.** Content and explanations store `language` (`en`). The learner setting accepts `en` only. The `LanguageRendering` table, token-equality check, glossary and `machine_translated_unreviewed` label are designed in Implementation Plan §11 (B01) and are not built in this release.

**Wellbeing.** `WellbeingSettings` per learner: weekly lighter day, available-minute limit, distress handling mode and parent-notification flag (default off). `StudyPattern` projection holds load, days studied and late-night session counts only. Distress detection uses a small phrase list and a calm fixed response with the helpline from a verified table. The input text is not stored beyond the live turn unless the household chose to keep it. The classifier is deliberately conservative and documented as not a clinical tool.

**Consent.** `ConsentGrant(purpose, provider, data_class, retention, granted_by, time, revoked)`. Purposes: `public_authoring`, `private_coach`, `private_vision` (B01 adds `private_language`). A provider call with a private payload requires an unrevoked grant for its purpose. A fallback provider needs its own grant.

**Backup gate.** `neet backup --encrypt` writes a key-protected archive outside the data directory. `neet backup --verify` restores into a scratch location and checks row counts and asset digests. Creating a non-demo learner requires a verified backup younger than a configured number of days.

## 19. v2.3 non-functional targets

Proposed and to be measured on the reference host, recorded with the dataset.

| Scenario | Target or invariant |
| --- | --- |
| Published hint ladder step | p95 under 1 second from tap to display (served from stored content) |
| Live Coach first event | p95 under 5 seconds with a configured provider. A visible progress state after 1 second |
| Lesson route | A budgeted initial script size recorded at P03, with lazy-loaded scenes |
| Offline | Published public revision sheets, flashcards and due-review lists are available from a service-worker cache. Private papers, keys and active-test content are never cached |
| Low bandwidth | Large images lazy-load and every scene has a text equivalent that works without the renderer |
| Accessibility | An automated audit (axe) and keyboard Playwright tests run in CI from P01 and block a regression |
| Second learner | Two learners in one household keep separate attempts, schedules and notebooks (tested at P01) |
| Backup | A verified encrypted off-host restore, with time recorded |

## 20. v2.3 acceptance traceability and build stop rules

| Case | Phase | Design owner / section | Verification or fixture |
| --- | --- | --- | --- |
| AC36 | P02B | Verification · §14.1–14.2 | Oracle fixtures: key off by ×10, dimension mismatch, two options in tolerance, unbalanced equation. Confirm no model code executes |
| AC37 | P02B, P09 | Golden and oracle sets · §§14.5–14.6 | Run the sets. Seed faults. Report real human coverage |
| AC38 | P02B | Fact table · §14.3 | Traced, mislabelled-stage and unsourced Biology claims. Check stored text against `usage_basis` |
| AC39 | P03B | Diagnosis · §§15.1–15.2 | Force-and-mass answer D, a skip and an unlinked wrong answer |
| AC40 | P03B | Recurrence · §15.1 | Three families across two sessions versus one |
| AC41 | P03B | Notebook · §15.1 | Fail, retry, fresh family. Rebuild the notebook from events and compare |
| AC42 | P03B | State machine · §16 | Rotation, prerequisite jump, five-attempt exit and guess protection |
| AC43 | P03B | Level suggestion · PRD §15.4.1 | Evidence level 1, 4 and manual override |
| AC44 | P03B, P05 | Confidence · §15.1 | Sure-wrong, guess-correct and strict-mode absence |
| AC45 | P05, P06B | Marks advice · §17 | +4/−1 and +3/−1 profiles, calibration thresholds |
| AC46 | P05, P08 | Pacing · §17 | Digital, manual and untimed sittings |
| AC47 | P06B | Scheduler · §17 | Cold start, long history, 80-item backlog. Re-run AC17 |
| AC48 | P06B | Cards · §17 | Build, withdraw a fact, review |
| AC49 | P03 | Templates · §18 | Four templates plus an unmatched concept. Invariant tests |
| AC50 | P06B | Language readiness · §18 | Only `en` accepted. Language field on every item. Full Hindi case is backlog B01 |
| AC51 | P06B | Wellbeing · §18 | Load limit, gaps, distress phrase, parent view |
| AC52 | P03B, P09 | Gate · PRD §15.12 | Three audit outcomes |
| AC53 | P01, P02B | Consent, backup and spend · §§14.7, 18 | All-off first run, no-backup learner, over-reservation job |
| AC54 | P03B | Registry and Coach display · §14.8, PRD §15.15 | Sampled agreement, a seeded invalid approximation withdrawn, and the six display blocks with source labels |
| AC55 | P03B | Action palette · §21 | Nine actions before and after commit and in a strict sitting. Evidence effects as specified |
| AC56 | P06 | Dashboard · §21 | One answer versus five first-seen. Next actions each carry a reason and an evidence link. Text tables for charts |
| AC57 | P01, P03, P07 | Navigation, entry and layout · §21, Functional Flow §§2–4 | Nine entries by keyboard, four input types and a mock result, layout at desktop and phone widths |
| AG07 | P01 onward | Build agent · AUTOBUILD stop rules | Force two failures, a spend ceiling and a failed gate |
| AG08 | P02B, P09 | Error-budget service · §14.6 | Inject confirmed wrong keys in one subject |

**Build stop rules (summary).** After two consecutive failed verification passes on the same acceptance cases, after the spend ceiling, or after a failed phase gate, the build agent stops the affected work, writes the blocker to the progress file and continues only independent work. It never skips a gate to reach a later phase. AUTOBUILD states the full rules.

## 21. v2.3 command and query contracts

Same conventions as §3: versioned JSON under `/api/v1`, an actor check on every request, `Idempotency-Key` on mutating commands, and the failure semantics in §3. Anything that returns academic content first checks the exam lock and consent.

| Method and path (prefix omitted) | Input → result | Important condition |
| --- | --- | --- |
| POST /activities/{id}/slots/{slot}/confidence | `sure`, `unsure` or `guess` → stored tag | One per first commit. Rejected in a strict sitting. A correct guess is stored as correct and excluded from level advancement |
| GET /attempts/{id}/diagnosis | → hypotheses (category, strength, evidence, status), the allowed probe and the repair route | Never changes marks or first pass. Skips return no cause |
| POST /attempts/{id}/diagnosis/probe | Probe answer or `declined` → hypothesis confirmed or rejected | At most one probe per wrong attempt |
| GET /notebook, GET /notebook/{entry} | Filters (subject, unit, chapter, topic, category, status, difficulty, source, mastery, due, repeated) → entries | A rebuildable projection. Includes the entry's linked retries |
| POST /notebook/{entry}/retries | → linked attempt on the same or a fresh family | First pass untouched. A revealed family is practice only |
| POST /teaching-sessions, POST /teaching-sessions/{id}/events | Objective, trigger, requested strategy → session. Check answer or learner request → next state | Applies the rotation rules. Returns `exam_locked` without content in a strict sitting |
| GET /teaching-sessions/{id} | → state, strategies tried, check results, level | Style preference is shown only past the thresholds |
| PUT /learners/{id}/teaching-level | `beginner`, `intermediate`, `advanced` or `auto` → setting | A manual value persists until changed |
| POST /tutor/actions | Palette action and question reference → the mapped behaviour | Maps each of the nine actions. `Show Shortcut` before commit records solution seen. Strict sittings reject it |
| GET /shortcuts?item={id} | → verified fast methods with Use when and Do not use when | Only methods whose verification receipt passed |
| GET /reviews/catchup, GET /cards/due, POST /cards/{id}/reviews | Date and learner → capped ranked list, due cards, a card result | Original due dates kept. Card recall writes recall evidence only |
| GET /dashboard, GET /dashboard/next | Learner and period → projections with denominators, and the ranked next actions with reasons | Small samples suppressed. Each action links to evidence |
| GET /pacing/{sitting}, GET /marks-advice | Sitting or learner → observed pacing, break-even and calibration advice | Observed or manual times only. Fewer than 20 tagged answers returns `insufficient_data` |
| PUT /learners/{id}/language | `en` → setting | Any other value returns `LANGUAGE_NOT_AVAILABLE` (backlog B01 adds `hi`, `hinglish`) |
| POST /renderings | Backlog B01. Not routed in this release | Returns 404 until B01 |
| GET /household/consents, PUT /household/consents/{purpose} | Purpose and state → grant | Purposes: `public_authoring`, `private_coach`, `private_vision` (B01 adds `private_language`). A revoke stops in-flight private jobs |
| PUT /learners/{id}/wellbeing | Limits, lighter day, distress mode, notification flag → settings | Notification default off |
| POST /admin/backups, POST /admin/backups/{id}/verify | → encrypted off-host archive receipt, restore verification | A non-demo learner cannot be created without a verified backup younger than the configured age |
| POST /mocks/import | Paper, learner answers and optional key → import job | Confirmed questions with learner answers create notebook entries. A score total is an external observation |
| GET /audit/next, POST /audit/{id}/verdict | → a sampled item in student view. Verdict after the answer → audit record | Requires the auditor grant. Identity is recorded. Never callable by an agent |
| GET /admin/status | → queue, spend, tier pauses, golden and oracle coverage, backup age | Redacted. Operator role |
| POST /editor/templates, POST /editor/facts, POST /editor/shortcuts | Draft → reviewed revision | A human review is recorded only for a real person |

## 22. Test strategy

| Layer | What is tested | Tooling and rule |
| --- | --- | --- |
| Unit and property | Evaluator grammar and parser rejection, dimensional checks, tolerance separation, slip simulation, scheduler cold start and adaptation, break-even arithmetic, rotation rules, token equality, scoring ledger | pytest with property tests for the parser and the numeric checks. A parser fuzz set confirms nothing outside the grammar is accepted |
| Oracle and golden | Seeded faults, catch rate, false-quarantine rate, human golden coverage | `neet eval oracle` and `neet eval golden`. Run on every change to a prompt, model route, evaluator or extraction rule |
| Contract | Pydantic and OpenAPI contracts, AG-UI event schemas, receipts, consent gates, exam lock on streams and downloads | Generated types in CI. Replay tests for reconnect and stale cursors |
| Domain integration | First-pass immutability across retries, diagnosis, strategy loops and notebook rebuilds. Idempotency and race tests for commit and submit | Real SQLite with WAL. Concurrent writers |
| End to end | J1 to J13 from the browser, including strict sittings, uploads and failure recovery | Playwright on the compiled app, desktop and a narrow mobile viewport |
| Accessibility | Keyboard-only flows, text equivalents of every template, greyscale print | axe plus scripted keyboard tests in CI from P01 |
| Content evaluation | Tier-0 units, template invariants at boundary values, shortcut verification, language-field validation | Fixtures with pinned prompts. Expected assertions computed outside the generating model |
| Load and restore | Answer-save p95, concurrent jobs, paper export, encrypted restore, deletion after restore | Reference host and dataset recorded with the result |
| Human | Audit sample, parent decisions, release sign-offs | Recorded with a real person. Never simulated |

Every phase reports tests run, tests skipped and why, and the evidence class of each result: simulation, replayed fixture, live integration, automated academic check, real human review or family observation.

## 23. Error, empty and locked states

Use stable machine codes and plain learner-facing messages. Never show raw errors, solutions or private data.

| Code | When | Learner or parent sees | Behaviour |
| --- | --- | --- | --- |
| `EXAM_LOCKED` | Help or academic content requested during a strict sitting | "Help is off during the test. It opens after you submit." | No content in the body, stream, cache or download |
| `CONSENT_REQUIRED` | A private feature without a grant | "To use this, turn on [purpose] in settings. Your lessons still work." | Link to the consent screen |
| `NEEDS_CLARIFICATION` | An extraction has an unreadable symbol, option or figure | One targeted question beside the crop | Other items proceed |
| `INSUFFICIENT_DATA` | A statistic below its sample minimum | "Not enough data yet" with the count | No inference shown |
| `BLUEPRINT_SHORTAGE` | A requested set cannot be built | Exact deficit and alternatives | No sitting starts |
| `TIER_PAUSED` | Scored publication paused by the error budget | "New practice for this subject is paused while we recheck it. Lessons are open." | Re-verification queued |
| `PROVIDER_UNAVAILABLE` | Live generation not possible | "New explanations are queued. Saved material still works." | Resume on the next capability check |
| `SPEND_CEILING` | Reservation refused | Same message as above for generation | Packaged content serves |
| `BACKUP_REQUIRED` | Creating a real learner with no verified backup | "Back up first, then add the learner." | Offer the backup run |
| `TOKEN_MISMATCH` | A rendering changed a protected token | The English text with a short note | Rendering withheld |
| `NO_FRESH_FAMILY` | A check or similar question has no unexposed family | A shortage notice and a rubric-based explain-it-back prompt | Not independent evidence |
| `PARKED` | Five strategies failed | Kind message and a prerequisite repair task | Parent note added |

## 24. v2.3 build-time configuration

Declare and validate on start; fail clearly with the code above.

| Setting | Purpose |
| --- | --- |
| `NEET_BACKUP_MAX_AGE_DAYS` | The age beyond which a backup no longer satisfies the real-learner gate |
| `NEET_SPEND_DAILY_CAP`, `NEET_SPEND_JOB_CAP` | Allowance and per-job ceilings. Absent means live paid dispatch is off |
| `NEET_TIER0_UNITS` | Unit IDs for the staged build. Default `PHY03,CHE01,CHE14,BIO03,BIO05` |
| `NEET_UNAUDITED_UNIT_CAP` | Extra units per subject allowed before an audit. Default 3 |
| `NEET_ERROR_WARN`, `NEET_ERROR_PAUSE` | Error-budget thresholds. Defaults 1 per 100 and 2 per 100 |
| `NEET_HELPLINE_TABLE` | Verified helpline entries and the date they were verified |
| `NEET_DEFAULT_LANGUAGE` | `en` unless the household changes it |
| `NEET_LLM_PROFILES` | Provider and model routes by profile, as in §13.4 |
