# NEET Mentor 2028 · Local-first logical architecture

**PRD v2.3 · Deployment companion · 27 December 2026**

Build and test the complete Class XI/XII application on one computer. A browser, one Python API process, one Python worker and persistent local storage are enough for the first installation. A hosted model can serve a locally running app. The app can also use an evaluated local model or serve previously published lessons while disconnected. Decide on cloud hosting after the local acceptance run.

[Seven architecture drawings (PDF)](NEET-2028-Architecture-Views.pdf) · [Logical overview (PNG)](NEET-2028-Logical-Overview.png) · [Functional flow](NEET-2028-Functional-Flow.md) · [Core architecture and decisions](NEET-2028-Architecture.md) · [Implementation milestones](NEET-2028-Implementation-Plan.md)

**Drawing set.** Page 1 logical view, page 2 the learning journey, page 3 the content-trust pipeline, page 4 build control, page 5 one local computer, page 6 a private network and page 7 the cloud option. The Mermaid diagrams below show the same relationships in text form.

## 1. Logical architecture

The boxes describe responsibilities. React runs in the browser. The gateway, assessment rules and publication policy are Python modules. LangGraph and the typed model adapters run inside the worker. Only the API and worker need to be supervised as application services on the first host.

```mermaid
flowchart TD
    UI["React learner and parent views"] -->|Commands| API["FastAPI session, consent and policy boundary"]
    API -->|Allowed AG-UI events over SSE| UI
    API --> D["Study, tests and evidence"]
    D --> R["Relational record of truth"]
    D --> X["Diagnosis, notebook and tutor strategy"]
    X --> R
    API -->|Enqueue run| R
    W["Course and tutoring worker"] -->|Lease jobs and append receipts| R
    W --> P["Typed source and model adapters"]
    P --> S["Permitted NMC, NTA and NCERT sources"]
    P --> M["GPT, Claude, Gemini or evaluated local model"]
    W --> V["Verification: evaluators, fact table, shortcut registry"]
    V --> Q["Blind check and publication policy"]
    Q -->|Eligible revision, check class, tier| R
    R --> B["Error budget and tier pause"]
    B --> Q
    W --> F["Private media and export store"]
    R -->|Authorised event journal| API
    R --> K["Encrypted off-host backup"]
    F --> K
```

| Component | Owns | A student-facing consequence |
| --- | --- | --- |
| React / Vite / AG-UI client | Scope selection, lesson and scene rendering, mind maps, practice, tests, Coach and parent views. Receives validated, typed UI events. | A learner can reopen a topic, follow an explanation and reconnect to an active job. |
| FastAPI application boundary | Same-origin HTTP, authentication, household/learner scope, consent, exam lock, idempotent commands and SSE replay. | Starting a strict test closes access to help across tabs, replay and downloads. |
| Deterministic domain services | Scope resolution, form assembly, deadlines, marking, exposure, mastery and scheduling. | The saved first answer, assisted retry and revised key remain individually traceable. |
| Python worker with LangGraph and Pydantic AI | Discovers permitted sources, maps the syllabus, designs lessons, authors questions, runs a blind solve, prepares Coach material and processes permitted uploads. | No family member needs to provide a syllabus, textbooks, question bank or per-topic prompts. |
| Verification and publication | Source/usage evidence, objective mapping, executable or factual checks, independent solution, family deduplication and immutable release receipt. | Usable originals appear as AI-checked practice. Verified PYQs require an authentic matching paper, key and usage evidence. |
| Source and model adapters | Allowlisted retrieval, scoped tool inputs, model capability, spend allowance and egress decisions. | A failed call leaves the current lesson usable and the unfinished content job resumable. |
| Data and operations | Application database, execution checkpoints, private originals/exports, redacted diagnostics and a recoverable backup set. | Restarting a worker preserves committed answers and the published catalogue. |
| Verification and error budget | Executable evaluators, the controlled fact table, the shortcut registry, check classes, independence labels, audit records and tier pauses. | Wrong keys and unsupported claims are caught before learners see them. A breach pauses new scored practice, not lessons. |
| Mistake intelligence and tutor strategy | Misconceptions, hypotheses, one optional probe, the notebook, confidence tags and the Teach-until-understood loop. | A wrong answer becomes a specific repair and a fresh check. The first pass never changes. |
| Retention and visuals | Adaptive scheduler, flashcards and the template library. | Reviews fit the available minutes. A scene is reviewed. |
| Consent, backup and spend | Per-purpose grants, encrypted off-host backups and spend reservations. | Private features need a grant. A real learner needs a restored backup. No job starts without a reservation. |

### Five paths to test

1. **Take a test.** React submits a response over HTTP. FastAPI checks learner, sitting, deadline and idempotency. The domain service commits the acknowledged response or terminal score and its evidence event together. Grading an existing form needs no model, network source or worker availability.
2. **Request a hint.** The API validates the mode and records disclosure before releasing the next published hint. For a generated Coach explanation, it creates a durable run. The worker validates the teaching output and appends display-safe events. React reconnects with its last sequence. Strict-test policy also applies to old streams and snapshots.
3. **Build the course.** Bootstrap the source register, snapshot permitted official material, reconcile statements and queue deficits across both classes and three subjects. Authors create original lesson, interactive scene, printable revision, question and hint packs. A blind solver sees the student-facing item. Publication checks the proposed answer against independent evidence. A blocked source or disputed answer stays visible as a gap while other topics continue. Uploaded learner papers live in a separate private workflow.

4. **Turn a wrong answer into learning.** The learner commits and the first pass is stored. Deterministic detectors build hypotheses from option links, slip simulation and prerequisites. The app asks at most one probe. The tutor rotates strategies, checks on fresh families and either confirms understanding with two independent successes or parks the topic after five failures. The notebook and the review schedule update. No step changes marks.
5. **Trust content before it scales.** An author emits an evaluator spec and fact rows. The executable or source check runs first, then an isolated blind solve, then the publication policy. A real auditor samples published items. The error budget computes the observed error rate and can pause one subject's scored tier. Tier 0 passes a gate before the other units are produced.

## 2. First deployment · one local computer

Use a single Compose project for the release rehearsal. The default host binding is loopback. A native Python and Vite development workflow may use the same adapters. Serve the compiled React app from FastAPI for final browser testing so the release uses one origin.

```mermaid
flowchart TD
    B["Browser on localhost"] -->|Loopback HTTP| A["FastAPI and built React assets"]
    subgraph Host["Local machine · private Compose network and volumes"]
        A --> DB["SQLite app database and durable jobs"]
        W["Python worker"] -->|Claim and complete| DB
        W --> C["LangGraph checkpoint database"]
        W --> F["Private assets and PDFs"]
        A -->|Authorised downloads| F
    end
    W -->|Public sources or authorised inference| E["Optional outbound access"]
    W -->|Local inference profile| L["Optional model on the same machine"]
    DB -->|Encrypted copy| BK["Off-host backup"]
    F -->|Encrypted copy| BK
    C -->|Encrypted copy| BK
```

| Local item | Proposed deployment contract |
| --- | --- |
| Process layout | Two long-running services, `api` and `worker`, built from the same immutable release. Bundle the React build in the API image. Run Alembic migrations once during initialisation, before either service accepts work. Serve at `http://127.0.0.1:8000` by default. |
| Persistence | Store `app.sqlite`, its WAL companions and `checkpoints.sqlite` in an engine-managed local volume. Use another volume for immutable assets, paper crops, exports and manifests. Share the local database volume only within this one machine. On Windows with Docker Desktop/WSL2, keep live DB files on its Linux filesystem. |
| Local tooling | Use uv and pnpm lockfiles, pytest and Playwright, synthetic households and a recording/replay model adapter. Keep static assets, fonts, browser code and the verified starter catalogue packaged for disconnected study. |
| Model and source access | With a configured GPT, Claude or Gemini endpoint, the worker alone sends allowed public authoring inputs over the network. Secret values stay server-side. With an evaluated local endpoint and a permitted source snapshot, generation can run offline within that snapshot. Live source refresh still needs connectivity. |
| Local-only operation | With neither a live nor local model, use packaged lessons, maps, revision, hints, tests, scoring and available PDFs. Mark new generation pending. A model fixture exercises software contracts only. Private paper egress defaults off in every profile. |
| Backup | Capture consistent DB snapshots and referenced assets with a version manifest, encrypted with a key the family holds. A restore includes job receipts, event cursors, checkpoints and deletion records. Test on a separate volume. Keep at least one recoverable backup outside the machine. A real learner cannot be created until a verified off-host restore has passed. |
| Verification libraries | The worker image carries the pinned evaluators (symbolic and numeric maths, units, chemistry structure checks) with their versions and licences recorded. No model-written code runs. |
| Templates and offline study | Reviewed scene templates, the glossary, flashcards and published revision sheets are packaged static assets. A service worker caches public content only. Private papers, keys and active-test content are never cached. |
| Consent and secrets | Provider credentials stay server-side. Private features follow the household's per-purpose grants. Helpline entries come from a verified table. |

**Build contract for Claude Code or Codex.** P01 should implement the following commands and readiness route. These are target entry points for the application repository. This architecture pack contains design documents and diagrams.

```sh
docker compose up --build -d
docker compose ps
curl --fail http://127.0.0.1:8000/health/ready
docker compose logs --tail=100 api worker
docker compose stop
docker compose exec api neet backup --encrypt --to /path/off-host
docker compose exec api neet backup --verify
docker compose exec api neet eval oracle
docker compose exec api neet status
```

Opening the local address should show the target year, adopted exam profile and the available catalogue. Readiness checks the schema and local storage. Worker health, source reachability and provider availability are separate statuses, so a provider outage does not take a saved exam offline. The first content milestone is six checked packets, one per class/subject pair. Complete P01–P09 with P02B, P03B and P06B, and measure full-course availability separately.

## 3. On-premises deployment · a shared private host

Choose this placement if the family wants to use the app from multiple devices without moving it to a cloud provider. A small server or VM runs the tested release and owns the volumes. Browsers reach one private HTTPS endpoint over the LAN or a controlled VPN. The database and worker stay on the host.

```mermaid
flowchart TD
    D["Family devices on LAN or VPN"] --> T["Private DNS and TLS reverse proxy"]
    T --> A["FastAPI and React assets"]
    A --> DB["Host-local SQLite and job journal"]
    W["Supervised Python worker"] --> DB
    A --> F["Private artifact volume"]
    W --> F
    W --> CP["Local checkpoint database"]
    W --> E["Policy-controlled source and inference access"]
    DB --> B["Consistent off-host backup set"]
    CP --> B
    F --> B
```

- Configure the proxy for long-lived SSE and disable response buffering on the events route. Set the heartbeat interval below the smallest idle timeout. Exercise an actual phone, a browser refresh and a dropped Wi-Fi connection.
- Enable persistent restart policies, host time synchronisation, private TLS, least-privilege file access and OS-protected secrets. Store backup copies on separate restricted storage. Keep redactable logs local by default.
- Single-host SQLite remains the supported baseline. If multiple hosts must write concurrently, first rehearse PostgreSQL, its checkpoint backend and shared private asset storage locally. Keep domain commands, AG-UI events, scoring rules and permissions compatible with the single-host deployment.
- Keep consent, the off-host backup gate and the verification libraries identical on a shared host. The helpline table needs no network.
- An isolated site can import a permitted, versioned source snapshot or prebuilt catalogue. Show the snapshot date and queue source refresh. Use an evaluated local model if offline authoring is required.

## 4. Optional cloud placement · after local acceptance

The smallest cloud move is a private VM with the same Compose release, persistent block disk and a tested backup. It suits the original household workload when remote hosting is the only change. For independent replicas, use the managed design below. The service categories are portable. AWS names are one optional mapping.

```mermaid
flowchart TD
    B["Authorised browser"] --> I["TLS ingress with SSE support"]
    I --> A["API service with React assets"]
    A --> DB["Private PostgreSQL"]
    W["Worker service"] -->|Leases, receipts and checkpoints| DB
    A --> F["Private object storage"]
    W --> F
    W --> E["Approved outbound gateway"]
    E --> M["Official sources and configured model"]
    DB --> R["Versioned recovery set"]
    F --> R
```

| Capability | Local / private host | Managed cloud example |
| --- | --- | --- |
| App and worker | Compose processes and locally built images | Two long-running container services, for example ECS on Fargate, using the same versioned image contracts. Scale workers within the DB, quota and provider limits. |
| Access | Loopback for development, private TLS proxy for LAN | TLS load balancer, for example an ALB, in front of the API only. Keep worker and databases private. Reconnect by durable cursor so any API replica can resume a stream. |
| Records, search and queue | SQLite, FTS5, DB jobs/outbox and separate local checkpoints | PostgreSQL, for example RDS for PostgreSQL, a tested search adapter and a PostgreSQL checkpointer. Keep DB leases and outbox initially. Handle transaction isolation and concurrent claims explicitly. |
| Files and recovery | Private persistent volume and off-host backups | Private object storage such as S3, versioned manifests and managed database backups. Preserve application ownership checks on download and export. |
| Configuration and observability | Host secrets, budget settings and redacted local traces | Managed secrets and scoped service identities, central redacted telemetry and per-route spending limits. Keep model credentials separate from learner sessions. |

## 5. Local exit criteria and optional migration

Complete the product locally and keep the local release usable for as long as it meets the need. Moving it is a later deployment decision. Keep a release manifest with image and dependency versions, schema revision, syllabus and prompt revisions, data and model profiles, commands run and observed results.

| Local proof | Evidence required before considering a move |
| --- | --- |
| Learning and course production | Run P01–P09 against AC01–AC57 and AG01–AG08. Inspect a complete XI and XII experience in each subject, scoped practice and a mixed-concept set, hints/Coach, quick revision, and the actual coverage and PYQ gaps. Distinguish a live provider result from a replayed fixture. |
| Exam integrity and privacy | Save/refresh/submit and race expiry. Verify one original score, unchanged by a later coached retry. Start an exam with an old Coach stream open. Verify the other household cannot replay an event or fetch a PDF and that revoked paper permission remains effective. |
| Long jobs and disconnected study | Disconnect after an SSE event and resume from its cursor. Restart the worker mid-publication and mid-paper. Inspect a single terminal receipt and ordered partial/final outputs on a 180-entry paper. Turn network access off and exercise the packaged curriculum, hints and scoring. |
| Load and restore | Run concurrent answer saves, source jobs and a paper export on the reference household workload. Check the proposed p95 save target of 500 ms. Restore onto empty storage, reconcile scores, exposure, manifests and deleted files, and measure actual recovery time. |
| Verification and learner safety | Run P02B and P03B. Seed the oracle faults and confirm they quarantine. Seed an error-budget breach and confirm the subject's scored tier pauses while lessons stay readable. Turn each consent switch off and confirm that published lessons still work. Create a real learner only after a verified encrypted off-host backup restores. |
| Teaching loop, notebook and tools | Fail an item and follow J4: a hypothesis, one probe, a strategy, a fresh-family check, a second check, then a notebook entry and a review. Exhaust five strategies and confirm the park and the parent note. Open each of the nine tutor actions before and after commit and during a strict sitting. |
| Language readiness, wellbeing and dashboard | Confirm only `en` is accepted. Enter a distress phrase and confirm a calm reply and no automatic notice. Confirm that one correct answer never shows mastery and that small samples show "not enough data". |
| Build control and cost | Force two failed acceptance passes, a spend ceiling and a failed gate. Confirm the build stops the affected work, records the blocker and continues only independent work. Compare the cost projection with measured spend. |
| Managed-adapter rehearsal, if chosen | Run PostgreSQL and a private object-storage test endpoint locally against the same contracts. Compare search/eligibility fixtures, form quotas, job claim races, streamed replay, score totals, file permissions and deletion. Checkpoint tests must resume or explicitly requeue from a safe receipt boundary. |

**Cutover order if cloud hosting is chosen.** Build the target from the locally tested release. Restore a synthetic rehearsal first. In a scheduled window, finish active sittings, stop new writes and pause worker leases. Snapshot the coherent local state and private assets, transfer them through the chosen adapters and verify row counts, key relations, asset digests, scores, permissions and deletion markers. Bring up the new endpoint privately, run browser and SSE smoke tests, then enable one writer environment and resume leases. Keep the local snapshot read-only through the acceptance window. If checks fail before new writes, route back to the local instance. After new writes, freeze both sides, reconcile the new commits and assets, and prove their safe replay before restoring local write access.

### Implementation references

- [Docker Compose application model](https://docs.docker.com/compose/intro/compose-application-model/) · [SQLite WAL and same-host requirements](https://sqlite.org/wal.html) · [SQLite consistent backups](https://www.sqlite.org/backup.html)
- [FastAPI SSE](https://fastapi.tiangolo.com/tutorial/server-sent-events/) · [AG-UI event types](https://docs.ag-ui.com/concepts/events)
- [AWS Fargate](https://aws.amazon.com/fargate/) · [Amazon RDS for PostgreSQL](https://aws.amazon.com/rds/postgresql/)
