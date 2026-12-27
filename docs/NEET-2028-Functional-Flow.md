# NEET Mentor 2028 · Functional flow

**PRD v2.3 · Functional companion · 27 December 2026**

This document shows what each person sees and does, what the system does in response, and which record is written at each step. It is the bridge between the product requirements and the build. Use it to check that a screen, a journey or a state change exists before implementing it. Every journey names the acceptance cases that prove it.

[Product requirements](NEET-2028-PRD.md) · [Architecture](NEET-2028-Architecture.md) · [Technical design](NEET-2028-Technical-Design.md) · [Logical architecture](NEET-2028-Logical-Architecture.md) · [Drawings (PDF)](NEET-2028-Architecture-Views.pdf) · [Plan](NEET-2028-Implementation-Plan.md)

## 1. People and roles

| Role | Who | What they can do | What they cannot do |
| --- | --- | --- | --- |
| Learner | The aspirant, using a nickname | Study, solve, ask for help, take tests, upload their own papers, see their notebook, schedule and dashboard, change teaching level | See another household's data, parent settings, solutions during a strict test, or reviewer and auditor tools |
| Parent | The household owner | Everything a learner can do for the household's learners, plus plan choices, consent switches, wellbeing settings, exports, deletions, weekly note and the parent view | Read reviewer or auditor tools, or change a recorded score without the dispute route |
| Reviewer | A subject expert with an editorial grant | Review and publish items and lessons, record a real academic review, resolve disputes | Open household papers, answers or notebooks |
| Auditor | A real person who solves published items for the error budget | Run the audit screen (item view first, key after answering) and record verdicts | Publish, edit items or see learner data |
| Operator | Whoever runs the host | Start and stop services, read redacted logs, run backups and restores, see spend and queue status | Read private papers, or publish content |
| Course agents and tutor (software) | Source scout, designers, writers, blind solver, verifier, tutor | Produce drafts, checks and explanations inside their tool scopes | Score, change a sitting, write consent, credit mastery, publish scored stock, or record any human decision |

A reviewer and an auditor can be the same person only when the household or deployment grants both roles. An author cannot approve or audit their own item.

## 2. Screen map and navigation

The learner's home has nine entry points. They are visible without instructions and reachable by keyboard.

```mermaid
flowchart TD
    H["Home · target 2028, rules year, today's plan"] --> UQ["Upload Question"]
    H --> UM["Upload Mock Test"]
    H --> PH["Physics"]
    H --> CH["Chemistry"]
    H --> BI["Biology"]
    H --> MM["My Mistakes"]
    H --> PR["Practice"]
    H --> RV["Revision"]
    H --> DB["Dashboard"]
    PH --> SEL["Selector · class, subject, chapter, topic"]
    CH --> SEL
    BI --> SEL
    SEL --> LRN["Learn selection"]
    SEL --> QR["Quick revision"]
    SEL --> PR
    SEL --> PYQ["Previous-year questions"]
    SEL --> MT["Create mini test"]
    UQ --> CNF["Confirm extraction"]
    UM --> CNF
    CNF --> LS["Question learning screen"]
    PR --> LS
    PYQ --> LS
    MM --> LS
    LRN --> LS
    LS --> MM
    RV --> FC["Flashcards and due reviews"]
    DB --> NXT["What to study next"]
    NXT --> LS
    MT --> SIT["Test sitting"]
    SIT --> RVW["Post-test review"]
    RVW --> LS
    H --> PAR["Parent view (parent role)"]
```

## 3. Screen inventory

| Screen | Purpose | Main actions | Reads | Writes | Empty, locked or error behaviour | Cases |
| --- | --- | --- | --- | --- | --- | --- |
| Home | Orient and start the next useful thing | Open today's plan, open any of the nine entries, switch level | Plan, due reviews, catalogue status | Nothing | Shows the target and the adopted rule year. A fresh install shows the first available lesson | AC57 |
| Selector | Choose scope across subjects, chapters and topics | Select, deselect, search, save, preview | Curriculum tree, availability | Selection revision, scope snapshot | A filter with zero eligible items names the constraint | AC25 |
| Learn | Study a topic or a selection | Step a scene, predict, open map, print revision | Lesson revision, templates | Introduction, prediction, exposure | Partly populated subjects list available objectives and real gaps | AC26, AC27 |
| Question learning screen | Work on one question with the tutor | Solve, Hint, Coach, action palette, retry, similar question | Item view, tutor state | First pass, help events, attempts, confidence | A strict test shows only the locked state without academic content | AC28, AC55, AC57 |
| Practice | Generate and submit a set | Choose scope, source and count, answer, submit, reattempt | Eligible families | Activity, slots, attempts | A shortage names the deficit and alternatives | AC30, AC35 |
| Test sitting | Take a timed or untimed test | Answer, flag, submit | Form snapshot | Drafts, commits, terminal result | Refresh keeps the original deadline. Help is locked | AC14, AC15 |
| Post-test review | Learn from a finished test | Reveal solutions, open notebook entries, retry | Result, solutions | Notebook entries, retries | Keys stay collapsed until the learner reveals | AC31, AC35 |
| My Mistakes | Revisit and repair | Filter, open an entry, retry, practise the concept | Notebook projection | Linked retries, hypothesis confirmation | Empty state invites a first practice set | AC41 |
| Revision | Review due items and flashcards | Answer cards and checks, catch up | Review tasks, cards | Review results, scheduler state | Capped list after a lapse with original due dates visible | AC47, AC48 |
| Dashboard | See progress and what to do next | Open an area, open a recommendation | Projections | Nothing | Small samples show "not enough data yet" | AC56 |
| Upload Question and Upload Mock Test | Bring in a question, a paper or a mock result | Upload, confirm extraction, clarify, choose mode | Private paper workspace | Paper, pages, entries, jobs | Consent off shows what is needed. Typed entry always works | AC33, AC34, AC57 |
| Parent view | Weekly decisions | Read note, accept plan, change settings and consents | Parent aggregates | Plan, consent, wellbeing | Zero attempts show "No observations yet" | AC18, AC19, AC51 |
| Reviewer workspace | Editorial decisions | Review, publish, correct | Drafts and receipts | Review decisions | Self-approval blocked | AC08, AC23 |
| Audit screen | Human check of published items | Solve, compare, record a verdict | Sample drawn by the service | Audit record | No auditor available shows audit coverage 0% | AC37, AC52 |
| Operator status | Health, spend, queue, tier pauses, backup age | Run backup, start restore drill | Redacted telemetry | Backup receipts | Pauses and shortages stay visible | AC53, AG08 |

## 4. Journeys

### J1 · First run

1. The operator starts the app. Readiness checks the schema and storage. Worker, source and provider health are separate indicators.
2. The parent creates the household and a learner with a nickname. The app asks for no syllabus, books or timetable.
3. The consent screen lists four private-data purposes, each off. Published lessons work regardless.
4. The parent runs a verified encrypted backup to an off-host location. A real learner cannot be created before this step succeeds. A demo profile skips it.
5. Home shows "Target 2028 · practising under verified 2026 rules" and the first available lesson. The default plan starts with school progress unknown.

Writes: household, learner, consent grants (all off), backup receipt. Cases: AC53, AC57.

### J2 · Learn a topic

1. The learner picks a subject tile and selects a topic or a whole chapter.
2. The scope preview shows what is included and the real availability. Learn opens the lesson, or an overview for broad scopes.
3. The learner follows a scene: predict, change a variable, reveal, read the explanation and transcript.
4. The learner opens the topic map or prints the A4 revision sheet.
5. Retrieval questions end the lesson. The first completed introduction anchors the review ladder.

Writes: introduction date, prediction, exposure of served examples. Cases: AC26, AC27.

### J3 · Solve, hint or Coach on one question

```mermaid
flowchart TD
    A["Open question"] --> B{"Mode"}
    B -->|Solve| C["Choose an option"]
    B -->|Coach first| K["Warn: worked answer will be shown"]
    C --> D{"Hint?"}
    D -->|Yes| E["One hint at a time, up to three"]
    E --> C
    D -->|No| F["Optional confidence: sure, unsure, guess"]
    F --> G["Commit · first pass saved"]
    G --> H{"Correct?"}
    H -->|Yes| I["Short confirmation and optional fast method"]
    H -->|No| J["Diagnosis flow (J4)"]
    K --> L["Coach: question, concept, solution, fast method, trap, key learning"]
    L --> M["Fresh transfer question later"]
    I --> M
```

System rules: the first committed choice, the highest pre-commit hint, the first serving and later attempts are stored separately. A hint never highlights an option. A pre-commit Coach reveal is recorded as solution seen and never as independent evidence. Cases: AC28, AC30.

### J4 · A wrong answer becomes learning

```mermaid
sequenceDiagram
    participant L as Learner
    participant UI as Learning screen
    participant S as Study and assessment
    participant D as Diagnosis
    participant T as Tutor strategy
    participant N as Notebook and scheduler
    L->>UI: Commit an answer (with optional confidence)
    UI->>S: Commit command
    S-->>UI: First pass stored, result shown
    S->>D: Wrong or skipped answer event
    D->>D: Option links, slip simulation, stem and sibling checks
    D-->>UI: Hypotheses plus at most one probe
    L->>UI: Answer the probe or decline
    UI->>D: Confirm or reject hypothesis
    D->>T: Repair route
    T->>UI: Explain with strategy S1
    L->>UI: Check question on a fresh family
    alt passes
        T->>UI: Second independent check later
        T->>N: Understood, schedule delayed review
    else fails
        T->>T: Rotate strategy or jump to foundations
    end
    N-->>UI: Notebook entry updated, review task added
```

Steps in plain words:

1. The learner commits. The result and first pass are stored first.
2. For a wrong answer the app says one possible cause in a gentle sentence and says it is not sure yet. A skip receives no invented cause.
3. The app asks at most one short question, such as "How did you get 20?", and accepts "I'm not sure".
4. The matching repair opens: a misconception micro-lesson, a formula-meaning check, a unit drill, a prerequisite lesson or a sibling comparison.
5. The tutor explains with one strategy, then asks a check on a different family. It needs two independent successes to call the concept understood. After five failed strategies it parks the topic, schedules prerequisite repair and tells the parent that a person or another resource would help.
6. Advanced questions on that objective stay locked until understood. The learner can open them early and the attempts are labelled.
7. The notebook entry and a fresh-family review are created.

Writes: hypotheses, probe response, strategy attempts, check results, notebook projection, review tasks. Never writes marks or first-pass facts. Cases: AC39 to AC44, AC52.

### J5 · Generate and submit a practice set

1. The learner opens Practice from a saved or new selection and chooses source, difficulty and count.
2. The app resolves the scope and generates a set, or reports a shortage and alternatives.
3. The learner answers one item at a time, optionally with hints, Coach and a confidence tag, then submits the set.
4. The first-pass result shows correct, wrong and blank counts and unaided accuracy. Every row reopens with its attempt history.
5. A skipped item reopens with its key hidden. Wrong items feed the diagnosis flow.

Cases: AC30, AC32, AC35.

### J6 · Mini test and strict full mock

1. The learner or parent requests a blueprint. A preflight resolves eligibility and either returns a feasible assignment or the exact shortage.
2. Starting a strict sitting locks hints, Coach, solved PDFs and old tutor streams across tabs and replays. Confidence prompts are off. The learner may mark items for review and add retrospective confidence notes afterwards.
3. Answers autosave as drafts. Submitting or reaching the original deadline finalises one terminal score, once.
4. Review opens after the deadline. Marks-aware advice and pacing appear from observed times only. Paper mocks accept manual section finish times, labelled manual.
5. Wrong answers flow into J4. Score revisions from a corrected key append and recompute evidence.

Cases: AC12 to AC16, AC31, AC44 to AC46, AG05.

### J7 · Upload a question, paper or mock result

1. The learner chooses Upload Question or Upload Mock Test and the way in: typed text, a photo or screenshot, a multipage PDF, or a mock result sheet with their marked answers.
2. If vision extraction needs a provider and consent is off, the screen says what to enable and still offers typed entry.
3. The app lists the extracted questions in printed order beside the source crop. An unclear symbol, option or figure gets one targeted question. Only the affected items wait. Confirmed items proceed.
4. The learner chooses Try it first, Solve and explain, or Check my work.
5. A solved paper appears with the original numbering, status per item and a count such as "2 of 3 solved". It can be exported. A 180-question paper is one resumable job.
6. A mock result import creates notebook entries only for confirmed questions where the learner supplied answers. A coaching total stays an external observation with no item-level mastery.
7. A deleted or revoked paper stops all jobs from publishing.

Cases: AC07, AC22, AC33, AC34, AC57, AG03, AG05.

### J8 · Daily revision

1. Home shows today's list, capped by available minutes. After a lapse the app shows a ranked catch-up list with original due dates.
2. Two fresh short questions per checkpoint, then flashcards for recall facts.
3. Results update the adaptive scheduler. Several overdue checkpoints are never completed together.

Cases: AC17, AC47, AC48.

### J9 · Parent's week

1. The parent opens the weekly note. Each statement links to its attempts.
2. The parent sees coverage, retention, first-seen accuracy, hint use, repeated-mistake flags, parked objectives, calibration and pacing where observed, and study patterns such as load and days studied.
3. The parent accepts or edits the proposed fresh and cumulative time split, adjusts the lighter day, and reviews consents.

Cases: AC18, AC19, AC51.

### J10 · Reviewer and auditor

1. The reviewer opens a draft with its receipts, check classes, independence and fact rows. They record a real academic review or return it.
2. The auditor opens a sampled item in the student view, answers it, then sees the key and records a verdict.
3. The error-budget service recomputes the error rate and interval. A breach pauses the subject's scored tier.

Cases: AC37, AC52, AG08.

### J11 · Course production and trust

```mermaid
flowchart TD
    S["Source scout · official documents"] --> M["Map statements to objectives"]
    M --> P["Plan work by deficit, Tier 0 first"]
    P --> A["Author lesson, item, misconceptions, evaluator spec, fact rows"]
    A --> V{"E or S check passes?"}
    V -->|No| Q["Quarantine with reason"]
    V -->|Yes| B["Blind solve in an isolated context"]
    B -->|Disagree| Q
    B -->|Agree| G["Publication policy"]
    G --> T{"Tier paused?"}
    T -->|Yes| H["Hold scored publication"]
    T -->|No| R["Publish with check class, independence, audit status"]
    R --> U["Audit sample by a real person"]
    U --> E["Error budget"]
    E -->|Breach| T
    Q --> P
```

Cases: AG01, AG02, AG06, AC36 to AC38, AC52.

### J12 · Level and wellbeing

1. Explanations are in English. A learner who asks for Hindi sees a short message that it is planned (backlog B01). Stems and options stay as published.
2. The learner or the suggestion changes the teaching level. A manual choice persists.
3. If the learner types a distress phrase, the app responds calmly, offers a break, suggests speaking with a trusted adult and shows the verified helpline. It does not diagnose. The text is not shown to the parent. Notification is off by default.

Cases: AC43, AC50 (readiness), AC51.

### J13 · Failure and recovery

| Event | What the learner sees | What the system does |
| --- | --- | --- |
| Provider unavailable | Published lessons, hints, tests and scoring continue. New generation shows as queued | Queue work, resume after the next capability check |
| Spend ceiling reached | A note that new generation is paused | Stop dispatch, keep serving packaged content |
| Worker restarts mid-run | The stream reconnects from its cursor | Replay events after the cursor, one terminal state |
| Tier pause | Lessons stay. Scored practice in that subject shows a pause notice | Stop new scored publications, queue re-verification |
| Backup too old or missing | Parent sees a warning. A new real learner cannot be created | Block creation, offer a backup run |
| Exam started with an old Coach tab open | Tutor shows the locked state | Reject replay and snapshots |

Cases: AG03 to AG08, AC53.

## 5. The action palette

The nine tutor buttons are the same on every learning screen. Each maps to a defined behaviour.

| Button | What happens | Evidence and lock behaviour |
| --- | --- | --- |
| Explain More Simply | The next unused strategy, starting with S1 | Same lock as Coach. Counts as a strategy attempt |
| Show Animation | S3 with a verified template and a prediction first | Falls back to a stepwise figure or text |
| Give Real-Life Example | S2 with a stated limit of the example | Biology and inorganic facts use a comparison table, not an analogy |
| Explain the Formula | The relation, its conditions, units and one worked substitution | A formula card is offered for revision |
| Show Shortcut | The verified fast-solving method with Use when and Do not use when | Before commit it records solution seen. In a strict test it is locked |
| Why Is My Answer Wrong? | The diagnosis flow (J4) | Needs a committed answer. Hidden before commit |
| Try Similar Question | A fresh family, or a shortage notice | Never repeats an exposed family as independent evidence |
| Test My Understanding | The check question (J4) | Two independent successes needed to call it understood |
| Move to Next Question | Next slot, no spoilers | Skipped items stay reopenable |

## 6. State machines

| Object | States and transitions |
| --- | --- |
| Question attempt | `served` → `draft` → `committed` (first pass frozen) → `retry` attempts appended. Help events attach with timestamps |
| Teaching session | `PROBE` → `EXPLAIN(s)` → `CHECK` → `CONFIRM` → `UNDERSTOOD`, or `ROTATE` → `PARKED`. `EXAM_LOCKED` overrides |
| Sitting | `ready` → `active` → `submitted` or `expired` → `scored` → `revised` by appended adjudication |
| Paper | `uploaded` → `extracted` → `needs_clarification` or `confirmed` → `solving` → `partial` or `complete` → `exported` |
| Content item | `draft` → `checked` → `published` (tier set) → `corrected` or `retired`. `quarantined` from any step |
| Tier | `open` → `paused` (error budget) → `open` after a passing audit |
| Review task | `scheduled` → `due` → `done` or `overdue` → `done late`. Original date kept |
| Consent grant | `off` → `granted` → `revoked`. A revoke stops in-flight private jobs |

## 7. Events and visible notices

| Event | Who sees it | Form |
| --- | --- | --- |
| Review due | Learner | Home list. No push beyond the app by default |
| Repeated mistake flagged | Learner and parent | Notebook badge and weekly note line with links |
| Objective parked | Learner and parent | Kind message to the learner. Weekly note line to the parent |
| Tier paused | Operator and reviewer | Status view and reviewer queue |
| Score revised | Learner and parent | Correction note with before and after |
| Backup age warning | Parent and operator | Settings banner |
| Distress phrase | Learner only | Calm message and helpline. Parent notified only if the household chose it |

## 8. Journey to acceptance traceability

| Journey | Cases |
| --- | --- |
| J1 First run | AC53, AC57 |
| J2 Learn | AC25 to AC27, AC49 |
| J3 Solve, hint, Coach | AC28, AC30, AC54, AC55 |
| J4 Wrong answer to learning | AC39 to AC44, AC52 |
| J5 Practice | AC30, AC32, AC35 |
| J6 Tests and mocks | AC12 to AC16, AC31, AC44 to AC46, AG05 |
| J7 Upload | AC07, AC22, AC33, AC34, AC57 |
| J8 Revision | AC17, AC47, AC48 |
| J9 Parent | AC18, AC19, AC51 |
| J10 Reviewer and auditor | AC23, AC37, AC52, AG08 |
| J11 Course production | AC36 to AC38, AC52, AG01, AG02, AG06 |
| J12 Level, wellbeing | AC43, AC50, AC51 |
| J13 Failure and recovery | AC53, AG03 to AG08 |
| Dashboard and next action | AC56 |
