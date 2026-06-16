CLASSIFICATION: UNCLASSIFIED — Open-source doctrinal abstraction. Not for operational use. No CUI.

# 00 — Orchestrator Overview: How the Eight Intelligence Disciplines Fit Together

## Abstract

This compendium is the connective tissue between the eight discipline files in this repository. Each discipline compendium (HUMINT, SIGINT, GEOINT, OSINT, MASINT, All-Source, Counterintelligence, Targeting) is self-contained and teachable to a downstream agent. This file explains how they are supposed to interlock in practice: what each does well, what each fails at, where they hand off to one another, and how the planning–collection–analysis–targeting machinery is supposed to function as a single distributed system rather than eight independent silos.

The receiving agent should treat this overview as the **operating manual** for the other eight files. Read this first. Then read each discipline file as a deep dive. Then return here when you need to remember how a HUMINT report becomes a targeting decision, or why a SIGINT externals pattern is only ever a tip and not a finding.

## 1. The Eight Disciplines at a Glance

The U.S. Intelligence Community and most allied services organize collection and analysis around a small number of disciplines. The exact list and naming vary (ICD 304, JP 2-0, AJP-2 family), but the working taxonomy below is the one used throughout this compendium.

| # | Discipline | Primary Phenomenon | Primary IC Owner | Lead Doctrine | Compendium File |
|---|---|---|---|---|---|
| 1 | **HUMINT** — Human Intelligence | Information from human sources via interpersonal contact | CIA (DO/NCS), DIA (DCS), service HUMINT units, FBI (domestic) | JP 2-0, JP 2-01.2, FM 2-22.3, ICD 304, ICD 310 | 01-humint-compendium.md |
| 2 | **SIGINT** — Signals Intelligence | Intercepted electromagnetic emissions (comms, electronic, foreign instrumentation) | NSA/CSS, service cryptologic elements | JP 2-0, JP 3-13.1, EO 12333, FISA, USSID 18 | 02-sigint-compendium.md |
| 3 | **GEOINT** — Geospatial Intelligence | Imagery, imagery intelligence, and geospatial information about features and activities on Earth | NGA, NRO (collection), service imagery elements | JP 2-03, ICD 113, 10 USC §467 | 03-geoint-compendium.md |
| 4 | **OSINT** — Open-Source Intelligence | Publicly available information (PAI) and commercially available information (CAI) | DNI Open Source Enterprise (OSE), every IC element | ICD 301, ATP 2-22.9, AJP-2.9 | 04-osint-compendium.md |
| 5 | **MASINT** — Measurement and Signature Intelligence | Technically derived signatures (nuclear, geophysical, electro-optical, radar, RF, materials) | DIA Directorate for MASINT/Technical Collection, AFTAC, NCMI | JP 2-0, ICD 304, ATP 2-22.4 | 05-masint-compendium.md |
| 6 | **All-Source** | Synthesis of all disciplines into finished assessments | CIA DA, DIA DI, INR, NIC, J2 staffs | JP 2-0, JP 2-01, ICD 203, ICD 206, ICD 208 | 06-allsource-compendium.md |
| 7 | **Counterintelligence (CI)** | Detection, deception, exploitation, disruption, and neutralization of foreign intelligence entity (FIE) activity | FBI, CIA CI, military service CI elements, NCSC (coordination) | EO 12333, ICD 700, ICD 750, DoDD 5240.02, FM 2-22.2 | 07-ci-compendium.md |
| 8 | **Targeting Intel** | Intelligence support to lethal and non-lethal effects | Joint targeting community (J2/J3), service targeting cells, SOF intel | JP 3-60, JP 3-09, CJCSI 3370.01, AJP-3.9 | 08-targeting-compendium.md |

Notes on the taxonomy:

- **Six "INTs" plus two synthesizers.** HUMINT, SIGINT, GEOINT, OSINT, MASINT are collection disciplines that produce single-source reports. CYBER is sometimes carved out as a seventh "INT" but is treated here as a collection vector that produces SIGINT-shaped and OSINT-shaped reporting, plus its own CI-relevant attribution work. All-Source and Targeting are **synthesizing** disciplines that consume the outputs of the collection INTs. Counterintelligence is its own discipline because it inverts the analytic question — instead of asking "what is the adversary doing," it asks "what is the adversary doing **to us**."
- **No discipline is self-sufficient.** The defining property of mature intelligence work is that every single-source product is suspect until corroborated by an orthogonal source. A SIGINT externals pattern without GEOINT corroboration is a hypothesis. A HUMINT lead without MASINT or imagery confirmation is a rumor. The job of All-Source is to turn that web of single-source signals into a defensible judgment.

## 2. What Each Discipline Does Well — and Where It Fails

Knowing the **comparative advantage** and **characteristic failure mode** of each discipline is the foundation of orchestration. If you mistake what a discipline is good at, you will over-task it; if you mistake what it is bad at, you will be deceived by it.

| Discipline | Strongest At | Weakest At | Characteristic Failure Mode |
|---|---|---|---|
| **HUMINT** | Intent, plans, internal politics, doctrine inside an adversary's head | Real-time collection at scale; verification of single-source reports | Fabrication (Curveball), hostile control (double-agent feed), source bias mistaken for adversary signal |
| **SIGINT** | Pattern of life from externals, geolocation, large-scale comms structure | Intent (content is encrypted; externals show "what" not "why") | Over-collection / under-analysis, EMCON denial, deception by radio silence or chaff |
| **GEOINT** | Physical observables — what exists, where, when, in what configuration | Hidden activity, intent, anything indoors or underground | Camouflage/decoys, revisit gaps, NIIRS over-promise, ABI data overload |
| **OSINT** | Context, baseline, civil-environment understanding, attribution from public data | Anything intentionally hidden; protection against information warfare | Confirmation-bias amplification, deepfake/synthetic media, sock-puppet contamination |
| **MASINT** | Detecting things other disciplines can't see (nuclear, chemical, RF anomalies, signatures) | Attribution under uncertainty, library gaps, slow tasking | Signature spoofing, sensor saturation, calibration drift, overclassification blocking fusion |
| **All-Source** | Producing a single defensible judgment from contradictory single-source inputs | Speed; deep technical specifics | Politicization, layering errors, source-rating drift, confidence inflation |
| **Counterintelligence** | Detecting penetrations, running deceptions, validating defectors and sources | Avoiding the paranoia trap (the Angleton problem) | Over-reaction (mole-hunt paralysis) or under-reaction (Ames 1985–1994) |
| **Targeting** | Turning intelligence into actionable engagement decisions with legal/CDE rigor | Strategic effect; targeting solves the tactical problem, not the political one | Wrong target (al-Shifa, Chinese Embassy 1999, Kunduz 2015), BDA optimism, whack-a-mole without network targeting |

A practical rule: **never use a discipline against its weakness.** If you want to know what an adversary intends, HUMINT and All-Source synthesis are your primary tools — SIGINT externals will give you what they are **doing**, not why. If you want to know whether an underground facility houses a centrifuge cascade, MASINT (effluent, RF, particulate) and GEOINT (construction patterns, ventilation, power) get you closer than HUMINT will. If you want to know whether a recent defector is genuine, CI is the only discipline that can answer that question, and even CI takes years.

## 3. The Intelligence Cycle — and Why It Is Not a Cycle

Every doctrinal publication teaches some version of the **intelligence cycle**: planning and direction, collection, processing and exploitation, analysis and production, dissemination, and feedback. This is the diagram that gets drawn on the whiteboard.

| Phase | Doctrinal Definition | What Actually Happens |
|---|---|---|
| **Planning & Direction** | Customer requirements drive collection priorities (PIRs, NIPF) | Customers don't know what they want until they see a draft answer; PIRs are often retro-fitted |
| **Collection** | Disciplines collect against approved requirements | Collection runs on inertia, platform availability, and what is collectable; PIRs get matched after the fact |
| **Processing & Exploitation** | Raw data is turned into usable form (decryption, translation, image exploitation, signature library matching) | Bottleneck — typically the slowest phase; PED (Processing, Exploitation, Dissemination) is where most "collected" data dies unread |
| **Analysis & Production** | All-source analysts integrate single-source reporting into finished products | Drafted under deadline; KJs (key judgments) often shaped before evidence is fully integrated |
| **Dissemination** | Finished intelligence is pushed to customers | Push and pull both; many products are never read by intended consumer |
| **Feedback** | Customers tell collection what worked | Almost never happens systematically; feedback loop is mostly broken |

The cycle metaphor is misleading for three reasons that the receiving agent should internalize:

1. **It is not sequential.** All five phases run in parallel constantly. Collection does not stop while analysis is happening. New tasking flows in mid-cycle.
2. **It is not a single loop.** It is a mesh of overlapping loops. A single PIR may trigger HUMINT, SIGINT, and GEOINT collection plans that all run on different cadences with different processing pipelines.
3. **The feedback arrow is mostly aspirational.** The "feedback" phase that closes the cycle on the diagram almost never closes in practice. This is the most reliable failure of the intelligence enterprise, and the reason that single-source reporting often persists in collection plans years after it has stopped being useful.

Three other cycles run alongside or inside the intelligence cycle and matter as much:

- **F3EAD** (Find, Fix, Finish, Exploit, Analyze, Disseminate) — the targeting-flavored inversion of the cycle, originated in JSOC during Iraq operations under McChrystal. The point of F3EAD is that the **Exploit** and **Analyze** phases happen **after** the engagement, so each strike feeds the next find. See compendium 08.
- **D3A** (Decide, Detect, Deliver, Assess) — the older Army targeting framework. Still doctrinally present but less prominent in JSOC-heritage SOF work. See compendium 08.
- **The Collection Management Cycle** — PIRs become Information Requirements (IRs), which become Specific Information Requirements (SIRs) and Collection Requirements (CRs), which become tasking on platforms. The collection manager is the human in the middle of this. See compendium 06.

The four cycles run simultaneously. A targeting cell can be inside the **Fix** phase of F3EAD for one target while the all-source shop is inside the **Analysis & Production** phase of the intelligence cycle for the same target system. They are not the same activity.

## 4. The PIR / CCIR / EEFI / FFIR / RFI Plumbing

This is the part of the doctrine that is least exciting and most consequential. Every collected report, every analytic product, every targeting decision is traceable backward through this requirements lattice. If you cannot answer "which PIR did this satisfy," you cannot defend your collection plan.

| Term | Full Name | Owner | Function |
|---|---|---|---|
| **CCIR** | Commander's Critical Information Requirement | Commander | The two or three things the commander **must** know to make a decision. Includes PIR + FFIR. |
| **PIR** | Priority Intelligence Requirement | Commander, advised by J2 | Information about the **adversary, terrain, or weather** that the commander must know. The PIR drives the J2 collection plan. |
| **FFIR** | Friendly Force Information Requirement | Commander, advised by J3 | Information about **friendly forces** the commander must know (typically combat power, posture). |
| **EEFI** | Essential Elements of Friendly Information | Commander | What the **adversary must not learn** about us. Drives OPSEC, CI, deception. |
| **SIR** | Specific Information Requirement | J2 collection manager | A specific question that, if answered, helps answer a PIR. Each PIR generates multiple SIRs. |
| **IR / EEI** | Information Requirement / Essential Element of Information | Analyst / planner | The granular item of information needed; an SIR may decompose into many EEIs. |
| **CR** | Collection Requirement | Collection manager | Tasking submitted to a specific INT or platform to answer an SIR/EEI. |
| **RFI** | Request For Information | Any consumer | A formal request from one element to another for information the requester believes the other can answer. |
| **NIPF** | National Intelligence Priorities Framework | DNI | The strategic-level prioritization framework that drives national collection at the IC level. |

The **PIR-to-CR plumbing** is what turns a commander's question into actual tasking on a satellite, an interrogator, an open-source desk, or a sensor. The chain is:

> Commander has decision to make → CCIR identifies what is critical → PIR identifies the adversary/environment piece → J2 staff decomposes PIR into SIRs → Collection manager translates SIRs into CRs against specific INTs → Single-source elements collect against CRs → Reports flow back → Analysts integrate into product → Product addresses original PIR → Commander makes decision

When this plumbing breaks — and it breaks routinely — collection is happening but no one can articulate the question it is supposed to answer, or analysts are being asked questions for which no collection has ever been tasked. The most common failure is that **collection inertia outlives the PIR that justified it.** A platform that was tasked against a 2002 PIR is still collecting against the same target set in 2026 because no one closed the CR.

## 5. IPOE — The Universal Pre-Analysis Step

Before any meaningful analysis or targeting can happen, the operational environment has to be characterized. The doctrinal vehicle for this is **IPOE** (Intelligence Preparation of the Operational Environment, JP 2-01.3 / ATP 2-01.3), formerly IPB (Intelligence Preparation of the Battlefield).

IPOE has four steps that the receiving agent must memorize. Every compendium in this repository assumes IPOE has been done.

| Step | Name | Question Answered | Primary Discipline Inputs |
|---|---|---|---|
| 1 | **Define the Operational Environment** | What are the boundaries (geographic, time, domain) of the problem? | All-Source, OSINT for civil baseline |
| 2 | **Describe Environmental Effects** | How do terrain, weather, civil considerations, infrastructure, electromagnetic environment shape what is possible? | GEOINT (terrain, weather), OSINT (civil/cultural), MASINT (EM environment) |
| 3 | **Evaluate the Threat** | Who is the adversary, what is their order of battle, doctrine, capability? | All disciplines; HUMINT for intent, GEOINT/OSINT for OOB, SIGINT for comms architecture |
| 4 | **Determine Threat Courses of Action** | What is the most likely COA (MLCOA) and most dangerous COA (MDCOA)? | All-Source synthesis; SATs (ACH, Red Team) |

IPOE outputs feed two products that thread through the rest of the cycle:

- The **MCOO** (Modified Combined Obstacle Overlay) — the GEOINT-foundation map showing terrain, obstacles, mobility corridors, and avenues of approach. See compendium 03.
- The **threat COA sketches** — typically two to four hypothesized adversary courses, with MLCOA and MDCOA flagged. These become the **competing hypotheses** that ACH (Analysis of Competing Hypotheses, compendium 06) tests against incoming reporting.

IPOE is **not a one-time event.** It is updated continuously as new collection arrives and as the operational environment changes. A stale IPOE is one of the most reliable indicators that an intelligence shop has lost its grip on the problem.

## 6. How the Disciplines Hand Off to One Another

The hand-offs between disciplines are where most intelligence value is created and most intelligence value is lost. The matrix below shows what each row discipline typically passes to each column discipline.

| From → To | HUMINT | SIGINT | GEOINT | OSINT | MASINT | All-Source | CI | Targeting |
|---|---|---|---|---|---|---|---|---|
| **HUMINT** | — | Selectors, network maps | Locations, facility descriptions, photos from source | Names for OSINT validation | Signature descriptions from source | Intent, plans, doctrine | Source vetting, possible doubles | Target nominations, PID inputs |
| **SIGINT** | Lead candidates from contact lists | — | Geolocations for GEOINT collection | Selectors for OSINT enrichment | Externals/comms profile for signatures | Pattern of life, structure | Adversary CI activity indicators | Geolocation/PID for engagement |
| **GEOINT** | Source meeting site recon | Target locations for SIGINT tip | — | Open-source imagery validation | LiDAR/spectral feeds | Physical baseline, change detection | Surveillance imagery on suspects | Target coordinates, CDE inputs, BDA imagery |
| **OSINT** | Spotting leads, biographic context | Open selectors, infrastructure | Open imagery cross-check | — | Open-source signature literature | Civil baseline, context, attribution | Public-record adversary org charts | Pattern of life, civil environment |
| **MASINT** | Source corroboration on industrial activity | RF environment | Multispectral/HSI handoff | Open-source MASINT confirmation | — | Capability confirmation (nuclear, CW, BW) | Adversary capability discovery | Signature-derived target validation |
| **All-Source** | New PIRs to HUMINT collection | New PIRs to SIGINT collection | New PIRs to GEOINT collection | OSINT tasking | MASINT tasking | — | CI-relevant findings | Target development packages |
| **CI** | Source vetting, dangle hunts | FIE comms patterns | FIE surveillance imagery | FIE attribution research | FIE technical signatures | Counter-narrative input | — | Sensitive-source protection in target packages |
| **Targeting** | Post-strike SSE/source debrief feeds | Post-strike SIGINT exploitation | Post-strike BDA imagery | Post-strike open-source impact assessment | Post-strike signature confirmation | Targeting effects assessment | CI-relevant captured material | — |

Two patterns are visible in this matrix:

1. **All-Source sits in the middle.** Almost every cell has a "to All-Source" leg, because synthesis is what All-Source does. The All-Source desk is the place where the row and column INTs are reconciled.
2. **Targeting feeds back into all of them.** The **Exploit-Analyze** phase of F3EAD pushes captured material, post-strike imagery, and debriefs back into the collection disciplines, which is why F3EAD is sometimes described as the cycle that "runs the intelligence cycle backwards."

## 7. The Tip-and-Cue Pattern

The most common cross-discipline interaction is **tip-and-cue**: one discipline detects something it cannot fully resolve, and tips another discipline that can. The classic tip-and-cue chains:

| Tip From | Cue To | Why |
|---|---|---|
| SIGINT externals (geolocation) | GEOINT collection | SIGINT puts a pin on a map; GEOINT confirms what is at that pin |
| GEOINT change detection | SIGINT, MASINT | New construction at suspected site → SIGINT comms profile, MASINT signature collection |
| OSINT (social media post, news) | SIGINT, GEOINT, HUMINT | A geolocated photo or named individual triggers cross-INT validation |
| HUMINT source lead | All disciplines | A source claim about a facility, person, or activity → SIGINT/GEOINT/MASINT/OSINT tasked to corroborate |
| MASINT anomalous signature | GEOINT, HUMINT, SIGINT | An unexplained signature requires context that other INTs provide |
| All-Source hypothesis | All disciplines | An analytic gap triggers new collection tasking |

A clean tip-and-cue is **the** indicator of a healthy intelligence enterprise. When the SIGINT shop and the GEOINT shop can pass a target between themselves in hours rather than weeks, the enterprise is functional. When the same hand-off takes months because the tasking pipelines are mutually opaque, the enterprise is broken — and this kind of opacity is one of the most reliable predictors of the kind of failure documented in the 9/11 Commission Report and the Iraq WMD Commission Report.

## 8. The All-Source Mental Model

Every collection discipline produces **single-source reporting**. A single-source report is, by construction, suspect. The fundamental theorem of intelligence analysis is:

> **No single-source report should be treated as a finding. A single-source report is a hypothesis.**

This is not a metaphor. It is the operational rule. The job of All-Source is to maintain a **hypothesis space** — typically four to eight live hypotheses about what the adversary is doing or planning — and to evaluate each incoming single-source report against the full hypothesis set, not just the favored one.

The discipline that operationalizes this is **Analysis of Competing Hypotheses (ACH)**, originally formulated by Richards Heuer at the CIA's Sherman Kent School. ACH has eight steps:

1. Identify the possible hypotheses (the analyst is required to enumerate competitors, not just the leading candidate).
2. List the significant evidence and arguments for and against each hypothesis.
3. Prepare a matrix with hypotheses across the top and evidence down the side, and evaluate the **diagnosticity** of each piece of evidence — whether it discriminates between hypotheses.
4. Refine the matrix; remove evidence that does not discriminate.
5. Draw tentative conclusions about the **relative likelihood** of each hypothesis, focusing on disconfirming evidence rather than confirming.
6. Analyze sensitivity — how dependent is the conclusion on a few critical items?
7. Report conclusions including the alternative hypotheses considered.
8. Identify milestones for future observation that would indicate events are taking a different course than expected.

Three points the receiving agent must internalize about ACH:

- **It is about disconfirmation, not confirmation.** The point of ACH is to find the hypothesis that the evidence **least disconfirms**, not the one that the evidence most confirms. This is a deliberate counter to the confirmation bias that dominates unstructured analysis.
- **It is about discriminating evidence.** Evidence that is consistent with all live hypotheses is **not useful** for choosing between them, even if it feels rich. Most single-source reporting is non-diagnostic.
- **It is auditable.** The matrix is the artifact that lets a reviewer see what evidence was weighed against what hypothesis and how. An ACH matrix in the working file is one of the most reliable indicators that real analysis happened rather than narrative writing.

ACH is one technique inside a larger family of **Structured Analytic Techniques (SATs)**. Others — Key Assumptions Check, Devil's Advocacy, Red Team, Pre-Mortem, What-If, Outside-In, Cone of Plausibility, Backcasting, Cross-Impact Matrix — are detailed in compendium 06. Each technique has a specific purpose; they are not interchangeable. Picking the right SAT for the analytic problem is its own skill.

## 9. Estimative Language — The Most Misunderstood Thing in Intelligence

The most underestimated and most consequential part of analytic tradecraft is the language used to communicate uncertainty. Sherman Kent's "Words of Estimative Probability" (1964) was the foundational essay. ICD 203 codified the current standard.

| ICD 203 Term | Numeric Range (informal) |
|---|---|
| **almost no chance** | ~1–5% |
| **very unlikely** | ~5–20% |
| **unlikely** | ~20–45% |
| **roughly even chance** | ~45–55% |
| **likely** | ~55–80% |
| **very likely** | ~80–95% |
| **almost certain(ly)** | ~95–99% |

Three rules the receiving agent must apply consistently:

1. **Probability is not confidence.** Probability is how likely the analyst judges the event. Confidence is how reliable the analyst judges that probability estimate to be. The two are reported **separately**. A "likely" assessment with **low confidence** is doctrinally legitimate; it means the analyst's best guess is "likely," but the underlying sourcing or methodology is weak enough that the estimate could move.
2. **Never use a term outside the ICD 203 lexicon when estimating likelihood.** "Possible" is not in the lexicon and is forbidden in finished analytic product because it carries no probability content (almost everything is "possible"). "Could" and "may" are similar weasel words.
3. **Confidence levels are themselves defined.** High confidence requires multiple sources, including well-corroborated reporting, robust analytic methodology, and absence of significant intelligence gaps. Moderate confidence allows for less corroboration or some gaps. Low confidence flags fragmentary or single-source reporting, plausible but contested methodology, or significant gaps that the analyst cannot fill.

Kent's original frustration was that without disciplined estimative language, "probably" means 80% to the analyst and 30% to the policymaker. The ICD 203 lexicon exists to close that gap. The receiving agent should treat the lexicon as a hard constraint, not a stylistic preference.

## 10. ICD 203 Analytic Standards — The Nine Commandments

ICD 203 (Analytic Standards) defines the nine standards against which finished IC analytic product is supposed to be evaluated. Internalize these — they are the audit checklist for every product the receiving agent will produce.

| # | Standard | What It Requires |
|---|---|---|
| 1 | **Objective** | Free of distortion by bias, advocacy, customer expectation, or personal/organizational interest |
| 2 | **Independent of Political Consideration** | Findings are not shaped by domestic political environment or policymaker preference |
| 3 | **Timely** | Delivered when the customer can act on it |
| 4 | **Based on All Available Sources** | Integrates the full range of relevant intelligence; gaps are explicitly identified |
| 5a | **Properly describes quality and credibility of underlying sources, data, and methodologies** | Source descriptions in product enable customer to weight reporting |
| 5b | **Properly expresses and explains uncertainties** | Estimative language and confidence levels per ICD 203 lexicon |
| 5c | **Properly distinguishes between underlying intelligence information and analysts' assumptions and judgments** | The audit trail between evidence and judgment is transparent |
| 5d | **Incorporates analysis of alternatives** | Alternative hypotheses are considered and explained; dissent is documented |
| 5e | **Demonstrates customer relevance and addresses implications** | Product is connected to customer decisions, not just produced for its own sake |
| 5f | **Uses clear and logical argumentation** | Reasoning chain is explicit and follows from evidence to judgment |
| 5g | **Explains change to or consistency of analytic judgments** | Departures from prior judgments are flagged and explained; consistency is not assumed |
| 5h | **Makes accurate judgments and assessments** | The track record matters; products are subject to post-hoc review |
| 5i | **Incorporates effective visual information when appropriate** | Maps, charts, tables enhance understanding rather than decorate text |

These are not aspirations. They are the standards by which finished analytic product is supposed to be evaluated by the IC's Analytic Ombudsman and by customer rejection. Compendium 06 renders each standard in depth with violation modes and remediation patterns.

## 11. Targeting and the F3EAD Inversion

Targeting deserves a dedicated section in the orchestrator because it is the discipline where intelligence stops being an end in itself and becomes an input to a kinetic or non-kinetic decision.

The **Joint Targeting Cycle (JP 3-60)** has six phases:

| # | Phase | Activity |
|---|---|---|
| 1 | End-state and commander's objectives | Identify what success looks like and how targeting supports it |
| 2 | Target development and prioritization | Develop target system analyses (TSA), nominate targets, build target lists (JTL, JIPTL, NSL, RTL) |
| 3 | Capabilities analysis | Match targets to available capabilities (kinetic, non-kinetic, IO, cyber, space) |
| 4 | Commander's decision and force assignment | Commander approves; targets are assigned to executing units |
| 5 | Mission planning and force execution | Detailed planning, weaponeering, CDE, ROE check, execution |
| 6 | Assessment | BDA at three levels (physical, functional, target-system); MAEA; effects assessment |

**F3EAD (Find, Fix, Finish, Exploit, Analyze, Disseminate)** is the small-unit targeting variant developed in JSOC and popularized by McChrystal in Iraq. The key innovation is that **Exploit** and **Analyze** happen **after** the **Finish** — every engagement produces site exploitation material (documents, electronics, biometrics, witness statements) that feeds the next **Find**.

| F3EAD Phase | Activity | Primary Discipline |
|---|---|---|
| **Find** | Locate the target — name, position, identity | All-Source, HUMINT lead generation, OSINT, SIGINT selectors |
| **Fix** | Develop pattern of life, confirm location/identity for engagement window | GEOINT (FMV, persistent surveillance), SIGINT, HUMINT |
| **Finish** | Conduct the engagement (capture, strike, exploit, influence) | Operational element (kinetic or non-kinetic) |
| **Exploit** | SSE — document exploitation, biometrics, captured electronics, detainee questioning | HUMINT (debrief), SIGINT (captured comms), forensic exploitation |
| **Analyze** | Integrate exploitation material into target system understanding | All-Source, CI |
| **Disseminate** | Push new leads back into Find for next iteration | Collection management, All-Source |

F3EAD is the operational reason the targeting compendium (08) and the all-source compendium (06) are intertwined. A targeting cell that does not feed Exploit/Analyze back into Find is running attrition warfare, not network targeting.

The most consequential targeting concepts the receiving agent must remember:

- **PID (Positive Identification)** is the threshold question. No engagement without PID at the ROE-specified standard. PID is multi-source by doctrine — a single-source identification is never sufficient for a lethal effect.
- **CDE (Collateral Damage Estimation)** is a five-level methodology. Levels 1–3 are mechanical (weapon characteristics, BAS rings); Levels 4–5 involve human judgment and approval authority escalation. The CDE Reference Document is the doctrinal artifact.
- **Target System Analysis (TSA)** sees the adversary as a system of nodes and links (Strange's CG/CC/CR/CV; Warden's Five Rings; CARVER for individual targets; MSHARPP for personnel). Effective targeting strikes the node whose removal degrades the system most; ineffective targeting strikes whatever is easiest to kill.
- **BDA at three layers.** Physical (was the target destroyed?), functional (does the target system still function?), target-system (has the adversary's overall capability degraded?). Most BDA failures are at the functional and target-system layers — physical destruction is the easy part.

The targeting-to-intel feedback loop is the most important pipe in the entire enterprise. Compendium 08 renders this in depth.

## 12. Counterintelligence as the Inverter

Counterintelligence is the discipline that asks the inverse question of every other discipline:

| Discipline Asks | CI Asks |
|---|---|
| What is the adversary doing? | What is the adversary doing to **us**? |
| What is the adversary's HUMINT? | Who has the adversary recruited inside us? |
| What is the adversary's SIGINT? | What of ours is the adversary reading? |
| What is the adversary's GEOINT? | What of ours is the adversary watching? |
| What is the adversary's OSINT? | What of ours is the adversary harvesting openly? |
| What is the adversary's MASINT? | What of ours is the adversary signature-collecting? |
| What is the adversary's all-source picture? | What false picture have we let the adversary build of us? |
| What are the adversary's targeting decisions? | What of ours has the adversary already targeted? |

Because CI inverts every other discipline, **the CI function must be embedded inside every other discipline's production process.** A HUMINT case officer who is not running CI on her own source is not running a source — she is being run. A SIGINT analyst who is not asking whether the externals he is reading are deliberately shaped for him to read is not doing analysis — he is consuming adversary deception product. A targeting cell that is not asking whether the source that nominated the target is hostile-controlled is not targeting — it is being weaponized.

The most reliable indicator of mature intelligence work is that **the CI question is asked before the analytic question.** Compendium 07 renders the CI discipline in depth, including the recurring failure modes (Ames, Hanssen, Cambridge Five, Curveball, Stakeknife) and the recurring over-reactions (Angleton's "monster plot").

## 13. The Disciplines-on-Disciplines Table

The mature view of intelligence is that each discipline can be applied to itself and to every other discipline. This matrix captures it.

| Discipline → Self/Other | What This Means |
|---|---|
| **HUMINT on HUMINT** | Source vetting, dangle detection, double-agent operations — CI mission |
| **HUMINT on SIGINT** | Recruiting cryptanalysts, signals officers, comms operators |
| **HUMINT on GEOINT** | Recruiting imagery analysts, mappers, source-derived photo and facility description |
| **HUMINT on OSINT** | Source guidance on what to read, who to follow, what publications matter |
| **HUMINT on MASINT** | Recruiting weapons engineers, nuclear physicists, BW/CW program scientists |
| **HUMINT on CI** | Recruiting adversary CI officers (the highest-value HUMINT target set) |
| **HUMINT on Targeting** | Source-derived PID, network mapping, target nomination |
| **SIGINT on HUMINT** | Detecting clandestine contact via comms; identifying case officers via tradecraft signatures |
| **SIGINT on SIGINT** | Cryptanalysis, TA against adversary SIGINT |
| **SIGINT on CI** | Detecting hostile penetration via adversary handler comms |
| **GEOINT on HUMINT** | Surveillance imagery of meeting sites; pattern of life on suspect officers |
| **GEOINT on CI** | Surveillance imagery of suspected adversary intelligence officers |
| **GEOINT on MASINT** | Multispectral, HSI, SAR feeding signature libraries |
| **OSINT on everything** | Civil baseline, biographic enrichment, attribution, validation |
| **MASINT on HUMINT** | Polygraph (questionable validity but doctrinally used) |
| **MASINT on CI** | TSCM (technical surveillance countermeasures), TEMPEST |
| **All-Source on All-Source** | Red Team analysis, devil's advocacy, alternative analysis |
| **CI on every discipline** | The inversion described in §12 |
| **Targeting on Targeting** | Counter-targeting, deception, OPSEC for friendly targeting cycles |

The receiving agent should treat this matrix as a checklist when evaluating an intelligence problem. If the matrix has empty cells where they ought to be populated — e.g., a HUMINT-heavy operation with no GEOINT corroboration or no CI vetting — that is itself a finding.

## 14. The Big Failure Modes — Across the Enterprise

Each compendium documents its own failure modes. The orchestrator-level failure modes — the ones that cut across multiple disciplines — are these.

| Failure Mode | Description | Cross-Cutting Indicator | Countermeasure |
|---|---|---|---|
| **Single-source dependence** | A judgment rests on one source that has not been corroborated | Curveball, Tonkin Gulf, many HUMINT failures | Mandate multi-source PID for high-consequence judgments; flag single-source reporting explicitly |
| **Mirror-imaging** | The analyst assumes the adversary thinks like the analyst | India 1998 nuclear test surprise, Pearl Harbor, Yom Kippur | Red Team, Team A/B, ACH with adversary hypotheses explicitly constructed |
| **Confirmation bias amplification** | Each new piece of evidence is filtered through a favored hypothesis | Iraq WMD 2002 | ACH with disconfirmation focus, Key Assumptions Check |
| **Politicization** | Analytic product is shaped by policymaker preference | Iraq 2002 NIE, Vietnam estimates 1965–67 | Independence of judgment standard (ICD 203 #2), Analytic Ombudsman |
| **Layering** | Analysts build on prior judgments without revisiting underlying evidence | Iraq WMD layering on UNSCOM-era confidence | Periodic re-baselining; "starting from scratch" exercises |
| **Stovepipe failure** | Disciplines do not share with each other | 9/11 connect-the-dots failure | Cross-discipline fusion cells; integrated all-source teams; ICD 208 dissemination standard |
| **Collection inertia** | Old collection plans persist past their utility | Many post-Cold-War platforms collecting against vestigial targets | Periodic PIR-to-CR audit; sunset clauses on collection requirements |
| **PED bottleneck** | Collection outpaces processing/exploitation capacity | Most modern collection systems | Investment in PED, ML-assisted triage, prioritized exploitation |
| **Source-rating drift** | A source initially rated B-2 (usually reliable, probably true) drifts to A-1 (completely reliable, confirmed) without re-evaluation | Multiple HUMINT failures, including Curveball | Periodic source re-validation; Admiralty Code application discipline |
| **Confidence inflation** | "Low confidence" assessments are restated as "moderate" or "high" in summarization | Briefing-by-briefing degradation of dissent | KJ language audit; quote-the-NIE rule for derivative products |
| **CI under-application** | Adversary CI activity is not factored into source/SIGINT/GEOINT reliability assessments | Ames, Hanssen, Stakeknife | CI question asked before analytic question; CI presence on every fusion cell |
| **Estimative-language laxity** | "Possible," "could," "may" used where ICD 203 lexicon is required | Most journalistic intelligence summaries; many briefings | Style-guide enforcement; KJ language audit |
| **Feedback-loop failure** | No mechanism to tell collection what worked and what didn't | Endemic across IC | Customer feedback discipline; product utility metrics |

The receiving agent should treat this table as the cross-cutting checklist when reading any intelligence product, drafting any assessment, or evaluating any source. Most catastrophic intelligence failures — Pearl Harbor, Tet, Yom Kippur, the Shah's fall, Soviet collapse, Iraq WMD, 9/11 — combine three or more of these failures simultaneously.

## 15. Tradecraft Standards Across the Enterprise

The standards documents the receiving agent should be aware of, by discipline:

| Domain | Standard | What It Governs |
|---|---|---|
| **Analytic standards** | ICD 203 | Quality of finished analytic product |
| **Sourcing in product** | ICD 206 | How sources are described in finished product |
| **Analytic product format** | ICD 208 | How finished product is structured and disseminated |
| **HUMINT** | ICD 304, ICD 310, FM 2-22.3, AR 381-100 series | HUMINT collection, source operations, interrogation |
| **SIGINT** | EO 12333, FISA, USSID 18 (public level) | SIGINT collection, minimization, US persons rules |
| **GEOINT** | ICD 113, 10 USC §467, NSG framework | GEOINT functional management, accuracy standards |
| **OSINT** | ICD 301, ATP 2-22.9, AJP-2.9 | Open-source collection and reporting |
| **MASINT** | ICD 304, ATP 2-22.4 | MASINT collection and signature library |
| **CI** | EO 12333, ICD 700, ICD 750, DoDD 5240.02, FM 2-22.2 | CI collection, programs, protection |
| **Targeting** | JP 3-60, CJCSI 3370.01, AJP-3.9, DoD Law of War Manual | Joint targeting, target development, LOAC |
| **Source reliability** | Admiralty Code (A1–F6) | Cross-INT source evaluation |
| **Estimative language** | ICD 203 lexicon | Probability and confidence expression |

Each compendium renders the standards relevant to its discipline in depth. This table is the index.

## 16. Reading Order for the Downstream Agent

The receiving agent should read the compendiums in this order for maximum coherence:

1. **00-orchestrator-overview.md** (this file) — the operating manual
2. **06-allsource-compendium.md** — the synthesis discipline that ties everything together; read second so subsequent single-source readings have a frame
3. **04-osint-compendium.md** — the lightest entry, builds the civil baseline mental model
4. **03-geoint-compendium.md** — physical observables, terrain, the MCOO
5. **02-sigint-compendium.md** — externals, pattern of life, the legal regime
6. **01-humint-compendium.md** — intent, the agent acquisition cycle, the failure mode set
7. **05-masint-compendium.md** — the signature disciplines that detect what others can't
8. **07-ci-compendium.md** — the inverter; read after the six INTs because CI's job is to apply to all of them
9. **08-targeting-compendium.md** — the output discipline that turns intelligence into action

After this sequence, the receiving agent should be able to:

- Identify which discipline owns which kind of question.
- Diagnose a single-source report's likely weak spots before relying on it.
- Plan a multi-INT collection package against an arbitrary intelligence question.
- Write a finished analytic product to ICD 203 standard.
- Critique an existing analytic product against the nine ICD 203 standards.
- Build a target intelligence package to JP 3-60 standard.
- Apply ACH and the other SATs to a real analytic problem.
- Recognize the cross-cutting failure modes when they appear.

## 17. What This Compendium Is Not

A short list of things the receiving agent should not confuse this compendium with:

- **It is not classified.** Every word is doctrinal abstraction from open sources. The receiving agent should not treat anything in this repository as CUI, FOUO, or higher.
- **It is not operational.** Specific TTPs (tradecraft, techniques, procedures) at the operational level are deliberately not included. Where operational specifics would be required for a real-world task, the receiving agent must obtain them from properly cleared and authorized sources.
- **It is not jurisprudence.** The legal regime governing intelligence operations (EO 12333, FISA, the AECA, the Hughes-Ryan Amendment, the National Security Act, IRTPA, Title 10 vs Title 50, the Geneva Conventions, the Detainee Treatment Act, the Army Field Manual, the Law of War Manual) is summarized only at the doctrinal level. The receiving agent must consult counsel and current statute for any actual legal question.
- **It is not exhaustive.** Each compendium prioritizes substance over completeness. There are books, doctrinal publications, and cases not covered. The selection is doctrinally representative, not encyclopedic.
- **It is not infallible.** Doctrine evolves. The receiving agent should treat anything in this compendium as a 2025–2026 snapshot and verify against current sources for high-consequence decisions.

## Sources for This Overview

The synthesis above draws on the same source corpus that informs the individual compendiums. The most consequential underlying works:

- JP 2-0, Joint Intelligence
- JP 2-01, Joint and National Intelligence Support to Military Operations
- JP 2-01.3 / ATP 2-01.3, Intelligence Preparation of the Operational Environment
- JP 3-60, Joint Targeting
- ICD 203, Analytic Standards
- ICD 206, Sourcing Requirements
- ICD 208, Maximizing the Utility of Analytic Products
- ICD 304, Human Intelligence
- ICD 700, Protection of National Intelligence
- ICD 750, Counterintelligence Programs
- EO 12333, United States Intelligence Activities
- Sherman Kent, "Strategic Intelligence for American World Policy"; "Words of Estimative Probability"
- Richards Heuer, "Psychology of Intelligence Analysis"
- Heuer & Pherson, "Structured Analytic Techniques for Intelligence Analysis"
- Mark Lowenthal, "Intelligence: From Secrets to Policy"
- Loch Johnson, "National Security Intelligence"
- Robert Clark, "Intelligence Analysis: A Target-Centric Approach"
- Stanley McChrystal, "Team of Teams" (F3EAD origin)
- 9/11 Commission Report
- WMD Commission Report (Iraq WMD)
- Roberta Wohlstetter, "Pearl Harbor: Warning and Decision"

CLASSIFICATION: UNCLASSIFIED — Open-source doctrinal abstraction. End of file.
