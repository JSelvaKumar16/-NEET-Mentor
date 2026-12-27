# NEET Mentor 2028 — Product requirements for full Class XI and XII preparation

**Mission JIPMER Puducherry · Product requirements v2.3 · 27 December 2026**  
**Audience** — Learner, parent, academic lead, Physics/Chemistry/Biology reviewers and assessment editor.  
**Operating model** — The application builds and maintains its own coaching materials. A learner can start with the default course without providing a syllabus, books, question bank or timetable.

**Change in v2.2.** This revision adds autonomous course production, an explicitly labelled AI-checked practice bank and the six acceptance cases AG01–AG06. The original 35 acceptance cases still govern the assessed and academically reviewed experience. The new practice bank lets the family use lessons and tests while external academic, historical or empirical evidence is unavailable. See §§6.1, 11 and 13.

## 1. Product outcome and evidence standard

A learner preparing for NEET (UG) should be able to study any examinable Class XI or XII concept, solve an unfamiliar question without a hint, retain that knowledge across months and use it in a timed paper. The parent should be able to see where marks were lost and what the learner can do about it this week. JIPMER Puducherry is this family’s aspiration. Readiness is expressed through observed work, timed scores and coverage. A household practice record cannot establish an All India Rank or an admission probability.

**What “100%” can mean here.** The product must account for 100% of the adopted official syllabus statements and reproduce 100% of the published structural and scoring rules applicable to a selected exam profile. Those are auditable claims. The 2028 paper, chapter distribution, difficulty and individual questions are unknown. Exam likeness for original material must be established through comparison with actual released papers, independent academic review and, when enough data exist, performance evidence. Each claim stays separate in the student interface.

| Label the family sees | Evidence required | Example |
| --- | --- | --- |
| Official rule for a named year | Published NMC or NTA document, precise locator, year and review date | Number of Physics questions in the 2026 profile. |
| Verified previous-year question (PYQ) | Authentic stem and choices, matching administration, language, booklet and final key, with permitted use | A booklet question can be replayed with its original option order. |
| AI-checked original | Source-grounded explanation or original MCQ passed the autonomous publication gates in §11, with a stated check class and solver independence (§15.1) and an audited or unaudited status. A practice score identifies the bank used. | An original chapter test with generated questions, model-estimated difficulty and deterministic marking. |
| Original, academically reviewed | Original authorship, independent solution, approved scope and key, documented comparison with a reference form | A newly written capacitor question. |
| Reference-calibrated mock | Approved form, subject counts, sealed inventory, peer review and documented comparison in §7 | A new 180-item paper using the 2026 rules. |
| Practice setting | Explicitly identified family choice or product default | A 30-minute chapter test, 75/25 weekly time split or custom extra time. |
| Pending verification | A future rule, missing key, unclear source or insufficient observations | Formal 2028 profile, unreviewed item or empirical difficulty for a new question. |

The earlier six-topic plan remains a set of useful example lessons. Completion in this PRD is measured across the entire adopted syllabus and full papers. The existing six-topic master prompt pack belongs to the earlier scope.

**Reading guide.** Sections 2–3 define the exam and curriculum. Sections 4–5 cover the two-year plan, selection controls, visual learning, coaching and solved uploads. Sections 6–9 define scoped PYQs, question quality, Practice Mode, mini tests, mixed-concept sets, mocks and marking. Sections 10–13 cover progress, academic operations, an original sample set and acceptance. The source register is in §14. Section 15 holds the v2.3 additions.

### 1.1 Validation of the requested student experience

The comparison below records what v2.0 specified and where v2.1 defines the student-visible behaviour. It is a requirements audit. Product acceptance still requires a demonstration against the scenarios in §13.

| Student need | Finding in v2.0 | Requirement in this revision |
| --- | --- | --- |
| Select one or many subjects, chapters and topics | Chapters and general filters were present. Combining branches and selecting a whole subject were implicit. | §4.3 defines selection, scope preview and reuse in Learn, Practice, PYQs and Mini Test. |
| Learn any selection in depth | Explanations, narrated visuals and A4 chapter sheets were present. Per-topic mind maps and the output for a whole selection were partial. | §5.1 specifies the topic pack, combined map and quick revision views. |
| Answer independently, request hints or switch to a mentor | Three hints and Coach appeared in the lesson flow. The controls and methodical teaching contract varied by context. | §5.2 defines both question modes, including what gets recorded before and after help. |
| Practise selected previous-year questions | Source verification was defined. A scoped PYQ collection with the same teaching tools was implicit. | §6.4 makes PYQs independently selectable, reviewable and coachable. |
| Generate and submit a multiple-choice practice set | Guided practice and chapter tests existed. A dedicated Practice Mode and set-level submission were partial. | §8.1 defines the complete journey from selection through per-question reattempt. |
| Choose difficulty for a short test and receive mixed-concept questions | Custom tests and integration existed. The five difficulty levels and default integration behaviour were missing. | §§8.2–8.3 define the difficulty rubric, mini-test setup, two kinds of mixing and inventory shortfalls. |
| Upload a whole question paper and learn from every answer | A single uploaded doubt, paper replay and OMR scoring were specified. Whole-paper tutoring and a consolidated solved paper were missing. | §5.3 defines question extraction, solutions, paper-wide concept mapping, revision and export. |

## 2. The official exam profile

Version the syllabus, exam scheme, language, accommodation policy and final answer key independently. For this edition the verified planning profile is **NEET (UG) 2026**. The learner-facing label is **Target 2028 · practising under verified 2026 rules**. Check the official notices before adopting a later year. A later bulletin, corrigendum or session-specific notice applies only to its stated scope. [NMC syllabus and official notice](https://neet.nta.nic.in/document/syllabus-for-neet-ug-2026-examination/) · [NTA 2026 information bulletin, examination scheme, printed pp. 21–22](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf#page=26)

| Verified 2026 setting | Required experience |
| --- | --- |
| Physics 45 questions / 180 marks, Chemistry 45 / 180, Biology (Botany and Zoology) 90 / 360 | A full form contains exactly 180 questions for 720 marks. Report Biology as one official total. Botany, Zoology and shared-concept tags support study. Subsection ordering or a finer split needs evidence for that form. |
| 180 minutes, with the ordinary sitting 2:00–5:00 p.m. IST in the published scheme | One continuous three-hour clock. Offer that time slot for a home rehearsal and allow the family to pick another. The student chooses how to divide the time among subjects. |
| Pen-and-paper examination | Printable booklet plus numbered optical mark recognition (OMR) practice sheet is the closest home rehearsal. Label the on-screen equivalent a digital rehearsal. |
| Four options, single best response and 180 compulsory questions | Every item occupies a scored position. A student can still leave it blank for zero. The paper contains no optional question pool under this profile. |
| Ordinary marking is +4 correct, −1 incorrect, 0 unanswered | Preserve blanks and apply official final-key exceptions in §9. Custom school tests display their own rule. |
| Approved compensatory time | For the qualifying physical limitation to write described in the 2026 bulletin, one extra hour is specified for this three-hour exam. Offer the matching rehearsal profile, show the duration, and keep personally chosen practice time separate. |
| Medium | English is the initial family preference. Record the actual language and booklet for authentic replays. Offer a bilingual exam-aligned form only after qualified review of both versions and the applicable language policy. |
| Permitted aids and feedback | In a strict mock, omit calculator, formula sheet, search, hints, coaching, transcription help and live correctness. The learner uses rough-work space and sees explanations after time expires or the paper is submitted. |

Historical-paper replay retains its own duration, options and section rules. For example, the NTA’s 2025 notice removed the earlier optional Section B. Reassembling an older paper into a current-style mock creates a custom form and must be labelled accordingly. Historical raw scores from different rules are displayed with their denominators. [NTA clarification on the 2025 pattern change](https://nta.ac.in/Download/Notice/Notice_20250125132355.pdf)

## 3. Full curriculum register

The following 50 unit IDs follow the NMC 2026 sequence of **20 Physics, 20 Chemistry and 10 Biology**. Each row defines a study area and an observable example of mastery. The official document linked below supplies the complete scope of every row, including conditions, named examples and depth limits. The phrases in the tables are editorial summaries. The grade column is a **planning placement** for study against the school timetable. Some official units span both years. NTA subject totals do not prescribe an XI/XII percentage or chapter quota. [NMC full syllabus, Annexure I](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/01/202601081066816297.pdf)

### 3.1 Physics

| Unit | Study year | Required learning coverage | Example of independent evidence |
| --- | --- | --- | --- |
| PHY01 · Measurement | XI | Units and dimensions, significant figures, least count, uncertainty and derived quantities. | Find which of four results reports a measured quantity with defensible precision. |
| PHY02 · Kinematics | XI | One- and two-dimensional motion, vectors and components, relative motion, projectiles, circular motion, motion graphs. | Obtain distance and signed displacement from a velocity graph that crosses zero. |
| PHY03 · Forces and motion | XI | Newton’s laws, impulse and momentum, concurrent forces, static and kinetic friction, circular dynamics. | Decide whether a block slips before applying a friction formula. |
| PHY04 · Work, energy and power | XI | Work by constant or variable force, power, potential and kinetic energy, energy conservation, vertical circles and collisions. | Use the area under a force graph to find a speed or identify an impossible outcome. |
| PHY05 · Rotational motion | XI | Centre of mass, moments of inertia and axes theorems, torque, angular momentum, rigid-body equilibrium and dynamics. | Predict how angular speed changes when mass distribution changes at fixed angular momentum. |
| PHY06 · Gravitation | XI | Field and potential, variation of g, Kepler relationships, escape and orbital quantities. | Distinguish energy needed to escape from speed in a circular orbit at the same radius. |
| PHY07 · Solids, fluids and thermal properties | XI | Elasticity, fluid pressure and flow, viscosity, surface effects, expansion, calorimetry, phase change and heat transfer. | Identify the correct temperature plateau or predict a change in flow using stated assumptions. |
| PHY08 · Thermodynamics | XI | Thermal equilibrium, laws of thermodynamics, internal energy, heat, work and thermodynamic processes. | Read a pressure–volume path and find the sign of work and change in internal energy. |
| PHY09 · Kinetic theory of gases | XI | Ideal-gas equation, microscopic interpretation, RMS speed, degrees of freedom, energy sharing and mean free path. | Predict what changes at fixed pressure when absolute temperature doubles. |
| PHY10 · Oscillations and waves | XI | Periodic and simple harmonic motion, energy, pendulum, travelling and standing waves, harmonics and beats. | Distinguish fundamental frequencies of open and closed pipes from their allowed patterns. |
| PHY11 · Electrostatics | XII | Charge, field and flux, Gauss-law applications, dipoles, potential, dielectrics and capacitors. | Work out how capacitor energy changes when a battery is disconnected before a change. |
| PHY12 · Current electricity | XII | Conduction and drift, resistance, cells and internal resistance, electric power, network laws and bridges. | Infer the resistance in a balanced bridge or the terminal voltage under load. |
| PHY13 · Magnetic fields and materials | XII | Fields from currents, forces on charges and conductors, current loops, galvanometers, dipoles and magnetic materials. | Decide both the direction of deflection and how it changes if the charge reverses. |
| PHY14 · Induction and alternating current | XII | Magnetic flux and induction, inductance, AC quantities, impedance, resonance, power, generators and transformers. | Predict which way a loop current flows or find the power factor from supplied data. |
| PHY15 · Electromagnetic waves | XII | Displacement current, wave properties, transverse fields, spectrum and applications. | Match an application to its spectral region and infer the field orientation. |
| PHY16 · Optics | XII | Mirrors, refraction, lenses, prisms, total internal reflection, instruments, interference, diffraction and polarisation. | Read a ray or fringe diagram and predict the effect of changing one distance or wavelength. |
| PHY17 · Radiation and matter | XII | Photoelectric observations and energy balance, matter waves and de Broglie relation. | Interpret a stopping-potential graph and distinguish intensity effects from frequency effects. |
| PHY18 · Atoms and nuclei | XII | Scattering and atomic models, hydrogen spectra, mass defect, binding energy, fission and fusion at syllabus depth. | Use energy-level differences to compare emitted wavelengths. |
| PHY19 · Electronic devices | XII | Semiconductor devices and characteristic curves, rectification, optoelectronic devices, voltage regulation and logic gates. | Infer the gate output or identify a component from its labelled I–V curve. |
| PHY20 · Experimental skills | XI + XII | All 18 numbered activities in the source, with readings, observations, graphs, uncertainty and instrument interpretation. | Read a scale with a zero error or select what a measured slope represents. |

**Physics practical coverage audit.** Account separately for calipers, screw gauge, pendulum damping, metre-rule moments, elastic modulus, capillarity, viscosity, resonance tube, calorimetry, metre-bridge resistivity, Ohm’s law, galvanometer half-deflection, parallax focal-length measurements, prism deviation, travelling-microscope refraction, diode curves, Zener breakdown and identification of electrical components. The focal-length entry has multiple optical elements. A generic “lab skills” card cannot satisfy the list. [NMC Physics unit 20, PDF pp. 7–8](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/01/202601081066816297.pdf#page=7)

### 3.2 Chemistry

| Unit | Study year | Required learning coverage | Example of independent evidence |
| --- | --- | --- | --- |
| CHE01 · Matter and chemical amounts | XI | Atomic/molecular mass, mole and molar mass, composition, formulae, chemical equations and stoichiometry. | Find the limiting reactant from masses and balanced coefficients. |
| CHE02 · Atomic structure | XI | Radiation and atomic spectra, Bohr and quantum models, quantum numbers, orbitals and electronic configuration. | Reject an impossible quantum-number combination and give the governing restriction. |
| CHE03 · Bonding and molecular structure | XI | Ionic and covalent bonding, polarity, resonance, shapes, hybridisation, orbital bonding and hydrogen bonds. | Distinguish molecular shape from electron-pair arrangement or infer bond order. |
| CHE04 · Chemical thermodynamics | XI | Systems and state functions, first law, enthalpy changes, Hess cycles, entropy, spontaneity and free energy. | Reverse and scale supplied reactions to obtain the enthalpy of a target reaction. |
| CHE05 · Solutions | XII | Concentration measures, vapour pressure, ideal/non-ideal behaviour, colligative properties and abnormal molar mass. | Interpret an unexpectedly large osmotic pressure under a stated dissociation assumption. |
| CHE06 · Equilibrium | XI | Physical and chemical equilibrium, constants, pressure/temperature effects, acid–base models, pH, buffers, hydrolysis and solubility. | Decide whether a change alters the equilibrium composition, the equilibrium constant or both. |
| CHE07 · Redox and electrochemistry | XI + XII | Oxidation numbers and balance in XI. Study conduction, electrode potentials, cells, Nernst relation, free energy and batteries in XII. | Write the electron count for a supplied cell reaction and predict how concentration affects its emf. |
| CHE08 · Chemical kinetics | XII | Rate law, order, molecularity, integrated zero- and first-order relations, half-life and temperature effects. | Infer order from an initial-rate table or select the correct linear plot. |
| CHE09 · Periodicity | XI | Periodic classification, block structure and trends in atomic/ionic size, energetics, valence and reactivity. | Rank an isoelectronic series while holding electron count fixed. |
| CHE10 · p-block trends | XI + XII | Groups 13–18, configurations, broad trends and distinctive first-member behaviour as specified in the NMC unit. | Explain a first-member exception using bonding or size. Keep the notified depth visible. |
| CHE11 · d- and f-block | XII | First-row transition behaviour, oxidation states and characteristic properties, named compounds, lanthanoids and actinoids. | Use oxidation state and electronic configuration to identify an unpaired-electron count. |
| CHE12 · Coordination chemistry | XII | Ligands, coordination and denticity, naming, isomers, bonding models, colour, magnetism and applications. | Distinguish coordination number from the number of ligands in a chelate. |
| CHE13 · Organic purification and characterisation | XI | Separation and purification choices, elemental characterisation, quantitative composition and empirical/molecular formulae. | Select a separation principle from the physical properties given or interpret analytical data. |
| CHE14 · Organic principles | XI | Nomenclature, functional groups, isomerism, bond cleavage, intermediates, electronic effects and reaction classes. | Rank specified intermediates and identify the stabilising effect. |
| CHE15 · Hydrocarbons | XI | Alkane conformations, alkene/alkyne behaviour, aromaticity, reactions and substituent effects within named scope. | Identify a carbon skeleton from the products of a stated reaction. |
| CHE16 · Halogen compounds | XII | Carbon–halogen bonds, substitution, properties, uses and environmental implications of named compounds. | Use a supplied substrate and conditions to distinguish substitution outcomes. |
| CHE17 · Oxygen compounds | XII | Alcohols, phenols, ethers, aldehydes, ketones and carboxylic acids, with characteristic reactions, acidity and identification. | Select which observation distinguishes a specified aldehyde from a specified ketone. |
| CHE18 · Nitrogen compounds | XII | Amine structures, classes, basicity and identification, plus diazonium salts and their roles in reaction schemes. | Infer which amine fits a set of observations under specified conditions. |
| CHE19 · Biomolecules | XII | Carbohydrates, amino acids, proteins and enzymes, vitamins, nucleic acids and introductory hormone chemistry. | Identify a bond or constituent from a structural fragment. |
| CHE20 · Practical chemistry | XI + XII | Functional-group and elemental tests, principles of named preparations, titrimetry, qualitative salts and listed observation-based experiments. | Infer the relevant ion or endpoint from observations, or identify the source of a measurement discrepancy. |

**Chemistry scope checks.** For CHE20, account for every specified preparation, detection category, titrimetric exercise, listed cation/anion and experiment. Include thermochemistry, sols and rate observations in their specified practical context. Record any explicit exclusion, including insoluble salts in the listed salt-analysis context. For the family’s mole-to-gas exercise, mark stoichiometry against CHE01 and ideal-gas reasoning against PHY09. Citing a school chapter title cannot create an independent full Chemistry unit on gases. [NMC Chemistry units 1–20, PDF pp. 9–14](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/01/202601081066816297.pdf#page=9)

### 3.3 Biology, including Botany and Zoology

| Unit | Study year | Required learning coverage | Example of independent evidence |
| --- | --- | --- | --- |
| BIO01 · Diversity of living organisms | XI | Classification, nomenclature, major microbial groups, plants and animals, identifying traits and representative examples. | Identify a group from distinguishing traits, then reject a plausible neighbouring group. |
| BIO02 · Structure of plants and animals | XI | Plant morphology, modifications, tissues, flowering-plant anatomy, listed families, animal tissues and organ systems in the specified insect and frog. | Identify a tissue from an unfamiliar drawing or compare the two animal body plans. |
| BIO03 · Cell structure and function | XI | Cell types, organelles, membranes, nucleus, biomolecules, enzymes, cell cycle, mitosis, meiosis and significance. | Count chromosomes and chromatids at a specified stage from a labelled diagram. |
| BIO04 · Plant physiology | XI | Photosynthesis, pathways and limiting factors, respiration, respiratory quotient, plant growth, differentiation and growth regulators. | Predict how a changed condition affects a photosynthesis graph or distinguish two growth responses. |
| BIO05 · Human physiology | XI | Breathing, circulation, excretion, movement, neural and endocrine coordination, physiological regulation and listed disorders at specified depth. | Interpret valve states in the cardiac cycle or infer the effect of a change in ADH on water reabsorption. |
| BIO06 · Reproduction | XII | Flowering-plant reproduction, fertilisation and post-fertilisation events, alongside human reproductive systems, development and reproductive health. | Infer embryo and endosperm genotypes or identify the stage shown in a developmental sequence. |
| BIO07 · Genetics and evolution | XII | Mendelian and non-Mendelian inheritance, chromosomal basis, linkage, sex determination, inherited disorders, molecular inheritance, gene expression, evolution and population genetics. | Solve a pedigree with stated assumptions or recognise when a population-genetics model applies. |
| BIO08 · Biology and human welfare | XII | Human health and disease, elementary immunity, selected health topics and beneficial roles of microorganisms in everyday life and ecosystems. | Distinguish immune-memory concepts or match a beneficial role to its biological context. |
| BIO09 · Biotechnology and applications | XII | Conceptual principles of biotechnology, medical and agricultural applications, transgenic organisms, biosafety, patents and biopiracy at syllabus depth. | Distinguish the purpose of an application from its outcome or identify the ethical issue described. |
| BIO10 · Ecology and environment | XII | Population attributes/interactions, ecosystem processes and energy flow, ecological pyramids, biodiversity and conservation. | Interpret an age distribution or explain why a given pyramid can or cannot be inverted. |

**Biology scope checks.** Split broad units into assessable strands. BIO05 needs separate records for breathing, circulation, excretion, movement, neural control and chemical coordination. BIO07 needs distinct records for inheritance, molecular biology and evolution. For BIO02 use the bulletin’s clarification covering **an insect and a frog**. Maintain accepted historical and current names for plant families, with an edition-specific reference before assessing a synonym. Tag common biology concepts once and expose them in either study view. [NMC Biology units 1–10, PDF pp. 15–18](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/01/202601081066816297.pdf#page=15) · [NTA syllabus FAQ, Appendix III, question 4](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf#page=81)

### 3.4 From unit coverage to a complete two-year course

One official unit can span several school chapters. A chapter can also contribute to two NMC units. The product must provide **both** a school chapter navigator and an exam syllabus navigator. Use the learner’s board, book edition and academic year when known. CBSE/NCERT-aligned sequencing is the starting convention for this English-medium family. A different school sequence changes the planner without changing the NMC scope. [CBSE senior-secondary Physics course](https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Physics_SecP2_2026-27.pdf) · [CBSE senior-secondary Chemistry course](https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Chemistry_SecP2_2026-27.pdf)

| Coverage record | Required evidence |
| --- | --- |
| Official statement or named subcomponent | Stable scope ID, one unit, source year, page and bullet/sub-bullet, plain-language objective, class/strand, depth qualifiers and named exceptions. Preserve a source locator when dividing a long bullet into several objectives. |
| School chapter | Board, year/edition, class, subject, chapter name and sections. Map to zero, one or more official statements. Distinguish examined material, school-only enrichment and useful prerequisites. |
| Learning assets | An original explanation, prerequisite or retrieval check, misconception and appropriate diagram, example or observation. Identify author, independent reviewer and version. |
| Assessment and retention | Link each objective to approved unassisted evidence and delayed-review inventory. Display shortages by objective, even when a unit has hundreds of other questions. |
| Coverage counts | Show the share of official statements mapped, taught through approved materials, independently assessable and evidenced by this learner. Display each numerator over the full statement count. Keep unresolved entries in the denominator. |

**Example.** A student who completes a lesson on meiosis has started BIO03. That one lesson can move the meiosis objective to “studied.” Cell structure, organelles, biomolecules, enzymes and mitosis retain their own states. Similarly, a learner in Class XI who has completed oxidation numbers sees the XII electrochemistry strand of CHE07 as pending. The coverage screen shows both. “Full course available” requires an independent line-by-line reconciliation of the entire adopted source and its clarifications, plus approval of each mapped learning and assessment asset. A list of 50 headings alone does not pass.

### 3.5 How a student finds the right school chapter

The chapter view uses the official exam unit as a parent or cross-reference and the student’s book edition as the displayed reading order. The examples below show the grain of a chapter route. Reconcile the complete selected edition against §3.4 when publishing. [CBSE XI/XII subject curriculum index, 2026–27](https://cbseacademic.nic.in/curriculum_2027.html)

| School route | How the learner reaches examinable work |
| --- | --- |
| XI Physics | Mechanics leads from units to straight-line and plane motion, forces, energy, rotation and gravitation. The separate school chapters on solids, fluids and thermal properties have distinct lesson and assessment views inside PHY07. Oscillations and waves remain separate chapter choices inside PHY10. |
| XII Physics | Electric charges/fields and potential/capacitance each lead into PHY11. Moving charges and magnetic materials lead into PHY13. Ray and wave optics can be practised separately before a combined PHY16 test. |
| XI Chemistry | Atomic structure, periodicity and bonding prepare inorganic trends. Mole concept, thermodynamics and equilibrium form a numerical route. Basic organic techniques and principles map to CHE13 and CHE14 before hydrocarbons. Redox is available independently of XII cells. |
| XII Chemistry | Solutions, electrochemistry and kinetics support a physical-chemistry part test. d/f-block and coordination support an inorganic part test. Halogen compounds, alcohols/phenols/ethers, carbonyl compounds/acids, amines and biomolecules remain separately selectable. |
| XI Biology | The living world, biological classification, plant and animal kingdoms feed BIO01. Morphology, anatomy and structural organisation feed BIO02. Cell structure, biomolecules and division feed BIO03. Plant and human physiology have chapter-level tests within BIO04 and BIO05. |
| XII Biology | Plant reproduction, human reproduction and reproductive health feed BIO06. Inheritance, molecular inheritance and evolution feed BIO07. Health and disease, microbes, biotechnology principles/applications, population ecology, ecosystems and conservation each retain their own study routes under BIO08–BIO10. |

## 4. The student's two-year preparation plan

Start from the student’s actual position. Ask which chapters school and coaching have completed, what is currently being taught, when the next tests take place, available minutes on each day, language, print access and preferred accommodations. A self-rating enters the plan as self-report. A short entry diagnostic samples previously taught areas. Offer “not taught yet” so an early Class XI student is never diagnosed as weak in a Class XII chapter they have never studied.

| Preparation stage | What the learner actually does | Decision before advancing |
| --- | --- | --- |
| Entry or mid-year transfer | Map completed chapters, take a small untutored diagnostic across subjects, enter recent coaching results if available and create a realistic weekly calendar. | Confirm a first study week with one new objective, an older recall objective and a timed set. Preserve unknowns. |
| Class XI first pass | Follow the school/coaching order. Build numerical fluency in Physics and physical Chemistry, diagram reading in Biology, and retrieval of terms and conditions. Use chapter checks after instruction. | Each completed chapter has dated evidence, a list of missed objectives and its next delayed check. |
| Class XI consolidation | Mix chapters without naming the method. Build up to subject and XI-wide part-syllabus tests. Introduce physical answer-sheet practice early. | Show fresh vs cumulative performance, transfer/bubbling errors and the XI objectives that need repair before XII. |
| Class XII alongside XI revision | Each week pair current XII content with a needed XI prerequisite and an older mixed set. Examples include gravitation and electric fields, redox and electrochemistry, or meiosis and inheritance. | If the learner misses a XII problem, distinguish the older prerequisite gap from a new XII concept or arithmetic error. |
| School and board examination periods | Let the family enter assessment weeks and adjust available time. Preserve short cumulative reviews. Written derivations or school practicals can support school preparation. | Show board-only deadlines and NEET tasks separately. Recover missed reviews over available days after the busy period. |
| First full-syllabus cycle | After sufficient teaching coverage, sit a sealed full paper and complete its analysis before the next one. An earlier full paper may be taken as a diagnostic with untaught coverage clearly marked. | Identify subjects running out of time, high-frequency error types and units lacking fresh evidence. |
| Final revision and rehearsal | Alternate full-length papers, targeted repair, spaced retrieval and paper/OMR practice. Retain at least one unseen form for the final rehearsal. | Show the last comparable scores, spread, time conditions, coverage and a short final review list. Supply the official target-year profile when verified. |

The calendar proposes work the learner can finish. It must support a late start, vacation, illness, backlog, a single weak subject and a revised school sequence. Keep the official exam date blank until a qualifying notice confirms it. Relative phases can run from a parent-entered target date marked provisional. If the calendar cannot fit all selected work, show the shortfall and give the family a choice of moving a mock, reducing the new material or increasing available time.

### 4.1 Saturday chapter tests and Sunday cumulative tests

Keep the two **purposes** as track labels. A postponed Sunday cumulative quiz taken on Monday is still cumulative. Use the earlier PRD’s proposed starting allocation of 75% of planned study minutes on newly taught material and 25% on older material. This is a changeable study allocation. The official paper composition comes from §2.

| Example week with 240 available minutes | Fresh work | Cumulative work |
| --- | ---: | ---: |
| Monday–Friday | 120 min on the current chapter, examples and short independent checks | 30 min of due recall in short blocks |
| Saturday | 60 min for a chapter test and analysis | — |
| Sunday | — | 30 min for a mixed quiz and analysis |
| Total | **180 min** | **60 min** |

If two consecutive weeks each have at least five independently answered questions on each track and cumulative accuracy trails fresh accuracy by at least 15 percentage points in each week, propose 65/35 for the next week. At 240 minutes that is 156/84. Display counts, syllabus overlap, difficulty and prior exposure beside the comparison. A drop caused by testing untaught chapters calls for a scope change. The parent or learner accepts or edits the proposed allocation. A full three-hour rehearsal needs its own time budget, including separate review time.

### 4.2 A complete study session

For any selection of class, unit, chapter, topic or subtopic offer Learn, Revise, Practise, Test and Solve Doubts. Use the available time (for example 15, 30, 45, 60 or 90 minutes) to adjust the quantity of work. Foundation, standard and extension depth must preserve the official scope label. An extension may teach a useful idea without entering the strict mock pool.

**v2.3 session additions.** A study session can include the Teach-until-understood loop (§15.4) when a check fails, a confidence tag at each commit (§15.5), a verified fast method after the solution (§15.15) and a flashcard round at the end (§15.7). The learner can change the teaching level at any time.

**Worked 30-minute session.** In Class XI Physics, use 3 minutes to check friction and kinetic energy, 7 to predict and observe a sliding block, 6 for a worked example, 6 for guided practice, 6 for an unseen independent item and 2 to schedule recall. A 2 kg block sliding at 6 m/s on level ground with μ = 0.3 and g = 10 m/s² has 36 J of kinetic energy. The 6 N opposing force brings it to rest in 6 m. Hint 1 asks which force removes energy. Hint 2 asks how work relates to kinetic energy. Hint 3 supplies the intermediate 36 J and 6 N. A subsequent correct choice records assisted progress. A simple number swap stays in the same family. A fresh graph-based problem can establish independent evidence.

### 4.3 One selection across subjects, chapters and topics

**Student story.** “I want all of Current Electricity, only the measuring-instruments topics from Experimental Skills, and Chemical Kinetics. I want to study them now and use exactly that selection for practice tomorrow.” Represent the selection as the union of the chosen objectives. Preserve the full path from subject to chapter to topic so identically named topics stay distinguishable.

| Selector | Student action | Observable result |
| --- | --- | --- |
| Class | Choose XI, XII or both. | Eligible chapters and topics show their year. Switching the class previews any selected branches that would be removed. |
| Subjects | Choose one or multiple. Offer Physics, Chemistry and Biology, with Botany, Zoology and shared Biology available as study filters. Choose **Whole subject** when desired. | Whole Physics includes every in-scope Physics objective for the chosen classes. Choosing Biology and Botany together includes shared objectives once. |
| Chapters | Select one, several in the same subject, or chapters under different selected subjects. Choose a whole chapter or expand it to narrow the selection. | Whole-chapter selection includes its examinable descendants. Removing one topic changes the parent to “partly selected”. Unrelated branches keep their selections. |
| Topics and subtopics | Select individual leaves or multiple topics across any chosen chapters. Use search, breadcrumbs, select all in branch, clear branch and clear all. | Two selected leaves in one chapter include those two. Selecting a parent and a child counts their overlap once. Clearing the last selection returns to the selector. |
| Scope preview | Before opening an activity, inspect included subjects, chapters, topics, mapped objectives and eligible original/PYQ family counts. | If only part of a chapter is selected, the summary names the selected topics. If a filter leaves zero eligible questions, explain which constraint caused it. |
| Carry selection forward | Choose **Learn selection**, **Quick revision**, **Practice**, **Previous-year questions** or **Create mini test**. Save a named selection or return to edit it. | Changing activity keeps the same scope. Changing a saved scope affects new activities. Started sets, prior results and their source versions keep the scope used at the time. |

**Scope example.** A learner selects Physics and Chemistry. Under Physics they choose the entire Current Electricity chapter and the Ohm’s law observation topic under Experimental Skills. Under Chemistry they choose only the first-order half-life topic. A half-life question is eligible. An unrelated Chemistry question is outside the selection. A practical current–voltage data item that genuinely needs both resistance and observation skills is eligible as integrated. Shared references to Ohm’s law count once in coverage. Prerequisite links may open background material and clearly label it as additional reading.

## 5. Requirements for lessons, revision and doubt solving

| Capability | Required experience | Acceptance example |
| --- | --- | --- |
| Concept teaching | Give prerequisites, a short foundation, a deeper explanation with conditions, worked examples, common errors and retrieval questions. Keep units and symbolic definitions visible in numericals. | A learner who thinks every mole occupies 22.4 L is asked for temperature and pressure before applying a gas-volume relation. |
| NCERT reading connection | Provide edition-specific book/chapter/section references when verified. Use original language and original diagrams. Provide a reviewer fallback for changed chapter numbering. | Two textbook editions can reference the same official objective without duplicating it. |
| Visual and narrated lessons | Use diagrams for structure, sliders for cause and effect, and narrated stepped sequences where motion matters. Include pause, replay, transcript, prediction and a static/text alternative. | A student follows one homologous pair through meiosis, pauses after division I and counts chromosomes before revealing the labels. |
| Formula and numerical work | Explain applicability, sign convention and units. Give one solved example and one representation change. Offer handwritten/rough-work reasoning in review. | A student recognises when displacement and distance differ after a sign change on a graph. |
| A4 revision and memory | Supply a printable chapter sheet with relationships, key equations or vocabulary, labelled diagram, traps and three rapid-recall prompts. Provide a multi-chapter map where relationships are meaningful. | The student can distinguish emf from terminal voltage using the sheet and answer a new question without referring to it. |
| Guided practice | Allow answer, check, three progressive hints, Coach, bookmark and explicit “I guessed.” Preserve the first answer and help used. | Opening the solution shows rationale for all options. A correct retry remains a retry. |
| Genuine combined questions | Require a meaningful contribution from every tagged objective. An incidental context or decorative second topic does not qualify. | Stoichiometry supplies moles and gas conditions supply volume. Inheriting a tag solely because a question mentions a gas is rejected. |
| Upload or type a doubt | Accept a learner’s own typed question, attempted solution, image, diagram or permitted multipage question paper (§5.3). Offer Guide Me, Check My Work and Explain Completely. Preserve signs, indices, units and structural labels. | When an exponent is unreadable, ask for the value and wait. Guide Me offers one step. Check My Work identifies the first unsupported step. |
| Follow-through | After a full explanation, offer a new-family check and a later review. A live response is labelled tutor guidance. | A question solved from a photograph never silently becomes an approved PYQ, a shared bank item or independent evidence. |

For known questions, show how distractors arise after submission. For a wrong learner answer, distinguish a *possible* misconception from a confirmed cause. For an ambiguous question, show the two interpretations and ask for the missing information. Save bookmarks and progress through interruptions. Provide report-a-problem on every item, diagram, solution and translation.

### 5.1 What opens when the student selects Learn or Quick revision

For a single topic, open its detailed lesson directly. For multiple chapters or a whole subject, open a navigable overview with coverage, prerequisites and a suggested sequence. Every selected topic remains individually accessible. The learner can study the entire selection over several sessions and resume at the last completed step. A short time budget changes the suggested session length while preserving access to the full material.

| Student view | Required contents and interaction |
| --- | --- |
| Detailed explanation | Open with the question this concept helps answer and its prerequisites. Explain it from first principles, introduce terminology, state assumptions, derive the relevant relation or biological sequence, and explain why each step follows. Give a worked example, an unfamiliar application, a common misconception and a check for understanding. For factual topics, use distinguishing features and counterexamples. |
| Interactive visual lesson | Use an original simulation, labelled diagram, graph or sequence appropriate to the concept. Let the learner predict, change a variable or reveal a stage, observe the result, and explain why it changed. Provide step/back, pause/replay for animation, narration with synchronised highlighting, captions/transcript and a keyboard/text equivalent. For static structures, use selectable labels or comparisons. |
| Topic mind map | Start with the selected concept. Label relationships such as “depends on”, “is measured by” or “produces”. Selecting a node opens its explanation, example, related questions and errors. Provide an ordered text outline with the same links. |
| Combined mind map | For multiple topics or a whole subject, group by chapter, collapse branches, mark prerequisites and show meaningful connections across branches. Shared concepts appear once. For unrelated branches, show separate groups. A selected node can start a narrower practice set. |
| Quick revision | Offer a scan-friendly view and printable A4 sheet for a topic or chapter. Include key ideas, formulae with conditions or core vocabulary, one diagram, common traps and three rapid-recall prompts with answers hidden. For a broad selection, provide an indexed revision pack plus a concise overview. |
| Questions tied to the selection | From a lesson or map, open reviewed original NEET-style MCQs, matching verified PYQs, a mixed set or a mini test. Carry forward the selected scope, show eligible counts and distinguish source types. |

**Visual reference.** AI Atlas describes a learning experience in which narrated steps accompany changes in an interactive diagram. NEET Mentor should use that teaching approach with its own subject-specific figures, labels and controls. For a capacitor lesson, synchronise a highlighted charge distribution with each explanatory step. Let the learner predict the effect of disconnecting the battery and changing the plate spacing, then reveal how charge, potential and energy respond. The same state changes must be readable in the transcript. [AI Atlas](https://aiatlas.codefirsttech.ai/#/)

### 5.2 Two ways to work through any eligible question

Apply the same two choices to reviewed originals, verified PYQs, post-test review and confirmed questions from an uploaded paper. For a paper with a disputed question, show the uncertainty and alternatives before drawing a conclusion. Strict tests release help after submission. Practice makes it available as the learner works.

| Mode | What the student does | What the product records |
| --- | --- | --- |
| **Solve** | Read the stem, inspect the figure, select one option, change it before commit, and submit. The learner can stay unaided or press **Hint** up to three times. Hint 1 identifies the concept. Hint 2 points to a method or representation and explains when it applies. Hint 3 gives one intermediate quantity, observation or logical step and asks the student to finish. | Save the first committed choice, highest hint used before commitment, any later tries and the source/version. No hint highlights an answer option or reveals the final answer. |
| **Coach / Mentor** | Choose **Teach me this question** before answering or from review. Opening Coach first clearly indicates that the worked answer will be revealed. The learner can return to the question, explain the method in their own words and try a fresh transfer problem. | Mark a pre-answer reveal as solution-seen. A post-commit reveal is stored after the original attempt. The first result, score and assistance history remain available. |

**Coach explanation contract.** The worked answer must be readable even if the student has forgotten how to start.

1. Restate what is asked. Separate the given data, constraints and target. For a negative stem, make the requested exception clear.
2. Name the concepts and essential prerequisite. Explain the cue that suggests this method. Say when it would fail or when a different interpretation matters.
3. Set up the diagram, relation, comparison or sequence. Work through each necessary step with a brief educational justification. Show substitutions, units and signs in numericals. For Biology or factual Chemistry, show the evidence that distinguishes the options.
4. Select the final answer and check it using units, a limiting case, a consistency check or an independent fact as appropriate. Explain why each other option fails using the wording or data in the question.
5. Summarise **what to learn**, the most useful exam-time cue and one common error. Link the reasoning to a small concept map. Offer an alternative or faster method when it is sound, then one new-family transfer question with its answer hidden.

**v2.3 additions to the Coach contract.** Coach shows the labelled blocks in §15.15 (Correct answer, Concept, Detailed solution, Fastest reliable method, Common trap, Key learning), marks each factual statement as an NCERT-aligned fact or an added explanation, and obeys the action palette in §15.16. A wrong answer runs the diagnosis flow in §15.2 before the full solution.

**Worked interaction using the practical item in §12, Q9.** In Solve, Hint 1 asks which feature of a voltage–current plot survives a constant voltage offset. Hint 2 asks the learner to calculate the slope after converting current to amperes. Hint 3 supplies ΔV = 0.30 V and ΔI = 0.00050 A, then asks for the slope and intercept. In Coach, show the model V(read) = IR + offset. The slope is 600 Ω. At 1.00 mA the true voltage drop is 0.60 V, so the 0.70 V reading implies a +0.10 V offset. Substitution at 1.50 mA gives 1.00 V, which checks the result. The learner takeaway is “use differences to remove a constant offset, then recover the offset from one data point.” The map connects observed readings → slope → resistance and observed reading minus true drop → offset. A transfer item can ask which of two plotted lines represents the same resistor after the voltmeter is recalibrated.

**Example of the question-level mind map shown after Coach.** Selecting either branch reopens the matching step of the solution.

```mermaid
flowchart TD
    D["Current and voltage readings"] --> M["Measured voltage = IR + offset"]
    M --> S["Slope from two readings"]
    M --> I["Intercept at zero current"]
    S --> R["Resistance: 600 Ω"]
    R --> I
    I --> Z["Meter offset: +0.10 V"]
    R --> V["Check the final data row"]
    Z --> V
```

### 5.3 Upload a question or whole paper and receive a solved paper

**Start.** Offer **Upload question or paper** from Solve Doubts, Practice and the home screen. Accept a typed question, photos of individual pages, an image or a multipage PDF the learner is permitted to use. Ask whether the learner wants to **Try it first**, **Solve and explain the paper**, or **Check my work** with an attempted solution or marked answers. For a permitted whole paper, support a full 180-question booklet as one logical job, including page batches when necessary. Display accepted pages, missing pages and progress.

1. **Confirm the paper.** Present an ordered list keyed to the printed question number, page and section. Preserve option numbers, shared passages, units, superscripts, structures, diagrams and subparts. Allow page reordering, corrections and adding a clearer crop. If numbering restarts by section, retain both the section and printed number. Duplicate photos do not create extra questions.
2. **Resolve uncertainty.** Display transcription and figure beside the source crop privately. Ask a targeted question about a missing symbol, diagram or option. Mark only affected questions “needs clarification” and let the learner proceed with confirmed questions. Preserve written-response questions in their original format. A separate original MCQ may be suggested later as practice.
3. **Try, guide or reveal.** In Try it first, keep answers hidden and accept responses. Any confirmed MCQ supports Solve with three hints or Coach. In Solve and explain, give an answer index plus the full §5.2 Coach explanation for each solvable question. In Check my work, compare the learner’s response or written steps and identify the first unsupported step. Distinguish a provided answer key, a verified official key and a tutor-derived solution. Flag any disagreement.
4. **Deliver the solved paper.** Retain the original numbering and a jump-to-question index. Show for each item its confirmed statement or allowed reference, answer, derivation, diagram explanation, concepts, traps, option rationales where applicable, and solution status. Offer a printable/downloadable solved PDF with the same ordering and visible unresolved entries. A partial result must report solved/total and list exactly what is outstanding. Retry a corrected entry without duplicating the paper.
5. **End with a learning summary.** For each concept, show the source questions, applicable method and conditions. Include a combined mind map, an outline equivalent, a quick-revision summary and suggested follow-ups classified as reattempt or fresh transfer. When the learner supplied responses, distinguish confirmed errors, skips and possible misconceptions. A paper uploaded solely for explanation cannot establish the learner’s accuracy or weaknesses.

**Example output.** A three-question upload contains a resistance graph, an inheritance cross and a gas-volume numerical with an unreadable exponent. The answer index shows Q1 solved, Q2 solved and Q3 awaiting that exponent. The downloadable summary says “2 of 3 solved” and keeps Q3 in place. After confirmation, update Q3 and the concept map. Link Q1 to slope and units, Q2 to allele segregation, and Q3 to gas variables and unit consistency. Preserve separate concept branches when there is no meaningful scientific link.

## 6. What qualifies as an authentic or exam-like question

### 6.1 Source and publication labels

| Source class | Requirements for use | Permitted claims |
| --- | --- | --- |
| Verified PYQ | Year, sitting/date, language, booklet/series, item number, exact stem/figure and option order, official final or revised-final key, source locator, reuse permission or other documented usage basis. Check current syllabus fit separately. | “Verified PYQ”, with provenance. Offer faithful replay if the permitted rights cover it. |
| Official reference only | Authoritative paper, sample, notice or answer key available for checking a characteristic. Display only what the usage basis permits. | Can substantiate a format or a scoring decision. A key alone cannot authenticate an invented stem. |
| AI-checked original | Original authorship, source locators (Fact Table rows with a `usage_basis`, §15.1), independent blind solution, executable or reference checks and a successful policy receipt. | Eligible for self-study, scored formative practice, mini tests and, once audited (§15.1.2), full-length practice under a named profile. Unaudited items are excluded from full forms. Uses its own progress series. |
| Reviewed original | New question, independently solved, academically approved, unambiguous options, reference comparison, rights and current scope. | “Original NEET-style practice.” The difficulty initially carries an expert-estimated label. |
| Adapted, translated or derived | Record the parent family, permission where required, what changed, translator/reviewer and a fresh key check. | “Adapted” or “reviewed translation.” Keep exposure linked to the original. |
| Learner/coaching upload, recollection or AI draft | Private tutoring or reviewer queue according to rights and consent. Never use an unverifiable year or source label. | “Learner-provided” or “draft.” Payment, popularity or an official-looking header is insufficient provenance. |

The exam bulletin describes restrictions on publishing or reproducing exam content. NCERT separately publishes terms for its online books. Store bibliographic references by default and check rights before reproducing protected text, images or incorporating textbook links in the product. Authenticity and permission are two separate checks. [NTA 2026 bulletin, chapter 16](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf#page=58) · [NCERT textbook service and terms](https://www.ncert.nic.in/textbook.php)

### 6.2 Observed reference examples

Use actual question locators so editors can see the level of inference and length of the task. The following are observations about a specific NTA-hosted English E1 booklet, identified by its document link. They are **examples of form**, with no inference about their frequency in 2028. This booklet uses historical section rules. [NTA English E1 reference booklet](https://nta.ac.in/Download/ExamPaper/Paper_20231108004734.pdf)

| Locator in that booklet | What the editor can observe | What to check in an original |
| --- | --- | --- |
| Physics Q7 | The circuit drawing carries information essential to reasoning about a null reading. | The diagram and its text equivalent specify the same topology and polarities. |
| Physics Q12 | Two propositions are evaluated through one of four combined choices. | Truth values and option order are explicit and only one choice fits. |
| Chemistry Q52–53 | List matching and assertion–reason formats appear as single-choice items. | Matching alternatives are distinct. A causal explanation is tested only when the stem asks for one. |
| Botany Q102 | A short selection tests a precise biological distinction across named structures. | The terminology, stage and comparison are all within the mapped scope. |
| Zoology Q151–152 | Both matching and paired statements appear within the same subject. | The item measures subject knowledge, with enough information to evaluate each statement. |

The NTA archive also identifies the **2020 English E1** paper separately. “E1” alone is therefore unsuitable as a unique paper ID. The 2025 final key and the 2026 re-examination final key have distinct administrations. Record these differences even when subject, code or displayed option numbers appear to match. [NTA question-paper archive](https://neet.nta.nic.in/archive/) · [2025 final key](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2025/06/2025061450.pdf) · [2026 re-examination final key](https://neet.nta.nic.in/final-answer-keys-for-neet-ug-2026-re-examination/)

### 6.3 Item specification

Every published item carries a family ID and immutable item version, language, subject for scoring, one primary official objective, optional genuinely required secondary objectives, study year, question format, thinking skill, source, rights, review date, exposure history and expected solution time with its evidence status. A new original has four distinct stable options, one defensible best option, an independent worked solution, a rationale for every option, assumptions, units, diagram alternatives, an estimated difficulty with reason and a post-test remediation target. Official key exceptions belong to the historical item version.

**Forms to support.** Direct knowledge and conceptual application, numerical reasoning without a calculator, diagrams/graphs/tables, paired statements, assertion/reason, list matching, sequencing, classification and correctly highlighted negative or exception stems. All must resolve to the response format of the selected exam profile. A mock should include ordinary direct items where the reference warrants them. Increasing calculation length or manufacturing obscure multi-chapter puzzles is a poor proxy for difficulty.

**Subject-specific editorial standard.**

| Area | What a realistic item demands | Common reasons to return it |
| --- | --- | --- |
| Physics | Choose a model, read a diagram or graph, apply a relation under stated conditions, reason about direction, sign, units or scale. | An unlabelled axis changes the answer, options differ only beyond the given precision, or excessive arithmetic masks the idea. |
| Physical Chemistry | Consistent units and standard-state assumptions, a specified concentration or balanced equation where needed, plausible hand computation. | The answer depends on an unstated temperature or a hidden rounding convention. |
| Inorganic Chemistry | Accurate trends and exceptions, configurations, coordination, nomenclature or interpretation of an observation. | A broad statement has two counterexamples in scope or an ambiguous oxidation state. |
| Organic Chemistry | Interpret a structure, property or reaction with enough conditions to identify the best answer. | Two specified pathways fit, stereochemistry is underspecified, or layout changes a bond. |
| Botany | Identify structures, compare processes and exceptions, or follow an inference across plant form, physiology, inheritance or ecology. | Distractors are all from the wrong category or a labelled figure unintentionally reveals the answer. |
| Zoology and shared Biology | Use precise physiological, anatomical, genetic and ecological reasoning. State life stage, conditions and inheritance assumptions when material. | A statement changes meaning with age or stage, or an expected probability is described as a guaranteed family outcome. |

A **question family** includes cosmetic rewordings, numeric substitutions, translations, reordered answers and redrawings with the same underlying task and cues. Comparing fingerprints can suggest a match. A content reviewer resolves borderline cases. A new context asking for a different inference may be a genuinely new family. If a learner recognises an item from coaching, record the self-report and exclude it from fresh-performance claims. Keep the earned exam mark.

### 6.4 Previous-year questions for the current selection

Provide a **Previous-year questions** action in the selector, lesson, mind map and Practice Mode. Show verified matching questions grouped by year or selected topic, with counts before the learner starts. Allow filters for year, sitting, official subject, chapter/topic, difficulty estimate, attempted/unseen and source language. Filtering by a whole subject includes its eligible chapters. For selected leaves, use primary or demonstrably required secondary mappings. A passing mention of a term is insufficient.

* A learner can choose **PYQs only**, **Reviewed originals only** or **Both**. In Both, show the planned and delivered source counts. For each PYQ, show its year, sitting, booklet/series and source status. Offer the original option order and label translation or adaptation separately.
* In **Solve**, the original question and options stay visible and the key stays hidden until feedback is requested or the set is submitted. All three hints and **Coach / Mentor** are available in learning contexts. Label editorial hints, derivations, distractor notes and maps as teaching additions. Distinguish the official answer from the explanation written by NEET Mentor.
* After submission, offer **Reattempt**, **Use hints**, **Open Coach**, **Show related concept** and **Try a fresh question** when eligible inventory exists. If a final key accepted more than one option, retain the applicable official outcome and display the annotation from §9.
* If there are no rights-cleared, verified PYQs for a selected topic/year, say so and show which filters caused the shortage. Offer to broaden years, view a permitted reference or switch explicitly to reviewed originals. Preserve the chosen scope until the learner changes it.

## 7. Making the “exam-like” claim measurable

**Reference-paper study.** Before publishing a calibrated form, the assessment editor selects dated, lawfully usable, authenticated administrations. Aim for at least three distinct relevant administrations for distribution claims, prioritising recent comparable rules. Record the precise booklets and final keys, the syllabus overlap and reasons for exclusions. Different codes, translations and shuffled forms of one sitting count once. Treat re-examinations separately, noting shared items or selection effects. If comparable recent papers cannot be authenticated, publish an academically reviewed practice form and state the limitation.

**What gets measured.** Two reviewers independently classify a stratified sample by subject, official unit, XI/XII/shared, format, reading load, calculations, diagram dependence, cognitive demand and expected time. Record whether time/difficulty was inferred by reviewers or observed from a learner group. Summarise distributions by paper and across papers using counts, denominators, ranges and source dates. Document disagreements and the adjudicated definition. A chapter seen five times in a small corpus is reported with its observed count and corpus size. Its count in the next paper is unknown.

| Calibration decision | Proposed product acceptance threshold | If the check fails |
| --- | --- | --- |
| Structural fidelity | Exact source-backed count, response type, maximum marks, timing and score rules for the selected profile on every form. | Correct the form or label it a custom drill. |
| Editorial agreement | Independently review every mock item for correctness. In a double-coded sample of at least 30 items per subject across the proposed series, seek ≥85% exact agreement on primary objective and format separately. | Resolve disagreement, refine the rubric and recode the affected category before using distribution claims. |
| Form-level composition | Compare four subject-relevant dimensions: grade coverage, reasoning demand, response format and visual dependence. For each reported share, use the observed cross-paper range. Flag departures beyond that range by more than the greater of five percentage points or one item’s share in the subject. | Review flagged cells individually. Show denominator and signed reason for a justified exception. With sparse evidence, publish counts and an uncertainty label. |
| Reviewer judgement | A subject reviewer who did not write the item independently solves it. A form editor checks length, difficulty progression, option cues and fatigue across the whole paper before release. | Return flawed items, rebuild the affected form and retain version history. |
| Empirical performance | For consented, comparable, first-seen, untutored attempts, record sample size, proportion correct, omissions and time where observable. Proposed evidence floor: 100 first exposures per item for provisional group statistics. | Keep the “expert-estimated” label below the floor. One family’s timings remain individual coaching evidence. |
| Unusual results | In a suitably sized cohort inspect negative item–rest correlation, implausibly quick correct responses, an unused distractor or large unexplained subgroup differences. | Investigate the key, wording, translation, prior exposure and sample composition. An unusual result triggers review, not automatic removal. |

**Editorial example.** Imagine three comparable Physics papers had 4, 5 and 6 graph/diagram-dependent items out of 45. A proposed form with 12 of 45 is well outside the observed range and tolerance. The editor must rebalance or justify its purpose as a visual-reasoning practice set. These illustrative figures demonstrate the decision rule. The product must withhold numeric similarity claims without a validated interpretation.

**Inventory needed for honest promises.** Seal families for (a) learning and worked examples, (b) guided practice, (c) chapter/part tests, (d) delayed checks and (e) full mocks. For each objective require a reviewed explanation, a guided family, an independent family and a separate delayed family as the minimum to claim basic coverage. Provide additional fresh families for every stronger mastery or retest promise. For a default series of **six mutually unseen full mocks** under the 2026 scheme, reserve at least **1,080 distinct eligible families** across the series, including 270 Physics, 270 Chemistry and 540 Biology, beyond teaching and exposed items. A ten-form promise requires 1,800. Further constraints can increase the reserve. Frequency estimates alone do not certify stock. Preflight the actual forms together for overlap, topic/format balance and rights. Display “four fresh forms available” if only four can be assembled.

## 8. Test types, assembly and exam-day rehearsal

| Mode | Included material | Clock, support and scoring | How the result can be used |
| --- | --- | --- | --- |
| Diagnostic | Small sample of presumed prerequisites or class-entry objectives | Optional timing, first choice recorded, feedback after the diagnostic | Provisional starting point and next lesson. |
| Dedicated Practice Mode | One or many selected subjects, chapters or topics, including whole subjects | Four-choice MCQs, optional hints or Coach, set submission and review of every question | First-pass practice feedback, guided reattempts and error diagnosis (§8.1). |
| Mini test | Current selection, learner-chosen count, difficulty and source | Timed or untimed, scoring on submit, hints and Coach available in review | Short independent check with a frozen first-pass result (§8.2). |
| Chapter / mixed-chapter test | One or more taught chapters, optional integrated items | Fixed blueprint, timed or untimed, feedback after submission | First-seen independent evidence where eligible. |
| Part-syllabus / class mock | Specified taught subset, XI-only, XII-only or a mixed range | Declared duration, subjects, marks and coverage on the cover | Compare with later tests of comparable scope. A half-length form is a part test. |
| Historical paper replay | One identifiable official sitting, with original order, applicable instructions, final key and rights | Preserve its original rules and display any previously seen items | Compare the learner with their own record for that paper and profile. |
| Full exam-aligned mock | Complete published-year format, broad XI/XII coverage, approved and sealed form | One continuous timer, no in-test feedback, official scoring and explicit paper/digital mode | Evidence of pace, prioritisation, marking discipline and current score range. |
| Error repair | Failed objectives, original mistakes, then genuinely new transfer items | Explanations and guided attempts first (the Teach-until-understood loop, §15.4, and Mistake Notebook entries, §15.3), fresh unassisted retest afterwards | Separate remediation success from repeated-item recall. |

**Preflight.** Before starting, show question count, time, maximum score, subjects, source mix, syllabus profile, exposure status, support settings and accommodations. For custom forms convert percentage quotas to displayed whole counts. Overlapping tags may satisfy multiple dimensions, but a family fills only one position. Check a feasible complete allocation before starting the clock. For example, requesting 20% verified PYQs in a 50-item set needs 10 rights-cleared, keyed, eligible PYQs. If only six qualify, report a shortage of four and offer the explicit choices of lowering the quota or choosing a smaller set. A shortage must never silently insert new originals, reuse exposed families or borrow a sealed mock.

**Paper/OMR rehearsal journey.**

1. Generate a numbered booklet, matching form-code practice OMR, plain-language instructions, working space and a private answer key released after the sitting. Check pagination, figure labels and row numbering in black and white. Each page prints its form code. The design clearly identifies this as a practice sheet.
2. Before starting, the learner or parent checks the form code and timing profile. The student may choose the subject order unless that precise form specifies otherwise. One timer covers reading, solving and transferring answers. Show no per-question countdown or live correctness.
3. Use a paper booklet for working decisions and the OMR sheet for final responses. Train the difference between a pencilled intention in a rough-work note and the bubble actually darkened. The student can skip and return to a question. A physical pen mark remains visible. Practise checking row alignment after a skipped item.
4. On finish, preserve the original sheet or learner-confirmed transcription according to consent. Support manual entry so a student without a scanner can still score a paper. For scan capture show confidently read, blank, multiple-marked and uncertain states. Review an uncertain row against the original in a neutral view with the key hidden. Verify form code, order and row alignment before scoring.
5. Record unresolved or invalid marks separately. Apply a penalty for an invalid marking only if the specific profile has a verified rule for that case. Otherwise mark the score provisional or give its possible range until adjudicated. Multiple bubbles on a student sheet are different from an official key later accepting multiple answers.
6. After submission unlock the paper, the recorded response, the official or reviewed key, a solution, mistake **hypotheses** (§15.2, never certain labels) and an evidence-linked repair plan. “I had worked out option 2 but filled row 38 instead” becomes a transfer error only when the learner confirms it, while the marked score still reflects the actual sheet.

**Digital equivalent.** Allow navigation and tentative choices before confirming a simulated ink mark. Distinguish a revisable digital test from a strict ink-commit rehearsal. A refresh restores the sitting and the original deadline. A lost network connection cannot extend the timer or reveal keys. Clearly flag any missing, unrecoverable responses before the result is treated as comparable. A self-reported interruption labels the sitting “interrupted”. For paper mocks, actual per-question time is unknown unless separately observed. Display elapsed sitting time without inventing question-level timing.

### 8.1 Dedicated Practice Mode

**Practice** is a top-level student action. It can begin with a blank selector or a selection carried over from a lesson, mind map, revision sheet or previous session. The student can generate one question immediately or build an entire set.

| Step | Student control and expected behaviour |
| --- | --- |
| 1 · Choose scope | Select class, one or more subjects, one or more chapters and any combination of topics using §4.3. A whole subject or chapter is a valid scope. Show the selected paths and clear or edit controls. |
| 2 · Configure | Choose item count, difficulty or distribution, reviewed originals / verified PYQs / both, unseen-only if desired, and interleaved and integrated coverage under §8.3. Show eligible counts and any constraints that need changing. |
| 3 · Generate questions | **Generate question** or **Generate set** assembles four-option NEET-standard MCQs from eligible approved stock. Show the confirmed scope, number, difficulty and source mix. Generated drafts follow the academic review rules before becoming scored inventory. |
| 4 · Solve | Present one item at a time or a navigable list. Select one option, change or clear an uncommitted choice, flag/bookmark, skip, or return to it. Keep unfinished choices through refresh. **Check this answer** optionally commits it for immediate feedback in practice. **Hint** and **Coach / Mentor** are available throughout a practice session. While a strict test is active, its help lock also applies when the learner tries to open Practice in another tab. |
| 5 · Submit set | Show answered, skipped, assisted and revealed counts before final confirmation. **Submit set** commits remaining choices once and freezes the first-pass results. Skipped questions stay blank. A learner may submit a partly answered set. A full reveal before answering is reported as “solution seen”. If a later choice is correct, show that as assisted. |
| 6 · Review every question | Provide **All**, **Correct**, **Incorrect**, **Skipped**, **Used hints**, **Coach opened** and **Bookmarked** views. Each row shows original choice and first-pass status. Offer **Reattempt before seeing the solution** with the key collapsed. A separate **Show solution** action displays the key, reasoning, concept links and distractor feedback. |
| 7 · Reattempt and learn | From any row, including correct or skipped items, retry the same question unaided, reveal hints one at a time or open Coach. Show the original and subsequent attempts side by side with the help used. A retry never overwrites a score or becomes fresh mastery evidence. Offer a genuinely unseen transfer item separately. |
| 8 · Apply the review | End with covered topics, source breakdown, assisted and revealed counts, repeated errors with evidence, a revision map and suggested next tasks. Save the selection so tomorrow’s practice can request fresh families under the same filters. |

**Reporting example.** A five-question practice set ends with two correct unaided, one correct after Hint 2, one wrong unaided and one blank. Display 3 correct, 1 wrong, 1 blank, and 2/3 first-pass accuracy on unaided answered practice questions. The hinted success is visible. If the learner reattempts the wrong question correctly after opening Coach, review shows both outcomes. First-pass practice statistics stay fixed. Independent mastery continues to use the qualifying test and delayed-check rules in §10.

### 8.2 On-demand mini tests and five difficulty levels

From any selection, **Create mini test** opens the same scope and inventory preview. Offer **5, 10 or 15 questions** and a custom count within available stock. The learner can choose one difficulty for the entire test or a whole-number mix, a timed or untimed sitting, source choice and whether to include integrated items. A five-question quiz is a custom learning test and carries its own maximum marks. For a timed test, display the chosen duration before start. Do not infer a mandatory per-item time from the difficulty label.

| Difficulty shown to the student | Editorial definition | Example demand |
| --- | --- | --- |
| Direct | Recognise or recall one in-scope fact, definition or relationship. | Identify the unit of electrical resistance. |
| Easy | Apply one familiar idea with explicit data and little interpretation. | Find resistance from a stated voltage and current. |
| Medium | Choose the method, combine straightforward steps or interpret a table, diagram or exception. | Infer resistance from two readings when the meter has a constant offset. |
| Hard | Coordinate multiple relevant ideas or change representation under plausible distractors. | Separate internal from external voltage drops using a circuit and a load graph. |
| Very Hard | Resolve a demanding, multi-step inference or discriminate between plausible models under stated conditions, within the adopted syllabus. | Decide which circuit model fits two load measurements and a limiting case. |

These are product difficulty labels, not official NTA item grades. Store the reviewer’s basis and any available calibration evidence as in §7. Difficulty and integration are separate fields. A difficult single-concept item and an easy two-concept item are both valid.

**Example request.** Build a 10-question test with 2 Direct, 2 Easy, 3 Medium, 2 Hard and 1 Very Hard item. Request two integrated items *within* those ten. Show the actual count by difficulty and source before start. If no eligible Very Hard family exists, show “1 requested, 0 available” and ask the learner to revise the blueprint. During the test, defer feedback, hints and Coach. After submission, unlock every §8.1 review action. A fresh first-pass score remains available after any number of guided reattempts.

### 8.3 Interleaving topics and integrating concepts

A student selecting multiple topics or a whole subject should see both **questions from different areas** and **questions that require connecting ideas**, wherever eligible stock supports them.

| Question mix | Construction rule | Worked selection example |
| --- | --- | --- |
| Interleaved single-topic questions | Alternate or distribute eligible items across the selected branches. Preview actual coverage. When there are more branches than slots, identify which are sampled and allow a larger set. | Five selected chapters and a three-item quiz can sample at most three single-topic branches. List the sampled branches. |
| Integrated questions | At least two selected objectives are necessary to solve one question. The editor identifies the inference that uses each. Count the item once in the set and once in its scoring subject, with all genuinely required concepts shown in review. | A Physics item gives a voltmeter observation series. It needs both the current–voltage relation and interpretation of instrument offset. |
| Multiple subjects | Include questions across the chosen subjects. Allow cross-subject integration if it is scientifically meaningful and reviewed. A set can also combine valid within-subject integrated questions with separate items from another subject. | Chemistry stoichiometry can supply amount for Physics ideal-gas reasoning. A circuit question and an unrelated Botany question belong to distinct branches. |

**Default.** When multiple distinct topics are selected or the scope is a whole subject, preselect **Include integrated questions**, proposing at least one eligible integrated item within the requested total. Also show branch coverage. A learner can adjust the count or choose a pure single-topic drill. In a one-item set, show whether the proposed question is integrated and which branches it covers. If no genuine combination exists, explain the shortfall and offer an interleaved set or broader topic choices for explicit acceptance. Full mocks and faithful historical replays continue to follow their own blueprints.

## 9. Scoring, final keys and disputes

**Ordinary score.** For ordinary single-key items under the 2026 profile, score = 4 × correct − incorrect. Report blanks, negative deductions and raw score even if the total is negative. Three figures answer different questions: attempt rate = answered / available, independent accuracy = qualifying correct / qualifying answered, and exam score = marks on the submitted responses under the frozen rules. Seen questions can count towards the paper score while being excluded from independent evidence.

| Key state or response | Behaviour under the 2026 profile |
| --- | --- |
| One accepted answer | +4 for that single response, −1 for an incorrect option and 0 for blank. |
| More than one, but fewer than all options accepted in the final key | A learner marking any one accepted option receives +4. Other single choices follow the ordinary incorrect rule. A blank stays 0. |
| All options accepted | Every learner who attempted the item receives +4. An unanswered item receives 0. |
| No correct option, defective or dropped item under the bulletin’s provision | All candidates who appeared receive +4, including those who left it blank. |
| Provisional key, missing booklet mapping, disputed scan or subsequent revised-final key | Label the result with its state. On a published revision, show original and revised totals, date, authority and affected items. Never convert an award on a defective item into conceptual mastery. |

These are separate real-world cases. For example, the **2025 final key, booklet 45, Q40**, lists options 1 and 2. This supports an audit of official multi-key treatment. It supplies no evidence about the stem wording or topic if the matching paper is unavailable. [NTA 2026 marking exceptions, printed p. 21](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf#page=26) · [NTA 2025 final key, booklet 45](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2025/06/2025061450.pdf#page=1)

**Example result from an original full mock.** Each row reconciles to the count and marks on the cover. The learner attempted 165/180 and answered 141/165 correctly. The 24 wrong answers deducted 24 marks. A missed correct answer can represent a larger opportunity than its negative deduction. Changing a wrong response to a right one changes the raw score by five marks. Show any such scenario as hypothetical.

| Subject | Correct | Wrong | Blank | Marks |
| --- | ---: | ---: | ---: | ---: |
| Physics | 32 | 8 | 5 | 120/180 |
| Chemistry | 35 | 7 | 3 | 133/180 |
| Biology | 74 | 9 | 7 | 287/360 |
| **Total** | **141** | **24** | **15** | **540/720** |

**Challenges.** “My response was read incorrectly” opens the recorded response and scan for verification. “The key or wording is wrong” opens an academic dispute with the exact item version and the learner’s reasoning. A reviewer can confirm, correct, accept an alternative or retire an original. Keep the old result, revised result and change reason visible. A model cannot overrule an official key. An editor’s academic disagreement can be annotated without changing historical official scoring.

## 10. Mastery, delayed recall and the parent’s weekly decisions

Track evidence at objective level. Preserve the family’s 0–6 progression, with performance descriptions the learner can understand. Level 0 means no observation. Level 1 means introduced. Level 2 requires successful guided work or a qualifying independent correct response. A solution reveal before the answer demonstrates exposure. It does not demonstrate understanding.

| Evidence level | Proposed product rule |
| --- | --- |
| 3 · Independent direct recall | Two first-seen, unassisted correct answers from distinct direct families. |
| 4 · Independent application | Level 3 plus two further distinct qualifying application families. |
| 5 · Transfer | Level 4 plus two distinct qualifying tasks requiring a new representation, unfamiliar context or a genuine combination of objectives. For a factual objective use a documented distinction, classification or application where appropriate. If transfer is academically inapplicable, show the applicable evidence and exempt the level with a reviewer reason. |
| 6 · Retained | Applicable earlier evidence plus two distinct correct unassisted application/recall tasks at a delayed checkpoint at least 14 local calendar days from introduction. Select the type approved for the objective. Store the date and actual delay. |

Independent evidence requires the first committed answer on a previously unseen family in an unassisted test or independent delayed check. A first wrong answer remains an observation after a successful retry. Record guessing as self-report. v2.3 §15.5 defines the confidence tag and its effect on evidence. Let the parent inspect response, family, date, hint level and test conditions. Keep the highest evidenced level, latest delayed result and current review status as separate facts. A weak recent check can trigger action even when past performance was strong.

**Retention through two school years.** Anchor day 1, 3, 7 and 14 reviews to the first completed introduction, using Asia/Kolkata study dates. At each checkpoint offer two fresh short questions before revealing answers. Suggest day 30, 60 and 90 mixed retrieval for previously retained material and revisit it during subsequent part/full mocks. Long-term intervals are changeable product defaults. A delayed task completed late records its actual delay. A repeated or already revealed family is still useful practice, with its evidence labelled accordingly. If inventory is exhausted, show the shortage. Following a miss, offer a short prerequisite repair and schedule a fresh follow-up. Do not mark several overdue checkpoints completed by one sitting.

**Parent view.** Show coverage of all official objectives by subject and grade, introduced versus independent versus retained, upcoming and overdue reviews, first-seen accuracy with denominator, pre-answer hint use, numerical/diagram accuracy, omitted items, raw marks, negative marks and pacing where actually observed. Compare up to three recent comparable mocks by date, raw score, score range, subject totals, form profile and exposure. Separate manually entered coaching totals, board marks and repeated papers. A subject with zero attempts displays “No observations yet”. Samples below five are marked small.

**v2.3 parent view additions.** Repeated-mistake flags with links to the three attempts (§15.3), parked objectives that need a person or another resource (§15.4), confidence calibration and pacing from observed data only (§15.5–15.6), study patterns such as load and days studied (§15.10), and the language and level settings. The learner has their own dashboard in §15.17.

**Example weekly note.** “On Saturday you got 8/10 first-seen current-electricity questions right. On Sunday you got 3/6 right on older circuits and left two more blank. Two errors involved terminal voltage under load. On Tuesday, draw the two voltage drops from memory and try one new circuit. On Thursday, try a timed four-question mixed set. The recent paper session had no per-item timings, so we cannot yet tell whether speed contributed.” Each factual sentence must open the supporting attempt or report.

**Readiness discussion.** A parent can choose a personal score goal and see how often it was met on comparable, uninterrupted, fresh full mocks. Report recent range and the number of qualifying papers. Show “insufficient evidence” if only a single full mock, old-profile replays or repeated items are available. Explain score variation using actual evidence where available. Avoid converting household results into a national percentile, rank prediction, a JIPMER cutoff or an admission guarantee.

## 11. Academic operations, privacy and accessibility

### Autonomous course production

At installation, start a resumable course build from the source register in §14. Discover admissible editions and corrections, reconcile each official statement, design the learning sequence and produce original lessons, worked examples, meaningful mixed questions, misconception-based distractors, hints, Coach derivations, diagrams, interactive scenes, mind maps and printable quick revision. Produce mini tests, full-length practice and delayed checks from distinct eligible families. Publish ready objectives incrementally. Continue across all three subjects and both classes even when one source, question, or diagram is unresolved. Personal uploads and learner test answers are voluntary learning activities. The owner supplies no materials, prompts per chapter, workflow approvals or reviewer roster.

Agents work from the pinned edition and year with English, Asia/Kolkata, a full XI/XII catalogue and a reversible XI foundations start. Use the §4 default study plan with its assumptions visible. Start school progress as unknown. Infer progress only from observed learning events and accept optional overrides later. External processing of learner data stays off by default. Public curriculum production can use the deployment’s configured provider and spending allowance independently.

| Publication decision | Evidence and learner effect |
| --- | --- |
| Publish for AI-checked study and formative assessment | Archive the source locator, generation and blind-solve receipts, objective mapping, duplicate-family check, answer validation, independent factual or numerical check and use permissions. Reject ambiguity or conflicting sources. Serve AI-checked lessons, hints, tests and full-length papers with the method of checking and estimated difficulty visible. |
| Award the academically reviewed, reference-calibrated, or verified historical label | Apply the existing evidence requirements of §§6–7 to the exact revision. Record a real reviewer only if a real person reviewed it. An original cannot become a PYQ by similarity. Keep AI-checked practice marks and delayed progress separate from certified readiness and strict mastery claims. |
| Withhold and keep building | Attach a reason, retry eligible sources or regenerate a fresh original within a bounded budget. Continue other objectives. Show a source link or bibliographic reference where permitted. Show missing PYQs as missing. Count all gaps against the correct denominator. |

Uncontested official profile updates can be activated for future work once source identity, scope reconciliation and deterministic scoring fixtures pass the adoption policy. Conflicting interpretations stay staged until an authoritative correction or qualified adjudication. Existing sittings keep their original versions.

The following owners apply to the additional academic certification route and optional household choices. They are not prerequisites for autonomous course construction.

| Owner | Decision and evidence |
| --- | --- |
| Curriculum lead | Approves the annual source register and every unit/statement mapping. Reconciles school-only, supporting, examined and retired objectives, including official corrections. |
| Subject author and independent reviewer | Author writes the lesson/item, solution and distractors. Independent reviewer solves it from student-visible information only, then checks the key, assumptions, scope, diagram, language and legitimate alternatives. A disagreement goes to a second qualified decision-maker. |
| Assessment editor | Verifies family deduplication, reference corpus, form-level calibration, key and timing, print legibility, permissions and rights-cleared stock. Signs off the exact immutable form version. |
| Learner and parent | Choose timetable, language, goals and optional uploads. View evidence, correct misread responses through the documented process and report disputed items. |
| Product owner | Approves the educational defaults, family reporting and criteria for “complete”, “verified” and “calibrated”. Publishes unresolved issues and affected student-facing claims. |

**Publication and correction.** Content moves through draft → independently solved and reviewed → approved → published → corrected or retired. Keep source, reviewers, dates, rights and affected learners for each version. A suspected wrong key or material ambiguity removes an original from new scored forms pending review. The subject lead rechecks it, affected learners get a correction note and scoring/evidence are recalculated with an audit trail. Preserve what the learner saw on the day. Publish a source-change log when NMC or NTA adds, removes or narrows scope. Newly added objectives appear as pending. Retired topics can remain in a labelled historical view.

**Accessibility and data.** Students must be able to navigate by keyboard, enlarge text, read diagrams via an equivalent description, distinguish options without colour, and print in greyscale. Narration needs a transcript. An alternative description must convey the same evidence as the image while withholding the key. Store the minimum family information, use a nickname and protect parent/reviewer controls. Parent-enabled external processing identifies what leaves the device. Offer typed entry, export and deletion. Use the previous household default of 24-hour original-image expiry for doubt uploads. An OMR evidence image has a separate, clearly disclosed retention choice for a pending read dispute. Never include one learner’s private coaching paper or marked sheet in another learner’s bank. v2.3 §15.11 adds first-run consent switches, an off-host backup gate and spend reservations.

## 12. Original sample questions for academic review

Under v2.3 each numerical sample below is a fixture for the **E** class (§15.1): its key must be reproducible by an `EvaluatorSpec` before it enters scored stock. The ten samples are review aids and carry no audit status until a person audits them.

These **ten original exemplars** make the product standard inspectable. They cover each grade and learning stream. They illustrate scope, question form and distractor quality. They have no claim to past-paper provenance or empirically measured difficulty. Student mode shows only the stem and choices. The review notes appear after submission. Since this document reveals the keys, these families are unsuitable as unseen checks for anyone who has read them.

### Q1 · Class XI Physics · PHY02 · Reading a motion graph

A velocity–time graph is a straight line from −2 m/s at 0 s to +4 m/s at 3 s. What **distance** does the particle travel in these 3 s?

1. 3 m
2. 5 m
3. 6 m
4. 9 m

**Key 2.** Velocity changes sign at 1 s. The magnitudes of the two triangular areas are 1 m and 4 m. Distance is 5 m. Option 1 gives signed displacement. Option 3 treats the final triangle as spanning the whole interval. Option 4 takes the average of the two endpoint speeds without accounting for the zero crossing.

### Q2 · Class XII Physics · PHY11 · Capacitors and energy

A capacitor of capacitance C carries charge Q. It is disconnected from its source and connected across an identical uncharged capacitor through a resistor. After equilibrium, how much energy has been dissipated in the resistor?

1. 0
2. Q²/(2C)
3. Q²/(4C)
4. Q²/C

**Key 3.** Charge divides equally. Initial energy is Q²/(2C), and the final total is twice (Q/2)²/(2C) = Q²/(4C). The difference is Q²/(4C). Option 1 assumes conservation of stored electrostatic energy. Option 2 dissipates all initial energy. Option 4 exceeds it.

### Q3 · Class XI Chemistry · CHE06 · Paired statements

A reversible gas reaction is exothermic in the forward direction and is initially at equilibrium. **Statement I:** adding a catalyst at constant temperature changes the equilibrium constant. **Statement II:** lowering the temperature increases the equilibrium constant for the forward reaction. Which choice is correct?

1. Both statements are true.
2. Only statement I is true.
3. Neither statement is true.
4. Only statement II is true.

**Key 4.** A catalyst speeds approach to equilibrium in both directions. At a fixed temperature it leaves the equilibrium constant unchanged. Cooling favours the exothermic direction and increases its equilibrium constant. Options 1 and 2 misstate the catalyst effect. Option 3 also rejects the temperature effect.

### Q4 · Class XII Chemistry · CHE07 · Electrochemical reasoning

At 298 K a cell reaction transfers two electrons. The reaction quotient increases by a factor of 100 while the standard emf stays fixed. Use E = E° − (0.0592 V/n) log₁₀ Q. How does the cell emf change?

1. It decreases by 0.0592 V.
2. It decreases by 0.0296 V.
3. It increases by 0.0592 V.
4. It stays constant.

**Key 1.** The logarithm increases by 2. With n = 2 the change is −0.0592 V. Option 2 misses the change of two log units, option 3 reverses the sign, and option 4 confuses standard emf with the emf under the stated conditions.

### Q5 · Class XI Botany · BIO02 · Interpreting anatomical evidence

In an unnamed transverse section, the xylem and phloem lie on alternate radii. The protoxylem lies closer to the periphery than the metaxylem. Which description fits both observations?

1. Conjoint bundles with endarch xylem
2. Radial bundles with endarch xylem
3. Radial bundles with exarch xylem
4. Conjoint bundles with exarch xylem

**Key 3.** Alternating radii identify the radial arrangement. Peripheral protoxylem identifies an exarch pattern. Option 2 fits only the first observation, option 4 fits only the second and option 1 fits neither. A labelled diagram version must preserve the evidence without printing either answer term.

### Q6 · Class XII Botany · BIO06/BIO07 · Flowering-plant reproduction

An AA plant is the female parent in a cross with an aa plant. Assume a typical angiosperm embryo sac with two maternal polar nuclei. Which pair gives the embryo genotype followed by the primary endosperm genotype?

1. Aa and Aaa
2. Aa and AAa
3. AA and AAa
4. aa and Aaa

**Key 2.** Egg A and sperm a give Aa. Two maternal A copies and the other paternal a give AAa in the primary endosperm. Option 1 reverses the maternal/paternal dosage. Options 3 and 4 also assign the embryo an impossible genotype for this cross.

### Q7 · Class XI Zoology · BIO05 · Cardiac cycle

During ventricular ejection in a normal cardiac cycle, which valve state allows blood to enter the aorta and pulmonary artery while preventing its return to the atria?

1. Atrioventricular open, semilunar open
2. Atrioventricular open, semilunar closed
3. Atrioventricular closed, semilunar closed
4. Atrioventricular closed, semilunar open

**Key 4.** Ejection requires open semilunar valves. Closed atrioventricular valves prevent backflow into the atria. Option 2 describes a filling configuration. Option 3 corresponds to an isovolumetric interval. Option 1 fails the backflow condition.

### Q8 · Class XII Zoology · BIO07 · Conditional inheritance

An unaffected father and a carrier mother have a child. Consider a fully penetrant X-linked recessive trait, with no new mutation. **Given that the child is a son**, what is the probability that he shows the trait?

1. 1/2
2. 1/4
3. 3/4
4. 0

**Key 1.** A son receives the father’s Y and one maternal X. The carrier mother transmits the affected allele with probability 1/2. Option 2 incorrectly counts the probability of being a son a second time. Option 3 would require a different inheritance model. Option 4 incorrectly relies on the father’s unaffected X.

### Q9 · Cross-year Physics practical · PHY12/PHY20 · Observation table

The current through an ohmic resistor is measured accurately. A voltmeter across it has a constant zero offset. Its readings are as follows.

| Current (mA) | Recorded voltage (V) |
| ---: | ---: |
| 0.50 | 0.40 |
| 1.00 | 0.70 |
| 1.50 | 1.00 |

Which pair gives the resistance and the voltmeter reading at zero current?

1. 700 Ω and 0 V
2. 600 Ω and −0.10 V
3. 0.60 Ω and +0.10 V
4. 600 Ω and +0.10 V

**Key 4.** The slope is 0.30 V / 0.00050 A = 600 Ω. Substitution in the middle row gives an intercept of +0.10 V. Option 1 assumes the line passes through the origin. Option 2 reverses the offset. Option 3 fails to convert milliamperes to amperes. The same figure may be presented as a plot if the tick marks preserve the stated precision.

### Q10 · Class XII inorganic Chemistry · CHE12 · Match the lists

Match each complex with the pair **(metal oxidation state, coordination number)**. In this question en is neutral bidentate ethane-1,2-diamine.

| Complex | Candidate pair |
| --- | --- |
| A. [Ag(NH₃)₂]⁺ | I. (+2, 6) |
| B. [Co(en)₃]³⁺ | II. (+1, 2) |
| C. [NiCl₄]²⁻ | III. (+3, 6) |
| D. [Fe(CN)₆]⁴⁻ | IV. (+2, 4) |

1. A–II, B–III, C–IV, D–I
2. A–II, B–I, C–IV, D–III
3. A–IV, B–III, C–II, D–I
4. A–II, B–III, C–I, D–IV

**Key 1.** Neutral ammonia leaves silver at +1 with two donor atoms. Three neutral en ligands supply six donors to cobalt(III). Four chlorides give nickel(II) with four donors. Six cyanide ligands give iron(II) with six donors. Option 2 exchanges oxidation states between six-coordinate complexes. Option 3 exchanges silver and nickel. Option 4 exchanges the coordination numbers of the two +2 metals.

## 13. Acceptance criteria for product and academic sign-off

The following can be evaluated through a paper prototype, sample content, a worked report or a future product demonstration. They are requirements for sign-off. Their inclusion here does not certify that a bank, a working application or a calibrated mock series already exists.

| ID | Review scenario | Evidence required to pass |
| --- | --- | --- |
| AC01 · Full scope | Reconcile the adopted syllabus with the curriculum register. | Exactly 20 Physics, 20 Chemistry and 10 Biology units, and every notified subcomponent accounted for at statement level. Unresolved mappings are visible. |
| AC02 · Both school years | Browse XI, XII, both and a topic taught in different terms at two schools. | Both sequences reach the same exam objective, with correct textbook edition and no double-counting of a shared unit. |
| AC03 · Partial mastery | Introduce meiosis but leave organelles untouched. Complete XI redox before XII electrochemistry. | Report only the studied objectives. Neither broad unit is marked complete. |
| AC04 · Practical content | Sample all Physics experimental entries and the Chemistry practical groups. | Reviewers can locate their observation-based questions, source boundaries and permitted depth. |
| AC05 · Official correction | Inspect the BIO02 animal entry and the signed-off criteria. | Both the insect and frog are included with the NTA clarification attached. |
| AC06 · Complete learning loop | Study an XI chapter, use Hint 3, finish the problem, take an unseen check and return two weeks later. | Guided, first-seen and delayed results are separately traceable to dated families. |
| AC07 · Doubt handling | Submit a question with an unclear exponent, followed by the learner’s own solution. | Tutor asks for confirmation, then identifies the first unsupported step. No false source label or mastery credit appears. |
| AC08 · Authentic PYQ | Present one original item falsely labelled PYQ, one mismatched booklet key and one documented historical item. | Only the documented, rights-cleared item is eligible for authenticated replay. A syllabus change affects current eligibility separately. |
| AC09 · Official versus custom | Assemble a mixed XI/XII 2026-profile mock and a custom 50-question drill. | The first uses 45/45/90, 720 marks and 180 minutes, with no optional block. The second shows its own blueprint and score maximum. |
| AC10 · Benchmarked paper | Inspect a paper claiming exam likeness. | Corpus manifest, item locators, author/reviewer roles, form comparison, scope and caveats exist. A single historical paper produces no chapter-frequency forecast. |
| AC11 · Sealed inventory | Promise six fresh forms after a learner has already seen part of the bank. | Show six actual disjoint eligible forms and the required subject counts, or reduce displayed availability. A reordered translation cannot restore freshness. |
| AC12 · Shortage | Request ten verified PYQs when six are eligible, or quotas that cannot be jointly satisfied. | Display the deficit or incompatible combination. No test begins until a feasible change is chosen. |
| AC13 · Paper transfer | Use a practice booklet, skip a row, upload a skewed sheet, and then try a different form code. | Code mismatch is detected. Ambiguous rows are reconciled against the sheet with the key hidden. Actual marks and intended answers remain distinguishable. |
| AC14 · Timing and feedback | Open tutor during a mock, refresh mid-sitting and return after deadline. | The original deadline holds, help remains locked and the terminal score is issued once. Digital timing claims match the observations available. |
| AC15 · Score reconciliation | Score the §9 full mock and a short paper with one correct, two wrong and one blank. | Totals are 540/720 and 2/16 respectively. With two wrong and the rest blank, −2 is preserved. |
| AC16 · Exceptional key | Test an accepted pair, all options accepted, a dropped item, an unanswered item and a revised final key. | Each follows §9 with a reproducible audit. Blanket awards do not promote mastery. Provisional and revised scores carry their own dates. |
| AC17 · Retention queue | Introduce an objective on 2 January IST and complete the last checkpoint on 18 January. | Initial due dates are 3, 5, 9 and 16 January. The final attempt records 16 days elapsed and two days overdue. Reopening it creates no extra credit. |
| AC18 · Family action | Compare two eligible weeks each showing 8/10 fresh and 5/10 cumulative correct. Repeat with only four cumulative responses in one week. | First case offers 156/84 minutes from a 240-minute week, with family acceptance. Second case displays insufficient evidence for that proposal. |
| AC19 · Honest analytics | Read a parent report for one coached paper, one seen replay and one fresh mock. | Source, exposure, conditions, skipped items and denominators are visible. No national rank or invented response time is displayed. |
| AC20 · Accessibility | Complete a graphical item with a keyboard/text equivalent and print a full form in greyscale. | Essential information and answer choices match, no option is leaked and no figure or OMR row is clipped. |
| AC21 · Year transition | A new notice revises an objective, duration or marking rule. | Academic owner records the difference, impact and effective year. New forms use the adopted version. Earlier papers replay with their original rules. |
| AC22 · Household control | Correct a misread OMR row, export progress and delete a learner’s private upload. | Authorised roles can act, changes preserve the appropriate audit record, and private material never appears in another learner’s course. |
| AC23 · Evidence labels | Review all ten original examples, a provisional key and an uncalibrated draft form. | Examples are labelled original, official keys retain their actual status, and unmeasured difficulty or timing is labelled estimated. |
| AC24 · End-to-end two-year readiness | Start in XI, enter XII with unfinished XI topics, complete mixed revision and sit a strict full mock. | The family can identify one retained XI concept, one new XII gap, one time/transfer issue and the next concrete study action using visible evidence. |

Cases AC36–AC57 and AG07–AG08 for v2.3 are in §15.13.

**Additional student-workflow acceptance cases for v2.1**

| ID | Review scenario | Evidence required to pass |
| --- | --- | --- |
| AC25 · Hierarchical selection | Select two subjects, one whole chapter, two topics in another chapter and a shared Biology objective via two paths. Remove one child, then open Learn, Practice and PYQs. | The preview shows the exact union once, partially selected parents and no unrelated branches. All three activities retain the same scope. Removing all choices prompts a new selection. |
| AC26 · Detailed learning pack | Open one topic, then two chapters, then an entire subject. Navigate a map node to a lesson, revision and related MCQs. | Every selected topic has a detailed explanation, worked examples, an interactive or annotated visual, a topic map and quick revision. Broad selections add a navigable combined map and indexed revision pack. |
| AC27 · Visual prediction | Run the capacitor lesson with narration, then use only the keyboard and transcript. Change one physical condition before reveal. | The visual, explanation and nonvisual equivalent update consistently. Pause, step, replay and the learner’s prediction are available. |
| AC28 · Solve or Coach | Work §12 Q9 in Solve unaided, with progressive hints, and with Coach first in separate fixtures. | Each hint reveals only its own level. Coach yields the method, 600 Ω, +0.10 V, verification, distractor explanations, takeaway and transfer. The three histories are distinguishable. |
| AC29 · Verified PYQ tutoring | Select a topic/year with an eligible verified PYQ, then try one with zero verified stock. | The eligible question supports answer selection, three hints, Coach and post-submit retry with provenance visible. The empty case offers an explicit filter or source change. |
| AC30 · Practice and retries | Generate five items, commit two unaided correct, one hinted correct and one wrong, leave one blank and submit. Reattempt the wrong item with Coach. | First pass shows 3 correct, 1 wrong, 1 blank and 2/3 unaided answered accuracy. Every row can be reopened. Subsequent results and hints appear beside the original. |
| AC31 · Mini-test blueprint | Request the §8.2 ten-item mix, then remove the only eligible Very Hard family. | The feasible set contains exactly the requested counts. A shortage blocks start and identifies the missing level. Help is available in post-test review. |
| AC32 · Genuine mixed concepts | Choose two related topics, an entire subject, and two unrelated topics in separate runs. | The first two configurations offer integration where inventory supports it. A reviewed item identifies its two necessary steps. For unrelated topics, accept an explicit interleaved alternative without falsely tagging a question as integrated. |
| AC33 · Whole-paper upload | Upload a multipage paper with a shared diagram, repeated question number in a new section, a duplicate page and an unclear exponent. | The student can verify questions against the page, correct the exponent, solve confirmed items meanwhile, and obtain a numbered solved PDF with derivations and honest status counts. |
| AC34 · End-of-paper learning | Open the summary of a completed uploaded paper with and without submitted student answers. Run a 180-question paper through the same workflow. | Each solution links to concepts, a method and a combined map or outline. The complete export contains all 180 question entries once. Personal accuracy appears only where learner responses were supplied. |
| AC35 · Generate from scope and review without spoilers | Open Practice from a named multi-topic selection, generate one MCQ, then generate and finish a set. Choose a previously skipped item for reattempt before revealing its key. | The MCQ has four selectable choices. A checked answer is committed once. The saved scope survives both runs. The skipped item reopens with a hidden key and can be attempted with hints or Coach. |

### Product decisions to review before implementation planning

| Decision | Proposed position | Who should validate it |
| --- | --- | --- |
| Scope and source baseline | All 50 units and every notified statement in the 2026 planning profile, plus an annual update and historical replay policy. | Curriculum lead and subject reviewers |
| Family fit | English-first, XI/XII school sequencing, strong Saturday fresh learning and protected Sunday cumulative work. Revisit time shares from measured results. | Learner and parent |
| Fidelity and inventory | Six disjoint full-form reserves, recent authenticated reference corpus where available, individual human review and form-level calibration thresholds in §7. | Assessment editor and subject leads |
| Success criteria | Full curriculum availability, accurate marking including exceptions, demonstrably fresh items, and parent reports that support a specific learning decision. | Product owner and family |
| Evidence still required | Rights and matched final keys for any hosted PYQs, statement-by-statement sign-off, actual form and question calibration, family trial observations and official 2028 rules when published. | Named academic/content owners at product review |

### Acceptance for autonomous operation

| Case | Pass condition |
| --- | --- |
| AG01 · Empty installation | Given an authorised model endpoint, a public-source policy and network access, start with zero owner files or questionnaires. Automatically retrieve a dated authority record, populate the default plan and build a usable XI and XII lesson packet. All three subjects enter the persistent work queue. Record coverage against the adopted register. |
| AG02 · Honest publication | A grounded original passes into labelled practice. A deliberately ambiguous key and an unsupported biological assertion are quarantined. A generated PYQ request and missing reproduction rights cannot produce a verified PYQ. Certified counters exclude automatically checked stock. |
| AG03 · Interruption and recovery | Disconnect mid-run, reconnect with the last event cursor, and kill the worker after one item is written. The client recovers the final status once and exactly one item revision is published. |
| AG04 · Provider portability | Exercise the same typed contract with GPT, Claude and Gemini adapters using recorded fixtures, and record a separate live capability result per authorised endpoint. Budget expiry or lack of credentials leaves cached lessons usable and an honest queue status. |
| AG05 · Learner privacy and exam integrity | Strict exam and Try-it-first views reveal no key through stream, render state, tool events or an old run. A revoked upload stays out of subsequent provider calls, reconnects and output. |
| AG06 · Continuous coverage | A changed source, temporarily unavailable chapter and exhausted generation budget are surfaced per objective. Unrelated work continues and the scheduler resumes eligible jobs when conditions clear. Six available fresh forms require six actual valid, disjoint allocations in the indicated evidence tier. |

## 14. Primary sources and verification record

Sources checked on **23 December 2026**. Each source below supports a different claim. An official answer key can settle a recorded option, while an official paper is needed to inspect the wording, figure and response order. The school curriculum supports study sequencing. Only the applicable NEET syllabus determines exam scope.

| Ref | Primary record and locator | Use |
| --- | --- | --- |
| S01 | [UGMEB/NMC NEET (UG) 2026 syllabus via NTA](https://neet.nta.nic.in/document/syllabus-for-neet-ug-2026-examination/) and [full annexure](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/01/202601081066816297.pdf) | Source units and their boundaries. Physics begins at PDF p. 4, Chemistry p. 9 and Biology p. 15. |
| S02 | [NTA NEET (UG) 2026 information bulletin](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2026/02/202602231394640855.pdf) | Printed pp. 21–22 for structure, score, mode, time and medium. Appendix III FAQ for the Biology clarification. Chapter 16 for content terms. |
| S03 | [NTA January 2025 clarification](https://nta.ac.in/Download/Notice/Notice_20250125132355.pdf) | Historical change from optional Section B to the 180-compulsory-item format. |
| S04 | [NTA NEET question-paper archive](https://neet.nta.nic.in/archive/) and [2020 English E1 booklet](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2022/02/2022021555.pdf) | Authentic archive and booklet identity. |
| S05 | [NTA-hosted English E1 booklet with historical sections](https://nta.ac.in/Download/ExamPaper/Paper_20231108004734.pdf) | Item-level observations in §6.2. Document identity and locator matter because booklet codes recur. |
| S06 | [NTA 2025 final keys](https://cdnbbsr.s3waas.gov.in/s37bc1ec1d9c3426357e69acd5bf320061/uploads/2025/06/2025061450.pdf) and [NTA 2026 re-examination final keys](https://neet.nta.nic.in/final-answer-keys-for-neet-ug-2026-re-examination/) | Real multi-key example and session-specific provenance. |
| S07 | [NTA notice on recorded OMR responses and provisional keys](https://nta.ac.in/Download/Notice/Notice_20250603142956.pdf) | Distinction between a challenge to the captured response and a challenge to the answer key. |
| S08 | [NCERT textbook service](https://www.ncert.nic.in/textbook.php), [CBSE Physics XI/XII](https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Physics_SecP2_2026-27.pdf), [CBSE Chemistry XI/XII](https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Chemistry_SecP2_2026-27.pdf) and [CBSE Biology XI/XII](https://cbseacademic.nic.in/web_material/CurriculumMain27/SecPart2/Biology_SecP2_2026-27.pdf) | Book references, usage terms and school sequencing. Record the actual school edition at onboarding. |

**v2.3 source additions.** The wellbeing helpline table (for example Tele-MANAS) and any NCERT text usage terms are not covered by S01–S08. Each is a separate record that the build must verify and date at release (§15.10, §15.1 `usage_basis`). A Hindi glossary is a backlog record (B01). Until then the product shows them as unverified.

**Review status.** This is a full-course product specification grounded in published documents. Its proposed educational thresholds, question examples and bank-capacity targets are ready for academic and family review. It makes no claim that 2028 rules have been confirmed, official questions have been licensed, a full bank has been authored, or its difficulty has been measured on a representative cohort.

## 15. v2.3 additions: verified teaching, mistake intelligence and sustainable study

v2.3 keeps every v2.2 evidence label, scoring rule and acceptance case (AC01–AC35, AG01–AG06). It adds the capabilities a strong tutor needs and v2.2 left thin: independent verification of science content, a diagnosis of *why* an answer was wrong, a teaching loop that changes strategy until the learner can solve a fresh question, calibrated confidence, marks-aware decisions, adaptive retention, a verified visual library, Hindi/Hinglish explanations, wellbeing defaults and an honest, staged route to scale. None of these features creates a new claim. Each one writes observations into the existing evidence model (§10) and carries a visible label. Sections 15.15 to 15.17 add the fast-solving registry, the navigation and learning screen, and the learner dashboard that the original brief required.

**Terms used below.** *Hypothesis* is a possible cause the system has inferred and the learner has not confirmed. *Probe* is one short question that tests a hypothesis. *Strategy* is one way of explaining (plain, real-life, interactive, analogy, foundations). *Check* is a fresh question that tests whether a strategy worked. *Verification class* is how a fact or answer was independently checked: **E** executable, **S** source-grounded, **H** human.

### 15.1 What “verified” means for science content

A model agreeing with itself is not verification. v2.3 requires an independent check of a class that matches the content.

| Content | Required independent check | Examples | If the check is missing |
| --- | --- | --- | --- |
| Numerical Physics and physical Chemistry answers | **E**: a deterministic evaluator recomputes the key from typed givens, checks units and dimensions and confirms that exactly one option lies within tolerance. | 2 kg and 10 N give 5 m/s². A μ·N friction item returns 6 N. A mole item balances before it computes. | Quarantine from scored use. It may appear only inside a lesson as a labelled worked illustration after an **E** check of the example itself. |
| Chemical equations, formulae, charges, molar masses | **E**: parse, atom and charge balance, pinned atomic-mass table. | Redox balancing, stoichiometry, empirical formula. | Quarantine. |
| Organic structures and mechanisms | **E**: structure validity, distinct option identities, functional-group queries and electron-movement steps that conserve valence and charge. | Rank intermediates, name a product, show SN1 versus SN2 arrows. | Quarantine. A reaction outcome that is not a named NCERT-level rule also needs **S**. |
| Qualitative Chemistry (inorganic, trends, exceptions) | **S**: a row in the controlled fact table or a permitted source passage, with qualifier, condition and locator. | A first-member exception, a periodic trend direction. | Quarantine. |
| Biology facts, diagrams, processes | **S**: each tested claim resolves to a controlled fact-table row or a permitted passage, including stage, qualifier and direction. Label sets come from a label registry. | Which structure, which stage, which direction. | Quarantine. |
| Genetics, probabilities, counts, ecology arithmetic | **E**: enumerate the cross or compute the quantity. Chromosome and chromatid counts follow a stage rule table. | Punnett ratios, pedigree probability, energy-flow arithmetic. | Quarantine. |
| Diagrams and scenes | **E**: scene invariants at boundary values plus a text equivalent that states the same relationships. | Charge stays fixed after the battery is disconnected. | Withhold the scene and show text. |
| Any item entering a full-length form or a stronger label | **E** or **S** as above, **and** inclusion in the audit sample of §15.1.2, **and** a blind solve from a different model family when one is permitted. | | Keep it out of full forms. |

**Rules.**

1. No scored original publishes on model agreement alone. At least one **E** or **S** class check must pass, and one blind solve must agree.
2. The evaluator never executes model-written code. Items carry a typed evaluator specification in a restricted expression grammar that the platform parses itself.
3. A same-model blind solve is labelled **I0**. A second model from the same vendor is **I1**. A second vendor is **I2**. The label is stored with the publication receipt and is visible to reviewers.
4. A claim that cannot be traced to **E**, **S** or **H** stays out of scored stock. It may still appear in a lesson only as a plainly labelled study note.
5. The only legitimate route from AI-checked to “academically reviewed” is a real person's recorded review (§6.1, §11). An agent cannot supply it.
6. Every figure of the form “checked” states its class (E, S, H) and independence (I0–I2).

#### 15.1.1 Golden set

Maintain a held-out **golden set** that is used only to evaluate the pipeline and never to teach. The target is at least 150 human-verified items per subject, including organic, inorganic and physical Chemistry, and Botany and Zoology. Until a real teacher has verified items, the system holds a **synthetic oracle set** (numeric families with known answers, genetics crosses, equation-balancing cases, seeded wrong keys, seeded ambiguous stems, seeded unsupported Biology claims). The oracle set can test the executable checks and can show that seeded faults are caught. It cannot validate qualitative science. The dashboard states “human golden coverage: N of 450” until a person has done the work.

#### 15.1.2 Error budget and audit

Treat the wrong-key rate of AI-checked stock as a measured quantity.

| Measure | Proposed threshold, to be validated | Automatic action |
| --- | --- | --- |
| Confirmed wrong or ambiguous key in a random audit of at least 100 published items per subject, reported with its 95% interval | Warn at more than 1 in 100. Pause the subject's AI-checked scored tier at more than 2 in 100 | Stop new scored publications for that subject and tier, keep lessons readable, queue the affected objectives for re-verification |
| Valid learner “report a problem” on an item | Two valid reports on one item | Remove it from new forms pending review |
| Full-length form eligibility | At least 300 audited items per subject, observed error ≤ 1%, and upper 95% bound ≤ 3% | Items outside the audited population do not enter full forms |
| Seeded faults in the oracle set | 100% of seeded numeric and equation faults caught. At least 95% of seeded qualitative faults flagged | Block release of the verifier change |

An audit is a real person solving the item from the student-visible view and then comparing with the key. If no person is available, audit coverage is reported as 0%, items remain **unaudited**, and they are excluded from full forms, from strong mastery claims and from the certified trend. The product works without an auditor but says so.

### 15.2 Mistake intelligence

For every incorrect or skipped answer, store *hypotheses*, not verdicts. Do not conclude the cause from the selected option alone, and never present a hypothesis as a fact.

| Category | Signals the system may use | Assigned automatically? |
| --- | --- | --- |
| A. Conceptual misunderstanding | The selected option is linked to a known misconception. A prerequisite probe fails. The same misconception recurs across families. | As a hypothesis. Confirmed by a probe or recurrence |
| B. Formula confusion | The selected option equals the answer from a wrong-relation error mode (for example F·m instead of F/m). | As a hypothesis with high strength |
| C. Calculation mistake | The selected option equals a slip mode (sign, power of ten, unit conversion, dropped square, arithmetic). Correct setup shown in the learner's work. | As a hypothesis. Strong when the learner's written steps are present |
| D. Misreading the question | A negative stem, an exception, a unit or a condition that the selected option ignores. | Hypothesis from stem features plus the option |
| E. Missing foundational knowledge | Failure on a prerequisite objective's check item. | Only after a probe |
| F. Confusion between similar concepts | The selected option is the right answer to a sibling concept (for example mass and weight, mitosis and meiosis). | Hypothesis from sibling links |
| G. Wrong elimination | The learner marked the correct option as eliminated, or eliminated by an invalid rule. | Only with learner input (elimination marks) |
| H. Recall failure | A factual item answered wrongly, with right answers on the related concept elsewhere. A low-confidence answer. | Hypothesis |
| I. Time pressure | Observed timing, with a pace well below the learner's own typical, in a timed set. | Only with observed timing. Never from a single answer |
| J. Careless mistake | The learner solves it correctly on an immediate untimed retry without help and says they knew it. | Only after that retry or a self-report |

**Flow.**

1. Run deterministic detectors first (misconception links on options, error-mode simulation, stem-feature checks, prerequisite probes already on file). A numeric item's evaluator is rerun with common slips applied. When the learner's chosen value matches a slip mode, that mode becomes a candidate.
2. Ask **at most one** short probe when the leading hypotheses differ in what the learner should do next. Example: “How did you get 20? (I multiplied; I guessed; I ran short of time; I'm not sure)”. The learner can decline or answer “I don't know”. A probe answer confirms or rejects a hypothesis. A decline leaves it a hypothesis.
3. Store hypotheses with strength, evidence and status (`hypothesis`, `confirmed`, `rejected`). Show the strongest one in plain language and say that it is a guess until confirmed.
4. Route the learner to the matching repair: a misconception micro-lesson, a formula-meaning check, a unit drill, a stem-reading drill, a prerequisite lesson, a sibling comparison table, an elimination rehearsal, a recall card, a pacing set, or a slow-down check.
5. Create or update the Mistake Notebook entry (§15.3).

**Worked example (the original “force and mass” question).** A 2 kg body has a 10 N net force. Options: A 2, B 5, C 10, D 20 m/s². The learner picks D. The evaluator reruns the item with slip modes and finds that F×m = 20 matches. The system says, “You picked D. One possibility is that force and mass were multiplied rather than divided. I'm not sure yet. How did you get 20?” The learner answers “I multiplied.” That confirms category B for this item and links it to the misconception “acceleration grows with mass”. The tutor then runs the force → acceleration visual (§15.8), asks the doubling-mass question and schedules a fresh check.

**Tone.** Never write that a question was easy. Say “Let's break this down in smaller steps.” Never imply that the learner is weak or careless. A careless-mistake hypothesis is offered only after a verified correct retry and is phrased as “You may have known this. Let's find what tripped the first attempt.”

### 15.3 Mistake Notebook

A learner-facing, rebuildable view over attempts, hypotheses and help events. Each entry stores:

| Field | Source |
| --- | --- |
| Original question, figure and options | Published item revision (or a confirmed upload crop) |
| Selected answer, first-commit time, help used | First pass record |
| Correct answer and its key status | Key revision (official, supplied, tutor-derived) |
| Subject, unit, chapter, topic, difficulty | Objective mapping and the item's difficulty basis |
| Mistake hypotheses with status | §15.2 |
| Underlying concept and prerequisite | Objective graph |
| Plain explanation, key formula or fact, shortcut when valid | Coach contract |
| Practice items and results | Linked retries and fresh transfers |
| Mastery status | Evidence level for the objective (§10) |
| Next review date | Scheduler |

**Filters.** Subject, unit, chapter, topic, mistake category, status of the hypothesis, difficulty, source (original, PYQ, upload), mastery level, due state and “repeated mistake”.

**Rules.** A retry from the notebook is a new attempt linked to the old one. It never changes the first-pass record. A retry of an already revealed family is practice and does not advance mastery. A fresh family can. A paper uploaded for explanation can place entries into the notebook only when the learner supplied their own answers. An entry cannot be created from a coaching total.

**Repeated mistake.** The same misconception on at least three distinct families, in at least two sessions, creates a repeated-mistake flag that opens the three source attempts. One occurrence is shown as a single observation.

### 15.4 Teach me until I understand

When the learner cannot follow an explanation, change the *strategy* and measure the effect, instead of repeating the same words.

| Strategy | What it is | Rules |
| --- | --- | --- |
| S1 Plain | The simplest accurate explanation in short steps | Starts at the learner's level (§15.4.1) |
| S2 Real-life example | One everyday case that has the same structure | The case must state where it stops matching |
| S3 Interactive | A scene from the verified template library (§15.8) with a prediction first | Falls back to a stepwise diagram when no template exists |
| S4 Analogy or story | A short analogy | Must declare where the analogy breaks. Biology and inorganic facts are never replaced by an analogy |
| S5 Foundations | Break the idea into prerequisite ideas and check each | Used first when a probe shows a prerequisite gap |

**Loop.** (1) Probe the prerequisite when the first wrong answer suggests a gap. (2) Explain with a strategy. (3) Ask one check question on a different family from the question that was missed. (4) If the check passes, ask a second, independent question later in the same session or next day. (5) If it fails, rotate to the next unused strategy. S1 → S2 → S3 → S4 → S5 is the default order. A prerequisite gap jumps to S5. A learner's request (“Show animation”, “Explain more simply”) overrides the default. The same strategy with the same content revision is never repeated back to back.

**What counts as understood.** Two successes on distinct fresh families, one in the loop and one later. A four-option check alone is not enough because a guess passes 25% of the time. Require one of: a correct answer tagged “sure”, a numeric or short-entry answer that is not multiple choice, or a second independent success.

**Gating.** Advanced questions on the objective stay locked until the learner is understood. The learner may override with a note. The override is recorded and the resulting attempts are labelled “opened early”.

**Style preference.** Count which strategies produce passes for each concept type. Show a preference only after at least three attempts with each of two strategies and a difference of at least 30 percentage points. Always label it “so far” and let the learner reset it.

**Exit.** After five strategy attempts without understanding, stop. Park the objective, schedule a prerequisite repair and a later retry, tell the learner kindly that this concept needs another source or a person, and add it to the parent's weekly note as “needs a human teacher or a different resource”. The loop does not run indefinitely.

**Exam lock.** The loop is unavailable during a strict test. It follows the same lock as Coach.

#### 15.4.1 Teaching levels

| Level | Depth | Suggested when |
| --- | --- | --- |
| Beginner | Foundation, everyday example, full visual support | Objective evidence level 0–2, an unresolved prerequisite or a repeated failure |
| Intermediate | Standard depth, applications and worked examples | Level 3–4 |
| Advanced | Extension, mixed concepts, speed and exam strategy | Level 5–6 and stable recent accuracy |

The system suggests a level from observed evidence, accuracy, hints, time and repeated mistakes. The learner may change it at any time. A manual choice persists until the learner changes it. The scope label never changes.

### 15.5 Confidence and calibration

At commit in **Practice only**, offer **sure / unsure / guess**. It is optional but remembered. In every test (mini, chapter, mock or replay) no confidence prompt appears during the sitting, because mini tests defer hints and Coach like strict ones. The learner may mark items for review as in the real paper. After any test the learner may add **retrospective** confidence notes in review. They are labelled “retrospective” and are excluded from calibration.

- A **sure** answer that is wrong is the strongest signal of a misconception.
- A **guess** that is correct counts in accuracy but does not advance mastery levels. It is evidence about the question, not about the learner's understanding.
- Report calibration only from real counts: how often “sure” was right, how often “guess” was right, and how many answers were tagged. With fewer than 20 tagged answers show “not enough data yet”.

### 15.6 Marks-aware decisions and pacing

The profile's marking rule drives advice. For +4 and −1, the break-even chance of being correct is p = penalty ÷ (reward + penalty) = 1 ÷ 5 = 20%.

| Situation | Chance correct | Expected marks from attempting |
| --- | --- | --- |
| Blind guess among four | 25% | +0.25 |
| One option eliminated | 33% | +0.67 |
| Two options eliminated | 50% | +1.50 |
| Confident the answer is one option | 80% or more | +3.2 or more |

These numbers are arithmetic. Whether to attempt depends on whether the learner's confidence is **calibrated** (§15.5), so the coaching message is individual: “When you tag ‘unsure’ you are right about 38% of the time (14 of 37). Attempting at that level has been worth about +0.9 marks per question.” Custom tests show their own rule.

**Pacing.** Record observed time per item in digital sittings. Report the learner's own distribution, time by subject and position in the paper, accuracy by time bucket, items left blank and items revisited. The only external reference is the arithmetic average implied by the profile (180 minutes for 180 questions, one minute per question). State that this is an average and not a target for any subject. For a paper mock, accept manual section finish times and label them “manual”. Never invent per-item timings for a paper sitting.

### 15.7 Adaptive retention and flashcards

Keep the day 1, 3, 7 and 14 ladder as the cold-start schedule so AC17 still holds. Add a per-objective **adaptive scheduler** that updates stability and difficulty from each delayed result, in the style of an open-source FSRS implementation, with a documented fallback to a simple SM-2-style update. Before enough history exists the ladder governs.

- **Load cap.** A daily review cap taken from the learner's available minutes. Overflow is queued by priority: overdue and low mastery first, then exam weight of the objective's unit as a tie-break where the source evidence is cited.
- **Catch-up mode.** After a lapse, do not show hundreds of cards. Re-enter at a short, ranked list and keep original due dates visible.
- **Interleaving.** Delayed sets mix objectives and do not announce the method.
- **Exam-date compression.** If the family enters a provisional date, compress the long intervals in the last 60 days. Keep the date marked provisional.
- **No bulk credit.** Several overdue checkpoints are never completed by one sitting.

**Flashcards.** Generate cards only from verified objects: fact-table rows, evaluator-checked formula conditions, balanced named reactions and labelled figures. Types: formula and condition, NCERT-level biology fact, named reaction, distinguish-between, label-the-figure. Every card shows its source class (E or S) and objective. A card that depends on a claim later withdrawn is withdrawn. Cards use the same scheduler as questions but record their evidence separately. Recall of a card is *recall evidence* and does not by itself raise application or transfer levels.

### 15.8 Verified visual library

Visual teaching uses a library of parameterised, human-checked templates. The agent selects a template and supplies parameters. It does not write rendering code. A new template needs a recorded review of its invariants, labels, text equivalent and keyboard path.

| Unit | Template |
| --- | --- |
| PHY01 | Least-count and zero-error reader |
| PHY02 | Projectile with adjustable speed, angle and g. Motion-graph reader |
| PHY03 | Free-body diagram with force, friction, normal reaction and acceleration |
| PHY04 | Work–energy bar chart for a sliding block |
| PHY08 | Pressure–volume path with signed work |
| PHY09 | Gas piston with p, V, T |
| PHY10 | SHM and travelling wave |
| PHY11 | Capacitor with battery connected or disconnected |
| PHY12 | Series and parallel circuit with adjustable V and R and visible current |
| PHY13 | Charged particle in a magnetic field |
| PHY14 | Moving loop and induced current direction |
| PHY16 | Ray diagram for mirrors and lenses |
| PHY17 | Photoelectric graph |
| PHY18 | Energy-level transitions |
| CHE01 | Limiting-reactant bars |
| CHE02 | Orbital and quantum-number builder |
| CHE03 | Rotatable 3D molecular shape for VSEPR. Bonding electron transfer or sharing view |
| CHE04 | Hess cycle |
| CHE06 | Forward and reverse reaction rates with a stress change |
| CHE07 | Galvanic cell |
| CHE08 | Rate-law and half-life plots |
| CHE14, CHE16 | Step-by-step electron-pushing mechanism viewer (SN1, SN2, E1, E2 at NCERT depth) |
| BIO03 | Mitosis and meiosis stepper with chromosome and chromatid counters |
| BIO04 | Light and dark reactions with inputs and outputs |
| BIO05 | Heart with labelled chambers and valves and a cardiac-cycle stepper |
| BIO06 | Double fertilisation |
| BIO07 | Punnett square and pedigree |
| BIO10 | Age pyramid and energy flow |

Every template: labelled parts, a prediction before reveal, step/back, pause/replay where it animates, reduced-motion path, keyboard control, a text equivalent that carries the same relationships, and two invariants tested in code. A generated scene that has no template is labelled **illustrative sketch** and is never used as the sole support for a scored claim. If no accurate scene exists, show a verified static figure or text. Never show a decorative visual.

### 15.9 Explanation languages (English now, multi-language in the backlog)

**Decision (27 December 2026).** This release explains in **English only**. Hindi, Hinglish and any other language are deferred to backlog item **B01** in the Implementation Plan §11, which keeps the full design (token-equality check, glossary, review label, consent purpose, Hindi scans).

What this release still does so B01 stays cheap:

- Every item, explanation and lesson stores its `language` (`en`). PYQs record their real language and booklet.
- The learner language setting is stored with the single allowed value `en`. The interface offers no language choice.
- Stems, options, keys and scores are never changed by an explanation feature.
- A learner who asks for Hindi gets a short message that it is planned and not yet available.

### 15.10 Wellbeing and sustainable study

Preparation for this exam is stressful and the learner is likely a minor. Defaults, all changeable by the parent:

1. The planner never schedules beyond the learner's stated available minutes. It proposes one lighter day per week.
2. Show progress as “this week versus your last weeks”, never against a national cohort, rank or cutoff (already §10).
3. After a hard result, lead with what was learned and the next small step. No shaming language, no “easy” or “simple” judgments.
4. Use gentle weekly consistency (days studied this week), not breakable streaks that punish a missed day.
5. Detect obvious distress phrases and respond with a calm message that offers a break and suggests speaking with a trusted adult. Do not diagnose, counsel or promise outcomes. Show a national mental-health helpline contact that the build verifies at release time (for example, Tele-MANAS in India). Never send private distress text to a provider unless the household has granted that processing.
6. The parent sees study patterns (load, consistency, long late-night sessions) and not private reflections. Automatic notification of a distress message to a parent is **off** by default and is a recorded household choice.

### 15.11 Consent, backup and spend

- **First-run consent.** List each feature that sends data to a model provider: public course authoring (no learner data), Coach on a private question, whole-paper vision extraction. Language rendering of a private question is added with backlog item B01. Each has its own switch, defaults to off and states what leaves the device and for how long. A disabled feature shows what it needs, not an error. Published lessons and tests continue to work.
- **Backup.** Before the first real learner record is created, require a tested encrypted copy that is stored off the host. A synthetic demo profile is exempt.
- **Spend.** Show a live estimate and actual spend against the configured allowance. A background job never starts without a reservation.

### 15.12 Staged scale: Tier 0 first

The build does not run to 50 units before the content is trusted. **Tier 0** is the smallest slice that exercises every verifier type: PHY03 Forces and motion (numeric), CHE01 Matter and chemical amounts (numeric and equation balance), CHE14 Organic principles (structure and mechanism), BIO03 Cell structure and function (Botany and Zoology, diagrams and counts) and BIO05 Human physiology (Zoology, process and label).

Tier 0 must show, for each of the five units: a lesson, template visuals, hints, Coach, at least 20 verified item families, mistake-intelligence links on every distractor, a verified fast-solving method where one applies, flashcards, and a golden/oracle result. It then passes the **scale-up gate**:

| Gate | Condition to scale beyond Tier 0 |
| --- | --- |
| Verification | All seeded oracle faults caught. Executable coverage of numeric and equation items is 100% |
| Audit | Either a human audit of the Tier-0 items with errors within budget, or the continued **unaudited** status described in §15.1.2 |
| Teaching | A real learner or a reviewer has run the §4.2 study session and the §15.4 loop on a real mistake |
| Cost | Measured calls and tokens per accepted packet produce a projection for the remaining units that fits the allowance |

Without an audit the build may continue only as **unaudited**: capped at three further units per subject until audited, excluded from full forms, and labelled in every total.

### 15.13 Acceptance cases added in v2.3

| ID | Review scenario | Evidence required to pass |
| --- | --- | --- |
| AC36 · Executable verification | Submit a numeric item whose written key is wrong by a factor of ten, an item with a dimension mismatch, an item whose two options are both within tolerance, and an unbalanced equation | Each is caught by the evaluator and quarantined with a reason. The model's agreement with the wrong key does not publish it. No model-written code executes |
| AC37 · Golden set and error budget | Run the oracle set. Seed a wrong key, an ambiguous stem and an unsupported Biology claim. Report human golden coverage | All seeded numeric and equation faults are caught and at least 95% of qualitative faults flagged. Coverage is shown as the real figure, including 0% |
| AC38 · Biology source tracing | Publish a Biology item with a supported claim, one whose stage is wrong and one with no source | Only the traced item publishes. The others are quarantined. No stored text exceeds the rights recorded for its source |
| AC39 · Mistake hypotheses | The force and mass item answered D, a skip, and a wrong answer with no known link | D produces a formula-confusion hypothesis with evidence and a one-line probe. The skip does not receive a cause. The unlinked answer remains “unknown” and no time-pressure or carelessness is assigned |
| AC40 · Repeated misconception | The same misconception on three distinct families in two sessions, then on one family only | The first case raises a repeated-mistake flag that opens the three attempts. The second shows a single observation |
| AC41 · Mistake Notebook | Fail an item, retry it, then take a fresh family. Filter by subject, category and mastery | The retry is linked and the first pass is unchanged. Only the fresh family can change mastery. Filters work and the notebook rebuilds identically from events |
| AC42 · Teach until understood | A learner fails the check after S1, has a probed prerequisite gap, and later fails five strategies | S2 follows S1 for the first case. The gap goes straight to S5. After five attempts the loop stops, parks the objective, schedules repair and flags it for the parent. A single 4-option guess does not count as understood |
| AC43 · Teaching level | An objective at evidence level 1, then level 4, then a manual override | Suggested levels are Beginner, Intermediate and Advanced from evidence. The override persists. The scope label is unchanged |
| AC44 · Confidence | Tag answers sure, unsure and guess in Practice. Start a strict mock | A sure-wrong answer raises a misconception hypothesis. A correct guess does not advance mastery. Strict mode shows no confidence prompt. Fewer than 20 tagged answers show “not enough data” |
| AC45 · Marks-aware advice | Read the advice for a +4/−1 profile and a custom +3/−1 drill | Break-even is 20% and 25% respectively, computed from the profile. Advice uses the learner's calibration only when enough tagged answers exist |
| AC46 · Pacing | Review a digital mock, a paper mock with manual section times and a mock with no times | Observed times are shown only for the digital sitting. Manual times are labelled manual. The no-times case says it cannot judge speed |
| AC47 · Adaptive schedule | A new objective, an objective with a strong history and a learner returning after two weeks with 80 due items | The ladder governs the new one. The strong one lengthens. The returning learner sees a capped catch-up list with original due dates intact. AC17's dates still hold |
| AC48 · Flashcards | Build cards from verified objects, withdraw a fact, then review a card | Only verified objects produce cards, each with class and objective. The withdrawn fact withdraws its card. Card recall does not raise application or transfer levels |
| AC49 · Template visuals | Open the projectile, FBD, VSEPR and mitosis templates. Request a concept with no template | Each template has prediction, controls, labels, a text equivalent and two passing invariants. The unmatched concept returns a verified static figure or text, or a scene labelled illustrative |
| AC50 · Language readiness | Set the language through the API to `hi`. Inspect the language field on items and explanations | Only `en` is accepted. The field exists on every item and explanation. No language choice is shown. The full Hindi and Hinglish case is deferred to backlog B01 |
| AC51 · Wellbeing | Schedule beyond available minutes, miss two days, enter a distress phrase and read the parent view | The planner holds the limit and a lighter day. The consistency view does not punish the gap. The reply is calm, non-diagnostic and shows the verified helpline. The parent sees patterns but not the text, and no automatic notice is sent by default |
| AC52 · Scale-up gate | Try to start units beyond Tier 0 with no audit, then with an audit that exceeds the budget, then with one that passes | The first continues only as unaudited, capped and excluded from full forms. The second pauses the tier. The third scales |
| AC53 · Consent, backup and spend | First run with all consents off. Create a real learner without a backup. Start a job that exceeds the reservation | Features show what they need and lessons still work. The real learner is blocked until an encrypted off-host copy restores. The job does not start |
| AC54 · Fast method and Coach display | Open a Coach explanation for an item with a registered fast method. Try a method whose sampled check finds a counterexample. Open an item with no verified method | The six blocks appear in order. Concept statements are labelled NCERT-aligned fact or Added explanation with no invented locator. The method shows Use when and Do not use when. The failing method is restricted or withdrawn and never shown. The third item shows no shortcut |
| AC55 · Action palette | Press each of the nine actions before and after commit, and during a strict sitting | Each does its defined behaviour. Show Shortcut before commit records solution seen. Why Is My Answer Wrong is hidden before commit. Try Similar Question returns a fresh family or a shortage. Every action is locked in a strict sitting |
| AC56 · Learner dashboard | Open the dashboard with one correct answer in a topic, then with five first-seen answers, then with a parked objective and an overdue review | One correct answer never shows mastery. Weakest and strongest appear only at five or more. Each next action has a reason and a link to its evidence. Charts have text tables |
| AC57 · Navigation, entry and layout | Reach all nine home entries by keyboard. Submit a typed question, a screenshot, a multipage PDF and a mock result with learner answers. View the learning screen at desktop and phone widths | Every entry is reachable. Each input type is accepted or states why not. An unclear extraction asks one confirmation. The mock result creates notebook entries only for confirmed answered questions and keeps a score total external. The desktop layout is question, tutor, visual, practice and the phone layout is one stacked column with a sticky action bar |

| Case | Pass condition |
| --- | --- |
| AG07 · Build stop rules | An acceptance case fails twice in a row, a spend ceiling is hit and a phase gate fails. The build agent stops the affected work, records the blocker in the progress file and continues only independent work. It never starts a later phase on a failing gate |
| AG08 · Error-budget pause | Inject a rise in confirmed wrong keys in one subject | That subject's AI-checked scored tier pauses, lessons stay readable, affected items are queued for re-verification, other subjects continue and the pause appears on the status view |

### 15.14 Product decisions to validate

| Decision | Proposed position | Validator |
| --- | --- | --- |
| A correct “guess” does not advance mastery | Counts in accuracy, not in levels | Product owner |
| Confidence prompts are off in strict mocks | Fidelity to the real paper | Product owner |
| Error-budget thresholds | 1 in 100 warn, 2 in 100 pause, 300 audited for full forms | Assessment editor |
| Distress handling and parent notification | Calm reply, helpline, parent notification off | Parent and product owner |
| Hindi terminology (backlog B01) | Not needed for this release. Required before Hindi or Hinglish ships | A qualified Hindi-medium reviewer |
| Tier-0 unit choice | PHY03, CHE01, CHE14, BIO03, BIO05 | Curriculum lead |
| Weekly lighter day | One per week, changeable | Learner and parent |
| Show Shortcut before commit | Recorded as solution seen, locked in strict tests | Product owner |
| Dashboard sample minimum | Five first-seen answers per topic. Two weeks for a trend | Product owner |
| Mock result import | Learner-supplied answers become notebook entries after confirmation. A score total stays external | Parent and product owner |


### 15.15 Fast-solving methods and the Coach display

The original brief asks for two ways to every question: the full conceptual solution and a reliable fast method. A shortcut that fails on valid inputs is worse than none, so every fast method is registered, conditioned and verified.

**Coach display blocks.** Every Coach explanation shows these labelled blocks in order: **Correct answer**, **Concept**, **Detailed solution**, **Fastest reliable method**, **Common trap**, **Key learning**. The common trap comes from the item's misconception links (§15.2). The key learning is one sentence a learner can recite.

**Source labels.** Inside Concept and Detailed solution, mark each factual statement as **NCERT-aligned fact** (resolved to a fact-table row or permitted passage with a locator) or **Added explanation** (the platform's own reasoning). Never show a page number, quotation or locator that was not verified. Where no verified locator exists, state the book and chapter only if they are verified, otherwise state nothing.

**Technique catalogue.** Option elimination, dimensional analysis, approximation and order of magnitude, formula recognition, substitution of special values, graph interpretation, limiting cases, symmetry, logical reasoning, NCERT fact recognition and common-distractor spotting.

| Registry field | Content |
| --- | --- |
| Technique and objective IDs | Which catalogue technique and which objectives it serves |
| Use when | The conditions under which the method is valid, stated precisely |
| Do not use when | At least one concrete counterexample or boundary where it fails |
| Verification | **E**: the shortcut and the full method are run over sampled parameter sets inside the stated conditions plus boundaries, and both must select the same option. **S** for an NCERT-fact shortcut. A recorded counterexample restricts or withdraws the method |
| Items | The items on which it was verified |

Rules: a shortcut is shown only with its Use when and Do not use when lines. A method that fails verification is not shown. Fast methods are Coach-class help. **Show Shortcut** before commit records a solution-seen event. In a strict test it is locked. The speed advice in §15.6 links to the registry. The product never invents a shortcut at answer time.

### 15.16 Entry points, navigation and the learning screen

**Home.** Nine entries: Upload Question, Upload Mock Test, Physics, Chemistry, Biology, My Mistakes, Practice, Revision and Dashboard. A parent role adds the Parent view. The Functional Flow document maps each to its journey.

**Ways to bring a question in.** Typed text, a screenshot, a photo of a page, a multipage PDF, a previous-year question the learner types or uploads, several questions together, and a **mock result**. For every extracted question the app captures the statement, four options, the learner's selected answer, the supplied key if any, and its subject, unit, chapter, topic and difficulty with their basis. An unclear extraction asks for one targeted confirmation before the question is solved. With no supplied key the tutor derives a solution and labels it **tutor-derived**. An uncertain answer is never presented as settled.

**Mock result import.** The learner supplies a paper plus their marked answers, or a score sheet. Confirmed questions with learner answers create notebook entries labelled with the external source. A score total from coaching stays an external observation with no item-level mastery. Unconfirmed questions are listed as pending.

**Question learning screen.** Desktop: the original question, options and the learner's choice on the left, the tutor on the right, the visual explanation below, and practice with the action palette at the bottom. Mobile: one stacked column in the order question, tutor, visual, practice, with a sticky action bar. The tutor asks one meaningful question at a time. Everything works by keyboard and at larger text sizes.

**Action palette.** Explain More Simply, Show Animation, Give Real-Life Example, Explain the Formula, Show Shortcut, Why Is My Answer Wrong?, Try Similar Question, Test My Understanding and Move to Next Question. Each maps to a defined behaviour in the Functional Flow §5. Their effect on evidence and their strict-test lock follow the existing help rules.

**First use.** At most three dismissible tips. The screen must be usable by a school student without instructions.

### 15.17 Learner dashboard and next best action

The learner sees their own progress, not only the parent. Contents: questions attempted, correct, wrong and blank counts, subject and chapter accuracy with denominators, objective evidence levels (§10), repeated mistakes, observed average solving time, weakest and strongest topics, the revision backlog and improvement over time.

- A topic appears as weakest or strongest only with at least five first-seen answers. Below that, the card says "not enough data yet".
- A trend compares like with like: comparable activities over at least two weeks. One good day is not a trend.
- No single correct answer shows a topic as mastered. Levels follow §10.
- Every chart has a text table equivalent and works in greyscale.

**What to study next.** A deterministic ranking, with a visible reason and a link to the evidence for each suggestion:

1. A parked objective whose prerequisite repair is open.
2. Reviews overdue longest.
3. A misconception flagged as repeated.
4. A low-evidence objective in the chapter currently being taught.
5. A fresh-versus-cumulative imbalance proposal that meets the §4.1 evidence rule.

A model may phrase the suggestion. It does not choose the ranking.

