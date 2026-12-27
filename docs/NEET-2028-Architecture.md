# NEET Mentor 2028 — Architecture document

**Design for review · Revision 1.2 (v2.3) · 27 December 2026**  
**Product baseline:** NEET Mentor PRD v2.3, full Class XI and XII, Mission JIPMER Puducherry.  
[Product requirements](NEET-2028-PRD.md) · [Detailed technical design](NEET-2028-Technical-Design.md) · [Implementation phases and owners](NEET-2028-Implementation-Plan.md) · [Functional flow](NEET-2028-Functional-Flow.md) · [Logical architecture](NEET-2028-Logical-Architecture.md) · [Drawings](NEET-2028-Architecture-Views.pdf)

## 1. Architecture decision

Build **a React and TypeScript browser app, a Python FastAPI service and one durable Python worker on the same private host**. FastAPI serves the built React assets and same-origin API. The worker orchestrates source discovery, instructional design, question authoring, blind checking and tutoring. React receives authorised AG-UI events over SSE. SQLite owns the transactional record and private storage holds source artifacts according to their usage rights. One configured GPT, Claude or Gemini endpoint enables live course authoring.

This layout follows the actual workload. Saving an answer and closing a timed sitting need short, reliable transactions. Solving a 180-question upload may take several sessions, may need a clearer crop on one page and must survive restarts. A household should be able to continue with published lessons, tests, manual paper entry and local reports while an external provider is unavailable.

**Three durable records serve different purposes.** A published content revision tells us exactly what the student saw. A sitting and its score revisions tell us how that performance was marked. An evidence history tells us whether that learner had seen the family or requested help before answering. The parent can use all three to understand why a correct answer counted toward a score but yielded no new mastery evidence.

v2.3 adds verification, diagnosis and tutor-strategy modules inside the same monolith and worker (§§5.5, 5.6 and 10). This is a proposed greenfield architecture. The shared workspace contains the product and planning documents. Technology choices, capacity targets and operating procedures below require verification during implementation.

## 2. Analysis of the product requirements

| PRD area | Architectural consequence | Failure the design must make visible |
| --- | --- | --- |
| §§1–3 · Published rules and two-year scope | Version the target year, source syllabus, exam profile, school edition, item and key independently. Maintain a statement-level coverage register below the 50 unit headings. | “2028 confirmed” from a 2026 rule, or “100% covered” from listing 50 titles. |
| §4 · Calendar and selection | One objective resolver serves school and exam navigation. Save paths for editing and freeze resolved objective IDs when a session starts. Calendar uses local study dates and purpose-based tracks. | Double counting shared Biology, shifting last week’s test scope or treating an untaught XII chapter as a weakness. |
| §5 · Lessons, interaction and tutoring | Versioned lesson scenes, narration tracks, maps and accessible outlines share semantic state. Serve action-specific views for Solve, Hint and Coach. Support human confirmation in uploads. | A diagram and transcript disagree, an early hint leaks the key, or one unreadable exponent blocks an entire paper. |
| §§6–7 · Questions, PYQs and exam likeness | Editorial provenance and rights are publication data. Family identity spans rewordings and translations. Calibration is a signed report on an exact series. | An official-looking key authenticates an invented stem, or six shuffled forms are advertised as six independent papers. |
| §8 · Practice, tests, mocks and OMR | Separate practice commitments, timed drafts, ink marks and final scoring. Use shared scope and review controls. Preflight actual joint constraints before starting. | A strict-test route returns a worked answer, marginal counts promise an impossible set, or a booklet code mismatch yields a plausible score. |
| §9 · Scoring and disputes | An immutable form carries the original rules. Separate captured-response and answer-key disputes. Append adjudications and recompute derived evidence. | A human correction destroys the original score, or a dropped-question award increases mastery. |
| §10 · Retention and parent decisions | Evidence links to objectives, family exposures and assistance timestamps. Rebuildable projections drive the queue and parent dashboard. | A same-family retry looks fresh, a late review looks on time, or an external coaching total generates item-level evidence. |
| §11 · Operations and family privacy | Separate household authority, academic publishing authority and process identity. File access, provider consent, retention and deletion apply to derivative assets too. | A reviewer can browse a private paper, or a deleted upload reappears after a worker retry or restore. |
| §15.1 · Verification, golden set and error budget | An executable and source-grounded check layer, a controlled fact table, an oracle and golden set, and a service that pauses a tier. Only that module writes check classes | A scored item publishes on model agreement alone, a Biology claim has no source, or a seeded wrong key reaches learners |
| §§15.2–15.5, 15.15 · Diagnosis, notebook, teaching loop, confidence, fast methods | Hypothesis-first diagnosis that never touches marks. A tutor state machine with a bounded exit. A registry of verified shortcuts | A guess is stored as cause, a retry changes the first pass, a loop never ends or a shortcut fails on valid input |
| §§15.6–15.11, 15.16–15.17 · Retention, visuals, wellbeing, consent, navigation, dashboard | An adaptive scheduler beside the ladder, template-driven scenes, per-purpose consent and a backup gate, projections with sample minimums | A private paper reaches a provider without a grant, or a dashboard calls one answer mastery |
| §§12–14 · Examples, acceptance, primary sources | Treat the ten worked samples as exposed fixtures for readers. Bind AC01–AC57 to observable tests and distinguish academic sign-off from software verification. | A fixture with a fabricated review is counted as real published stock. |

## 3. System context and runtime topology

The student uses a browser on a phone, tablet or desktop. Course agents maintain the public curriculum from the §14 register. A deterministic publisher releases eligible originals to the AI-checked bank. Optional academic editors can certify exact versions. The parent can later customise the plan or grant narrowly scoped permission for private paper processing. Issued exams retain their adopted rule profile.

```mermaid
flowchart TD
    Browser["Student, parent or editor browser"] --> Web["React client and Python FastAPI"]
    Web --> Domain["Curriculum, study and assessment modules"]
    Domain --> DB["Relational database"]
    Domain --> Files["Private file store"]
    DB --> Worker["Background worker"]
    Worker --> DB
    Worker --> Files
    Worker --> Local["Local renderers and form solver"]
    Worker --> Graph["LangGraph workflow and typed model adapter"]
    Graph --> Provider["GPT, Claude or Gemini"]
    Graph --> Sources["NMC, NTA and edition references"]
    Web --> Events["Durable AG-UI event journal"]
    Worker --> Events
    Domain --> Diag["Diagnosis, notebook and tutor strategy"]
    Diag --> DB
    Worker --> Verify["Executable and source checks"]
    Verify --> Facts["Controlled fact table and shortcut registry"]
    Verify --> Budget["Error budget and tier pause"]
    Budget --> DB
    Web --> Consent["Consent gate and backup gate"]
```

The database-to-worker arrow denotes leased work read from the job table. A worker returns a result through the same application rules as an interactive request. Use a same-origin API for the browser. Publication state and role-specific response shapes are enforced before material reaches the browser, PDF renderer or model. A signed-in user downloading a PDF follows an authorised application route and receives only the permitted version.

### Deployment and storage

| Component | Initial design | Operational consequence |
| --- | --- | --- |
| Web | Vite builds React and TypeScript. FastAPI/Uvicorn serves static assets, JSON commands and the AG-UI SSE stream behind one origin. | A private session and the same policy guard protect the student, parent and editorial views. The browser receives presentation-safe events. |
| Database | SQLite on a persistent local volume. Enable foreign keys per connection, WAL mode and bounded busy handling. Short writes, explicit transactions, no network calls inside them. | One host owns the database. Long reads and writer contention are measured. Move the database to PostgreSQL before operating multiple writer hosts. [SQLite WAL](https://sqlite.org/wal.html) |
| Worker | Python worker from the same release runs LangGraph and invokes typed Pydantic AI model adapters. SQLite-backed leases schedule all work. | Durable IDs, checkpoints and outbox receipts let the worker resume a multi-day build. Exam writes retain priority. |
| File store | Immutable, generated storage IDs on a private local volume. Track owner, purpose, retention, source revision and cleanup state in the database. | Private papers, reusable approved assets and OMR evidence have different access and expiry. An object-store adapter is a hosting migration option. |
| Specialist tools | Local PDF/text/image handling and PDF rendering. A local constraint solver handles joint blueprints. OCR, speech and model providers are replaceable. | The exam contract remains deterministic. Detect unavailable adapters, retain local teaching material and allow manual input. |
| Environments | Isolated development/test/synthetic-household data and real family data. Distinct storage roots, sessions and provider settings. | Test-only approvals, tagged fixtures and generated stock cannot appear in the household bank. |

## 4. Module boundaries and data ownership

| Module | Owns and publishes | May consume |
| --- | --- | --- |
| Household and access | Accounts, memberships, child profile, role grants, consent, audit and deletion requests | Identity-provider or local session-library identity |
| Curriculum and scope | Adopted syllabus/profile revisions, official statements, school chapter/topic paths, objectives, named selections and scope resolution | Reviewed source register and selected school edition |
| Editorial and bank | Lessons, visuals, question families, item/key revisions, rights, provenance, equivalence links, publication and calibration decisions | Objective IDs, source locators, agent and policy receipts, and actual reviewer identity for academic certification |
| Study and tutor | Introductions, predictions, bookmarks, hint progression, help authorisation and instructional views | Approved lesson/item views, exam lock, paper confirmations and provider policy |
| Assessment | Preflight, sealed form/series, sitting, options order, saved responses, attempt commits, marks, OMR adjudications and score revisions | Published bank, scope snapshot, exposure and exam profile |
| Learning evidence | Exposure history, per-objective evidence, retention tasks, proposal history, parent aggregates and external observations | Committed study/assessment events, score amendments and local calendar |
| Paper workspace | Private input, pages, sections, confirmation, manual corrections, solutions, OMR capture and export requests | Media adapter, scoped tutor, authorised form/key context and asset store |
| Jobs and delivery | Leases, retries, artifact publication, projections, expiry and restore bookkeeping | Typed jobs from owner modules. Results return to the module that owns the record. |
| Verification | Evaluator specifications, fact table, shortcut registry, check classes, independence labels, golden and oracle sets, audit records, tier pauses | Published drafts, source locators, auditor verdicts. Writes only receipts and pauses |
| Mistake intelligence | Misconceptions, option links, error-mode results, hypotheses, probes, confidence tags, notebook and repeated-mistake projections | Attempts, help events, evaluator results. Never writes marks or first pass |
| Tutor strategy | Teaching sessions, strategy attempts, level settings and the style projection | Evidence, hypotheses and published explanations. Obeys the exam lock |
| Retention and cards | Scheduler state, load cap, cards and card reviews | Evidence events, fact rows and verified formulae |
| Visuals and wellbeing | Template registry, scene instances, wellbeing settings and study patterns | Verified content and consent grants |
| Consent, backup and spend | Grants, backup receipts and spend reservations | Household and operator commands |

These are boundaries inside one application. For example, Curriculum can report which 2026 objectives a chapter contains. Only Editorial can claim an approved question addresses one of them. Only Assessment can decide whether it meets a particular blueprint, and only Learning Evidence can determine whether the current learner had seen it. A repair script or ad hoc report must invoke the owning module’s command for state changes.

## 5. Six decisions that determine correctness

### 5.1 What happens when a student presses Submit

Assessment takes the household and learner from the authenticated context, verifies the sitting and original deadline, then commits the accepted responses, terminal state, initial mark revision and a durable evidence-update request in one transaction. A retry returns the existing result. Reports may update shortly afterward and expose their “as of” revision. An exam-lock check can finalise an expired sitting even if a periodic worker was down.

For paper sittings, **time closed** and **responses transcribed** are different events. Work ends at the deadline. The parent may submit the completed OMR sheet later. That action records previously made marks and preserves the scan or manual capture history. Uncertain bubbles and conflicting form codes have explicit states. A student can review the paper after the applicable capture process, without a late transcription reopening the test.

### 5.2 How a family receives an honest “fresh mock” count

A preflight request resolves the objective union and filters the bank by edition, rights, purpose, publication, grade and prior exposure. The allocator must find actual disjoint assignments across the series. Reservations and published form versions remain private until issued. Study, delayed review and full-mock pools have separate eligibility. Revalidate if the learner studies an item between preflight and issue. The example six-form requirement needs at least 270 Physics, 270 Chemistry and 540 Biology families, plus a valid allocation under the remaining constraints.

A proven form with valid labels can be used even if a larger series cannot yet be proved possible. A solver time limit is reported as “capacity not yet established”, with the largest already verified lower bound, if any. It cannot prove a shortage simply by timing out.

### 5.3 How one upload becomes a solved paper

```mermaid
flowchart TD
    Input["Private paper and ordered pages"] --> Extract["Extract sections, items and shared figures"]
    Extract --> Confirmed["Confirmed items"]
    Extract --> Unclear["Items needing clarification"]
    Unclear --> Fix["Student correction or new crop"]
    Fix --> Confirmed
    Confirmed --> Work["Solve, guide or check student work"]
    Work --> Export["Numbered result and learning summary"]
    Unclear --> Export
    Export --> Revision["Partial or complete PDF revision"]
```

Unresolved entries reach the export as labelled placeholders. Correcting a shared diagram invalidates all item solutions that depend on it. A new export keeps the original question order and reports its solved/total count. Jobs for a deleted paper may finish executing externally, but their outputs cannot be published or returned. Consent and deletion checks run at enqueue, before sending private data, and again before accepting results.

### 5.4 What a reviewer may assert

A new question needs a linked objective, family assignment, answer key, source class, permitted use, independent solution and recorded publication decision. A verified previous-year question also needs the exact paper/series/language and matching final key. Reference-only material may support a format observation. Form calibration carries the evidence specified in PRD §7, including the corpus, distinct administrations, reviewer agreement and measured or estimated difficulty. Historical snapshots retain what was presented even when future delivery rights change. Display of restricted historical materials continues to respect current permission.

### 5.5 How a wrong answer becomes learning

```mermaid
flowchart TD
    C["Commit with optional confidence"] --> F["First pass stored and scored"]
    F -->|Wrong or skipped| D["Detectors: option link, slip simulation, stem, sibling, prerequisite"]
    D --> H["Hypotheses with strength and status"]
    H --> Pr["At most one probe, learner may decline"]
    Pr --> R["Repair route"]
    R --> T["Tutor: strategy S1 to S5"]
    T --> K["Check on a fresh family"]
    K -->|Pass| K2["Second independent check"]
    K2 -->|Pass| U["Understood: unlock advanced, schedule review"]
    K -->|Fail| T
    K2 -->|Fail| T
    T -->|Five failures| X["Parked: prerequisite repair and a note for the parent"]
    H --> N["Notebook entry"]
    U --> N
```

The first pass is frozen before any of this starts. Diagnosis writes hypotheses and never marks, eligibility or independent evidence. A correct guess is stored as correct and does not advance a level. The tutor stops after five strategies. A skip and an unlinked wrong answer receive no invented cause.

### 5.6 How content is trusted before it scales

```mermaid
flowchart TD
    A["Author: lesson, item, misconceptions, evaluator spec, fact rows"] --> E{"Executable or source check"}
    E -->|Fail| Q["Quarantine with reason"]
    E -->|Pass| B["Blind solve in an isolated context"]
    B -->|Disagree| Q
    B -->|Agree| G["Publication policy and tier check"]
    G --> Pub["Publish with check class, independence, audit status"]
    Pub --> Au["Audit sample by a real person"]
    Au --> Bu["Error budget"]
    Bu -->|Breach| Pa["Pause that subject's scored tier"]
    Pa --> G
```

Tier 0 (PHY03, CHE01, CHE14, BIO03, BIO05) is built first and must pass the scale-up gate. Without an audit, further units continue as unaudited, capped and excluded from full forms. Human golden coverage is always reported, including zero.

## 6. Decision record and alternatives

Decisions A01–A08 cover the application and record of truth. A09–A12 specify the agent runtime.

| Decision | Reason for the initial choice | Revisit when |
| --- | --- | --- |
| A01 · Modular monolith with one worker | One household and a shared transaction boundary allow the first development phases to be demonstrated without distributed coordination. | Multiple installations need central publication, independent deployments or stronger isolation. Split along the owner boundaries in §4. |
| A02 · Relational truth and separately stored files | Constraints and transactions protect scoring and eligibility. Large images and exports can expire independently. | Multi-host writes, shared storage or measured contention justify PostgreSQL and object storage. Rehearse migration and reconcile ledgers first. |
| A03 · Durable work table with an outbox | A committed score cannot lose its downstream update. Jobs can restart after interruptions to long papers. | Queue age and backlog breach service targets with a healthy database and bounded concurrency. |
| A04 · Exact, validated form assignments | A counted list of available items cannot guarantee overlapping quotas or six mutually unseen forms. | Switch solver implementations if profiling supports it. Keep the same input and independent result validator. |
| A05 · Autonomous authoring with two publication standards | Agents publish evidence-checked originals for lessons and formative assessment through a deterministic policy. Reviewed originals, verified PYQs and calibrated mocks retain distinct evidence requirements. | Tune gates from held-out evaluation results. Preserve past labels and scores when policies or models change. |
| A06 · Reviewed scene models for visuals | A single model state can drive the figure, narrated step, prediction and text equivalent. | Richer animation is needed for a specific learning objective. Preserve its accessible semantic representation. |
| A07 · Original events plus versioned adjudications | The learner can inspect original, corrected and repeated work. Analytics can be rebuilt after a correction. | The corpus grows enough to require projection partitioning or archival. Preserve household deletion capability. |
| A08 · Family-first deployment | Local private data and manual fallbacks support the expected first user. | Public SaaS, schools, billing, federated identities or an institutional tenancy model would trigger a separate architecture review. |

| Agent decision | Reason | Operational proof |
| --- | --- | --- |
| A09 · AG-UI events over SSE | Support streamed coaching, lesson-generation progress, reconnection and accessible status in React. Keep all student writes on authenticated command endpoints. | Disconnect after a saved hint. Replay from a cursor with the same hint count and content version. |
| A10 · One workflow engine (amended in §10.2) | LangGraph owns graph state. Pydantic AI handles typed, bounded model calls within nodes. SQLite holds application jobs, receipts and public event cursors. | Restart during a node, replay a receipt and observe one publication and one terminal event. |
| A11 · Provider-neutral routing | Configure GPT, Claude or Gemini once per deployment. Routing considers capability, data class, price limits and measured performance on the same fixtures. | Run conformance against each adapter. A disallowed provider never receives a private payload, including on fallback. |
| A12 · Source-driven production | A scheduler discovers official documents, builds a statement backlog and releases checked originals continuously. | Starting from no owner-supplied content, produce usable XI/XII packets, report missing stock and resume after a source revision. |

## 7. Trust, availability and operations

**Authority.** The student reads published material, submits work and accesses their own permitted papers. The parent manages authorised learners, permissions, exports and scheduling choices. A reviewer receives editorial material by role, not access to household papers. A worker uses the paper/job owner’s scope. An administrator can operate the service, with sensitive access audited and restricted. Separate demo and real environments at storage and session boundaries. Enforce access on every object read/write, including PDFs, captions, images, API responses and background result delivery. [OWASP authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

**Upload boundary.** Accept configured file types, validate actual contents, bound page count/pixel count/bytes per batch, isolate parsing, store outside the public document root and use generated names. Batch limits must still permit a full 180-item job. Never log raw content, private source text, answer keys, external credentials or original filenames containing identifying information. Parent controls must disclose purpose, provider, input and retention. Keep unknowns visible on external processing or deletion receipts. [OWASP file upload guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)

**Answer privacy.** The active-test browser payload contains question and choice material only. The same learner cannot fetch hints, review solutions, solved PDFs or an exposed alternate route while the exam is active. An already downloaded paper or an independent device is beyond a private app’s enforcement. Record interrupted or self-reported aided sittings as such.

**Backup and restore.** Use SQLite's consistent backup mechanism and an asset manifest referencing immutable file revisions. During capture, pin referenced assets against routine cleanup. Store backups with restricted access and bounded retention. Erasure takes precedence over restoring expired originals. Maintain deletion records outside the backup being restored, apply them in an isolated restore, verify asset access, then reopen the app. Record recovery time and data-loss window on a synthetic restore drill. [SQLite online backup](https://www.sqlite.org/backup.html)

**Consent, backup and spend.** Private payloads reach a provider only under a purpose-specific grant, and a revoke stops in-flight private jobs. A real learner cannot be created until an encrypted off-host backup has been restored successfully into a scratch location. No job starts without an unexpired spend reservation. Helpline text comes from a verified table with its verification date.

**Delivery.** Build a versioned web/worker pair, run migrations on a verified backup, perform a compatibility/readiness check, and release both with the same schema contract. A failure before migration commit can be rolled back transactionally. For an incompatible completed migration, restore the coherent database/files snapshot or use a tested forward fix. Preserve and reconcile new writes before any production restore. Keep unpublished corrected keys and failed paper outputs private through recovery.

### Proposed service objectives to validate

These numbers are engineering hypotheses for the private installation. The PRD supplies the functional constraints and academic denominators.

| Scenario | Initial target or invariant | How to measure |
| --- | --- | --- |
| Small household workload | Reference run on a documented 4-core/8 GB host with 5 interactive sessions, a 5,000-family synthetic bank and one 180-item upload in progress | Record runtime, dataset, disk, cold/warm runs and actual concurrency. |
| Answer save / normal read | p95 under 500 ms for an acknowledged answer save, and under 1 second for common scope/queue reads on the reference run | Measure handler-to-commit time separately from network latency. Repeat while rendering a paper. |
| Blueprint | Return a small-set preview within 2 seconds target, or a progress ID and later result | Record eligible candidates, solve status, elapsed time and independently validated size. |
| Correctness | Zero duplicate first commits, zero cross-household artifacts and zero private key fields in active-test responses | Replay race, permission and response-contract tests at each release. |
| Recovery | Proposed host-loss RPO 24 hours and RTO 4 hours with daily backups. Process restart must preserve committed transactions and resume jobs | Time a restore at reference size. Acknowledged online saves have a different durability boundary from a host-loss backup. |
| Paper processing | A 180-item job survives restart and exports exactly 180 ordered entries. Partial status stays available while awaiting clarification | Report queue age, progress, retries and unresolved count. External OCR latency is measured separately. |
| Tutor first event | Published hint ladder step p95 under 1 second. Live Coach first event p95 under 5 seconds with progress shown after 1 second | Measure from tap to first rendered event on the reference run |
| Verification throughput | Executable checks on a numeric item complete in under 2 seconds on the reference host | Time the evaluator separately from any model call |
| Accessibility | Zero automated violations on the core screens and every template reachable by keyboard | axe and scripted keyboard tests in CI |

Monitor write contention, deadline rejections, stale client versions, provider failures, lease expiry, false shortage reports, stale projections, file cleanup, backup age, rights expiry and fresh form availability. Record correlation IDs, revision IDs and aggregate counts. Operational telemetry cannot be used to infer per-item timing on a physical paper.

## 8. Delivery dependencies and open choices

| Phase | First architectural proof |
| --- | --- |
| P01–P02 | Private roles, backup/restore, profile versions, full unit register, statement gaps, independently approved publication and shared selector. |
| P03–P04 | A prediction drives narration and transcript. Solve/Coach and a practice retry create separate evidence. Scoped PYQs expose their actual stock. |
| P05–P06 | A timed submission survives refresh/races. Corrected scores propagate to evidence. Asia/Kolkata study dates drive a reproducible family plan. |
| P07–P08 | A restartable paper job exports its partial and completed revisions. Sealed series and OMR reconciliation work across paper and digital paths. |
| P02B | Evaluators reject a seeded wrong key, a unit mismatch and an unbalanced equation. A Biology claim without a source quarantines. A seeded breach pauses a tier |
| P03B | A wrong answer produces a hypothesis and one probe. A strategy loop rotates, jumps to foundations and exits after five failures. Tier-0 passes its gate |
| P06B | Adaptive review lengthens a strong objective and caps a catch-up list. A translation with a changed number is blocked. A distress phrase gets a calm reply |
| P09 | The AC ledger passes with identified test provenance. Curriculum, rights, provider readiness and real household trial results receive independent sign-offs. |

| Open decision | Working assumption | Owner and latest useful decision |
| --- | --- | --- |
| Actual target host and network reach | Private single host with persistent local disk and family browser access | Engineering and parent at P01 |
| School editions, source material and PYQ rights | Source agents locate official publications, record edition and reuse scope per purpose, and withhold unverifiable reproductions. | Scheduler reconciles sources from P02 onward with a dated gap report. |
| Provider and media capabilities | Use a configured, capability-tested endpoint for public content within deployment budgets. Private paper egress defaults off. | Bootstrap probes public authoring automatically. Optional private processing needs a separate household grant. |
| Storage and retention parameters | Doubt originals expire after 24 hours by default. OMR disputed evidence gets a distinct disclosed policy | Parent and operator before P07/P08 |
| Full-course/full-form claim | Require actual eligible assignments, statement-level academic reconciliation and permission receipts | Subject leads and assessment editor at P09 |
| 2028 exam rules | Stage newly discovered official materials. Activate a new profile for future sittings only when the versioned adoption checks pass. Keep conflicting interpretations pending. | Source scout and deterministic adoption service. Optional academic adjudication for unresolved discrepancies. |
| Tier-0 audit person | No auditor assumed. Content continues as unaudited under a cap | Parent and product owner at P03B exit |
| Hindi reviewer (backlog B01) | Needed only when multi-language support starts | Parent, when B01 is scheduled |
| Helpline text | A national helpline from a verified table, checked at release | Product owner at P06B |
| Off-host backup location | An external drive or cloud folder with a user-held key | Parent at P01 |

The [technical design](NEET-2028-Technical-Design.md) specifies the data contracts, algorithms, state transitions and individual acceptance tests needed to turn these decisions into implementation.

## 9. How the course builds itself

| Agent or service | Input it obtains itself | Output and authority |
| --- | --- | --- |
| Source scout and curriculum mapper | Allowlisted NMC syllabus and notices, NTA bulletin, released paper/final-key catalogue and NCERT edition metadata in PRD §14 | Dated source revisions, usage basis, official statements, school-to-exam mappings and prerequisite graph. Unreadable or ambiguous source sections remain unresolved. |
| Course planner and lesson designer | Eligible objective, prerequisites, class, source depth and current stock | Lesson sequence, original worked examples, stepwise explanations, goal-specific revision, recall cards, labelled map, accessible scene and printable equivalent. |
| Item writer and blind subject solver | Writer receives objective, permitted facts and blueprint. Solver gets only the student-visible stem, choices and figure. | Original item family, answer choice, worked solution, distractor rationale, progressive hints and transfer tasks. Separate invocations, isolated context and auditable receipts. Seek diversity across configured models when permitted. |
| Evidence checker and publisher | Source locators, independent answer, deterministic numerical or reference checks, rights, duplicate checks and current version | Policy service can publish AI-checked formative stock, quarantine a candidate or retire it with reason. A model cannot grant permissions, write official keys, or self-certify expert review. |
| Tutor and paper assistant | Published teaching pack or a permitted private paper, allowed mode and learner response if present | Bounded hint, Coach explanation, visual state, quick revision and end-of-paper learning summary. Tools receive only the data authorised for that view. |
| Coverage planner and maintenance worker | Coverage deficits, due tasks, changed sources, budget and provider health | Next content jobs, revised artifacts and availability per grade, subject, objective and evidence tier. No prompt per chapter or owner task queue. |
| Verifier and error-budget service | Published drafts, evaluator specs, fact rows, audit records | A deterministic receipt with check classes and independence. A tier pause. No model can write either |
| Diagnosis and tutor-strategy services | Attempts, hypotheses, evidence and published explanations | Hypotheses, a probe, strategy attempts and a notebook entry. Never marks or first-pass facts |

**First installation.** Apply migrations, load the versioned public-source registry and bundled original starter packets, enqueue reconciled syllabus work and show the first available lesson. Start with no questionnaire. Prefer missing prerequisite lessons in each subject, then guided, independent and delayed families, then sealed stock. Reserve worker time per subject and alternate XI/XII to avoid starving Biology or XII. A source refresh checks expiry/corrections and enqueues only affected descendants. An unchanged edition reuses work. Empty stock always has a visible denominator and reason.

**Authority and failure.** Public curriculum calls can use an authorised installation credential, managed identity or compatible preconfigured endpoint. Keep owner inputs out of the content pipeline. Each tool has a typed schema, allowed resource scope, timeout and bounded output. The model receives source text as untrusted study material. Only the publisher and domain services write catalogue, scoring or mastery state. Disable external processing of household material until its specific grant exists. With no eligible model, funding or network, serve bundled/published material and queue the rest. An adapter resumes automatically after its next successful capability check. Local inference is an optional evaluated deployment choice.

**Development stack.** Start with a supported Python 3.13 patch, FastAPI with native SSE, Pydantic v2, SQLAlchemy 2.x/Alembic, LangGraph, Pydantic AI, React 19/TypeScript, Vite and the AG-UI Python/JS SDKs. Use uv and pnpm lockfiles, Ruff, a Python type checker, pytest, Vitest and Playwright. Export the FastAPI OpenAPI schema and generate typed browser contracts in CI. Use OpenTelemetry spans with redacted attributes, versioned prompt fixtures and a synthetic model adapter. P01 must resolve supported compatible patch versions, record the dependency matrix and test it through the actual ASGI service and browser. Upgrade through the same conformance suite. [FastAPI SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/) · [AG-UI events](https://docs.ag-ui.com/concepts/events) · [AG-UI client](https://docs.ag-ui.com/sdk/js/client/overview) · [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [Pydantic AI providers](https://pydantic.dev/docs/ai/models/overview/) · [React](https://react.dev/) · [Vite](https://vite.dev/guide/) · [uv](https://docs.astral.sh/uv/) · [OpenTelemetry for Python](https://opentelemetry.io/docs/languages/python/)

## 10. v2.3 architecture changes

v2.3 adds three modules to the modular monolith and tightens two decisions. No new deployable service is introduced. The drawings in `NEET-2028-Architecture-Views.pdf` and `NEET-2028-Logical-Overview.png` show the v2.2 topology and remain valid for deployment. The modules below sit inside the FastAPI service and the worker. A redrawn diagram is listed as a P01 documentation task.

### 10.1 New and changed modules

| Module | Owns | Boundary rule |
| --- | --- | --- |
| **Verification** (`neet/verify/`) | Evaluator specifications, subject checks, the controlled fact table, verification receipts, the golden and oracle sets, the error-budget service and tier pauses | Only this module writes `check_classes`, `independence` and `TierPause`. The publisher reads them. No model output can set them |
| **Mistake intelligence** (`neet/diagnosis/`) | Misconception library, option links, error-mode results, hypotheses, probes, confidence tags, the notebook projection and the repeated-mistake flag | Writes hypotheses only. Never writes marks, first-pass facts or independent-evidence eligibility |
| **Tutor strategy** (`neet/tutor/`) | The Teach-until-understood state machine, strategy attempts, the style projection and level suggestions | Reads evidence and writes strategy records. Obeys the exam lock exactly as Coach does |
| **Retention** (changed) | Adds the adaptive scheduler, load control and flashcards to the review-task relation | Never rewrites an issued due date |
| **Visuals** (changed) | Template registry, parameter schema, invariants and the renderer allowlist | Scenes are `(template, version, parameters)` only |
| **Wellbeing** (new, small) | Wellbeing settings and the distress response. Language rendering is backlog B01 | Private text goes to a provider only under a consent grant |

### 10.2 Decision record additions

| Decision | Reason | Revisit when |
| --- | --- | --- |
| A13 · Executable verification before model agreement | Same-model agreement shares errors. Numeric, equation, structure, genetics and scene claims can be checked in code | A class of item cannot be checked in code. It then needs **S** or **H** |
| A14 · A controlled fact table for Biology and qualitative Chemistry | Biology is half the paper and cannot be checked by arithmetic. A traced fact is checkable and storable under recorded rights | A rights decision allows stored passages, or a licensed corpus replaces it |
| A15 · Hypothesis-first diagnosis | One answer rarely identifies a cause. Detectors give candidates and a probe confirms | Measured probe confirmation rates show a detector is unreliable |
| A16 · A tutor state machine with a bounded exit | Strategy rotation without an exit loops. Five attempts then a human or another resource | Pilot data show a different bound serves learners better |
| A17 · Template-driven visuals | A model cannot be trusted to draw accurate science. A reviewed template cannot drift | A new concept class needs a template. Add it through review |
| A18 · Tiered scale-up with an error budget | Trust must precede volume. Tier 0 exercises every verifier before 50 units are produced | Measured error rate and audit capacity support a faster path |
| A19 · Consent switches and a backup gate | Private features need an informed grant. A two-year record needs an off-host copy | The deployment moves to multi-user hosting (see A08) |
| A20 · Cost reservation per job | Unbounded generation is the main cost risk | A provider offers a hard account cap that the app can read |

**A10 amended.** LangGraph remains the preferred workflow engine for the worker. P01 runs a short spike. If LangGraph passes AG03 (restart in a node, replay a receipt, one publication) with the pinned versions, adopt it. If it does not, use the durable job table with explicit step receipts and the same public contracts. The model-call layer is typed in both cases. The choice is recorded in the progress file and does not change any student-visible behaviour.

### 10.3 How a wrong answer flows now

See §5.5. The same flow appears as journey J4 in the Functional Flow and on the drawing set.

### 10.4 Risk register (v2.3)

| Risk | Consequence | Mitigation |
| --- | --- | --- |
| Biology claims are wrong but self-consistent | A learner memorises a falsehood | Fact table, **S** requirement, error budget and audit. Unaudited items stay out of full forms and strong claims |
| Evaluator spec written by the same model carries the same mistake | The check passes a wrong answer | The spec is checked for dimensional consistency, tolerance separation and oracle behaviour. Blind solve is separate. Audit sample |
| Rights to NCERT text are unclear | The fact table cannot store the source | Store paraphrase and locator only. Owner decides |
| Cost grows beyond the allowance | Build stalls or overspends | Tier 0 first, reservations, measured projections |
| Learner abandons a loop that feels endless | Frustration | Five-attempt exit with kind wording and a parent note |
| Distress handling is mistaken for care | False reassurance | Conservative, non-clinical, helpline, parent notification off by default and documented |
| Machine-translated explanations mislead (backlog B01) | Meaning drift | Not in this release. B01 keeps the token equality check, unreviewed label and a human review route |
| Single host failure | Two-year record is lost | Encrypted off-host backup gate and restore drill |
