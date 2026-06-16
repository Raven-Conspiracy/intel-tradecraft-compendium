# OPEN-SOURCE INTELLIGENCE: A TRADECRAFT COMPENDIUM

**Classification: UNCLASSIFIED**
**Prepared: June 2026**
**For: Downstream analytic use — zero external library access assumed**

---

## ABSTRACT

This compendium provides a self-contained reference on Open-Source Intelligence (OSINT) tradecraft for an analyst or automated system operating without access to external libraries, classified holdings, or live internet resources. It covers the doctrinal foundations of OSINT across United States, NATO, and allied frameworks; the core frameworks and analytical techniques practitioners apply; canonical books and thinkers who shaped the discipline; worked historical cases demonstrating OSINT methodology in practice; failure modes and their mitigations; tradecraft standards with full tabular reference; and a glossary of 100-plus terms. All content is drawn from publicly available doctrine, published research, court records, and open investigative journalism. No operational specifics beyond published public doctrine are included. No classified materials are cited or referenced. The compendium is intended as a durable reference that enables independent analytical practice without recourse to external resources.

---

## SECTION 1: WHAT OSINT IS

### 1.1 Definition Under Law and Doctrine

**10 USC 467 (as amended by the Intelligence Reform and Terrorism Prevention Act of 2004, IRTPA)** provides the statutory definition of Open-Source Intelligence. The text reads: "The term 'open-source intelligence' means intelligence that is produced from publicly available information and is collected, exploited, and disseminated in a timely manner to an appropriate audience for the purpose of addressing a specific intelligence requirement." This definition carries three structural elements that distinguish OSINT from raw information collection: it must respond to a specific requirement; it must pass through collection, exploitation, and dissemination; and it must reach an appropriate audience. Information that is publicly available but not subjected to this process is not OSINT under law — it is publicly available information (PAI), a broader and less demanding category.

**The IRTPA (Public Law 108-458, 17 December 2004)** was the legislative response to the 9/11 Commission's findings. Among its intelligence community restructuring provisions, the IRTPA created the position of Director of National Intelligence and mandated a series of structural reforms. One of its findings was that the intelligence community had systematically underinvested in open-source collection and analysis. The legislation explicitly directed the DNI to establish an Open Source Center and to develop open-source capabilities as a priority. ICD 301, issued by DNI Negroponte in 2006, gave institutional effect to this mandate.

### 1.2 Distinctions: PAI, CAI, GAI, OSINF vs. OSINT

The field uses a vocabulary of overlapping but distinct terms that must be precisely understood to avoid analytic confusion.

| Term | Full Name | Definition | Doctrinal Source |
|------|-----------|-----------|-----------------|
| PAI | Publicly Available Information | Any information published or broadcast for public consumption, available to anyone without legal or access restriction | ATP 2-22.9, IC OSINT Strategy 2024 |
| CAI | Commercially Available Information | Information available for purchase from commercial data brokers, imagery providers, database services; requires financial transaction but not legal compulsion or clandestine access | IC OSINT Strategy 2024 (January 2024 formal incorporation) |
| GAI | Gray Literature | Published material outside conventional commercial or peer-reviewed channels; includes policy documents, working papers, NGO reports, military doctrinal publications, conference proceedings | NATO OSINT Handbook; ATP 2-22.9 |
| OSINF | Open-Source Information | PAI that has been assembled or compiled but not yet subjected to the intelligence process; a news article, a database entry, a government publication at this stage | ATP 2-22.9 |
| OSINT | Open-Source Intelligence | OSINF that has been deliberately collected against specific requirements, processed, analyzed, and disseminated as a finished intelligence product | 10 USC 467; ICD 301; ATP 2-22.9 |
| OSINT-V | Validated OSINT | OSINT that has been corroborated and endorsed by a cleared all-source analyst; carries more weight in classified intelligence products | ATP 2-22.9; Robert Steele canon |

**The critical distinction between PAI and OSINT** is not the content of the underlying information but the process applied to it. A social media post is PAI. A social media post that has been collected against a specific requirement, evaluated for source reliability and information credibility, cross-referenced with other collection, analyzed for its intelligence meaning, and disseminated in a finished product is OSINT. This distinction has institutional implications: PAI can be collected by anyone; OSINT production requires an intelligence process and professional tradecraft standards.

**CAI** entered formal US intelligence doctrine in January 2024, when the IC OSINT Strategy explicitly incorporated commercially available information into the OSINT umbrella. This reflected practical reality: commercial satellite imagery, commercial signals data, commercial data broker holdings, and commercial social media analytics tools had become indispensable to intelligence work. The IC's formal definition of OSINT now encompasses both freely available PAI and purchased CAI, provided the acquisition pathway does not involve legal compulsion or clandestine means.

**Gray literature** occupies an important intermediate space. It is published — in the sense that it exists in the public record — but it is not indexed or widely distributed by commercial publishers. Government white papers, military doctrine documents, NGO field reports, think-tank working papers, and academic preprints are all gray literature. For OSINT purposes, gray literature is often more operationally specific and analytically useful than formally published material, precisely because it does not undergo the smoothing and generalization that commercial publication imposes. It requires specific evaluation: authorship and institutional affiliation must be assessed, the absence of peer review noted, and any institutional agenda or funding source considered as a potential source of bias.

### 1.3 The Open Source Center and Open Source Enterprise: Institutional History

**Phase 1: The Foreign Broadcast Information Service (FBIS), 1941–2005.** The FBIS was established in 1941 to monitor Axis shortwave broadcasts. Over sixty-four years it expanded to cover global radio, then television, then internet media, producing daily translated summaries of foreign press and broadcast content — called the "Open Source Collection" — that were consumed widely across the US government, military establishment, and diplomatic community. FBIS translated foreign-language content and assembled it into formatted products, but its mission was narrow: collect and translate. Analytical work beyond translation was largely outside its mandate.

**Phase 2: The DNI Open Source Center (OSC), 2005–2015.** DNI John Negroponte and CIA Director Porter Goss jointly announced the creation of the OSC in November 2005, in parallel with the signing of ICD 301. The OSC absorbed FBIS and expanded its mandate substantially. The CIA served as executive agent, with OSC director appointed by and reporting to the D/CIA. The OSC's expanded mission encompassed: collection from internet, satellite imagery, commercial databases, and social media (in addition to traditional broadcast and print); analysis, not just translation; research into new collection technologies; training for IC analysts and collectors; and IT management to facilitate government-wide access to open-source holdings. The OSC established a National Open Source Committee (NOSC) drawing senior executives from CIA, NSA, NGA, DIA, DHS, State/INR, FBI, and other IC elements to coordinate community-wide open-source strategy. An Open Source Board of Advisors drew expertise from outside government. The OSC also built an internet exploitation capability — systematic collection, analysis, and archiving of publicly available web content — that had no predecessor at FBIS.

**Phase 3: The Open Source Enterprise (OSE), 2015–present.** CIA Director John Brennan's 2015 organizational restructuring consolidated CIA into four main directorates, including a new Directorate of Digital Innovation (DDI). The OSC was redesignated the Open Source Enterprise and incorporated into the DDI. The name change was substantive: the shift from "Center" to "Enterprise" signaled a conceptual expansion from a primarily collection-and-translation organization to an enterprise-wide digital intelligence capability. The OSE retained the role of IC center of excellence for open-source collection, analysis, and tradecraft, with the D/CIA designated as OSINT Functional Manager (OSFM) — the IC's senior governance authority for the discipline. Randy Nixon, previously CIA's Director of Digital Futures, was appointed OSE director in December 2022. The OSE's ongoing mission: collecting, analyzing, and disseminating publicly available information of intelligence value; developing and maintaining OSINT tradecraft standards; and training IC analysts in open-source methods.

### 1.4 Why OSINT Often Outperforms Classified Collection for Context

The persistent institutional prejudice in favor of classified intelligence over open-source intelligence rests on a false premise: that secrecy is a proxy for value. Professional practitioners and formal doctrine have repeatedly documented five structural areas where OSINT provides superior or equivalent value.

**Shareability.** OSINT products derived from unclassified sources can be shared across classification barriers — with coalition partners who lack clearances, with law enforcement agencies that operate on different classification regimes, with non-governmental organizations operating in theater, with policymakers who lack clearances, and with the public in accountability contexts. Classified intelligence, regardless of its analytical quality, is useless to audiences that cannot receive it. AJP-2.9 explicitly treats OSINT as a coalition-enabling discipline for this reason.

**Timeliness.** For rapidly developing events, social media and open broadcast channels produce information in minutes. Classified collection systems require tasking, collection, processing, and dissemination pipelines that typically operate on longer timelines. During the MH17 shootdown, open-source evidence identifying the missile launcher was publicly assembled within twenty-four hours; formal classified assessments followed later.

**Volume and breadth.** The volume of publicly available information is orders of magnitude larger than the volume of information accessible through classified collection. Stephen Mercado's calculation — that the IC operated on "roughly 2% of the relevant multilingual information" available in the world's open-source domain — captures this asymmetry. A classified collection system that covers a fraction of the available information universe cannot provide equivalent context to a systematic exploitation of open sources.

**Verifiability and transparency.** Classified intelligence conclusions cannot be independently verified by their consumers. OSINT-based analysis can be reproduced, checked, and challenged by any analyst with access to the same sources. This transparency is both a quality-control mechanism and an accountability feature: OSINT that is wrong can be publicly corrected.

**Cost.** Classified intelligence collection is extraordinarily expensive. Human intelligence (HUMINT) operations require personnel recruitment, training, and deployment; signals intelligence (SIGINT) requires technical systems of enormous cost. Open-source collection is, at the margin, cheap. The IC OSINT Strategy 2024-2026 explicitly states that classified collectors should not be tasked against targets "already covered by open sources" — an acknowledgment that open-source coverage should be systematically checked before expensive classified collection is tasked.

---

## SECTION 2: DOCTRINAL FOUNDATIONS

### 2.1 ICD 301 — National Open Source Enterprise (2006)

Intelligence Community Directive 301 was signed by DNI Negroponte on 11 July 2006. It was the first formal DNI-level policy instrument governing open-source activities across all IC elements. It was rescinded in 2012 as its functions were absorbed into revised community-wide directives, but the institutional architecture it created persists.

**ICD 301's key policy mandates:**

| Mandate | Content |
|---------|---------|
| Centralized strategy | Programmatic oversight and evaluation under the Assistant Deputy Director of National Intelligence for Open Source (ADDNI/OS) |
| Distributed execution | Central strategy with decentralized execution across IC elements |
| Sharing requirement | IC elements required to share open-source information and tools to the maximum extent permitted by law, avoiding duplication |
| Validation obligation | All open-source exploitation must establish "appropriate source/information validation and verification procedures" per DNI standards |
| Product standing | Open-source reporting and analysis are explicitly "intelligence products" with equivalent standing to HUMINT- or SIGINT-derived products |
| Governance | Established the National Open Source Committee (NOSC), chaired by ADDNI/OS, with senior executives from CIA, NSA, NGA, DIA, DHS, State/INR, FBI |
| External expertise | Created authority for an Open Source Board of Advisors drawing on expertise outside government |

The directive's most consequential doctrinal innovation was its explicit statement that open-source products carry the same standing as products derived from classified disciplines. This formally disposed of the institutional prejudice — persistent in the IC before 2006 — that OSINT was a second-tier discipline whose outputs required classified validation before they counted as intelligence.

### 2.2 ATP 2-22.9 — Open-Source Intelligence (US Army, July 2012)

Army Techniques Publication 2-22.9 is a 91-page unclassified doctrine document addressed primarily to division-level audiences and below. The July 2012 edition is the publicly available full text; a June 2017 update exists in partially redacted form.

ATP 2-22.9 draws a distinction between open sources (sources of information not under direct US government control) and publicly available information ("any information that has been published or broadcast for public consumption"). OSINT is not merely collecting PAI — it is PAI subjected to the intelligence process: requirements-driven, systematically collected, processed, analyzed, and disseminated as a finished product.

**ATP 2-22.9's four-tier source classification:**

| Tier | Term | Description |
|------|------|-------------|
| 1 | Open-Source Data (OSD) | Raw print, broadcast, internet, or commercial data with no filtering or analysis applied |
| 2 | Open-Source Information (OSIF) | Data assembled into coherent form (news article, database entry) — filtered but not exploited for intelligence value |
| 3 | Open-Source Intelligence (OSINT) | OSIF that has been deliberately discovered, discriminated, distilled, and disseminated in response to intelligence requirements |
| 4 | Validated OSINT (OSINT-V) | OSINT corroborated and endorsed by a cleared all-source analyst; carries elevated weight in classified products |

The manual's structural concerns center on a paradox: over-reliance on classified databases has left military personnel "uninformed and ill-prepared to capitalize on the huge reservoir of unclassified information." Classification concerns can "undermine the ability to disseminate inherently unclassified information" — a structural problem in which OSINT processed through classified systems loses the shareability that is its principal comparative advantage. ATP 2-22.9 positions OSINT as particularly valuable for situational awareness, pattern-of-life analysis, force protection, targeting support, and civil information management. It emphasizes that OSINT collectors must practice counterintelligence awareness: the act of collection itself — what search terms are entered, which accounts are queried — can reveal collection priorities to adversaries who monitor their own digital footprint.

### 2.3 AJP-2.9 — Allied Joint Doctrine for Open-Source Intelligence (NATO, Edition A Version 1, June 2019)

AJP-2.9 is promulgated under STANAG 6522 and describes how OSINT activities are "planned, conducted and assessed in NATO, with a focus on the operational level." An Edition B Version 1 was published in August 2025, reflecting continued doctrinal refinement.

**AJP-2.9's definition:** "OSINT is derived from the systematic collection, processing, exploitation, and dissemination (CPED) of open source information, in any form, in response to intelligence requirements."

**AJP-2.9's structural contributions:**

| Feature | Content |
|---------|---------|
| JISR integration | Situates OSINT explicitly within the Joint Intelligence, Surveillance, and Reconnaissance process; OSINT must coordinate with HUMINT, SIGINT, IMINT/GEOINT, MASINT |
| PAI breadth | Codifies that PAI includes "any information or material posted on the Internet, published, broadcast (radio and television), or provided for general consumption" |
| Coalition sharing | Addresses OSINT as uniquely shareable across national caveats and with non-NATO partners and NGOs |
| Planning integration | Provides guidance on OSINT planning within intelligence requirements management cycles and the role of OSINT officers at joint force headquarters |
| Admiralty Code | Contains the normative version of the source-and-information rating system (the Admiralty Code) |

AJP-2.9's treatment of OSINT as a coalition-enabling discipline is its most operationally distinctive feature. Because OSINT is by definition derived from unclassified sources, it can be shared with partner nations who lack full NATO access and with non-governmental organizations operating in theater. This makes OSINT uniquely valuable in coalition environments where classified sharing is legally or politically constrained.

### 2.4 The IC OSINT Strategy 2024–2026

Released jointly by ODNI and CIA on 8 March 2024, the IC OSINT Strategy 2024-2026 is the first community-wide strategy specifically governing open-source intelligence. DNI Avril Haines described it as "the beginning of a long-term process that will professionalize the OSINT discipline, transform intelligence analysis and production."

The strategy establishes the D/CIA as OSINT Functional Manager (OSFM), with day-to-day functions vested in the Director of the Open Source Enterprise (D/OSE). The Defense Intelligence Enterprise Manager for OSINT at DIA and the IC OSINT Executive at ODNI (Jason Barrett, appointed October 2023) provide parallel governance tracks.

**The Four Strategic Focus Areas:**

| Focus Area | Core Actions |
|------------|-------------|
| 1. Coordinate PAI/CAI acquisition and expand sharing | IC Data Officers coordinate acquisition based on mission needs; centralized multi-domain data catalog; common OSINT platforms; pathway to deliver IC OSINT products to broader US government |
| 2. Establish integrated open-source collection management | Deconflict capabilities to avoid "wasting sensitive collection capabilities to obtain intelligence derivable from open sources"; new community-wide collection orchestration |
| 3. Drive OSINT innovation | Accelerate AI, ML, and human language technology to process open-source data at scale; test on unclassified systems; partner with industry and academia |
| 4. Develop next-generation OSINT workforce and tradecraft | Standardized training; professional "OSINT officer" cadre; updated tradecraft standards; OSINT community at forefront of IC in testing emerging tools |

The January 2024 publication of a new OSINT definition — explicitly including CAI alongside PAI — represents a substantive doctrinal modernization. The strategy's explicit statement that classified collectors should not be tasked against targets already covered by open sources constitutes a formal instruction to the IC to check open-source coverage before initiating expensive classified collection.

**The DoD OSINT Strategy 2024-2028** (published October 2024, replacing the 2012-2017 strategy) parallels the IC strategy: "OSINT is the premier source of intelligence information for decisionmakers and warfighters," with the goal of making OSINT the "first resort" source. DIA is designated the Defense Intelligence Enterprise Manager (DIEM) for OSINT by DoD Directive 5105.21 (January 2023).

### 2.5 NATO AJP-2.9, OSC Tradecraft Notes, NIU OSINT Guidance

The NATO StratCom Centre of Excellence (Riga, Latvia) publishes practitioner-oriented methodology alongside the formal AJP-2.9 doctrine. Its "Handbook of Russian Information Warfare" and annual "Social Media as a Tool of Hybrid Warfare" reports represent the most systematic publicly available NATO treatment of adversarial information environment analysis.

The National Intelligence University (NIU) — the IC's professional education institution — has published OSINT methodology guidance oriented toward analyst training. NIU materials emphasize the integration of OSINT with all-source analysis: OSINT is not a standalone product line but an input to the all-source analytic process alongside HUMINT, SIGINT, IMINT, and MASINT. NIU tradecraft notes on source evaluation apply the Admiralty Code and emphasize the cascade citation problem as the single most common OSINT analytic failure.

The Open Source Enterprise publishes periodic tradecraft updates that are not widely available publicly but whose methodological principles are reflected in IC Directive ICS 206-01 (Dissemination of PAI, CAI, and OSINT in Analytic Products, December 2024), which requires that PAI, CAI, and OSINT cited in disseminated analytic products be "discoverable and retrievable." This citation standard is a significant tradecraft advancement: it operationalizes transparency by requiring that the evidentiary chain in any OSINT-based product be traceable to specific, accessible source material.

### 2.6 EU INTCEN OSINT Practice

The European Union Intelligence and Situation Centre (EU INTCEN), operating under the European External Action Service, is the EU's civilian intelligence analysis body. It provides intelligence analysis to EU institutions and member states based substantially on open-source collection, supplemented by intelligence shared by member state services. Because EU INTCEN lacks independent clandestine collection capabilities, its analytical product is disproportionately OSINT-driven relative to member-state national intelligence services.

EU INTCEN's OSINT practice reflects the coalition-sharing imperative identified in AJP-2.9: its products must be shareable with EU institutions and officials who lack clearances for classified member-state intelligence. The EUvsDisinfo project, operated by the EEAS East StratCom Task Force (a separate but related entity), provides public-facing disinformation case documentation that applies OSINT methodology to the identification and rebuttal of Kremlin-attributed false narratives.

---

## SECTION 3: CORE FRAMEWORKS

### 3.1 The OSINT Intelligence Cycle

OSINT follows the standard intelligence cycle as applied to open-source collection. The IC formally recognizes six steps; most practitioner literature uses five.

**Phase 1: Planning and Direction.** The most consequential phase. What question must be answered? What is the Key Intelligence Question (KIQ) or Specific Intelligence Requirement (SIR)? Who are the consumers? What is the time constraint? What sources are acceptable? What are the OPSEC implications of collection activity? A defined requirement prevents collection from collapsing into undifferentiated data hoarding — the single most common OSINT failure. Planning also establishes chain-of-custody and evidentiary standards for legal or accountability purposes.

**Phase 2: Collection.** Acquisition of open-source data against defined requirements. Best practices: start broad and narrow through successive passes; automate ongoing collection (Google Alerts, RSS feeds, API queries); document the time and method of each acquisition; create redundant archives of perishable content (social media posts, web pages). Collection must be documented for reproducibility: a finished product that cannot be traced to specific, accessible collection events is not intelligence — it is assertion.

**Phase 3: Processing.** Raw collection is normalized, translated, transcribed, and formatted for analysis. Processing includes: deduplication; translation and transliteration; metadata extraction; format conversion (audio to text, image to labeled dataset); and initial triage. Structured source evaluation using the Admiralty Code is applied during processing. The scale problem emerges here: a social media collection sweep may yield tens of thousands of items, of which a fraction are analytically relevant.

**Phase 4: Analysis and Production.** The intellectual core. Analysis applies structured analytic techniques to processed collection to answer requirements. OSINT-specific analytic methods include: geolocation and chronolocation of imagery; network analysis of social media connections; link analysis of organizational relationships; pattern-of-life reconstruction; timeline reconstruction; and cross-source corroboration. Production creates a finished intelligence product — report, brief, database entry, visual — in the format appropriate to the consumer. The analytic product must state the confidence level in each finding and explicitly note limitations and gaps.

**Phase 5: Dissemination.** Delivery to consumers with handling markings, context, and sourcing. OSINT dissemination differs structurally from classified intelligence: products may be publishable, shareable with non-cleared partners, and entered as evidence in legal proceedings. OSINT products disseminated publicly carry heightened responsibilities around source protection (protecting private individuals in collection), legal standing, and accuracy. The "bottom line up front" (BLUF) model structures dissemination: key findings first, supporting evidence following.

**Phase 6: Evaluation and Feedback.** Consumer feedback closes the cycle: did the product answer the question? Was the format appropriate? Did new requirements emerge? This feedback loop is the mechanism by which OSINT practice improves institutionally.

### 3.2 Source Taxonomy

**Six canonical OSINT source categories (synthesizing ATP 2-22.9, AJP-2.9, and practitioner literature):**

| Category | Examples | Evaluation Notes |
|----------|---------|-----------------|
| Media | Newspapers, magazines, television, radio, online news, blogs, podcasts | Evaluate editorial standards, funding sources, track record on topic area; distinguish reporting from commentary |
| Public data / government records | Government budgets, census data, regulatory filings, court records, property records, corporate registrations, patent filings | Generally high reliability on administrative facts; watch for delay between event and public filing |
| Gray literature | Policy documents, working papers, NGO reports, military doctrine, think-tank publications, academic preprints, conference proceedings | Evaluate authorship, institutional affiliation, funding; absence of peer review is a quality risk |
| Direct observation / site visit | Photography, direct reporting, witness accounts, environmental sampling | First-hand collection; document conditions of observation, training and access of observer |
| Professional and academic publications | Peer-reviewed journals, professional conference papers, technical standards, expert testimony | Peer review reduces but does not eliminate error; check for retraction, citation context, author affiliation |
| Commercial data | Data broker holdings, commercial satellite imagery, commercial signals data, social media analytics, financial market data | Requires acquisition; evaluate vendor methodology, data provenance, temporal currency |

### 3.3 PAI vs. CAI: Distinction and Acquisition Pathways

The 2024 doctrinal incorporation of CAI alongside PAI reflects a significant practical evolution. The distinction is not about content — the same piece of information may exist as both PAI (if publicly visible) and CAI (if compiled into a commercial database and sold). The distinction is about acquisition pathway and cost.

| Dimension | PAI | CAI |
|-----------|-----|-----|
| Acquisition method | No cost; no transaction required; available to anyone | Requires purchase, subscription, or contract |
| Legal framework | No legal compulsion involved; no clandestine access | Commercial transaction; no legal compulsion; no clandestine access |
| Examples | News articles, government websites, social media, court records | Commercial satellite imagery, data broker holdings, commercial financial data, licensed database access |
| IC procurement approach | Direct collection by analysts | Coordinated acquisition through IC Data Officers; tracked in multi-domain data catalog |
| Ethical considerations | Privacy concerns arise from aggregation even of individually public data | Privacy concerns from commercial data broker holdings; legal restrictions on use in domestic law enforcement contexts |

The aggregation problem is significant for both PAI and CAI: individually innocuous data points, aggregated across multiple sources, can produce a highly sensitive composite profile of a private individual. The Fourth Amendment implications of government acquisition of aggregated CAI about US persons remain unsettled in US law.

### 3.4 Search Craft: Boolean Operators and Advanced Search Operators

**Boolean operators** are the foundational syntax of precise search. In most search engines and database systems:

| Operator | Function | Example |
|----------|---------|---------|
| AND | Both terms must be present | "missile" AND "launcher" |
| OR | Either term may be present | "Buk" OR "Buk-M1" |
| NOT / minus sign | Exclude the term | "Syria" NOT "Turkey" |
| Quotation marks | Exact phrase match | "surface-to-air missile" |
| Parentheses | Group operators | ("missile" OR "rocket") AND "Ukraine" |
| Wildcard (*) | Substitute for unknown word | "chemical * attack" |

**Google advanced search operators (dorks):** These operators focus retrieval against specific structural characteristics of indexed web pages. They are the basis of "Google dorking" — using advanced search syntax to find misconfigured servers, exposed documents, and unlisted content.

| Operator | Function | Example |
|----------|---------|---------|
| site: | Restrict to specific domain or site | site:mil filetype:pdf OSINT |
| filetype: | Restrict to specific file extension | filetype:xlsx "personnel roster" |
| intitle: | Search within page title only | intitle:"index of" "passport" |
| inurl: | Search within URL | inurl:admin login |
| intext: | Search within page body | intext:"not for public release" |
| cache: | View Google's cached version of a page | cache:bellingcat.com |
| before: / after: | Restrict by date | "MH17" before:2014-08-01 after:2014-07-17 |
| related: | Find similar pages | related:bellingcat.com |
| link: | Find pages linking to a URL (deprecated) | link:bellingcat.com |

**Bing-specific operators:**

| Operator | Function |
|----------|---------|
| linkfromdomain: | All indexed links from a specified domain |
| loc: | Restrict to specific country |
| ip: | Search by IP address |

### 3.5 Specialized Search Engines

**Academic:** Google Scholar covers peer-reviewed journals, books, theses, court opinions, and patents. Semantic Scholar applies AI to academic literature for semantic search — useful when exact terminology differs across disciplines. PubMed specializes in biomedical literature. JSTOR covers humanities and social sciences. SSRN covers pre-publication social science and legal scholarship. ArXiv covers physics, mathematics, computer science, and related disciplines.

**Code repositories:** GitHub Advanced Search allows searching code, commits, issues, users, and repositories. Filters include language, repository size, creation date, and file content. GitLab search operates similarly. Code repositories are increasingly significant OSINT sources: software developers inadvertently expose credentials, configuration files, infrastructure specifications, and personally identifying information in public repositories.

**Image verification:**
- **Google Images / Google Lens:** Largest general index; strong on commercial content, landmarks, products, and widely distributed images. Google Lens adds object recognition for equipment, logos, and scenes.
- **Yandex Images:** Most powerful for facial recognition and person identification in Russian and Eastern European digital spaces. Heavily indexes VKontakte, Odnoklassniki, Cyrillic-language content. Indispensable for investigations with Russian/Ukrainian subjects.
- **TinEye:** Focused on exact and near-exact image matching. Strength is finding repurposed images; provides earliest known use dates enabling approximate dating of image origin.
- **Bing Visual Search:** Can crop and search within an image, isolating a specific element for targeted reverse search.

**Web archives:**
- **Wayback Machine (archive.org):** Over 800 billion web pages archived since 1996. Provides point-in-time captures for pages since deleted or modified. Best practice: archive relevant pages in real time during an investigation; do not rely solely on existing archives for disputed content.
- **Archive.today (also archive.is, archive.ph):** On-demand archiving. Creates a permanent, tamper-evident snapshot at the specific moment requested. Captures dynamic web content more reliably than Wayback Machine in many cases. Standard tool for preserving evidence in information operations investigations.

### 3.6 Social Media Intelligence (SOCMINT) — Doctrinal Level

SOCMINT is the subdiscipline of OSINT derived specifically from social media platforms. It has specific methodological requirements reflecting the distinctive characteristics of social media as a source environment.

**Platform-agnostic structural characteristics:**

| Characteristic | Intelligence Implication |
|----------------|--------------------------|
| Ephemerality | Content is regularly deleted or modified; collection and archiving must be immediate and continuous |
| Unverified identity | Account identity is not verified by most platforms; persona authenticity requires separate assessment |
| Algorithmic curation | What appears in a feed is determined by platform algorithms, not pure chronology; collection methods must account for algorithmic filtering |
| High volume / low signal ratio | Volume of potentially relevant content vastly exceeds analytical capacity; systematic triage is required |
| Platform-specific data access | Each platform has different API access policies, terms of service, and data availability; collection methods must be platform-specific |
| Geographic and demographic indexing | Geotagged content, hashtag tracking, and demographic filtering enable targeted collection against specific locations and communities |

**OPSEC concerns for SOCMINT collectors:** The act of viewing social media profiles and content leaves digital traces — login events, search queries, account interactions — that may be observable by the account holder or by the platform. Viewing of private or semi-public content should be conducted with care for operational security. For sensitive investigations, collection accounts should be separated from personal accounts; browser fingerprinting (see Section 3.10) is a risk. The distinction between overt collection (accepted by most doctrine and legal frameworks) and covert collection (using false personas to access restricted content) has significant legal and ethical implications that vary by jurisdiction and context.

### 3.7 Geolocation and Chronolocation from Open Imagery

Geolocation — determining where a photograph or video was taken from its visual content alone — and chronolocation — determining when — are the most technically demanding foundational OSINT techniques. The Bellingcat methodology, described in Section 4.1, provides the canonical systematic procedure.

**Geolocation workflow:**

| Step | Action |
|------|--------|
| 1. Landmark identification | Examine image for distinctive visual features: architecture, vegetation, terrain, road configurations, signage, commercial branding, infrastructure, water features |
| 2. Hypothesis generation | Use contextual clues (language, cultural markers, climate indicators, vehicle types, electrical infrastructure, script) to generate geographic hypotheses |
| 3. Satellite comparison | Check candidate locations against satellite imagery (Google Earth, Bing Maps, Sentinel Hub, Planet Labs); match building footprints, road patterns, vegetation |
| 4. Street-level confirmation | Match specific visual details using Google Street View, Yandex Panorama, Baidu Maps, Mapillary |
| 5. Shadow analysis | For precise confirmation, analyze shadow directions relative to sun position using SunCalc or ShadowCalculator |
| 6. Documentation | Create side-by-side comparison images; result must be reproducible by independent analyst |

**Chronolocation indicators:**

| Indicator | Method |
|-----------|--------|
| Shadow length and azimuth | SunCalc: input candidate latitude/longitude and date, match shadow direction visible in image to derive time window |
| Construction and environmental state | Building construction stage, opened businesses, storm damage, seasonal foliage, event banners — dateable by reference imagery |
| Social media cross-reference | User-uploaded content geotagged to same location often provides date-stamped reference imagery |
| Weather cross-reference | Cloud type, precipitation, snow cover — verifiable against weather archive services for specific locations and dates |

**Key OSINT geolocation tools:**

| Tool | Function |
|------|---------|
| SunCalc (suncalc.org) | Computes sun azimuth and altitude for any location, date, and time; primary shadow analysis tool |
| ShadowCalculator | Independent computation of shadow lengths from object height, latitude, date, time |
| Google Earth Pro | Historical satellite imagery via Timeline slider; measurement tools for shadow length and object height estimation |
| Sentinel Hub / EO Browser | Free medium-resolution satellite imagery (10m); five-day revisit frequency; date selection |
| Maxar SecureWatch / Planet Labs | Commercial very-high-resolution imagery (50cm for Maxar, 3-5m for Planet); purchased or publicly released |
| PeakVisor | Mountain peak identification from ridge profiles; essential for alpine imagery geolocation |

**Sun angle and shadow azimuth analysis (conceptual):** Shadow azimuth — the compass direction of a shadow — is the inverse of the sun's azimuth. Shadow length is determined by the sun's altitude above the horizon: when the sun is low (dawn, dusk, winter), shadows are long; when the sun is high (midday, summer), shadows are short. Both azimuth and altitude are uniquely determined by latitude, date, and time. Given a confirmed location (latitude/longitude) and a confirmed time window (from contextual clues), shadow analysis can narrow the date. Given a confirmed date and a candidate location, shadow direction can confirm or falsify the geographic hypothesis.

**Geolocation using vegetation and architectural patterns:** Vegetation type (tropical, temperate deciduous, conifer, steppe) constrains geographic region. Architectural styles (building materials, roof pitch, window style, balcony design), electrical infrastructure (single-phase versus three-phase wiring, transformer configurations), road markings (driving side, lane marking conventions), and commercial signage (recognizable chains, regional brands) all provide geographic hypotheses that can be tested against satellite imagery.

**License plates and signage:** Vehicle registration plates follow national and regional formats. Signage characters identify language and script. Distinctive font and layout conventions in official signage (road signs, police vehicles, government buildings) narrow geographic hypotheses. Reference databases of national license plate formats are publicly available.

### 3.8 Verification: Source Triangulation and the Admiralty Code Applied

**Source triangulation** requires independent confirmation from sources with separate collection pathways. The key analytical question is: "How many independent observers, each of whom could have observed this independently, corroborate this claim?" A single Reuters photograph republished on two hundred news sites is one source, not two hundred. Two separately geolocated witness videos from different vantage points are two independent sources.

**The cascade citation trap:** Secondary sources cite primary sources. Tertiary sources cite secondary sources. In high-velocity information environments, a claim can be attributed to "widespread reporting" when in fact all reporting traces to a single original source. Best practice: trace every claim to its original primary source; identify whether each subsequent citation genuinely adds independent evidential weight.

**EXIF analysis (conceptual):** EXIF (Exchangeable Image File Format) metadata embedded in image files may contain: camera make and model; date and time of capture; GPS coordinates; shooting parameters (aperture, shutter speed, ISO); and software processing history. EXIF metadata can provide direct geolocation and chronolocation from the camera's internal GPS. However: EXIF can be stripped by platforms (most major social media platforms strip EXIF on upload); it can be falsified; and its absence is not evidence of manipulation. EXIF presence is corroborating but not dispositive; EXIF absence requires alternative verification methods.

**Reverse image search as a verification first pass:** Run every image through all three major reverse search engines (Google Images, Yandex Images, TinEye) before applying geolocation or chronolocation analysis. The first question for any image is: "Has this appeared before?" TinEye's earliest-use dating identifies whether an image predates the event it is claimed to document. Yandex's facial recognition identifies whether a person depicted has a separate digital identity elsewhere.

**Geolocation cross-check as verification:** An image whose claimed location can be independently confirmed through geolocation passes the most rigorous visual verification available. An image that fails geolocation — whose claimed location does not match the visual environment — is contradicted by independent evidence. An image that cannot be geolocated remains at Admiralty rating F6 on the location dimension.

### 3.9 Sock Puppets and Persona Management

A sock puppet is an artificial online persona designed to appear as a genuine individual while conducting coordinated inauthentic activity. Persona management — the creation and maintenance of artificial online identities — is a technique used in both offensive information operations (by adversarial state actors) and defensive or investigative OSINT (by intelligence services and investigators conducting undercover collection).

**Detection indicators for inauthentic personas:**

| Indicator | Description |
|-----------|-------------|
| Account creation date clustering | Many accounts created within a narrow time window suggests batch creation by a centralized entity |
| Follower/following ratio anomalies | Organic accounts accumulate followers over time; sock puppets may have disproportionate following-to-follower ratios or exclusively mutual-follow patterns within a network |
| Posting pattern regularity | Human posting follows circadian rhythms; automated accounts may post at machine-regular intervals independent of time zone |
| Content uniformity | Sock puppet networks often post identical or near-identical content with minimal variation |
| Biography patterns | Sequential usernames, generic or stock-photo avatars, identical bio structures across accounts |
| Engagement anomalies | Very high engagement relative to followers (coordinated amplification from within the network) or very low engagement relative to followers (purchased followers who do not engage) |
| Account age vs. activity history | Old accounts that suddenly become highly active on a specific topic without prior engagement with that topic |

**OPSEC, attribution risk, and legal/ethical boundaries:** Using false personas for investigation purposes raises significant legal and ethical questions that vary by jurisdiction and institutional framework. In US government intelligence contexts, the use of false personas against foreign targets is authorized under specific legal authorities; against US persons it is heavily restricted. In law enforcement contexts, undercover operations using online personas are subject to separate legal standards. For civil society investigators (journalists, NGOs), the use of false personas to access restricted content may violate platform terms of service and, in some jurisdictions, computer access laws. The Bellingcat ethical framework restricts person-identification and persona-related investigative techniques to cases involving alleged serious crimes or persons holding public positions of power.

### 3.10 Operational Anonymity at the Doctrinal Level

The concept of operational anonymity in OSINT collection addresses the risk that collection activity reveals the collector's identity, interests, or collection priorities to subjects of investigation or to adversary intelligence services.

**Browser fingerprinting (conceptual):** Web browsers transmit a distinctive set of technical parameters — user agent string, screen resolution, installed fonts, browser plugins, timezone, language settings, canvas rendering characteristics — that together constitute a "fingerprint" potentially unique to a specific browser installation. A subject monitoring visits to their social media profile or website can use fingerprinting to correlate multiple visits from the same browser, even without login, even across different IP addresses.

**TLS fingerprint (conceptual):** The TLS (Transport Layer Security) handshake that initiates encrypted connections transmits parameters — cipher suite ordering, extension set, record sizes — determined by the TLS implementation. Different software stacks produce distinctive TLS fingerprints. JA3 and JA3S fingerprinting tools allow identification of the client software stack behind an encrypted connection. Sophisticated monitoring can identify clients that present a VPN exit IP but a distinctive TLS fingerprint inconsistent with a typical end-user browser.

**VPN and Tor — doctrinal framing:** VPN (Virtual Private Network) services route internet traffic through a relay server, substituting the relay's IP address for the collector's actual IP address. This provides IP-level anonymity but does not address browser fingerprinting, TLS fingerprinting, or behavioral correlation. The anonymity provided by a VPN is only as strong as the VPN provider's own security practices and legal cooperation with law enforcement. Tor (The Onion Router) routes traffic through multiple encrypted relays operated by volunteers, providing stronger IP-level anonymity at the cost of significantly reduced speed. Neither VPN nor Tor is an infallible anonymization tool for sophisticated adversaries. The doctrinal standard for operational OSINT collection at institutional level involves dedicated collection infrastructure (separate devices, isolated networks, purpose-built collection accounts) that provides separation from operational networks and personal digital identities.

### 3.11 Commercial Data Brokers and Commercial Intelligence Tools

**Maltego** is a link analysis and data visualization platform that aggregates data from multiple open and commercial sources — domain registrations, IP addresses, social media profiles, email addresses, phone numbers, organizational affiliations — and visualizes the relationships between them as a graph. Its "transforms" query external data sources programmatically, allowing an analyst to map an organizational network or an individual's digital footprint from a single seed identifier. Maltego is widely used in corporate intelligence, law enforcement, and national security OSINT. Its conceptual contribution is the automation of link discovery across heterogeneous data sources.

**Recorded Future** is a commercial threat intelligence platform that indexes and analyzes open-source content — news, social media, technical security forums, paste sites, dark web content — using machine learning to identify threat-relevant patterns. It provides structured intelligence on cyber threats, geopolitical risks, and physical security concerns, with source attribution and confidence scoring. Recorded Future's analytical model aggregates large volumes of open-source content and surfaces signals that individual analysts would likely miss in manual collection.

**Babel Street** focuses on multilingual social media and public data analytics. Its platform ingests content from social media, news, and public data sources across multiple languages, applying translation and entity extraction to enable analysts to monitor and analyze global open-source content without language fluency in each relevant language. This directly addresses the English-language bias documented in Section 3.12.

These commercial tools represent the CAI dimension of OSINT: they purchase, license, or API-access data from primary sources and provide value through aggregation, analysis, and visualization that individual analysts could not replicate manually. Their use raises the data provenance questions discussed in Section 3.3: the analyst using a commercial tool must understand what underlying data the tool accesses, how it processes and weights that data, and what its known limitations and biases are.

### 3.12 Sentiment Analysis, Network Analysis, and Link Analysis

**Sentiment analysis** applies natural language processing to text collections to classify content as positive, negative, or neutral with respect to specified entities or topics. In OSINT applications, sentiment analysis enables: tracking public opinion trends on a topic over time; identifying shifts in sentiment around specific events; and — with appropriate caution — characterizing the overall tone of a media environment or social media discussion. Limitations are significant: sentiment analysis models trained on one language or cultural context perform poorly on another; sarcasm, irony, and cultural idiom are systematically misclassified; and the selection of what content to analyze introduces the same biases as any other OSINT collection.

**Network analysis** maps relationships between actors — accounts, organizations, individuals — to identify structures of influence, coordination, or affiliation. Applied to social media, accounts are nodes and follows/retweets/replies/mentions are edges. Network visualization tools (Gephi, NodeXL, Maltego, i2 Analyst's Notebook) render these as graphs. Structural properties carry intelligence: tightly interconnected clusters indicate communities; bridge accounts with connections across otherwise disconnected clusters have disproportionate influence or unusual roles; isolated subgraphs not connected to the broader network may be purpose-built for a specific community.

**Link analysis** focuses on the relationships between identified entities — individuals, organizations, locations, events — and maps those relationships to support investigation. It is the standard analytical method for organizational reconstruction: building a picture of command-and-control structures, financial networks, supply chains, or operational teams from fragments of open-source evidence. The Analyst's Notebook (IBM i2) platform is the most widely used link analysis tool in Western intelligence and law enforcement. Link analysis products — charts showing named entities and their documented connections — are a standard deliverable in OSINT products supporting investigation.

### 3.13 Disinformation and Information Laundering

**Information laundering** refers to the process by which a claim originating in a known disinformation source is amplified through intermediate channels until it enters mainstream media carrying the credibility of those channels rather than the discredit of its original source. The standard process:

1. State media or an official source makes a claim that would be immediately dismissed as propaganda if attributed directly.
2. The claim is picked up by front websites, secondary blogs, or fringe platforms that appear to be independent.
3. Those platforms amplify the claim using authentic-looking content.
4. Mainstream journalists, monitoring for breaking claims, find the laundered version and report it as a source dispute or developing story.
5. The original state-sponsored claim has now entered mainstream media with mainstream media's credibility.

**Narrative network mapping** — identifying the actors in the laundering chain, the timing of each amplification step, and the common infrastructure or coordination patterns — is the primary OSINT method for identifying and attributing information operations. The EUvsDisinfo methodology, the DFRLab attribution framework, and the Stanford Internet Observatory all apply variants of this approach.

**Bot signatures for network detection:** Automated accounts (bots) leave characteristic artifacts in network data: posting volumes impossible for humans; posting at times inconsistent with the claimed time zone; near-zero latency between similar posts from multiple accounts (suggesting scripted coordination); account creation in batches; and identical or near-identical content posted across accounts without the natural language variation that human usage produces. Tools including Botometer (Carnegie Mellon University) apply machine learning to these indicators to score accounts on likelihood of automation.

**Reflexive control as disinformation framework:** Russian information operations theory contemplates manipulating adversary decision-making by managing the information inputs to the adversary's own analytical process. An OSINT-driven intelligence product based on planted data serves the adversary's decision-shaping objectives. The structural defense is the same as the defense against any analytical failure: multiple independent sources with genuinely separate collection pathways, explicit documentation of source reliability, and adversarial review of conclusions.

---

## SECTION 4: CANONICAL BOOKS AND THINKERS

### 4.1 Eliot Higgins — "We Are Bellingcat: Global Crime, Online Sleuths, and the Bold Future of News" (Bloomsbury, 2021)

Eliot Higgins founded Bellingcat in July 2014. The organization grew from his solo practice of verifying conflict imagery from Libya and Syria on blogs, discovering — initially to win an argument in a comment thread — that he could geolocate conflict footage using Google Maps. A minaret at a road junction, a distinctive building facade, a hill profile: each became a landmark for matching video frames to satellite imagery. "I had clarified the front line of a war zone thousands of miles away" from his office in Leicester. The method scaled directly to more consequential investigations.

**The book's methodological core** centers on three investigation types that together constitute the Bellingcat approach: geolocation (matching visual imagery to satellite and street-level reference imagery), equipment identification (cross-referencing weapons systems and vehicles against technical databases and published inventories), and persona identification (tracing individuals through their digital footprint across social media, leaked databases, and public records).

The MH17 investigation is presented as the case that constituted Bellingcat as an organization. The methodological lesson Higgins draws: the investigation was completed not by a single investigator but by a distributed network of specialists contributing expertise in Russian military equipment, VKontakte social media analysis, satellite imagery interpretation, and Russian language. The Slack channel that became the Bellingcat Investigation Team demonstrated the distributed-expertise model: analytical tasks could be decomposed and assigned to contributors with complementary skills. This organizational innovation — open-source investigation as crowd-sourced specialty work — is as significant as any specific technical method.

**On verification standards:** The "firewall of facts" — the commitment to showing all evidence before any conclusion — is described as both an epistemic commitment and a practical defense against adversarial disinformation. Russian state media and Kremlin-affiliated commentators consistently attacked Bellingcat's credibility rather than the evidence chain. Higgins writes that the commitment to transparency made this attack strategy ineffective: every step of the methodology was public, the evidence was linkable, and any reader could independently verify the chain. The Bellingcat motto "Identify, Verify, Amplify" is contrasted with what Higgins calls the "Counterfactual Community's" motto: "Believe, Insist, Ignore."

**The Skripal investigation** methodology is described in detail: exhausting conventional reverse-image search, moving to photo album tracing through military academy graduate records, database cross-referencing of leaked Russian passport data against suspect biographical markers, and eventually cross-referencing phone records of scientists in Russia's nerve agent program who had been called by the suspects. The method demonstrates the iterative character of OSINT investigation: each piece of identified evidence generates new collection hypotheses, each failed search path narrows the remaining possibilities.

**On ethics:** Bellingcat restricts person-identification work to "people who may have committed a serious crime OR who hold public positions of power." This boundary is stated explicitly as a policy: OSINT methodology appropriate for investigating GRU officers is not appropriate for investigating private individuals. The dual-use problem — the same tools that enable accountability journalism can enable targeted harassment — requires an ethical framework, not just technical proficiency.

**On deepfakes:** Higgins argues that deepfake risk to rigorous OSINT practice is less than commonly feared, because robust investigations do not rest on single pieces of evidence. A deepfake will stand out as the one item that fails to cohere with the rest of a multi-source evidentiary structure. The primary deepfake risk is in low-rigor contexts — social media discourse, casual news consumption — where single striking images drive conclusions without systematic cross-referencing.

**The structural argument:** Higgins articulates OSINT as a democratic corrective to both classified intelligence and state disinformation. Traditional intelligence agencies produce outputs that cannot be shared without clearances, cannot be publicly scrutinized, and cannot support public accountability. Bellingcat demonstrates that open sources, properly exploited, can produce equivalent or superior analytical outputs at a fraction of the cost, with full public transparency. This is not a rejection of classified intelligence; it is a structural observation about where open-source practice has comparative advantage.

### 4.2 Robert David Steele — "The New Craft of Intelligence" (2002) and OSINT Canon

Robert David Steele — former CIA clandestine services case officer and co-founder of the Marine Corps Intelligence Activity — was for more than two decades the most prominent single advocate for making OSINT the foundational intelligence discipline in US government. His central argument: "Do not send a spy where a schoolboy can go." Steele estimated that 80 to 90 percent of intelligence needs could be met by open sources if properly resourced.

Steele organized what became the first formal OSINT conference in 1992 — the First International Symposium on National Security and National Competitiveness: Open Source Solutions — against CIA opposition, hosting it under Marine Corps authority. The conference brought together government and commercial practitioners to develop what Steele argued should become a systematic, government-wide open-source discipline. The 1992 conference set the institutional agenda for OSINT professionalization that ICD 301 partially realized fourteen years later.

**The core diagnosis:** The IC operated on roughly "2% of the relevant multilingual information" available in the world's open-source domain because it lacked language capacity, appropriate organizational design, and cultural orientation to exploit public information systematically. The investment pattern — 98 percent of intelligence budgets on classified collection, 2 percent on open source — was the inverse of what was analytically optimal. Steele documented through budget analysis and survey data that open-source contributions to finished intelligence ranged from 35 to 95 percent depending on the topic area, while open-source investment remained around 1 percent of total intelligence spending.

**The Validated OSINT concept:** Steele distinguished between commercial open-source products (OSIF — unprocessed) and Validated OSINT (V-OSINT), which required cleared all-source analyst endorsement. This distinction was both an analytical refinement and a political concession: it allowed Steele to argue that OSINT was not simply handing intelligence work to contractors, but a discipline requiring government validation of commercial and civil outputs before they entered the classified analytical process.

**Institutional proposals:** Steele advocated an "Open Source Agency" independent of CIA, a "Multinational Decision Support Centre" for NATO, and a "United Nations Open Source Decision Support Information Network." None were created in his lifetime. Steele died in 2021. The IC OSINT Strategy 2024-2026, published three years after his death, represents a partial institutional convergence with the direction he advocated — though without the organizational independence he sought. The IC's formal designation of OSINT as a priority discipline, the OSE's expanded mandate, and the CAI incorporation are all consistent with Steele's twenty-year argument.

**Limitations:** Steele's later career was marked by increasing association with conspiracy theories that damaged his credibility in mainstream intelligence circles. His core technical arguments about the systematic underutilization of open sources by the IC were, however, substantially validated by subsequent history. The appropriate analytical posture toward his body of work is to separate the documented institutional critique — which is well-evidenced and broadly accepted — from the personal idiosyncrasies that accumulated in his later writing.

### 4.3 Stephen Mercado — "Sailing the Sea of OSINT in the Information Age" (Studies in Intelligence, CIA, 2004)

Mercado, a CIA analyst, published the authoritative insider critique of IC OSINT underinvestment in the CIA's own scholarly journal. The central argument: "Slighting open source intelligence for secrets, obtained at far greater expense when available at all, is no way to run an intelligence community."

Mercado documented the OSINT share of the overall intelligence budget at approximately 1 percent — despite surveys putting open-source contributions at 35 to 95 percent of intelligence consumed in government. He called for doubling of OSINT spending, designation of FBIS as a coordinating entity, and organization of OSINT as a coherent discipline rather than what he called a "motley group" of scattered units with incompatible missions.

**The private sector as substitute:** Mercado's article specifically rebutted the argument that private sector OSINT contractors could substitute for a government OSINT capability. Government retains three unique advantages that the private sector cannot replicate: language capacity (trained analysts with area expertise and cultural knowledge beyond translation); classification integration (the ability to combine OSINT with classified collection in all-source analysis, which requires cleared personnel and access to classified holdings); and sustained collection (private sector collection cycles move with commercial demand, not intelligence requirements — a private contractor has no commercial incentive to maintain collection against a threat that its clients are not currently prioritizing).

**Five propositions:** (1) The line between overt and covert sources is more blurred than commonly imagined — some "public" information requires significant resources or expertise to exploit, approaching the practical difficulty of classified collection. (2) The distinction between open and secret information is more blurred than imagined — what is secret to one actor may be available to another. (3) Open information often equals or surpasses classified material in analytical value for a given question. (4) Slighting OSINT is no way to run an intelligence community. (5) The private sector is no substitute for government in applying open sources to national security challenges.

Mercado's work is significant as an internal institutional critique published in an official CIA journal — evidence that the case for OSINT professionalization was being made inside the IC before it was accepted in policy. The article remains a foundational text for understanding the bureaucratic resistance to OSINT institutionalization and the structural arguments that ultimately prevailed.

### 4.4 Heather Williams and Ilana Blum — "Defining Second Generation Open Source Intelligence (OSINT) for the Defense Enterprise" (RAND RR-1964-OSD, 2018)

This RAND report defines "second-generation OSINT" — the body of practices enabled by the internet and social media — as qualitatively distinct from "first-generation OSINT" which addressed traditional media.

**First-generation OSINT** targets: radio, newspapers, television, public documents, publicly-made speeches. Primarily the domain of FBIS and its international analogs. Collection was primarily manual, products were primarily textual, and the source environment was relatively stable and predictable.

**Second-generation OSINT** targets (Williams and Blum's comprehensive list): government and commercial websites, social media platforms across all major services, online databases and datasets, academic repositories, the dark web, the deep web, the domain name system, online forums and communities, and APIs. The enabling technologies are the internet and social media. The source environment is dynamic, ephemeral, and adversarially manipulable.

**Key findings for the defense enterprise:**

| Challenge | Description |
|-----------|-------------|
| Ephemerality | Sources are perishable — posts are deleted, pages modified, accounts suspended; collection and archiving must be immediate and ongoing |
| Volume and noise | Data volumes vastly exceed human analytical capacity; automated tools are necessary but introduce their own biases |
| Provenance | Most second-generation sources lack clear provenance; the Admiralty F6 rating is the default |
| Adversarial manipulation | Adversaries who understand OSINT collection methods can plant false information in the sources most likely to be observed |
| Tempo | Information changes in real time; intelligence products may be obsolete before dissemination |

The report's lasting contribution is its formal articulation of the manipulation problem: second-generation OSINT is uniquely vulnerable to adversarial shaping because adversaries can observe the collection environment and deliberately seed it with calibrated false information. This is the structural basis for the reflexive control concern discussed in Section 3.13 and the "planted disinformation" failure mode discussed in Section 7.

### 4.5 Hamilton Bean — "No More Secrets: Open Source Information and the Reshaping of U.S. Intelligence" (Praeger Security International, 2011)

Bean participated directly in the institutionalization of open source within the US government from 2001 to 2005, giving this work authority as both primary and secondary source. The book examines how the open-source information revolution forces structural changes in intelligence institutions — changes that those institutions resist for bureaucratic reasons even when the strategic case is compelling.

**The authority and legitimacy argument:** The contest over open-source information is not primarily technical — it is about authority, legitimacy, and the definition of intelligence work. Classification creates professional identity and institutional justification; OSINT threatens both. The question of who is authorized to produce intelligence products, who can evaluate their quality, and how open-source outputs relate to secret intelligence is a political question as much as a methodological one. Bean documents this institutional resistance through case studies of post-9/11 organizational changes, showing how bureaucratic incentives consistently delayed and constrained OSINT institutionalization even when analytical and budgetary arguments for expansion were accepted in principle.

**Three simultaneous reshaping forces:** Bean identifies three sectors simultaneously reshaped by the open-source information environment: the intelligence community (adapting tradecraft and institutional culture); the homeland security sector (increasingly relying on open-source analysis for domestic threat assessment); and the citizen activist community (now having access to analysis tools previously restricted to government analysts). The convergence of these three sectors in the post-9/11 period created new tensions around classification, privacy, civil liberties, and the definition of intelligence work that remain unresolved.

### 4.6 Renée DiResta — Computational Propaganda and Platform Manipulation

DiResta (Stanford Internet Observatory; subsequently Georgetown's McCourt School) is the leading academic and practitioner authority on computational propaganda and information operations as they manifest on social media platforms. Her Senate Intelligence Committee testimony (August 2018), "Computational Propaganda" in The Yale Review (2018), and associated technical reports defined the analytical framework for understanding modern information operations.

**DiResta's core framework:** Information operations are not primarily about specific false claims — they are about manipulating the information environment at scale to shape what topics are salient, what emotions are activated, and what communities are in conflict. The goal is to make manufactured content feel organic, trustworthy, and widely shared.

**The architecture of a modern information operation:**

| Stage | Action |
|-------|--------|
| 1 | Create personas — agents of influence, content creators, amplifiers |
| 2 | Create content — seeded to platforms by content-creator accounts |
| 3 | Initial coordinated amplification — bots and sock puppets boost engagement metrics |
| 4 | Organic amplification — ordinary users engage because content appears popular |
| 5 | Platform algorithm amplification — engagement metrics drive organic distribution |
| 6 | Media pickup — high engagement triggers news coverage, entering claims into mainstream channels |

**The key insight on algorithmic amplification:** Social media platforms are not neutral pipes — they amplify emotionally intense, conflict-oriented content because engagement is their business metric. State information operations did not create this mechanism; they discovered and exploited it. A well-designed information operation can use the platform's own infrastructure to scale propaganda at a fraction of the cost of traditional broadcast methods, and it can do so in a way that is difficult to distinguish from organic engagement.

**The IRA's strategic logic:** DiResta's documentation of the Internet Research Agency's operations revealed that the IRA targeted both sides of American political divides — not to move the left toward the right or vice versa, but to deepen existing divisions. The strategic objective was not belief change but social fragmentation: reducing the target society's capacity for collective deliberative action, making democratic governance more difficult. This operational logic is directly relevant to OSINT analysts: identifying information operations requires understanding their strategic objective, not just their tactical content.

### 4.7 Ben Nimmo — The 4D Framework and DFRLab Methodology

Ben Nimmo (Atlantic Council Digital Forensic Research Lab; subsequently Graphika and Meta) developed the 4D framework for characterizing Russian information operation responses to adverse coverage. The framework was derived from systematic observation of Russian state and Kremlin-affiliated media responses to investigations, not from Russian doctrinal documents.

**The 4D model:**

| D | Action | Description |
|---|--------|-------------|
| Dismiss | Attack the critic | Discredit the investigator rather than answer the evidence. "They're Russophobes." "Bellingcat is a CIA front." First response to appear after adverse coverage. |
| Distort | Twist the facts | Present alternative statistics; use emotive framing to change valence of true facts; call a war an "operation." |
| Distract | Change the subject | Introduce competing narratives; whataboutism — redirect to adversary's own conduct. Force the adversary to defend against a comparison. |
| Dismay | Intimidate | Make the cost of criticism clear; threaten journalists; use nuclear references; create a climate of fear. |

Nimmo also formalized the "Rule of One" principle in DFRLab attribution methodology: no attribution or significant factual claim about an information operation should be published based on a single indicator. Coordination, bot status, or state attribution each require multiple corroborating indicators. Minimum indicator requirements vary by claim type: account inauthenticity requires behavioral, content, and at least some technical indicators; state attribution requires behavioral, content, and infrastructure evidence plus plausible state motivation.

### 4.8 Anthony Olcott — "Open Source Intelligence in a Networked World" (2012)

Olcott, a former CIA officer, addressed the transformation of OSINT in the era of networked information and the implications for both professional intelligence work and the broader information ecosystem. His central concern was the collapse of the distinction between intelligence producer and intelligence consumer in the networked world: when any actor can conduct systematic open-source collection and analysis, the IC's monopoly on intelligence production — which was always more practical than legal — effectively disappears.

**The network effects on intelligence:** Olcott documented how networked information changes three structural characteristics of intelligence work. First, the speed of information availability: events that previously required human collectors to physically observe and report now generate immediate digital records accessible globally. Second, the breadth of collection: no individual collector or organization can monitor the full relevant information environment; distributed network collection is more comprehensive than centralized collection. Third, the nature of analysis: when sources are so numerous and heterogeneous, the analytical bottleneck shifts from collection to triage and integration — skills different from traditional all-source analysis.

### 4.9 Stevyn Gibson — "The Future of Open Source Intelligence" and Associated Work

Gibson's work (primarily through RUSI and UK academic outlets) addresses the institutional and methodological trajectory of OSINT in the post-social media era. His core argument is that OSINT is undergoing a professionalization wave analogous to the professionalization of other intelligence disciplines in the twentieth century — moving from ad hoc collection by generalists to systematic practice by trained specialists using standardized tools and methodologies.

**The professionalization argument:** OSINT professionalization requires: standardized training curricula; recognized certifications; ethical codes; institutional home within intelligence bureaucracies; legal frameworks governing collection methods; and quality standards for OSINT products. The IC OSINT Strategy 2024-2026's explicit focus on "developing the next-generation OSINT workforce and tradecraft" represents the institutional acceptance of this professionalization argument.

### 4.10 The RAND "Firehose of Falsehood" Analysis (Paul and Matthews, 2016)

Christopher Paul and Miriam Matthews, RAND Corporation (PE-198, 2016), documented the Russian propaganda model as characterized by two features distinguishing it from Soviet-era propaganda: a very high volume of messages across multiple channels, and a brazen willingness to spread outright falsehoods alongside partial truths.

**The strategic logic of volume:** Traditional propaganda models sought to persuade audiences that specific claims were true. The firehose model does not need to persuade — it needs only to overwhelm the audience's capacity for evaluation, making all claims seem equally uncertain. In an information environment saturated with conflicting claims, the psychological default is ambiguity: "nobody knows the truth." This epistemic nihilism is the goal of the firehose model, not belief in specific Russian narratives.

**Implications for OSINT practice:** The firehose model has direct implications for OSINT verification. High-volume false claims, distributed rapidly across multiple channels, can produce the "widely reported" appearance that mimics confirmation of a claim. The professional OSINT response is not to count sources but to verify independence: each "confirmation" must be traced to an independent collection pathway. This is the structural reason the Admiralty Code's rating-1 category requires genuinely independent corroboration, not simply multiple citations.

---

## SECTION 5: WORKED HISTORICAL CASES

### 5.1 MH17 — Bellingcat's Reconstruction of the Shootdown

On 17 July 2014, Malaysian Airlines Flight 17 was shot down over eastern Ukraine, killing all 298 people on board. The Bellingcat investigation, conducted between July 2014 and May 2016, produced a detailed reconstruction of the missile system's origin, route, and operational context that was subsequently validated by the Dutch-led Joint Investigation Team (JIT). The case remains the most thoroughly documented application of open-source methodology to a major international incident and established OSINT as court-admissible evidence.

**Phase 1: Geolocating the Buk in Ukraine (July 17-18, 2014).** Within twenty-four hours of the crash, Bellingcat volunteers began geolocating photographs and videos showing a Buk-M1 launcher on a low-loader transport through separatist-controlled Donetsk, Zuhres, Torez, Snizhne, and Luhansk. Each image was matched to specific street locations using satellite imagery and Google Street View. Witness accounts collected from Russian social media (VKontakte, Twitter) corroborated the sightings: many had been posted before the shootdown, during the convoy's passage through populated towns where it had blared a siren to clear traffic. A Twitter search using the query "бук торез until:2014-07-18" retrieves tweets from four hours before the shootdown.

**Phase 2: Identifying the specific launcher — the "fingerprint" methodology.** The launcher photographed in eastern Ukraine — designated "Buk 3×2" for its partially obscured identification number — was matched to a specific launcher from a Russian convoy filmed weeks earlier. Unique identifying features that constituted the "fingerprint": a distinctive center-of-gravity marking; specific damage to a fender including a missing mud flap at a particular location; a partial serial number beginning with "3"; and a wheel with missing spokes in a consistent position. These features appeared in both June 2014 Russian convoy photographs and July 2014 Ukraine photographs, establishing that the same physical launcher had moved from Russia into Ukraine and back. The JIT independently identified seven matching "fingerprints" confirming the launcher identity.

**Phase 3: Tracing the launcher to Russia's 53rd Anti-Aircraft Missile Brigade.** The June 23-25, 2014 convoy — filmed by Russian civilians at roadside — had transported Buk systems from a military base near Kursk to within twenty-five kilometers of the Ukrainian border. Analysis of vehicle license plates, unit marking patterns, and social media posts by members of the 53rd Anti-Aircraft Missile Brigade (military Unit 32406, based outside Kursk) established the convoy's origin. Brigade soldiers had posted photographs and videos on VKontakte and Instagram; some had posted military attendance records showing unit activities during June-July 2014.

**Phase 4: Social media order of battle.** Bellingcat researchers analyzed hundreds to thousands of social media profiles, ultimately identifying over 200 members of the 53rd Brigade. The resulting partial order of battle — commanders, missile launcher operators, drivers, support personnel — was assembled from soldiers' own photographs, cross-tagged mentions, certificates of exercise completion, and descriptions of their activities. This social media order of battle was shared with the JIT and with Dutch police as part of the formal criminal investigation.

**Phase 5: Establishing and refuting Russian counter-narratives.** Russia's Ministry of Defense presented satellite photographs claiming to show the Buk in Ukrainian-controlled territory. Bellingcat's forensic analysis found metadata inconsistencies, shadow directions inconsistent with the claimed time, and building footprints that demonstrated the images had been altered. Russia's alternate theory — that a Ukrainian fighter jet had shot down MH17 — was rebutted through technical analysis: the damage pattern on the aircraft's cockpit section was consistent with proximity-detonation Buk fragmentation, not air-to-air cannon fire.

**Methodological lessons:**

| Lesson | Application |
|--------|-------------|
| Civilians inadvertently document military activities | The Buk convoy was photographed by civilians who did not understand what they were seeing |
| Social media is both perishable and permanent | Some content was deleted after the shootdown, but much had already been archived or remained accessible |
| Adversary counter-narratives can become evidence | Russian fabricated photographic evidence was demonstrably false, strengthening the case |
| OSINT evidence is court-admissible | The MH17 prosecution established a precedent for OSINT-derived evidence in international criminal proceedings |

**Legal outcome:** Eliot Higgins served as a formal witness in the JIT investigation. Dutch investigators credited Bellingcat's open-source findings, which they independently verified, as foundational to the prosecution. In November 2022, a Dutch court convicted three individuals in absentia of murder in connection with the shootdown.

### 5.2 Skripal Poisoning — Identification of GRU Officers

On 4 March 2018, former Russian double agent Sergei Skripal and his daughter Yulia were poisoned with Novichok nerve agent in Salisbury, England. UK authorities identified two suspects who had traveled under the aliases "Alexander Petrov" and "Ruslan Boshirov." In September 2018, Bellingcat identified the suspects' true identities as GRU officers.

**Initial passport indicators:** The aliases were demonstrably non-authentic. The passport numbers for both suspects were suspiciously close together, suggesting simultaneous issuance from the same batch — a hallmark of Russian government alias creation. The passports also encoded a "3" indicator flagging them as "special" in Russian passport administration records. These indicators were identified through cross-referencing the publicly released passport images against researcher knowledge of Russian passport numbering conventions and the leaked "Black Book" database of Russian passport records.

**The Petrov identification methodology:** For "Petrov" (identified as Dr. Alexander Mishkin, GRU military doctor): (1) a previous genuine passport had been issued in St. Petersburg in 1999; (2) leaked databases were searched for individuals with matching biographical markers — same first name, date of birth, and city of origin as the alias document; (3) a match was found in the form of a medical doctor with documented connections to GRU's military medicine establishment; (4) verification was achieved through a photograph from the wedding of a senior Russian intelligence official's daughter, at which Mishkin's daughter had served as flower girl.

**The Boshirov identification methodology:** For "Boshirov" (identified as Colonel Anatoliy Chepiga, GRU Spetsnaz officer): (1) reverse-image searches were run against military academy graduation photographs; (2) cross-referencing was conducted against an open-source Russian government database of Heroes of the Russian Federation — a rare state award whose recipients are nominally publicly named; (3) Chepiga had received the Золотая Звезда (Gold Star) award, and comparison of facial photographs across multiple sources confirmed the identification.

**Cascade to the Navalny investigation:** Phone records for the "Petrov" alias revealed calls to scientists at a Moscow research facility associated with Russia's Novichok program. Cross-referencing those scientists' telephone and travel records revealed that they had followed opposition leader Alexei Navalny on nearly forty separate trips, including the trip on which he was poisoned in August 2020. This led to Navalny's team conducting recorded calls in which FSB officer Alexei Alexandrov, tricked into a phone conversation, confessed operational details of the poisoning. The database methodology developed during the Skripal investigation directly enabled the Navalny investigation.

**GRU unit reconstruction:** Through accumulated analysis of officers identified in Skripal and related investigations, Bellingcat mapped a significant portion of GRU Unit 161/GRU-29155 — an assassination unit — identifying its officers, support personnel, and operational patterns. This unit-level reconstruction from open sources — without access to any classified intelligence — constituted an extraordinary open-source intelligence product.

### 5.3 Khan Sheikhoun and Douma — Chemical Incident Investigation

The April 4, 2017 chemical attack in Khan Sheikhoun, Syria, and the April 7, 2018 attack in Douma required the application of OSINT to establishing facts in an actively contested information environment.

**Khan Sheikhoun:** The Syrian and Russian governments initially claimed the incident had been a conventional bomb strike on a chemical storage facility, not an aircraft-delivered chemical weapons attack. OSINT-based investigations (Human Rights Watch, Bellingcat, Syrian Archive) established through geolocation of imagery, analysis of munitions fragments, and crater analysis that the attack involved an air-dropped sarin-filled munition, not ground-level explosion of a storage facility. The OPCW's Fact-Finding Mission, which had access to classified technical intelligence in addition to open-source evidence, reached the same conclusion — validation of the open-source methodology by a body with access to classified corroboration.

**Douma:** The April 2018 Douma attack generated persistent disinformation regarding the placement of gas cylinders at the site. OSINT investigators including Bellingcat used geolocation of imagery, comparative analysis of blast patterns, and trajectory analysis to assess claims about the cylinders' placement. The methodology demonstrated both the power and limits of OSINT in contested scenarios: geolocation and physical analysis could establish facts about specific observable artifacts, but contested interpretations of physical evidence required specialized expertise beyond generalist OSINT practice.

**Methodological significance:** Both cases demonstrated that OSINT can establish physical facts — the type of munition, the location of impact, the nature of crater damage — that directly constrain narratives, even in adversarial information environments where all available evidence is disputed by at least one party. The method depends on multiple independent observers documenting the physical scene from different angles, combined with technical expertise in munitions identification and chemical agent symptomology from publicly available sources.

### 5.4 Wagner Group Identification Efforts

The Wagner Group, a Russian private military company functioning as a state-deniable instrument of Russian military power, operated in Ukraine from 2014, Syria from 2015, Libya from 2019, and sub-Saharan Africa from 2018 onward. Because the Russian government denied Wagner's existence for years, its activities were documented almost exclusively through open-source methods.

**Social media documentation in Syria:** Wagner's operations in Syria were documented through social media posts by Russian nationals who served with the group. Soldiers posted photographs of themselves in Syria with distinguishing features — camouflage patterns, equipment configurations, insignia, geotags — that allowed researchers to confirm deployment, identify specific operations, and build partial personnel rosters. After the February 2018 incident in which Wagner forces attacked US-backed Syrian Democratic Forces and took casualties from US airstrikes, Russian social media accounts mourning specific deceased individuals provided post-facto confirmation of personnel losses that the Russian government did not acknowledge.

**Casualty tracking from social media memorials:** A critical open-source methodology for tracking Russian casualties and unit deployments involves monitoring Russian social media for memorial posts — VKontakte pages, regional news obituaries, cemetery social media documentation — that identify deceased military personnel, their units, and often their last known locations. This methodology was applied systematically to Wagner casualties in Syria and Ukraine, producing independent estimates of military losses that Russian authorities did not publicly acknowledge.

**Cargo flights and logistics documentation:** Aviation tracking databases (FlightAware, ADS-B Exchange, FR24) document cargo aircraft movements. Systematic monitoring of Russian-registered or Russian-operated cargo aircraft flying routes consistent with Wagner supply lines in Africa — particularly routes from Russia to Libya, Central African Republic, Mali, and Sudan — provided open-source documentation of logistics activity consistent with Wagner deployments.

**Corporate and legal exposure:** Wagner-affiliated entities in Russia have commercial footprints — corporate registrations, real estate holdings, business licenses — that are matters of public record in Russian official databases. OSINT researchers cross-referenced these corporate records with identified personnel, property records, and procurement documents to establish organizational structures.

### 5.5 Russia-Ukraine 2022 — OSINT Documentation of Military Operations

The February 2022 Russian invasion of Ukraine generated the most intensive OSINT documentation of an active military conflict in history. Multiple academic researchers, commercial satellite companies, journalism organizations, and volunteer OSINT communities contributed to a comprehensive open-source intelligence picture.

**Pre-invasion buildup tracking:** Between October 2021 and February 2022, OSINT analysts documented the Russian military buildup through systematic collection of social media posts by Russian soldiers and civilians showing equipment convoys. Photographs and videos posted on VKontakte, Telegram, and Instagram showed tanks, armored personnel carriers, self-propelled artillery, logistics vehicles, and fuel trucks. Each image was geolocated by tracking railways through Google Earth and mapping the unique features of each train station or rail siding. Researchers including Rob Lee, Michael Kofman, and the Ukraine War Monitor team reconstructed convoy routes from garrisons in Siberia, the Urals, and southern Russia to assembly areas near the Ukrainian, Belarusian, and Moldovan borders. This open-source picture preceded most official government public statements on the scale of the buildup.

**Commercial satellite imagery as strategic communication:** Maxar Technologies, Planet Labs, and Airbus Defence and Space released commercial satellite imagery showing Russian force concentrations. The Biden administration's deliberate release — and encouragement of commercial imagery companies to release — pre-invasion satellite imagery was itself a strategic information operation: by making the Russian buildup visible before any attack, the administration sought to reduce Russia's ability to claim the invasion was a defensive response to Ukrainian provocation. This represented a novel use of OSINT as a deterrence and counter-narrative tool at the strategic level.

**Bucha verification:** Russian forces withdrew from Bucha in late March-early April 2022. Ukrainian journalists documented hundreds of civilian bodies. Russia claimed the scenes were staged. Maxar Technologies released commercial satellite imagery dated March 18-19, 2022 — approximately two weeks before withdrawal — showing bodies in street positions matching their April 2-3 locations in ground-level photographs. The satellite images, taken during Russian occupation, falsified the staging narrative. Bellingcat geolocated dozens of videos and photographs to specific Bucha streets using standard geolocation methodology. The intersection of temporal imagery analysis, geolocation, and physical evidence created a multi-source evidentiary record that met war crimes documentation standards.

**Equipment identification and loss tracking:** The Oryx open-source project systematically documented confirmed losses of Russian and Ukrainian military equipment through photographic and video evidence — applying the "fingerprint" methodology developed in MH17 to production tracking of armored vehicles, artillery systems, and aircraft. Each documented loss required photographic evidence sufficient to identify the specific vehicle type and, where possible, the specific unit and hull number. By mid-2024 Oryx had documented thousands of confirmed vehicle losses from each side, constituting the most detailed open-source equipment loss database in the history of warfare.

### 5.6 North Korea Sanctions Evasion — UN Panel of Experts Methodology

The UN Panel of Experts on North Korea — established under UN Security Council resolution 1874 (2009) and reporting annually — has documented North Korean sanctions evasion through systematic open-source methodology. Its annual reports constitute some of the most rigorous public documents in OSINT-driven investigative reporting.

**Ship-to-ship transfer tracking:** North Korean petroleum imports — prohibited above caps by UN Security Council resolutions — are partially conducted through ship-to-ship transfers at sea, evading port-based monitoring. The Panel documents these transfers through: AIS (Automatic Identification System) spoofing detection (comparing declared AIS positions with satellite imagery of actual ship locations); satellite imagery showing ships in close proximity during prohibited timeframes; cross-referencing flag state registrations and corporate ownership chains; and vessel-name changes used to disguise identities.

**Cyber theft documentation:** The Panel has documented North Korean state-sponsored cryptocurrency theft through open-source blockchain analysis, cross-referencing with government cybersecurity agency public reports and private sector threat intelligence. Blockchain transactions are public; attribution of specific wallets to North Korean state actors draws on technical indicators documented in public cybersecurity research.

**Coal and commodity export evasion:** Despite UN prohibitions, North Korea exports coal and other commodities through a complex network of shell companies, flag-of-convenience vessels, and transshipment hubs. The Panel's documentation uses: corporate registry filings in multiple jurisdictions; vessel tracking databases; satellite imagery of North Korean ports and loading activities; and commercial shipping databases tracking cargo manifests.

**Methodological discipline:** The Panel operates under UNSC authority and its reports must meet a standard of evidentiary rigor sufficient to support Security Council deliberations. Its explicit documentation of methodology — including the satellite imagery providers used, the database sources consulted, and the verification steps applied — makes its reports a model of transparent, reproducible OSINT practice at the institutional level.

### 5.7 Iran Nuclear Program — Open-Source Imagery Analysis

The Institute for Science and International Security (ISIS), led by David Albright, has for more than two decades produced open-source analysis of Iran's nuclear program based primarily on commercial satellite imagery analysis, public IAEA documents, and technical assessments derived from publicly available physics and engineering literature.

**Commercial satellite imagery for proliferation detection:** ISIS established the practice of using commercial satellite imagery — initially from IKONOS and QuickBird, later from Maxar, Planet, and Airbus — to monitor construction and operational activity at Iran's declared and suspected nuclear facilities. ISIS analysts identified construction of new facilities, expansion of known facilities, and pattern-of-life activity at sites including Fordow, Natanz, Parchin, and Arak. Commercial imagery at resolution of 50cm to 1m is sufficient to identify major construction activities, vehicle movements, and facility configurations consistent with nuclear program activities.

**Document and technical analysis:** Albright and ISIS colleagues analyzed the public technical literature on uranium enrichment, plutonium production, and weaponization physics to assess Iranian capabilities from declared data. IAEA safeguards documents, while sometimes partially redacted, contain enough technical specificity to support detailed open-source assessments when analyzed by qualified nuclear physicists. ISIS's published assessments — including key estimates of Iranian enrichment capacity and breakout timelines — were used by governments including the US and UK to inform policy decisions, demonstrating that open-source technical analysis can directly influence classified policy deliberations.

**The "Archive" document exploitation:** The "Atomic Archive" — approximately 100,000 documents and files obtained by Israeli intelligence from an Iranian storage facility in 2018 and partially released publicly — supplemented ISIS's open-source analysis. While the acquisition of the Archive was a clandestine operation, its partial public release created an open-source corpus for analysis. ISIS's exploitation of the publicly released Archive documents demonstrated the integration of OSINT with intelligence-released materials in a proliferation assessment context.

### 5.8 January 6, 2021 — Crowdsourced Identification from Open Sources

The assault on the United States Capitol on January 6, 2021, was live-streamed by participants on multiple platforms simultaneously, creating the most extensively documented domestic criminal event in American history. An ad hoc volunteer OSINT community calling itself "Sedition Hunters" assembled on Twitter and conducted systematic identification of suspects from publicly available video and photographic evidence.

**The Sedition Hunters methodology:** Volunteers divided labor across complementary analytical tasks. Some focused on archiving all available video and photographic material to permanent databases before platforms removed them — a recognition of ephemerality as the primary collection risk. Others built structured spreadsheets logging visual details — distinguishing clothing items, visible insignia, physical characteristics, equipment — enabling linkage of multiple images to the same individual. Others focused on facial comparison against publicly available social media profiles. Others concentrated on identifying group affiliations through insignia analysis.

**FBI cooperation and evidentiary standards:** The FBI simultaneously released photographs of unidentified suspects in "seeking identification" bulletins. Sedition Hunters systematically worked through these bulletins, submitting identification tips that were cited by name in at least thirteen criminal cases. The FBI used standard law enforcement verification — cell phone location data, credit card records, hotel bookings — before making arrests. The open-source community was not the final determination of identity but dramatically accelerated the identification pipeline.

**Scale and precedent:** More than 575 federal criminal complaints were filed within a year; by 2024 the number exceeded 1,200. The Sedition Hunters effort has been described by researchers as "likely the largest spontaneous, open-source information collection and analysis effort ever conducted by volunteers to assist law enforcement." John Scott-Railton of Citizen Lab partnered with Bellingcat to provide more structured analytical oversight to the volunteer effort.

**Methodological implications:** The January 6 case demonstrated both the power and the risks of crowdsourced OSINT. The identification pipeline was dramatically accelerated by distributed volunteer effort. But crowdsourced identification also produced errors: cases of mistaken identity where individuals resembling suspects were falsely identified and subjected to online harassment before the error was corrected. The mitigation — FBI verification before any public identification — was critical to preventing OSINT errors from producing real-world harms to wrongly identified individuals.

### 5.9 Pre-2014 Russia — GRU Officer Identification from Leaked Databases

Before the systematic Bellingcat-era methodology, earlier efforts to identify Russian military intelligence officers relied on a different set of open-source techniques. The 2014 publication of leaked Russian passport registration databases, combined with open-source corporate and property records, enabled researchers to conduct preliminary identification of individuals associated with Russian state activities.

**Passport database exploitation:** Leaked Russian passport and personal registration databases — circulating in digital form through various gray-market channels — contain biographical data (name, date of birth, registration address, passport number) for millions of Russian citizens. Cross-referencing these databases against known aliases, travel records, and associated biographical markers allows identification of real persons behind false identities. This was the foundational technique applied in the Skripal and subsequent GRU identification investigations.

**Vehicle registration cross-referencing:** Russian vehicle registration data, leaked in bulk form, can be cross-referenced against addresses associated with intelligence facility locations, known officer residences, and travel patterns. Vehicles registered to addresses near known GRU or FSB facilities, or registered to corporate entities with intelligence connections, provide leads for further investigation.

**Social media retrospective analysis:** Russian security service personnel who used social media before their affiliations became sensitive sometimes left digital traces — photographs, friend networks, employment references — that survived in caches and archives even after accounts were deleted. Systematic retrospective analysis of archived social media — using Wayback Machine captures, Google cached pages, and screenshot archives — recovers traces that current searches miss.

### 5.10 ISIS Social Media Exploitation (2014-2016)

The Islamic State conducted the most sophisticated state-like information operations of any terrorist organization to that point, using social media simultaneously as a recruitment platform, a propaganda mechanism, and a communications infrastructure. This content — publicly published for propaganda purposes — was simultaneously an intelligence collection target.

**Geolocation of training camps from propaganda imagery:** In 2014, Bellingcat geolocated an ISIS training camp in Mosul by analyzing propaganda images released by the organization — matching architectural details, terrain features, and landmark configurations to satellite imagery. ISIS's commitment to high-quality propaganda production meant that its imagery contained enough distinctive visual content to support systematic geolocation.

**Weapons inventory tracking:** Photographs of ISIS fighters and vehicles documented weapons systems including MANPADS (portable air defense systems), armored vehicles captured from Iraqi and Syrian forces, and heavy weapons. Cross-referencing against known military inventories allowed researchers to track weapons flows and assess ISIS's evolving military capability.

**The forty-eight-hour military application:** US military special operations forces reportedly used OSINT-derived geolocations from ISIS social media — including a post mocking ISIS's own social media practices — to strike a specific ISIS command center at a pinpointed location within forty-eight hours of the post. This case — widely cited in practitioner literature — illustrates the direct operational value of OSINT when timely collection and rapid analysis support kinetic decision-making.

**Counter-messaging network mapping:** ISIS's social media infrastructure was also an OSINT collection target for understanding recruitment pathways. The Institute for Strategic Dialogue and US researchers mapped Twitter networks through which ISIS content spread, identifying key amplifier accounts and the bridge accounts connecting ISIS's core to Western audiences. This network mapping informed both platform moderation strategies and counter-messaging targeting.

---

## SECTION 6: FAILURE MODES

### 6.1 Confirmation Bias Amplification

OSINT is structurally vulnerable to confirmation bias because the collection environment is effectively infinite: there is always more data, and what the analyst chooses to look for is inevitably shaped by what the analyst already suspects. An analyst who believes Entity A is responsible for Event X will collect evidence consistent with that hypothesis more efficiently than evidence against it. The open-source environment's vastness means that supporting evidence for almost any hypothesis can be found if sought.

**Structural mitigations:**

| Mitigation | Description |
|------------|-------------|
| Pre-collection hypothesis formulation | Explicitly formulate and record competing hypotheses before collection begins; Analysis of Competing Hypotheses (ACH) methodology |
| Mandatory negative results | Document evidence sought but not found; negative results carry equal analytical significance |
| Separated collection and analysis | Collection teams should not be briefed on current analytical judgment before collecting |
| Adversarial review | Assign an analyst specifically tasked with finding the best alternative explanation |
| Devil's advocate role | Formally designate a team member to argue the opposite conclusion |

### 6.2 Sock Puppet Exposure and Persona Burnout

Maintaining false personas for collection purposes carries risks beyond the ethical and legal concerns addressed in Section 3.9. Persona burnout refers to the operational security failures that occur when a collection persona's artificial nature is exposed — either through behavioral inconsistency, adversary counter-OSINT, or platform detection.

Once a collection persona is compromised, all collection conducted through it is potentially tainted: the subject of investigation now knows that OSINT collection has occurred, can assess what information was exposed, and may take evasive action. In investigations of adversary intelligence services, a burned persona may alert the subject to the investigative method being used, prompting operational security changes that affect future collection across multiple investigators.

The mitigation is compartmentalization: dedicated collection infrastructure, behavioral consistency in persona maintenance, and strict separation between collection accounts and any personal or institutional digital identity.

### 6.3 Deepfake and Synthetic Media

AI-generated synthetic video and audio represent an emerging threat to OSINT verification, particularly in high-velocity information environments where speed is prioritized over rigor. Detection methods as of 2026 include: examining subtle visual artifacts (unnatural eye movement patterns, inconsistent skin texture around hair edges, lighting discontinuities between subject and background), audio inconsistencies (unnatural prosody, spectral artifacts around voice transitions), and metadata analysis (absence of expected camera metadata, presence of AI generation tool artifacts in file structure).

**The liar's dividend:** The more significant near-term risk is not the deepfake itself but the epistemic uncertainty it creates. A state actor that produces plausible-deniability deepfakes does not need those deepfakes to be believed — it needs only to create sufficient uncertainty that authentic evidence is also dismissed as potentially fabricated. This "liar's dividend" raises the evidentiary threshold for all visual evidence, which advantages states conducting activities they wish to deny.

**Mitigation:** Rigorous OSINT practice that builds conclusions on multiple corroborating sources is structurally resistant to single-source deepfake manipulation. A deepfake will stand out as the one piece of evidence that fails to cohere with the rest of the evidentiary structure. The problem is in lower-rigor contexts — social media discourse, rapid news cycles — where single striking images drive conclusions without systematic cross-referencing.

### 6.4 Data Poisoning and Planted Disinformation

State actors who understand that their activities will be monitored through OSINT can deliberately plant false information in the sources most likely to be observed. This is qualitatively different from ordinary disinformation: it is designed to be collected, not merely to circulate.

**Operational patterns:**
- Military equipment moved along predictable OSINT-detectable routes while actual operational movement occurs on a different timeline.
- "Honeypot" social media accounts posting partially accurate information about genuine events, seeded with specific falsehoods designed to be cross-referenced and lend credibility to the false elements.
- Fabricated leaked documents designed to appear authentic and to be discovered by investigative journalists.
- Calibrated false signals in AIS data, social media geotags, or publicly accessible databases that create false impressions of unit location, capability, or intent.

**The reflexive control connection:** Russian information operations doctrine explicitly contemplates manipulating adversary decision-making by shaping the information that adversary collectors observe. An OSINT-driven intelligence product based on planted data serves the adversary's decision-shaping objectives, potentially more effectively than conventional disinformation because the OSINT analyst's own methodology lends credibility to the false information.

**Mitigation:** Multiple independent collection pathways that cannot all be simultaneously seeded. The key analytical question: "Could this evidence have been placed specifically for my collection process to find?"

### 6.5 Mistaking PAI for Ground Truth

PAI is observable, not verified. A social media post about an event is evidence that someone posted a claim about an event — not evidence that the event occurred. This distinction is critical and routinely violated in practice, particularly in high-velocity breaking-news environments where the pressure for rapid assessment compresses the time available for verification.

**Common forms of the error:**
- Using a social media post's geotag as established location without independent geolocation verification.
- Treating a government's published document as factually accurate rather than as evidence of the government's intended narrative.
- Using a news article's factual claims as established facts rather than as evidence of what a journalist reported.
- Treating database entries as accurate without assessing the data collection methodology behind the database.

**Mitigation:** Explicit and consistent application of the Admiralty Code. All raw PAI starts at F6 — untested source, unverifiable information — and must be moved off F6 through documented verification steps before being treated as established fact.

### 6.6 Attribution Errors

Attribution errors in OSINT — falsely identifying an actor as responsible for an action or artifact — carry severe consequences. False attribution of a crime or human rights violation to an innocent person; false attribution of a state operation to the wrong state; false identification of an individual as a suspect in a public forum: all can cause direct harm to the falsely identified party and undermine the credibility of OSINT practice generally.

**Common sources of attribution error:**
- Over-reliance on visual similarity without systematic geolocation verification.
- Single-indicator attribution (the Rule of One violation).
- Cascade citation producing false consensus around a single initial identification.
- Adversary deception deliberately producing evidence pointing to a false attribution target.
- Analytical confirmation bias driving collection toward confirming a pre-formed attribution hypothesis.

**Mitigation:** The Rule of One principle — no attribution published based on a single indicator. Multiple independent corroborating evidence streams. Explicit statement of confidence levels in all public attribution claims. Adversarial review before publication.

### 6.7 Legal and Ethical Violations

OSINT collection that crosses legal or ethical lines damages both the investigation and the broader credibility of open-source practice. Key legal and ethical boundaries:

| Boundary | Description |
|----------|-------------|
| Computer Fraud and Abuse Act (US) | Unauthorized access to computer systems, including using credentials obtained without authorization |
| Electronic Communications Privacy Act (US) | Interception of electronic communications; accessing stored communications without authorization |
| GDPR (EU) | Processing of personal data requires legal basis; legitimate interest applies to journalism and research under specific conditions |
| Terms of service | Platform ToS violations may not constitute criminal conduct but can taint evidence for legal proceedings and expose investigators to civil liability |
| Privacy rights | Systematic collection and aggregation of data about private individuals may constitute a privacy violation even when individual data points are public |
| Person identification ethics | Identifying private individuals as suspects in public OSINT products without sufficient evidence can constitute defamation and harm |

### 6.8 The Volume-Validation Tradeoff

The explosion of open-source data creates a structural tension between comprehensive collection and rigorous validation. Automated tools reduce the collection burden but introduce biases and failure modes. Triage decisions — what to examine and what to set aside — are inevitably based on prior hypotheses and carry implicit analytical assumptions.

The specific danger: in high-volume environments, analysts may apply the F6 rating to vast quantities of material, effectively treating all collection at the same confidence level and then using volume as a substitute for corroboration. "Many sources say X" is not equivalent to "many independent sources with separate collection pathways say X." Volume of a claim's circulation is a measure of the claim's propagation success, not of its truth.

### 6.9 OSINT-Only Briefings Without Source Criticism

OSINT products that present as established fact claims resting on uncorroborated, uncritically evaluated open sources are an institutional risk when consumed by decision-makers under time pressure. The absence of explicit source reliability and information credibility ratings (Admiralty Code digraphs) in a product is a warning sign. A specific variant: "open-source intelligence" that is actually OSIF — collected but not subjected to analytical process. Collection without analysis, analysis without source criticism, and source criticism without explicit documentation all degrade the integrity of the final product.

---

## SECTION 7: INFORMATION OPERATIONS AND DISINFORMATION ANALYSIS

### 7.1 Russian Active Measures in OSINT Terms

Russian "active measures" (aktivnyye meropriyatiya) is the Soviet and Russian term for a broad spectrum of influence activities: disinformation, forgery, political influence operations, blackmail, front groups, and controlled media. The doctrine is of Soviet origin, continuously developed and adapted.

**The 4D Model (Ben Nimmo, DFRLab):** Dismiss, Distort, Distract, Dismay — described in full in Section 4.7. This model describes the standard operational response pattern to unfavorable coverage, not a planning framework derived from Russian doctrine.

**The "Firehose of Falsehood" (RAND, Paul and Matthews, 2016):** High volume, multiple channels, brazen willingness to spread outright fiction alongside partial truth. Goal: epistemic overload, not belief change.

**Reflexive control:** See Section 3.13. The strategy of providing calibrated information inputs that cause the adversary to independently make decisions serving the controlling party's interests. The OSINT significance: if an adversary knows that OSINT collection will occur and knows the methods used, it can seed the collection environment with specifically calibrated misinformation designed to produce a desired analytical conclusion.

**The seven operational patterns of active measures (reconstructed from documented cases):**

| Pattern | Description |
|---------|-------------|
| Exploit existing divisions | Amplify genuine societal divisions rather than creating new ones |
| Create unquestionable lies | Bold, memorable, simple false claims |
| Wrap in a kernel of truth | Embed false elements in predominantly true narratives |
| Attribute to another actor | Use front groups, useful idiots, and legitimate media to carry the narrative |
| Find useful idiots | Identify credible intermediaries to carry narratives into mainstream discourse |
| Deny everything | Maintain deniability at all costs; do not acknowledge operations |
| Play the long game | Operations may mature over years |

### 7.2 Chinese Influence Operations

China's information operations differ from Russia's in operational style and strategic objective. Russian operations prioritize disruption and epistemic confusion; Chinese operations focus on narrative control — preventing unfavorable information (Xinjiang, Tibet, Taiwan, Tiananmen Square) from achieving Western mainstream distribution, and promoting positive narratives (Belt and Road Initiative, COVID response, economic model).

**"Spamouflage Dragon":** Documented by DFRLab, Stanford Internet Observatory, and ASPI: coordinated inauthentic networks on Twitter/X, Facebook, and YouTube amplifying pro-China and anti-Western narratives. Distinguished from Russian operations by focus on positive promotion of Chinese state positions rather than amplification of divisive domestic US or European content.

**Elite capture strategy:** Chinese operations rely heavily on building relationships with foreign politicians, academics, business leaders, and media owners rather than conducting mass disinformation campaigns. Academic exchange programs and Confucius Institutes have been documented as soft-influence infrastructure. This approach generates influence that is harder to identify and attribute through OSINT network analysis because it operates through individually legitimate-looking relationships rather than coordinated inauthentic accounts.

### 7.3 Iranian Disinformation Networks

Iran's operations combine: state media (PressTV, HispanTV, Al-Alam), influence websites targeting specific regional audiences, social media operations documented by Meta, Twitter, and Google's Threat Analysis Group. The "Liberty Front Press" network (documented by FireEye/Mandiant in 2018) operated social media accounts that accumulated substantial organic following before being identified as inauthentic — demonstrating that sophisticated influence operations can achieve real amplification before detection.

---

## SECTION 8: TRADECRAFT STANDARDS

### 8.1 The Admiralty/NATO Source-and-Information Rating System (Full Tabulation)

The Admiralty Code, formally codified in AJP-2.1 under STANAG 2511, separates intelligence evaluation into two independent axes: source reliability (letter A–F) and information credibility (number 1–6). The combination forms a two-character digraph (e.g., B2, F6). Independence of the two axes is the system's most important feature: a reliable source can produce improbable information; an unreliable source can produce confirmed information.

**Source Reliability Scale:**

| Letter | Label | Meaning |
|--------|-------|---------|
| A | Completely reliable | No doubt of authenticity, trustworthiness, or competency; history of complete reliability across multiple reporting events over time |
| B | Usually reliable | Minor doubts exist; strong overall track record; most established productive sources |
| C | Fairly reliable | Genuine doubt about authenticity or competency, though source has provided valid information in the past |
| D | Not usually reliable | Significant doubt exists; reports require independent verification before action |
| E | Unreliable | Lacks authenticity, trustworthiness, and competency; history of providing invalid information |
| F | Reliability cannot be judged | Default for any source without an established track record |

**Information Credibility Scale:**

| Number | Label | Meaning |
|--------|-------|---------|
| 1 | Confirmed by other independent sources | Independently corroborated by at least one separate source with a genuinely independent collection pathway; logically consistent |
| 2 | Probably true | Not independently confirmed, but logically sound and consistent with other reporting |
| 3 | Possibly true | Not confirmed; reasonably logical; agrees with some but not all other available information |
| 4 | Doubtful | Possible but not particularly logical; no other information to compare against |
| 5 | Improbable | Not confirmed, not logical, actively contradicted by other reporting |
| 6 | Truth cannot be judged | No basis for evaluating the information |

**Full 6x6 Matrix:**

| | 1 (Confirmed) | 2 (Prob. True) | 3 (Possibly True) | 4 (Doubtful) | 5 (Improbable) | 6 (Cannot Judge) |
|---|---|---|---|---|---|---|
| **A (Completely Reliable)** | A1 | A2 | A3 | A4 | A5 | A6 |
| **B (Usually Reliable)** | B1 | B2 | B3 | B4 | B5 | B6 |
| **C (Fairly Reliable)** | C1 | C2 | C3 | C4 | C5 | C6 |
| **D (Not Usually Reliable)** | D1 | D2 | D3 | D4 | D5 | D6 |
| **E (Unreliable)** | E1 | E2 | E3 | E4 | E5 | E6 |
| **F (Cannot Judge)** | F1 | F2 | F3 | F4 | F5 | F6 |

**Worked OSINT examples:**

| Rating | Description |
|--------|-------------|
| A1 | Commercial satellite image from a documented provider, geolocated against independently verified ground truth, whose specific content has been corroborated by multiple independent ground-level sources. Rare in practice. |
| B2 | Report from an established investigative outlet (e.g., Bellingcat, established regional journalist) on a topic within their documented expertise, whose conclusion is logically consistent with available information but not yet independently corroborated. Most solid OSINT findings from competent producers at first publication. |
| C3 | Open-source report from a source with mixed reliability history, covering a claim plausible given context but unsupported by other available information. Requires corroboration before use in consequential analysis. |
| E1 | Anonymous social media post from an account with no track record whose specific claim has been independently confirmed by multiple reliable sources. Information is confirmed; source remains unreliable. Illustrates the independence axiom. |
| F6 | Default for raw OSINT collection. Most social media posts, newly discovered websites, and single open-source claims. Not useless — the starting point for evaluation. An F6 item that cannot be moved off F6 after active evaluation must be labeled as such. |

**The independence requirement for rating-1:** A credibility rating of 1 requires genuine independence of collection. If Source B's report is derived from Source A's original report — directly cited, paraphrased, or amplified — B does not constitute independent confirmation. Independent confirmation requires a separate collection pathway: a second observer, a different technical collection system, a different geographic source with no access to Source A.

**The F6 problem in OSINT:** F6 is the starting point for the majority of raw OSINT collection. Most social media posts and web pages arrive from sources with no established track record and cannot immediately be independently corroborated. F6 does not mean worthless — it means "evaluate carefully, knowing you have no track record to lean on." Professional OSINT practice involves moving items off F6 through active verification, corroboration-seeking, and source characterization. The danger is treating F6 items as if they were B2.

### 8.2 DFRLab Verification Standards

| Standard | Description |
|----------|-------------|
| No single-indicator attribution | All attributed accounts must be connected to identifiable networks of inauthentic behavior, not simply to content the analyst dislikes |
| State attribution requirements | Behavioral evidence + content evidence + infrastructure evidence (where possible) + explicit confidence level |
| Traceable conclusions | All work documented with source links; conclusions traceable to specific evidentiary claims |
| Pre-publication review | Major findings reviewed by at least one analyst not involved in the investigation |
| Explicit confidence labeling | Claims assessed at lower confidence are labeled accordingly |

### 8.3 Bellingcat Publication Standards

| Standard | Description |
|----------|-------------|
| Transparency | Every factual claim sourced to a specific, linkable piece of evidence |
| Verification before publication | Nothing published until independently verified |
| Conservative conclusions | Conclusions limited to what evidence directly supports; speculation labeled as such |
| Person identification ethics | Individuals identified by name only when they may have committed a serious crime or hold public positions of power threatening criminal acts |
| Evidence chain integrity | Investigation documentation maintained in a form that could withstand legal scrutiny |
| Reproducibility | Methodology described in sufficient detail for independent analyst to reproduce the conclusion |

### 8.4 Archiving Discipline

The ephemeral nature of open-source content — social media posts are deleted, pages are modified, accounts are suspended — requires a systematic archiving discipline to preserve the evidentiary record.

| Practice | Standard |
|----------|---------|
| Archive in real time | Archive relevant content at first discovery, not after it is disputed |
| Use tamper-evident archives | Archive.today creates cryptographically stable snapshots; document the archive URL alongside the original source |
| Document collection conditions | Record: URL, date and time of access, method of collection, platform, account details |
| Separate collection from analysis | Maintain raw collection archives distinct from analytical products to preserve chain of custody |
| Multiple archive copies | Redundant archiving to multiple services (Wayback Machine + Archive.today) provides resilience against single-service failures |

### 8.5 IC Citation Standards (ICS 206-01, December 2024)

The IC's ICS 206-01 directive on dissemination of PAI, CAI, and OSINT in analytic products requires that citations and references to open-source material be "discoverable and retrievable." This standard operationalizes transparency: a finished OSINT-based analytic product must provide sourcing that allows the consumer to independently access and verify the underlying evidence. This standard was not universally applied before 2024 — IC analytic products sometimes cited OSINT vaguely without specific linkable references, preventing consumers from assessing source quality. ICS 206-01 addresses this deficiency directly.

### 8.6 Source Triangulation Rules

| Rule | Description |
|------|-------------|
| Count collection pathways, not citations | Multiple articles all citing a single original source count as one independent source, not many |
| Demand genuinely independent observation | Independent sources must have separate collection pathways; witnesses at the same event who coordinated their accounts are not independent |
| Test for independence | Ask: "Could these two sources each have observed this independently, without access to each other's report?" |
| Document triangulation explicitly | State in the analytic product which specific sources provide independent corroboration and why they are independent |
| Distinguish confirmation from consistency | A second source that says "this is consistent with what I know" is not the same as a source that independently confirms the specific claim |

---

## SECTION 9: TOOLING REFERENCE

### 9.1 Search Engine Differentiation

| Engine | Strength | Weakness | OSINT Use Case |
|--------|---------|---------|---------------|
| Google | Largest general index; best for commercial and high-traffic content; best object recognition via Lens | Under-indexes Cyrillic, Chinese, Arabic; algorithm optimized for commercial relevance | Baseline collection; landmark and object identification; English-language media |
| Yandex | Best facial recognition; deeply indexes Russian/FSU digital space; best for person identification in Russian context | Limited coverage of non-Cyrillic web | Russian-subject investigations; facial identification; VKontakte/Odnoklassniki content |
| Bing | Different indexing logic from Google; older and smaller-site coverage; linkfromdomain: operator; image crop-search | Less comprehensive than Google for most purposes | Cross-checking Google; domain link analysis; image element isolation |
| Baidu | Dominant for Chinese-language web; indexes WeChat, Weibo, Douyin, Chinese government content | Inaccessible without Chinese-language proficiency for most queries | Chinese-subject investigations |
| DuckDuckGo | Bing-based; no personalization; less content filtering | Less comprehensive | Baseline cross-check; accessing content algorithmically suppressed by Google |

### 9.2 Archive Services Comparison

| Service | Coverage | Strength | Limitation |
|---------|---------|---------|-----------|
| Wayback Machine (archive.org) | 800B+ pages since 1996 | Breadth; long history; automated periodic captures | Capture timing unpredictable; some dynamic content poorly captured |
| Archive.today | On-demand; 2012-present for most content | Real-time capture; tamper-evident; reliable dynamic content | No automated capture; only captures what is manually requested |
| Library of Congress Web Archive | US political/cultural web | Authoritative for US government content | Limited to US scope; not for breaking investigation use |
| Google Cache | Recent versions of indexed pages | Quick access to recently modified content | Not tamper-evident; not suitable for evidentiary use; cache updated without notice |

### 9.3 Infrastructure Analysis Tools

| Tool | Function | Key Capability |
|------|---------|---------------|
| WHOIS | Domain registration data | Registrant, registration date, name servers; historical WHOIS tracks ownership changes |
| Shodan | Internet-connected device index | Open ports, SSL certificates, software versions, geographic attribution; infrastructure exposure analysis |
| Censys | Internet-wide scanning with SSL/TLS focus | Certificate transparency log integration; subdomains via SAN analysis |
| crt.sh | Certificate transparency log search | All certificates ever issued for a domain, including subdomains; issuance timestamps |
| ViewDNS.info | DNS aggregation | Historical WHOIS, reverse IP lookup, WHOIS history, MX records, ASN lookup |
| Urlscan.io | URL scanning | Screenshots, outbound links, JavaScript loading, cookie behavior of scanned pages |

### 9.4 Image Verification Tools

| Tool | Function | Key Limitation |
|------|---------|---------------|
| FotoForensics (ELA) | Error Level Analysis for JPEG manipulation detection | Screening tool only; compression settings can produce false positives/negatives |
| ExifTool | Full metadata extraction from image and video files | Metadata can be stripped or falsified; absence is not evidence of manipulation |
| InVID / WeVerify | Video frame extraction, reverse search, YouTube metadata | Browser extension; rapid triage rather than definitive verification |
| Pimeyes | Biometric face search across indexed web | Privacy concerns; should be restricted to public figures and credible suspects |

### 9.5 Geolocation and Chronolocation Tool Reference

| Tool | Function | Application |
|------|---------|-------------|
| SunCalc (suncalc.org) | Sun azimuth and altitude by location, date, time | Shadow direction verification; chronolocation from confirmed location |
| ShadowCalculator | Shadow length from object height, latitude, date, time | Cross-check independent of SunCalc |
| Google Earth Pro | Historical satellite imagery via Timeline slider; measurement tools | Historical imagery access; shadow length estimation; building footprint matching |
| Sentinel Hub / EO Browser | Free 10m satellite imagery; date selection | Environmental change detection; large-scale movement; vegetation analysis |
| Maxar SecureWatch | 50cm commercial satellite imagery | High-resolution confirmation; conflict documentation |
| PeakVisor | Mountain ridge identification from photographs | Alpine imagery geolocation |

---

## SECTION 10: GLOSSARY

**Active Measures (Aktivnyye meropriyatiya):** The full Soviet and Russian doctrine of overt and covert influence operations: disinformation, forgery, political influence, front groups, controlled media, and information operations. The 4D framework (Dismiss, Distort, Distract, Dismay) describes the contemporary operational manifestation.

**Admiralty Code (NATO Intelligence Grading System):** A two-axis rating system for intelligence source reliability (A–F) and information credibility (1–6), codified in AJP-2.1 under STANAG 2511. Encoded as a digraph (e.g., B2, F6). The independence of the two axes is the system's most important feature.

**AIS (Automatic Identification System):** A vessel tracking system that transmits ship position, identity, speed, and heading on a standard radio frequency. Publicly accessible via tracking websites. Used in OSINT to track vessel movements; subject to spoofing by vessels seeking to conceal actual location.

**Analysis of Competing Hypotheses (ACH):** A structured analytic technique, developed at CIA by Richards Heuer, that requires analysts to explicitly list alternative hypotheses and test each piece of evidence against all hypotheses. Mitigation for confirmation bias.

**ASN (Autonomous System Number):** A unique number assigned to a group of IP address prefixes under a single administrative entity (internet service provider, corporate network, government entity). Used in OSINT infrastructure analysis to identify organizational ownership of IP addresses.

**Astroturfing:** The creation of artificial grassroots movements or manufactured public opinion through coordinated inauthentic behavior, creating the false impression of organic, independent support.

**ATP 2-22.9:** US Army Techniques Publication 2-22.9, "Open-Source Intelligence" (July 2012). Primary US Army doctrine for OSINT. Defines four tiers of open-source material: OSD, OSIF, OSINT, OSINT-V.

**Attribution:** In OSINT, the process of connecting a documented action or artifact to a responsible actor. Has graduated levels: technical, organizational, command, and state attribution. Each level requires additional evidence and carries different confidence levels.

**Bellingcat:** Open-source investigative journalism and research organization founded by Eliot Higgins in 2014. Developed and published systematic methodology for geolocation, chronolocation, equipment identification, and persona tracing from open sources. Self-described as "an intelligence agency for the people."

**BLUF (Bottom Line Up Front):** Analytic writing convention placing the key finding in the first sentence or paragraph, followed by supporting evidence. Standard in IC analytic products.

**Boolean Operators:** Logical connectors (AND, OR, NOT) used in database and search engine queries to combine or exclude search terms. Fundamental to precision search craft.

**Bot:** An automated social media account driven by scripts or algorithms, operating at volumes or speeds impossible for humans. May retweet, reply, or post without human intervention. Detection methods include Botometer (Carnegie Mellon) and BotSentinel.

**Browser Fingerprinting:** The collection of technical parameters transmitted by a web browser (user agent, screen resolution, fonts, plugins, canvas rendering) that together create a potentially unique identifier for a specific browser installation, enabling tracking across sessions even without cookies or login.

**CAI (Commercially Available Information):** Information available for purchase from commercial data brokers, imagery providers, database services; requires financial transaction but not legal compulsion or clandestine access. Formally incorporated into US IC OSINT doctrine in January 2024.

**Cascade Citation (As-Widely-Reported Problem):** The propagation of a claim through successive secondary and tertiary citations to the point where it appears to have multiple independent sources when it actually has only one. The most common OSINT source credibility failure.

**Certificate Transparency (CT) Logs:** A system requiring all publicly trusted SSL/TLS certificates to be logged to public databases. Searchable via crt.sh. Used in OSINT infrastructure analysis to identify all subdomains of an organization.

**Chronolocation:** Determining when a photograph or video was taken using visual content — shadow analysis, construction state, seasonal indicators, environmental changes — and cross-reference with dated reference imagery. Independent of metadata.

**CPED:** Collection, Processing, Exploitation, and Dissemination. The NATO AJP-2.9 formulation of the OSINT process cycle.

**crt.sh:** A certificate transparency log search tool. Returns all certificates issued for a domain including subdomains; provides issuance timestamps.

**Cyborg Account:** A hybrid social media account combining automated amplification (bot functions) with occasional human management for authenticity maintenance. More sophisticated and harder to detect than pure automated bots.

**Data Broker:** A commercial entity that collects, aggregates, and sells personal and organizational data from public and semi-public sources. Key sources of CAI in the intelligence context.

**Deepfake:** AI-generated synthetic video or audio that realistically simulates the appearance or voice of a real person. Detection remains probabilistic; multiple-source corroboration is the primary defense in OSINT.

**Dezinformatsiya:** Soviet and Russian term for disinformation — the deliberate introduction of false information into target audiences. Distinguished from propaganda (which may use true information) by the requirement of falsity.

**DFRLab (Digital Forensic Research Lab):** The Atlantic Council's Digital Forensic Research Lab. Leads on documenting and attributing information operations. Ben Nimmo developed the 4D framework at DFRLab.

**DNI (Director of National Intelligence):** The US government official heading the Office of the Director of National Intelligence (ODNI) and serving as head of the Intelligence Community. The DNI is the OSINT Functional Manager's principal at the IC level.

**ELA (Error Level Analysis):** A JPEG forensics technique examining compression artifact patterns. Used in image manipulation detection via FotoForensics. A screening tool, not definitive proof of manipulation.

**EXIF (Exchangeable Image File Format):** Metadata embedded in image files by digital cameras and smartphones. May contain GPS coordinates, date/time of capture, camera make/model, and processing history. Can be stripped or falsified.

**ExifTool:** Open-source software for reading, writing, and editing metadata in image and video files. Standard OSINT tool for metadata extraction.

**FBIS (Foreign Broadcast Information Service):** CIA's open-source collection organization from 1941 to 2005. Monitored foreign radio, television, and internet content; produced daily translated summaries. Absorbed into the DNI Open Source Center in 2005.

**Firehose of Falsehood:** Russian propaganda strategy characterized by very high volume of messages across multiple channels and brazen willingness to spread outright fiction. Goal: epistemic overload, not belief change. Documented by RAND (Paul and Matthews, 2016).

**GAI (Gray Literature / Gray-Area Information):** Published material outside conventional commercial or peer-reviewed channels. Includes policy documents, working papers, NGO reports, military doctrine, conference proceedings, technical standards.

**Geolocation:** Determining where a photograph or video was taken using its visual content, independent of metadata. Foundational physical intelligence technique in open-source conflict documentation.

**GEOINT-from-OSINT:** Geospatial intelligence derived from open sources — commercial satellite imagery, consumer mapping tools — rather than classified national technical means.

**Google Dorking:** Using Google advanced search operators (site:, filetype:, intitle:, inurl:, etc.) to find misconfigured servers, exposed documents, and unlisted content.

**Gray Literature:** See GAI.

**ICD 301:** Intelligence Community Directive 301, "National Open Source Enterprise" (DNI, 11 July 2006, rescinded 2012). First formal DNI-level policy instrument governing OSINT across all IC elements. Established the Open Source Center and the National Open Source Committee.

**ICS 206-01:** IC Standard 206-01 on dissemination of PAI, CAI, and OSINT in analytic products (December 2024). Requires citations and references to open-source material be "discoverable and retrievable."

**IMINT:** Imagery Intelligence. In the OSINT context, imagery derived from commercial satellite providers, consumer mapping tools, drone footage, and open-source photographic/video evidence.

**InVID / WeVerify:** Browser extension for video verification. Provides frame extraction, reverse image search, YouTube metadata display, and Google Maps integration. Standard rapid-triage tool for fact-checkers.

**IRTPA (Intelligence Reform and Terrorism Prevention Act of 2004, Public Law 108-458):** Legislative response to 9/11 Commission findings. Created the DNI position; mandated establishment of an Open Source Center; provided the statutory definition of OSINT at 10 USC 467.

**ISR (Intelligence, Surveillance, and Reconnaissance):** The combined intelligence functions from which OSINT operates alongside HUMINT, SIGINT, and GEOINT.

**JISR (Joint Intelligence, Surveillance, and Reconnaissance):** NATO's integrated ISR framework. AJP-2.9 situates OSINT explicitly within JISR.

**Key Intelligence Question (KIQ):** A formally stated question that defines the analytic requirement for an intelligence product. The starting point of the OSINT planning phase.

**Liar's Dividend:** The epistemic benefit to state actors from the existence of deepfake technology: because synthetic media exists, authentic evidence can be dismissed as potentially fabricated, raising the evidentiary threshold for all visual evidence.

**Link Analysis:** Analytical method mapping relationships between entities — individuals, organizations, locations, events — to support investigation of organizational structures, financial networks, or operational teams. Standard tool: IBM i2 Analyst's Notebook.

**Maltego:** Link analysis and data visualization platform aggregating data from multiple open and commercial sources. Maps organizational networks and individual digital footprints from seed identifiers through automated "transforms."

**Maskirovka:** Russian military deception doctrine — systematic use of camouflage, feints, false signals, and misleading information to conceal intentions and capabilities.

**Maxar Technologies:** Commercial satellite imagery provider. Produces 50cm-resolution optical imagery. Released key Ukraine-related imagery publicly during and after the 2022 invasion.

**Network Analysis:** Mapping relationships between actors — accounts, organizations, individuals — as a graph of nodes and edges to identify structures of influence, coordination, or affiliation.

**NIU (National Intelligence University):** The US Intelligence Community's professional education institution. Publishes OSINT methodology guidance oriented toward analyst training.

**NOSC (National Open Source Committee):** Established by ICD 301. Chaired by the ADDNI/OS; comprising senior executives from CIA, NSA, NGA, DIA, DHS, State/INR, FBI, and other IC elements.

**OSFM (OSINT Functional Manager):** The D/CIA's role under the IC OSINT Strategy 2024-2026 as the senior IC governance authority for the OSINT discipline.

**OSIF (Open-Source Information):** Publicly available information assembled but not yet subjected to the intelligence process. Becomes OSINT when processed against specific requirements.

**OSINT (Open-Source Intelligence):** Intelligence produced from publicly available information that is collected, exploited, and disseminated in a timely manner to an appropriate audience for the purpose of addressing a specific intelligence requirement (10 USC 467). Distinguished from OSIF by the intelligence process applied.

**OSINT-V (Validated OSINT):** OSINT corroborated and endorsed by a cleared all-source analyst. Carries elevated weight in classified intelligence products (ATP 2-22.9 framework).

**OSE (Open Source Enterprise):** The CIA's open-source intelligence organization, successor to the Open Source Center (2015-present). Part of the Directorate of Digital Innovation. The IC's center of excellence for OSINT collection, analysis, and tradecraft.

**OSC (Open Source Center):** The DNI/CIA open-source organization from 2005 to 2015. Successor to FBIS; predecessor to OSE.

**OPSEC (Operational Security):** Protecting information about collection activities, methods, and priorities from disclosure to adversaries. In OSINT: preventing subjects from learning they are being investigated and what collection methods are being used.

**Oryx:** Open-source project systematically documenting confirmed military equipment losses in the Ukraine war through photographic evidence. Applies "fingerprint" methodology to production tracking of armored vehicles, artillery, and aircraft.

**PAI (Publicly Available Information):** Any information published or broadcast for public consumption, available to anyone without legal or access restriction. The source material for OSINT collection.

**Pattern of Life Analysis:** Intelligence technique identifying routines, behaviors, and relationships of a subject through systematic accumulation of behavioral observations over time. Applicable through OSINT to social media activity patterns, travel records, and public records.

**PeakVisor:** Mountain peak identification tool using AI to match ridge profiles from photographs. Used for geolocation of alpine imagery.

**Pimeyes:** Biometric reverse face search engine. Uses facial geometry to find images across indexed web content. Privacy concerns require restriction to public figures and credible suspects.

**Planet Labs:** Commercial satellite imagery provider. Offers 3-5m resolution imagery with near-daily global coverage.

**Recorded Future:** Commercial threat intelligence platform indexing and analyzing open-source content (news, social media, technical forums, dark web) using machine learning to identify threat-relevant patterns.

**Reflexive Control:** Soviet and Russian information operations concept. The strategy of providing an adversary with calibrated information designed to cause the adversary to independently choose outcomes serving the controlling party's interests. The OSINT significance: adversaries knowing OSINT collection methods will occur can seed the collection environment with specifically calibrated disinformation.

**Reverse Image Search:** The process of using an image as a search query rather than text. Major tools: Google Images/Lens (broadest general index), Yandex Images (best for Russian/FSU subjects and facial recognition), TinEye (earliest-use dating, repurposed image detection). Best practice: run all three engines.

**Rule of One:** DFRLab principle that no attribution or significant factual claim about an information operation should be published based on a single indicator. Multiple corroborating indicators required.

**Sedition Hunters:** Ad hoc volunteer OSINT community that assembled after January 6, 2021, to identify Capitol assault participants from publicly available video and photographs. Submitted identification tips cited in at least thirteen criminal cases.

**Sentinel Hub / EO Browser:** European Space Agency platform providing free access to Sentinel satellite imagery (10m resolution, five-day revisit). Date selection and band combination for environmental and change detection analysis.

**Shodan:** Search engine for internet-connected devices. Indexes exposed services, open ports, software versions, SSL certificates, and geographic attribution for all reachable IPv4 addresses.

**SOCMINT (Social Media Intelligence):** OSINT derived specifically from social media platforms. Requires specific methodological handling for ephemerality, unverified identity, algorithmic curation, and platform-specific collection.

**Sock Puppet:** An artificial online persona designed to appear as a genuine individual while conducting coordinated inauthentic activity.

**Spearphishing:** Targeted phishing attack using personalized, credible lures crafted for a specific individual. Distinguished from mass phishing by specificity. GRU's FANCY BEAR/APT28 used spearphishing against DNC and Clinton campaign targets.

**Specific Intelligence Requirement (SIR):** A formally stated collection requirement defining what information is needed to answer an analytic question. The operational-level equivalent of the KIQ in the planning phase of the OSINT cycle.

**STANAG 2511:** NATO Standardization Agreement codifying the Admiralty Code (source reliability and information credibility rating system) across NATO member intelligence organizations.

**Stanford Internet Observatory (SIO):** Research organization at Stanford University investigating misinformation and influence operations on the internet. Renée DiResta's institutional home for her computational propaganda research.

**Sun Angle (Sun Azimuth):** The compass direction from which sunlight falls, expressed in degrees from north. The inverse of shadow azimuth. Used in geolocation and chronolocation to constrain date and time of image capture.

**SunCalc:** Web tool (suncalc.org) computing sun azimuth and altitude for any location, date, and time. Primary tool for shadow-based geolocation and chronolocation.

**TinEye:** Reverse image search engine focused on exact and near-exact image matching. Provides earliest known use dates for indexed images. Strength: detecting image repurposing.

**TLS Fingerprint (JA3/JA3S):** A characteristic signature of the TLS handshake parameters transmitted by a client application. Different software stacks produce distinctive fingerprints, enabling identification of client software behind encrypted connections even when IP addresses are masked.

**Tor (The Onion Router):** A network routing system providing IP-level anonymity by routing traffic through multiple volunteer-operated relays. Provides stronger anonymization than VPN at the cost of significantly reduced speed. Not infallible against sophisticated adversaries.

**UNOSAT:** United Nations Satellite Centre. Provides satellite imagery analysis in support of humanitarian activities. Relevant to OSINT in conflict documentation contexts.

**VPN (Virtual Private Network):** Network routing service substituting a relay server's IP address for the user's actual IP address. Provides IP-level anonymity. Does not address browser fingerprinting, TLS fingerprinting, or behavioral correlation.

**Wayback Machine:** Internet Archive's web archiving service. Over 800 billion pages archived since 1996. Primary tool for accessing deleted or modified web content; dating when content first appeared.

**WHOIS:** Domain registration database system. Provides registrant name, organization, email, physical address, registration and expiration dates, registrar, and name servers. Historical WHOIS tracks ownership changes over time.

**Yandex Images:** Yandex's reverse image search, including facial recognition. Superior to Google and TinEye for identification of Russian and Eastern European subjects. Deeply indexes VKontakte, Odnoklassniki, and Cyrillic-language content.

**VIGINUM:** France's Vigilance et protection contre les ingérences numériques étrangères. Established 2021 under the Secrétariat Général de la Défense et de la Sécurité Nationale. Monitors foreign digital interference in French political life.

**Wagner Group:** A Russian private military company functioning as a state-deniable instrument of Russian military power. Operated in Ukraine, Syria, Libya, and sub-Saharan Africa. Russian government denied its existence for years; OSINT documentation through social media and casualty tracking provided primary evidence of its operations.

**10 USC 467:** The US statutory definition of Open-Source Intelligence, as provided in Title 10 of the United States Code, amended by IRTPA 2004. Defines OSINT as intelligence produced from publicly available information that is collected, exploited, and disseminated in a timely manner to an appropriate audience for the purpose of addressing a specific intelligence requirement.

---

## SECTION 11: SOURCES

**Doctrinal:**
- ICD 301, "National Open Source Enterprise" (ODNI, 11 July 2006, rescinded 2012). Full text at info.publicintelligence.net/ICD301.pdf
- ATP 2-22.9, "Open Source Intelligence" (US Army, July 2012). Full text at bits.de (archived); FAS synopsis at fas.org/publication/army_osint/
- AJP-2.9 EDA V1, "Allied Joint Doctrine for Open Source Intelligence" (NATO, June 2019); Edition B V1 published August 2025
- DoDI 3115.12, "Open Source Intelligence (OSINT)" (DoD, August 2010, amended 2020)
- IC OSINT Strategy 2024-2026 (ODNI/CIA, March 2024). At dni.gov/files/ODNI/documents/IC_OSINT_Strategy.pdf
- DoD OSINT Strategy 2024-2028 (DIA, October 2024). At dia.mil/Portals/110/Documents/OSINT-Strategy.pdf
- ICS 206-01, Dissemination of PAI, CAI, and OSINT in Analytic Products (ODNI, December 2024)

**Books and Monographs:**
- Eliot Higgins, "We Are Bellingcat: Global Crime, Online Sleuths, and the Bold Future of News" (Bloomsbury, 2021)
- Hamilton Bean, "No More Secrets: Open Source Information and the Reshaping of U.S. Intelligence" (Praeger Security International, 2011)
- Heather Williams and Ilana Blum, "Defining Second Generation Open Source Intelligence (OSINT) for the Defense Enterprise" (RAND RR-1964-OSD, 2018)

**Academic and Practitioner Papers:**
- Stephen Mercado, "Sailing the Sea of OSINT in the Information Age," Studies in Intelligence Vol. 48, No. 3 (CIA, 2004)
- Christopher Paul and Miriam Matthews, "The Russian 'Firehose of Falsehood' Propaganda Model" (RAND PE-198, 2016)
- Renée DiResta, "Computational Propaganda," The Yale Review (October 2018)
- NATO StratCom COE, "Handbook of Russian Information Warfare" (2016). At stratcomcoe.org

**Practitioner/Methodology:**
- Bellingcat Online Investigation Toolkit. bellingcat.gitbook.io/toolkit
- DFRLab case archive. dfrlab.org/research/
- EUvsDisinfo database. euvsdisinfo.eu
- Bellingcat MH17 archive. bellingcat.com/tag/mh17/
- Bellingcat Skripal archive. bellingcat.com/news/europe/2018/09/
- Bellingcat Justice and Accountability Unit Manual. bellingcat.com/app/uploads/2022/12/JA-Manual-for-PUBLICATION.pdf

---

UNCLASSIFIED. All sources cited are publicly available. This document contains no classified information. Compiled June 2026 for downstream analytic use.
