# Intel Tradecraft Compendium

A nine-file, ~192,000-word self-contained reference on the eight core intelligence disciplines, written for downstream AI agents and human analysts who need substance — not pointers to substance.

## What This Is

Every discipline file in this repository renders the **content** of the doctrine, books, frameworks, and historical cases in the file itself. The receiving reader does not need a library, a JWICS terminal, or a university stack subscription. The files are designed so that an agent or analyst with **zero external access** can learn the discipline from the file alone.

All content is **UNCLASSIFIED** doctrinal abstraction drawn from open sources: joint publications, ICDs, Army FMs/ATPs, NATO AJP series, published scholarship, declassified materials, and practitioner literature. Nothing in this repository is CUI, FOUO, or operationally specific.

## The Files

| # | File | Words | Topic |
|---|---|---|---|
| 00 | [00-orchestrator-overview.md](00-orchestrator-overview.md) | ~6,700 | How the eight disciplines fit together — start here |
| 01 | [01-humint-compendium.md](01-humint-compendium.md) | ~21,800 | Human Intelligence |
| 02 | [02-sigint-compendium.md](02-sigint-compendium.md) | ~22,500 | Signals Intelligence |
| 03 | [03-geoint-compendium.md](03-geoint-compendium.md) | ~23,700 | Geospatial Intelligence (incl. deep treatment of H3 hexagonal indexing) |
| 04 | [04-osint-compendium.md](04-osint-compendium.md) | ~21,500 | Open-Source Intelligence |
| 05 | [05-masint-compendium.md](05-masint-compendium.md) | ~24,700 | Measurement and Signature Intelligence |
| 06 | [06-allsource-compendium.md](06-allsource-compendium.md) | ~27,500 | All-Source Analysis (the centerpiece) |
| 07 | [07-ci-compendium.md](07-ci-compendium.md) | ~21,300 | Counterintelligence |
| 08 | [08-targeting-compendium.md](08-targeting-compendium.md) | ~23,000 | Targeting Intelligence |
| | **TOTAL** | **~192,700** | |

## Structure of Each Discipline File

Every discipline compendium follows the same nine-section structure:

1. **What the discipline is** — definitions, scope, IC placement
2. **Doctrinal foundations** — the substance of JP / ICD / FM / ATP / AJP publications, tabulated
3. **Core frameworks** — mechanics of the analytic and operational frameworks, with worked examples and failure modes
4. **Canonical books and thinkers** — 8–15 works summarized in 400–800 words each (what each author actually argues)
5. **Worked historical cases** — 6–12 declassified or open-source cases at 500–1,200 words each
6. **Failure modes and warning signs** — indicator-to-countermeasure tables
7. **Tradecraft standards** — ICD 203, Admiralty Code, source evaluation, legal/ethical boundaries
8. **Glossary** — 60–150 terms in tabulated form
9. **Sources** — section-level breadcrumbs to the underlying corpus

## Reading Order

The orchestrator overview (`00-orchestrator-overview.md`) is the operating manual for the other eight files. Read it first. It explains how the disciplines hand off to each other, the F3EAD/IPOE/PIR/CCIR plumbing, the all-source mental model, the ICD 203 analytic standards, and the cross-cutting failure modes.

After the orchestrator, the suggested reading order is:

1. **06 — All-Source** (synthesis discipline; the frame for everything else)
2. **04 — OSINT** (lightest entry; builds civil baseline mental model)
3. **03 — GEOINT** (physical observables, MCOO, terrain)
4. **02 — SIGINT** (externals, pattern of life, legal regime)
5. **01 — HUMINT** (intent, agent acquisition cycle, failure mode set)
6. **05 — MASINT** (signatures, the technical disciplines)
7. **07 — CI** (the inverter; applies to all six INTs)
8. **08 — Targeting** (turns intelligence into action)

## Design Constraints

- **Length**: 15,000–25,000 words per compendium, by deliberate design. Below 15,000 the substance is insufficient for a downstream agent without library access; above 25,000 the file becomes harder to load and navigate.
- **Format**: Plain analytic prose. Heavy use of tables. No emojis. No markdown italics (bold only). Citations as section-level breadcrumbs, not inline footnote storms.
- **Classification**: UNCLASSIFIED throughout. Doctrinal abstraction only. No CUI. No operational TTPs beyond what is in open doctrine.
- **Voice**: Neutral analytic prose. No mentor voice. No flavor. The files are reference material, not narrative.

## What This Is Not

- It is not classified.
- It is not operational.
- It is not jurisprudence — consult counsel and current statute for any actual legal question.
- It is not exhaustive — selection is doctrinally representative, not encyclopedic.
- It is not infallible — doctrine evolves; treat this as a 2025–2026 snapshot.

## Companion Repositories

This compendium is the **knowledge layer** that sits underneath the system-prompt layer in the Raven-Conspiracy ecosystem. Related repositories:

- [Inquisitor](https://github.com/Raven-Conspiracy/Inquisitor) — Blue-cell domain agents
- [red-team-commander-wiki](https://github.com/Raven-Conspiracy/red-team-commander-wiki) — Red-cell adversary agents
- [the-red-ledger](https://github.com/Raven-Conspiracy/the-red-ledger) — Red ledger tracking
- [collection-management-wiki](https://github.com/Raven-Conspiracy/collection-management-wiki) — Collection management reference
- [munitions-uav-wiki](https://github.com/Raven-Conspiracy/munitions-uav-wiki) — Munitions and UAV reference

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

This repository is an open-source educational resource. Nothing in this repository is intended for operational use, real-world targeting, or any activity that would require legal authority, command authority, or proper classification handling. Verify all content against current doctrine and current law before relying on it for any consequential decision.
