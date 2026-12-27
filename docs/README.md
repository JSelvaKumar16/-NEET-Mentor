# Start NEET Mentor 2028 (kit v2.3)

Unpack this kit into your project repository. Open the repository in Claude Code or Codex and paste the single launcher below.

> Read NEET-2028-Prompts.md and apply BUILD and AUTOBUILD. Use the PRD v2.3, architecture, technical design and phase plan. Implement and verify the next runnable phases in dependency order, honouring the stop rules. Build the coaching materials from the source registry without asking me for inputs.

The root contains seven specifications (PRD, Functional Flow, Architecture, Logical Architecture, Technical Design, Implementation Plan and the prompt pack) and the drawings. `NEET-2028-Prompts.md` holds every prompt: AUTOBUILD, BUILD, the phases P01 to P09 with P02B, P03B and P06B, the course-production and runtime prompts, AUDIT, VERIFY and RESUME. The Implementation Plan §11 holds the backlog (multi-language support). The app will use its configured model access, public-source policy and budget. Without a live model it must serve packaged validated content and expose the generation queue status. Operational status and academic evidence attach to the built application. This kit contains its specifications and development prompts.

Phase order: P01, P02, P02B, P03, P03B, Tier-0 gate, P04, P05, P06, P06B, P07, P08, P09. Acceptance covers AC01 to AC57 and AG01 to AG08.

## Run and test locally first

Read [the local-first logical architecture](NEET-2028-Logical-Architecture.md), [the functional flow](NEET-2028-Functional-Flow.md) and [the seven drawings](NEET-2028-Architecture-Views.pdf) before running the launcher. Pages 1 to 4 show the logical view, the learning journey, the content-trust pipeline and the build control. Pages 5 to 7 show the local, private-network and cloud placements. The verification, diagnosis and tutor modules run inside the same API and worker (Architecture section 10). Implement P01 to P09 and the three v2.3 phases on a single machine. Rehearse the local exit criteria, save evidence and keep cloud deployment optional.

## Drawings

| Page | Drawing |
| --- | --- |
| 1 | Logical view (also `NEET-2028-Logical-Overview.png`) |
| 2 | A wrong answer becomes learning |
| 3 | Verify before volume |
| 4 | Build in stages, stop on evidence |
| 5 | Build and test on one computer |
| 6 | Run it on a private network |
| 7 | Move to cloud only when needed |
