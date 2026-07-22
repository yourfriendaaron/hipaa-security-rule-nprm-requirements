# QC Report — HIPAA Security Rule NPRM Cybersecurity Requirements Inventory

Source document: **Federal Register 2024-30983** — “HIPAA Security Rule To Strengthen the Cybersecurity of Electronic Protected Health Information,” 90 FR 898 (Jan 6, 2025), 45 CFR Parts 160 & 164 (NPRM).

Pipeline: acquire → split (28 section files) → 28 parallel extraction subagents → merge/dedup/xref (orchestrator) → independent QC subagent → deliverables.

**Overall verdict (independent QC subagent): PASS-WITH-NOTES** — full section coverage, continuous IDs, and a 5-section deep re-read all clean; only 3 cosmetic notes. Full detail in `qc-findings.md`.


---

## Total count

**305** distinct cybersecurity requirements (CYBER-001 … CYBER-305), consolidated from **507** raw extracted rows (199 duplicate preamble descriptions folded into their operative regulatory-text rows; 3 additional high-confidence duplicates merged by the orchestrator). 7 section files returned no-requirement attestations.

## Counts by regulatory status

| Status | Count | Meaning |
|---|---|---|
| proposed | 123 | proposed new requirement |
| modification | 86 | proposed modification of an existing requirement |
| existing | 62 | existing requirement restated |
| conditional | 32 | conditional requirement (applies only on a trigger) |
| ambiguous | 2 | ambiguous candidate — routed for human review, not asserted |
| **Total** | **305** | |

## Counts by responsible party

| Party | Count |
|---|---|
| covered entity or business associate | 275 |
| business associate | 9 |
| group health plan / plan sponsor | 7 |
| covered entity | 6 |
| health care clearinghouse (narrower category) | 2 |
| covered entity or business associate (as principal obtaining BA verification) | 2 |
| business associate / subcontractor | 2 |
| covered entity or business associate (that engages a business associate) | 1 |
| subcontractor | 1 |

## Counts by domain (see `domain-index.md` for the ID lists)

| Domain | Count |
|---|---|
| governance and accountability | 15 |
| risk analysis and management | 17 |
| asset and network inventories | 7 |
| identity and access management | 33 |
| authentication and MFA | 17 |
| encryption and data protection | 28 |
| vulnerability, patch, and configuration management | 21 |
| logging, monitoring, and audit controls | 17 |
| incident response and notification | 9 |
| backup, recovery, and contingency | 17 |
| testing and assurance | 7 |
| workforce and training | 15 |
| physical, device, and media safeguards | 31 |
| business associates and third parties | 39 |
| documentation and retention | 19 |
| compliance timing and transition | 13 |
| **Total** | **305** |

## Counts by CFR section (primary source)

| CFR section | Count |
|---|---|
| § 160.103 — Definitions | 1 |
| § 160.105 — Compliance & enforcement | 1 |
| § 164.302 — Applicability | 1 |
| § 164.304 — Definitions | 5 |
| § 164.306 — Security standards: General rules | 21 |
| § 164.308 — Administrative safeguards | 107 |
| § 164.310 — Physical safeguards | 29 |
| § 164.312 — Technical safeguards | 85 |
| § 164.314 — Organizational requirements | 21 |
| § 164.316 — Documentation requirements | 16 |
| § 164.318 — Transition provisions | 12 |
| § other —  | 6 |

## Sections with no cybersecurity requirements (attested)

7 of 28 section files were reviewed and attested "no cybersecurity requirements":
- `PRE-01-front-matter-front-matter-agency-summary-dates-add` — Front matter (agency, DATES, ADDRESSES — comment-period dates only)
- `PRE-02-table-of-contents-table-of-contents` — Table of Contents
- `PRE-14-v-regulatory-impact-analysis-v-regulatory-impact-a` — Regulatory Impact Analysis (cost/benefit estimates)
- `PRE-16-proposed-rule-proposed-rule` — Amendatory instructions / authority citations
- `PRE-17-appendix-a-to-subpart-c-of-part-164-security-stand` — Appendix A Security Standards Matrix (duplicative of §§164.306–164.316)
- `REG-01-160-103-definitions` — §160.103 "Electronic media" definition + Subpart C ToC
- `REG-11-164-320-severability` — §164.320 Severability clause

## Spot-check results (independent QC subagent, 5 files re-read in full)

- **§164.308 Administrative safeguards (REG-05, 98 rows):** all provisions mapped; 1h/24h/72h/15d/30d deadlines preserved; addressable→mandatory specs correctly labeled `modification`.
- **§164.312 Technical safeguards (REG-07, 65 rows):** all provisions mapped; combined "control + review/test" sentences split atomically; MFA=`proposed`, encryption=`modification`; 6-month/48-hour/monthly deadlines intact.
- **§164.314 Organizational requirements (REG-08, 13 rows):** complete; new 24-hour contingency-activation report = `proposed`, carried-over BA terms = `existing`.
- **Preamble §§164.308/164.312 section-by-section (PRE-09, PRE-12):** operative proposals captured via the REG rows; preamble-only obligations (password-sharing ban, penetration-testing qualifiers, exception documentation) captured; "should"/bulleted guidance, NIST pointers, and enforcement anecdotes correctly NOT extracted.

Cosmetic notes (no re-extraction required): (1) CYBER-104 cited to the training *timing* spec rather than the *content* spec — obligation still captured and distinct; (2) CYBER-104 embeds an illustrative example inline (flagged in notes); (3) CYBER-058 folds the two patch-exception prongs into one row (defensible — conditions of one exception).

## Cross-references

Cross-references carried by extracted rows were resolved against the manifest and section files; each resolved dependency is recorded inline in the `notes` column of `requirements.csv` (prefixed `Cross-refs:`), e.g. the MFA and encryption definitions (§164.304) point to their operative homes at §164.312(f)/(b); the asset-inventory/network-map definitions point to §164.308(a)(1). **No unresolved or dangling cross-references remain**, and no referenced material was inaccessible (the full rule XML was downloaded and split locally).

## Known limitations / reasons the extraction could still be incomplete

- **Interpretive line-drawing in the preamble.** The preamble (≈120k words) mixes operative clarifications with rationale, examples, and requests for comment. Subagents were instructed to extract only standalone obligations and legally-meaningful qualifiers from preamble; a genuinely operative clarification phrased as narrative could in principle have been treated as commentary. The operative 45 CFR text (REG-* files) was extracted exhaustively and is the authoritative layer.
- **Deduplication is conservative.** Where the same obligation is described in both the regulatory text and the section-by-section preamble, duplicates were folded into the operative row (sources listed under `notes → Also stated at:`). Two REG rows were never merged with each other, so no distinct operative obligation was collapsed; the trade-off is that a small number of near-duplicate preamble-only rows may remain as separate entries (erring toward over-inclusion, not omission).
- **"Existing" baseline rows retained.** Preamble descriptions of current-rule provisions being carried forward are kept as `existing` rows alongside the `proposed`/`modification` operative rows for the same control; this is intentional (captures the before/after) but means a single control can appear as more than one row.
- **Ambiguity routed, not resolved.** 2 rows are `ambiguous` candidates (`ambiguous.md`) awaiting human adjudication.
- **This is an AI-assisted extraction of a proposed rule.** It is a navigation and analysis aid, not legal advice; verify every obligation against the official Federal Register text before relying on it, and note the rule may change before (or may never be) finalized.
