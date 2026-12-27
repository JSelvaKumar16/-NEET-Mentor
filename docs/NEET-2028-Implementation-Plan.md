# NEET Mentor 2028 — Full Class XI and XII implementation plan

**Baseline:** PRD v2.3, 27 December 2026. **Delivery model:** build agent and autonomous course-production worker. **Audience:** engineering, academic reviewers and assessment editor.  
[Product requirements](NEET-2028-PRD.md) · [Master prompt pack](NEET-2028-Prompts.md) · [Functional flow](NEET-2028-Functional-Flow.md) · [Architecture](NEET-2028-Architecture.md) · [Technical design](NEET-2028-Technical-Design.md) · [Logical architecture](NEET-2028-Logical-Architecture.md) · [Drawings](NEET-2028-Architecture-Views.pdf)

## 1. Where to start and what the family will see

Unpack the build kit into the repository and open it in Claude Code or Codex. Start with AUTOBUILD in the master pack to implement successive phases without supplying content or restarting each phase by hand. Each P01–P09 file can also run on its own. The seven root Markdown documents travel together.

The first working demonstration arrives in **P03**. The learner selects Current Electricity and Experimental Skills, opens a graph-based lesson, predicts a result and tries the practical voltmeter question from PRD §12 Q9. A student who wants help receives one hint at a time. Coach explains why comparing two readings removes a constant offset, derives 600 Ω and +0.10 V, and verifies the result with a third point. In **P04**, the family can generate and submit a practice set and retry any question without losing the first-pass record. In **P06**, it can see which learning survived a delayed check. Six full unseen papers and an approved two-year curriculum are later publication decisions backed by actual inventory.

**v2.3 demonstrations.** After **P03B** the family can open the Tier-0 units. A learner answers the force and mass question with D, sees a gentle hypothesis, answers one probe, studies with a verified scene, passes a fresh check and finds the item in the notebook. After **P06B** they can see an adaptive review list and a flashcard round. Hindi and Hinglish are in the backlog (B01).

## 2. Delivery assumptions and estimates

The ranges below are the previous engineering baseline for the core app in engineer-weeks. They exclude the incremental orchestration, evaluation and stream work described below. Re-estimate after the P01 integration spike and the first six real starter packets in P03. Forecast generation from measured accepted packets per worker-hour, not from prompt count. External rights, optional human certification and actual household observations have independent lead times.

| Phase and prompt | Starts after | Estimate | Student-visible or operator-visible outcome | Primary acceptance cases |
| --- | --- | ---: | --- | --- |
| P01 · Foundation and exam profiles | Repository inspection | 1–2 | A private demo learner and parent can sign in. The home page shows the preparation target and the adopted rule year. | Foundation for every case, AC53, AC57 and AG07 |
| P02 · Curriculum, selection and publication | P01 | 2–3 | Browse XI/XII, select entire branches or individual topics, save scope and see actual published inventory. Reviewer can publish a version. | AC01, AC02, AC04, AC05, AC08, AC21, AC25 |
| P02B · Verification layer, golden set, error budget, consent and cost | P02 | 2–3 | Executable and source checks, fact table, oracle set, error-budget service and spend reservations. Quarantine works on seeded faults | AC36, AC37, AC38, AC53 (spend), AG08 |
| P03 · Lessons, visuals, Solve and Coach | P02 | 2–3 | Complete a detailed lesson, explore a map, print revision and solve the same example with different levels of help. | AC26, AC27, AC28, AC49, AC57 |
| P03B · Mistake intelligence, Teach-until-understood and Tier 0 | P03 and P02B | 2–3 | Misconceptions, diagnosis, notebook, confidence, strategy loop, levels, fast-method registry, action palette. Tier-0 units pass the gate | AC39–AC44, AC52, AC54, AC55 |
| P04 · Practice, mixed concepts and PYQs | P03 | 2–3 | Generate one MCQ or a set, choose a source, submit, review, reattempt and keep the original result. | AC29, AC30, AC32, AC35 |
| P05 · Mini tests and scoring | P04 | 2–3 | Sit a timed or untimed test at a chosen difficulty, resume it and receive a reproducible score and post-test review. | AC12, AC14, AC15, AC16, AC31 |
| P06 · Two-year planner and parent reporting | P05 | 2–3 | Get due reviews, see independent and delayed evidence, and adjust the Saturday/Sunday study balance. | AC03, AC06, AC17, AC18, AC19, AC56 |
| P06B · Adaptive retention, flashcards, pacing and wellbeing | P05 and P06 | 2–3 | Adaptive scheduler, cards, marks-aware advice, wellbeing defaults, English-only language field | AC45–AC48, AC50 (readiness), AC51 |
| P07 · Uploaded doubts and solved papers | P05 and Coach from P03 | 3–5 | Upload a single question or a full paper, clarify uncertain entries and download an ordered, explained PDF. | AC07, AC22, AC33, AC34 |
| P08 · Full papers, calibration and OMR | P05, P07 and the P02 editorial workflow | 3–5 | Sit a private digital or printed mock, reconcile the answer sheet and inspect the scoring/key provenance. | AC09, AC10, AC11, AC13, AC20 |
| P09 · Full-course verification and family launch | P06, P07, P08 plus actual content availability | 2–4 | See exactly which objectives, practice sets and fresh forms are available for release, with signed evidence for claims. | AC23, AC24 and regression of AC01–AC57 |

**Previous core-app estimate: 19–31 engineer-weeks.** v2.3 adds P02B, P03B and P06B and raises the range to 25–40 (see §9.1). The dependency chains diverge after P05. P06 can proceed independently of P07–P08 if staff are available. Academic publication can take longer than the software. The first decision to use reviewed lessons with the family can be made before a full-course release.

## 3. Technical baseline and change control

Use React/TypeScript with Vite and a custom AG-UI client adapter, FastAPI/Uvicorn serving JSON and resumable SSE, a Python LangGraph worker with typed Pydantic AI calls, SQLAlchemy/Alembic, SQLite on private local disk and private artifact storage. Use bounded provider profiles for GPT, Claude and Gemini. Scoring, exam timing, inventory allocation, publication policy, consent and mastery stay deterministic. Code against Technical Design §13, pin and exercise compatible versions, and migrate real pilot data before cutover.

| Boundary | Owned data and decisions | What other features depend on |
| --- | --- | --- |
| Household and privacy | Role, owner, session, parent consent, retention, export and deletion | Every access check, background job and downloadable paper |
| Curriculum and publication | Source document and edition, stable objective, unit, school chapter, reviewed content revision and rights | Selectors, lessons, filtering and true coverage denominators |
| Question bank | Family, item version, scoring subject, required objectives, source, difficulty basis, pools, review status, public stem and private solution | Practice, PYQs, sealed sets, transfer and retest |
| Attempts and assessment | First serving, exposure, help before answer, immutable first commit, retries, form snapshot, deadline and versioned key | Honest scores and reproducible parent reports |
| Learning | Introductions, tutoring mode, objective-level evidence, due reviews, delays and study preferences | The daily plan, mind maps and weekend allocation |
| Paper processing | Paper owner and version, page, section, printed number, crop, confirmed transcription, status, export version and job state | Private tutoring, paper PDF, OMR comparison and corrections |
| Verification and trust | Evaluator specs, fact rows, shortcut registry, check classes, audit records, tier pauses | Published drafts and independent solves. Only this boundary writes receipts and pauses |
| Diagnosis and teaching | Misconceptions, hypotheses, probes, confidence, strategy attempts, notebook | Attempts and help events. Never marks or first-pass facts |
| Retention, visuals | Scheduler state, cards, templates, renderings with labels | Verified objects and consent grants |

Adopt existing OpenSpec conventions if available. Give each phase a proposal or change note, scenarios tied to AC IDs, implementable tasks and a verification record. Archive a change when its code evidence exists. Track external academic evidence separately. Migrate existing pilot learners, families, exposures and saved attempts using stable identities. Record unresolved legacy mappings for review. Adding the full curriculum must preserve historical results and their old rule versions.

## 4. What closes each phase

| Phase | Implementation and demonstration | Evidence to keep |
| --- | --- | --- |
| P01 | Run from a fresh checkout. Seed an isolated synthetic household, start the app, switch student/parent/reviewer roles and exercise the backup/restore path on demo data. Verify a repeat seed does not duplicate records. | Actual commands, migration version, smoke result and chosen stack. |
| P02 | Index PHY01–20, CHE01–20 and BIO01–10. Map source statements and school editions. Show the insect/frog clarification and separately selectable redox/electrochemistry. Preview the exact union of selected branches, uncovered objectives and source counts. | Unit/statement reconciliation report, changed-year diff, publication history and scope before/after a filter change. |
| P02B | Run the oracle set: ×10 key, unit mismatch, two options in tolerance, unbalanced equation, invalid valence, mislabelled stage, unsupported claim. Seed a breach and show the tier pause with lessons still open. Show the spend reservation refusing a job | Catch and false-quarantine rates, library versions, golden coverage as a real figure, cost projection with inputs |
| P03 | Demonstrate a narrated capacitor lesson with accessible transcript, the Q9 Solve/Coach sequence, a Biology diagram and a Chemistry example. Combine topic maps, navigate nodes, print topic and broad-scope revision material. | Observed predictions and calculations, keyboard test, print preview and help-event history. |
| P03B | Run the force and mass journey end to end, then a learner who fails three strategies, jumps to foundations and exits after five. Run every action in the palette before and after commit. Open Coach with the six blocks. Run the Tier-0 gate | Hypotheses with evidence, notebook rebuild equal to the original, strategy log, shortcut verification counts, Tier-0 inventory by tier, gate outcome |
| P04 | Generate five scoped items. Commit two correct unaided, one correct after Hint 2, one wrong and one blank. Submit and retry the wrong one using Coach. Filter PYQs by provenance and show a zero-stock case. | Frozen 3/1/1 result, 2/3 unaided answered accuracy, linked retry, source counts and explicit shortage path. |
| P05 | Test the 2/2/3/2/1 difficulty mix over ten items, including two integrated items; remove a required family. Exercise autosave, timeout, duplicate submit, official exceptional keys and cross-tab help lock. | Concrete assignment or shortage, original deadline, marking ledger, key-dispute fixture and restored result. |
| P06 | Advance a test clock through a delayed check, then use real elapsed dates in the family trial. Enter a coaching total, inspect small samples and accept/edit a time-split proposal. | Objective history, dated task queue, dashboard denominators and evidence links. |
| P06B | Test cold start, strong history and an 80-item backlog. Build cards and withdraw a fact. Enter a distress phrase. Show the parent view | Scheduler outputs, card provenance, wellbeing settings, H3 status stated truthfully |
| P07 | Run a partially legible three-question paper and a 180-entry full paper. Re-upload a page, restart processing, correct one item and regenerate its PDF. Compare results with and without learner answers. | Confirmed numbering, separate key sources, example 2/3 partial and 3/3 corrected exports, verified 180/180 export and deletion evidence. |
| P08 | Print booklet/OMR, reject a mismatched booklet, reconcile a skewed scan and demonstrate digital and physical scoring. Check exposure-aware form availability as one series. | Form and key versions, scan/response audit, reference corpus and calibration status, per-subject inventory, print inspection and tested recovery. |
| P09 | Rehearse the journey from XI to XII, one older gap, a retained objective, a full sitting, a transfer error and a family action. Reconcile all ACs on clean and migrated profiles. | Requirement-level results, approved-content counts, tested provider list, outstanding permissions, reviewer signatures and release decision for each capability. |

## 5. Producing the full two-year course

Start the content worker in P02. It obtains the source revisions, builds per-objective content tasks and runs authors and blind solvers in separate contexts. A policy service can release AI-checked lessons, practice and full-length practice. Academic certification and reference calibration require the stronger evidence in PRD §§6–7. A missing reviewer creates no task for the family and does not suspend other production.

| Editorial batch | Coverage to reconcile across the batches | Representative work |
| --- | --- | --- |
| A · Cross-grade reference lessons | Start with PHY11/12/20, CHE07/08 and BIO03/07. These are teaching exemplars drawn from the full register. | Solve Q9, test capacitor predictions, teach first-order half-life, link meiosis and inheritance. Mark all exposed PRD examples. |
| B · Physics | PHY01–PHY20, with all 18 notified experimental activities and the distinct optical elements under focal length. | Review graphs, units, signs, protocols for reading observations, accessible text and print quality. |
| C · Chemistry | CHE01–CHE20, with separate XI/XII strands where appropriate, practical groups, named inclusions and exclusions. | Review conditions, structure rendering, distractor uniqueness, significant figures and stated assumptions. |
| D · Biology | BIO01–BIO10 across Botany, Zoology and shared concepts. Preserve sub-objective granularity within large units. | Check labels, synonyms, developmental stage, inheritance assumptions, source depth and the BIO02 clarification. |
| E · Assessments and historical papers | Independent, delayed and sealed pools plus authenticated historical sources across classes. | Deduplicate families across editions, translations and number swaps. Match sitting, booklet and final key before assigning verified PYQ status. |

A batch can publish small reviewed increments. When a student opens a partly populated subject, identify available objectives and genuine gaps. For each adopted statement track four distinct counts: mapped, approved teaching available, assessable independently, and evidenced for this learner. Keep unresolved statements in the denominator. Do not use a unit count as proof of statement coverage.

**Capacity example.** Let N be the reconciled objective count. The basic PRD availability target requires teaching coverage for each objective and distinct guided, independent and delayed stock mapped to it. Stronger transfer and retention promises need extra families. A genuine multi-objective question can map to several objectives and still occupies only one slot in a paper. For six fresh 2026-profile forms add **1,080 disjoint, eligible, unseen families** reserved for those mocks: 270 Physics, 270 Chemistry and 540 Biology. Solve the allocation for all six forms after prior exposure and rights filters. Measure verified original families per model-hour and unit cost in batches A and B. Separately measure expert-reviewed families per reviewer-week only where reviewers exist. Forecast by evidence tier and deduplicate across tiers. Include rework and unavailable PYQ rights in the forecast.

## 6. Acceptance ledger

The primary phase below owns the first end-to-end verification. Re-run cross-phase cases when later dependencies arrive. AC01/AC26 also require full inventory at publication. AC22 needs a second pass with OMR in P08. Crossing the AC count does not substitute for academic evidence.

| ID | Phase | Inspect this result |
| --- | --- | --- |
| AC01 | P02 | 50 units and statement-level denominator tied to the adopted source. |
| AC02 | P02 | Two school sequences address the same exam objective. |
| AC03 | P06 | Partial BIO03 and CHE07 progress stays partial. |
| AC04 | P02 | Physics experimental entries and practical Chemistry groups have locators. |
| AC05 | P02 | Insect and frog clarification is recorded. |
| AC06 | P06 | Guided, unseen and day-14 observations remain distinguishable. |
| AC07 | P07 | Unclear exponent prompts confirmation and Check My Work finds the first unsupported step. |
| AC08 | P02 | Mismatched key or fabricated provenance prevents verified publication. |
| AC09 | P08 | Full format and custom 50-question blueprint use their respective rules. |
| AC10 | P08 | Form calibration links to identifiable independent administrations and reviews. |
| AC11 | P08 | Six actual disjoint forms or the lower attainable count. |
| AC12 | P05 | Unsatisfiable count or joint constraint prevents start. |
| AC13 | P08 | Skipped row, uncertain bubbles and mismatched code remain distinguishable. |
| AC14 | P05 | Tutor lock, refresh, deadline and repeated submit preserve one result. |
| AC15 | P05 | Sample result 540/720, 2/16 short paper and negative raw score reconcile. |
| AC16 | P05 | Exceptional and revised keys preserve marks, states and evidence. |
| AC17 | P06 | Local dates and late review record actual elapsed and overdue days. |
| AC18 | P06 | Adequate evidence prompts 156/84 minutes; small samples withhold the proposal. |
| AC19 | P06 | Parent view separates coaching totals, replays and fresh evidence. |
| AC20 | P08 | Accessible equivalents and greyscale print survive a full form. |
| AC21 | P02 | Later syllabus/profile changes preserve earlier records and replay. |
| AC22 | P07 | Private export/deletion works; revisit OMR corrections in P08. |
| AC23 | P09 | All ten PRD examples, provisional keys and estimated difficulty carry honest labels. |
| AC24 | P09 | One continuous XI-to-XII family journey with evidence-linked next action. |
| AC25 | P02 | Multi-branch selection is deduplicated and carried into activities; rerun with P04. |
| AC26 | P03 | Topic to whole-subject lessons, maps and indexed revision; audit full inventory at P09. |
| AC27 | P03 | Capacitor prediction, narration and keyboard/text equivalent agree. |
| AC28 | P03 | Q9 yields distinct unaided, hinted and Coach histories. |
| AC29 | P04 | Scoped verified PYQs get the same help and review, with honest empty states. |
| AC30 | P04 | Five-question results remain frozen through guided retries. |
| AC31 | P05 | Exact difficulty mix or a reported missing Very Hard family. |
| AC32 | P04 | Integrated item proves two required concepts; unrelated branches can be interleaved. |
| AC33 | P07 | Mixed-section, duplicate-page, ambiguous paper produces an ordered solved PDF. |
| AC34 | P07 | One complete 180-entry export plus maps, with accuracy only from learner answers. |
| AC35 | P04 | Saved scope, four choices, single commit and spoiler-free retry. |

## 7. Release decisions

1. **Engineering demonstration, after P03.** Use a synthetic profile. Show a working lesson and question path with persisted state. Label fixture items visibly and keep them outside the family’s real academic record.
2. **Family study, after P04.** Open AI-checked lessons and formative practice. Show reviewed stock separately when available. Keep the scope preview and shortage states accurate. From P06, run a three-week household trial to observe actual day-14 retention and Saturday/Sunday patterns. A simulated day-14 test checks software behaviour only.
3. **Paper and test release, after P07/P08.** Expose supported ingestion and rehearsal capabilities with tested fallbacks. Match each verified historical paper to its rights and key. Only advertise the number of fresh full forms the learner can actually sit.
4. **Full-course claim, P09.** Publish autonomous availability and the remaining gaps by objective and evidence tier. For the separate certified claim obtain academic reconciliation against each source statement, independent review and actual eligible inventory for the claimed capabilities. Show reduced availability where evidence is missing. The new app may continue serving reviewed work while further subjects or formal 2028 rules await approval.

For each release retain the build revision, database migration, syllabus and rule versions, current AC ledger, sample counts, reviewed content manifest, remaining owner and the next action. A family release note should state what the learner can do today in one minute of reading.

## 8. Agent implementation milestones

| Phase | Additional working increment | Required evidence |
| --- | --- | --- |
| P01 | Start one FastAPI service, React/Vite client and durable Python worker. Connect the AG-UI lifecycle to a persistent run and introduce provider capability/budget policy. | A real browser recovers after disconnect and worker restart. Fixtures exercise GPT/Claude/Gemini. Report which live endpoints have actually passed. AG03, AG04. |
| P02 | Public-source bootstrap, curriculum mapper, work scheduler, receipts and policy publisher. Scan for changed editions and prioritise across both classes and all subjects. | No content upload, questionnaire or owner review required. One missing source does not prevent an unrelated packet from publishing. AG01, AG02, AG06. |
| P02B | Verification layer on the same artifacts. Evaluators, fact table, error budget and spend reservations. Tier-0 first ordering | Seeded faults caught. A paused tier stops scored publication only. AG08 |
| P03 | Automatically produce and package a minimum of six ready lesson packets, one per subject per class. Create maps, original scenes, transcript, printable revision and hint/Coach material. | Open published lessons in the normal UI. Trace source → blind checks → publication. Run numerical, qualitative, accessibility and public-payload checks. |
| P03B | Diagnosis, tutor strategy and notebook services over the same events. Tier-0 packets with misconception links and verified shortcuts | First pass unchanged after loops. Gate outcome recorded. AG07 |
| P04 | Generate original eligible item families to replenish selected-topic and mixed-topic deficits. Keep exact PYQs behind provenance and permission checks. | Demonstrate a validated original, a disputed candidate, genuine shortage and no mislabelled PYQ. AG02. |
| P05 | Enforce strict-exam locks on active and replayed agent streams. Apply deterministic scoring and separate evidence-tier filters. | An open Coach tab loses access at exam start. Formative marks do not enter certified trends. AG05. |
| P06 | Offer a usable default calendar and study sequence without survey answers. Adapt from observed outcomes with unknown school progress still shown. | A fresh learner completes a session and receives the next review without uploading a plan or reporting school scores. |
| P06B | Adaptive scheduler, cards, and wellbeing settings on the existing projections | Ladder dates intact. No notification by default |
| P07 | Isolate private OCR/Coach from the public course pipeline. Stream permitted progress, cancel stale work and regenerate after correction. | Revoke permission mid-run, resume after an expired cursor, and inspect the private paper export. AG03, AG05. |
| P08 | Assemble full-length AI-checked practice as stock grows and track formally calibrated series separately. | Show actual disjoint assignments by tier, estimated difficulty, rights and freshness. Pause only affected items under a source change. AG06. |
| P09 | Run the closed-loop build from an empty installation and publish a per-subject/grade coverage and cost report. | Validate AG01–AG08 and AC01–AC57. Report actual source revisions, real versus simulated providers, accepted and quarantined counts, and which claims lack evidence. |

The first end-to-end development slice is a Class XI Physics lesson that moves from a discovered syllabus locator through authoring, blind verification and policy publication into a React lesson card over AG-UI/SSE. Repeat the same workflow on a qualitative Biology objective and a Chemistry objective before scaling. Start the parallel XII queue in the same pass. Preserve coverage gaps and receipts after a restart.

## 9. v2.3 delivery changes

### 9.1 Phase order with the new phases

P01 → P02 → **P02B** → P03 → **P03B** → *Tier-0 scale-up gate* → P04 → P05 → P06 → **P06B** → P07 → P08 → P09. P06B can run in parallel with P07 when staff allow. The existing phase prompts keep their numbers and gain v2.3 amendments (see §9.3).

The P02B, P03B and P06B rows are in the §2 table.

**Revised core-app range: 25–40 engineer-weeks**, up from the earlier 19–31, once P02B, P03B, P06B and the amended acceptance work are added. The agent runtime, evaluation and stream work remain additional, as stated in §2. Re-estimate after P01's spike and after Tier 0.

### 9.2 Human checkpoints

The build never stops engineering work to wait for a person. A checkpoint changes only what can be *labelled* and *scaled*.

| Checkpoint | When | A real person does | Effect when it has not happened |
| --- | --- | --- | --- |
| H1 · Tier-0 audit | After P03B | Solve and compare at least the Tier-0 scored items and 30 fact-table rows | Content continues as **unaudited**, capped at three further units per subject, excluded from full forms (PRD §15.12) |
| H2 · Language review (backlog B01) | Not scheduled | A qualified Hindi-medium reader reviews the glossary and a sample of explanations | Hindi and Hinglish stay unavailable until this is done |
| H3 · Family decisions | After P06B | Parent confirms wellbeing defaults, helpline text and notification choice, and consent switches | Defaults stay: lighter day on, notification off, private features off |
| H4 · Release sign-offs | P09 | Existing owners in PRD §11 | Claims stay at the evidence tier achieved |

### 9.3 Amendments to existing phases

| Phase | v2.3 amendment |
| --- | --- |
| P01 | First-run consent switches (AC53). Navigation shell with the nine home entries (AC57). Encrypted off-host backup gate with a verified restore. LangGraph spike that decides A10. Accessibility checks (axe and keyboard) in CI. Two-learner household test. Redraw the architecture view. Build stop rules and progress file fields (AG07) |
| P02 | Hand the item-spec fields that P02B needs: evaluator spec slot, misconception link slot, fact IDs. Record the Tier-0 unit choices |
| P03 | Build the template registry and the first templates in PRD §15.8 for Tier 0, with invariants (AC49). Lessons use S1–S4 explanation blocks. Q9 and the capacitor remain the demos. Build the question learning screen layout for desktop and phone (AC57) |
| P04 | Every distractor links to a misconception or an error mode. Capture confidence at commit (AC44). The practice generator can exclude exposed families for strategy checks |
| P05 | Confidence is off in every sitting (retrospective notes allowed in review, excluded from calibration). Capture observed per-item time. Marks-aware break-even from the profile (AC45). Pacing data model (AC46) |
| P06 | Learner dashboard and next best action with sample minimums (AC56). Keep the cold-start ladder and AC17. Surface hypotheses and the repeated-mistake flag in the parent view. Level suggestion in the planner |
| P07 | Mock result import and the four input types (AC57). Consent gating for vision and Coach. Notebook entries only when the learner supplied answers. English papers only. Hindi scans are backlog B01 |
| P08 | Manual section times for paper mocks (AC46). Only audited or deterministic-checked items enter full forms |
| P09 | Re-run the error-budget audit, Tier gates and AC36–AC57. Cost report. Language and wellbeing review status. Final claims table |

### 9.4 Tier-0 first and the scale-up gate

1. Build PHY03, CHE01, CHE14, BIO03 and BIO05 end to end through P02B and P03B. Each unit has a lesson, template visuals, hints, Coach, at least 20 verified item families, misconception links on every distractor, flashcards and oracle results.
2. Measure accepted packets and families, calls and tokens per accepted unit, quarantine reasons and time.
3. Run the gate in PRD §15.12 (verification, audit, teaching, cost).
4. Scale to further units in fair batches. Without an audit, scale as **unaudited** under the cap.

### 9.5 Cost model

`projected cost = Σ over remaining objectives (lesson calls + families × calls per family + re-verification) × measured tokens per call × configured rates`. Keep the measured inputs and the configured rates visible beside the figure. Show a range from the best and worst measured quartile. Report actual spend against it at P09. No background job starts without a reservation (A20). With no allowance, live paid dispatch is off and the packaged Tier-0 content serves.

### 9.6 Updated acceptance ledger

| ID | Phase | Inspect this result |
| --- | --- | --- |
| AC36 | P02B | Executable checks catch ×10 keys, unit mismatches, ambiguous options and unbalanced equations. No model-written code executes |
| AC37 | P02B, P09 | Oracle and golden results with real human coverage reported |
| AC38 | P02B | Biology claims trace to facts. Unsupported or mislabelled claims quarantine |
| AC39 | P03B | Hypotheses carry evidence and status. Skips and unlinked answers receive no invented cause |
| AC40 | P03B | Repeated misconception needs three families across two sessions |
| AC41 | P03B | Notebook rebuilds from events. Retries are linked and first pass is unchanged |
| AC42 | P03B | Strategy rotation, prerequisite jump, five-attempt exit and guess protection |
| AC43 | P03B | Evidence-based level suggestion and a persistent manual override |
| AC44 | P03B, P05 | Confidence tags, sure-wrong signal, guess handling and strict-mode absence |
| AC45 | P05, P06B | Break-even from the profile and advice that uses calibration only when sufficient |
| AC46 | P05, P08 | Observed, manual and missing time are distinct |
| AC47 | P06B | Ladder, adaptive lengthening, capped catch-up and AC17 intact |
| AC48 | P06B | Cards only from verified objects. Withdrawals propagate |
| AC49 | P03 | Template visuals with invariants. Honest fallback |
| AC50 | P06B | Language readiness: only `en` accepted, language field on every item (full Hindi case in backlog B01) |
| AC51 | P06B | Load limit, gentle consistency, calm distress reply, parent view and default no notification |
| AC52 | P03B, P09 | Scale-up gate outcomes |
| AC53 | P01, P02B | Consent, backup and spend gates |
| AC54 | P03B | Fast methods are verified, conditioned and shown with the six Coach blocks and honest source labels |
| AC55 | P03B | All nine tutor actions behave as specified, including strict-test locks |
| AC56 | P06 | Dashboard with sample minimums and next actions that each carry a reason and evidence link |
| AC57 | P01, P03, P07 | Nine entries, four input types and a mock result, desktop and phone layouts |
| AG07 | P01 onward | Stop rules honoured |
| AG08 | P02B, P09 | Error-budget pause |

### 9.7 Release decisions added

- **Tier-0 demonstration, after P03B.** Five units with real verification and the mistake and teaching loop. Label unaudited content.
- **Family study, after P04.** Unchanged, but with Tier-0 content first and the scale-up gate respected.
- **Language release (backlog B01, proposed P10).** Offer Hindi and Hinglish with the unreviewed label until review, after the English launch.
- **Full-course claim, P09.** Include the error-budget audit, cost report and tier gates in the claims table.

## 10. Definition of done, risks and ownership

### 10.1 Definition of done for every phase

A phase is done only when all of these hold. The progress file records each one.

1. The normal user entry point works from a clean installation and from representative pre-existing data.
2. Every acceptance case the phase owns passes with recorded evidence, and each result is labelled simulation, replayed fixture, live integration, automated academic check, real human review or family observation.
3. The Functional Flow journeys touched by the phase run end to end in the browser, including the failure and locked states.
4. Tests exist at each layer in Technical Design §22 and the accessibility checks pass.
5. First-pass immutability, exam-lock and consent-gate regression tests pass.
6. Check class, independence and audit status are reported for every published item the phase produced.
7. Gaps, quarantines and unaudited counts are listed. Nothing is hidden in a total.
8. Spend against the allowance is recorded.
9. A handoff states commands, demo path, proven cases and open dependencies.

### 10.2 Risks and mitigations

| Risk | Likelihood and impact | Mitigation | Owner |
| --- | --- | --- | --- |
| Self-consistent but wrong Biology facts reach learners | Medium likelihood, high impact | Fact table with source tracing, error budget, audit, unaudited exclusion from full forms | Verification lead |
| Evaluator spec carries the same mistake as the solver | Medium, high | Dimensional and tolerance checks, oracle faults, blind solve, audit sample | Verification lead |
| NCERT usage rights are unclear | High, medium | Store paraphrase and locator only. Owner decides on more | Product owner |
| Cost exceeds the allowance | Medium, medium | Tier 0 first, reservations, measured projection, stop at ceiling | Build agent and operator |
| Content volume stalls on audit capacity | High, medium | Unaudited cap, deterministic checks, scale only after the gate | Product owner |
| Strategy loop frustrates the learner | Medium, medium | Five-attempt exit, kind wording, parent note, learner can open early | Tutor lead |
| Machine translation drifts in meaning (only when B01 starts) | Medium, medium | Token equality, unreviewed label, H2 review | Language reviewer |
| Distress handling is mistaken for care | Low, high | Conservative, non-clinical, verified helpline, notification off by default | Parent and product owner |
| One host loses the two-year record | Low, high | Encrypted off-host backup gate and restore drill | Operator |
| Library or model drift changes verification results | Medium, medium | Pinned versions, oracle suite on every change | Build agent |
| Dashboard misleads on small samples | Medium, medium | Sample minimums and "not enough data yet" | Product owner |
| Scope creep inside a phase | High, medium | Stop rule S7. Record ideas in the progress file | Build agent |

### 10.3 Roles and decisions

| Decision | Responsible | Needed by |
| --- | --- | --- |
| Tier-0 audit performed by a real person | Product owner arranges an auditor | P03B exit |
| Hindi glossary and sample review (backlog B01) | A qualified Hindi-medium reader | Before B01 ships |
| Wellbeing defaults and helpline text | Parent and product owner | P06B exit |
| Off-host backup location and key | Parent | P01 |
| Rights decision on NCERT text | Product owner | P02B |
| Error-budget thresholds | Assessment editor | P02B |
| Release claims | Subject leads, assessment editor, product owner | P09 |

The build agent does not wait for any of these. Each one changes a label, a cap or a claim, and the progress file records which have actually happened.

### 10.4 Dependency summary

P01 → P02 → P02B → P03 → P03B → Tier-0 gate → P04 → P05 → P06 → P06B and P07 (parallel) → P08 → P09. The functional journeys J1 to J13 are built incrementally. J1 in P01, J2 and J3 in P03, J4 in P03B, J5 in P04, J6 in P05, J8 and J9 in P06 and P06B, J7 in P07, J10 and J11 across P02B to P03B, J12 in P06B and J13 throughout.

## 11. Backlog (deferred scope)

Items here are **not** part of the build. No phase, acceptance case or stop rule depends on them. Each keeps the design already written so it can be picked up later without redesign.

### 11.1 B01 · Multi-language support (Hindi first, then others)

**Decision (27 December 2026).** The first release is **English only**. Hindi and Hinglish explanations, and any other language, move here as one multi-language feature.

**What the first release keeps, so B01 stays cheap:**

- Every item, explanation and lesson carries a `language` field (value `en`). PYQs already record their real language and booklet.
- The learner language setting exists as a stored value with the single allowed value `en`. The Settings screen does not offer a language choice.
- Generated explanations are English text. The tutor prompts return English and do not branch on language.
- Stems, options and keys are never altered by any explanation feature.

**What B01 will add (design retained):**

| Part | Design to reuse |
| --- | --- |
| Explanation languages | English, Hindi and Hinglish for explanations, hints, Coach and flashcards. Hinglish means everyday Hindi in Roman script with English technical terms |
| Token-equality check | A deterministic check extracts numerals, units, symbols, chemical formulae, variables and option letters from the English source and from the rendering and requires equality. A mismatch blocks the rendering. A translation can never change the key, the options or the score |
| Glossary | NCERT-style terms mapped to Hindi terms with locators. A missing term stays in English in brackets |
| Review label | `machine_translated_unreviewed` until a qualified Hindi-medium reader approves a pack |
| Data and routes | `LanguageRendering(source_id, source_revision, language, tokens_checked, label, reviewer)`, `PUT /learners/{id}/language` (`en`, `hi`, `hinglish`), `POST /renderings` |
| Consent | A fourth consent purpose `private_language` for rendering a private question. Default off |
| Prompt | A runtime rendering prompt to be written when B01 starts. It renders a published English explanation, hint, Coach step or flashcard, keeps every number, unit, symbol, formula, variable and option letter identical, uses the glossary and returns the review label |
| Hindi scans | Only if a Hindi fixture passes the configured vision route. Otherwise the upload screen says Hindi papers are not supported |
| Bilingual exam-aligned form | Only after qualified review of both versions and the applicable language policy |
| Other Indian languages | Not planned. Each would need its own glossary, reviewer and token rules |

**Acceptance when picked up (was AC50):** request a Hindi and a Hinglish explanation, then corrupt a number in a translation. Numbers, units, symbols and options match the source, the corrupted version is blocked, the unreviewed label shows and the key never changes.

**Human work when picked up (was checkpoint H2):** a qualified Hindi-medium reader reviews the glossary and a sample of explanations.

**Entry criteria.** English release is stable, a Hindi-medium reviewer is available, the AG04 provider probe includes a Hindi fixture and the error budget (AG08) is not paused.

**Suggested placement.** After the English P09 launch, as its own phase **P10 · Multi-language**, reusing P06B contracts.

### 11.2 Other candidates (not scheduled)

None recorded. Add new items here with a decision date and the reason they were deferred.
