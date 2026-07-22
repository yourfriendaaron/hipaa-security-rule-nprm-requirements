# HIPAA Security Rule NPRM — Cybersecurity Requirements Inventory

A searchable, traceable inventory of **305 cybersecurity requirements** extracted from the proposed rule
**“HIPAA Security Rule To Strengthen the Cybersecurity of Electronic Protected Health Information”**
— [90 FR 898 (Jan 6, 2025)](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information),
45 CFR Parts 160 & 164 (Federal Register document 2024‑30983).

### 🔎 Live site
**https://yourfriendaaron.github.io/hipaa-security-rule-nprm-requirements/**

Full-text search plus filters by CFR section, regulatory status, cybersecurity domain, responsible party, and
whether a deadline applies. Every requirement is mapped to its **named CFR section** (e.g. *§ 164.312 — Technical
safeguards*) and, where identifiable, its **named standard** (e.g. *§ 164.308(a)(4) — Patch Management*).

> ⚠️ **This is a proposed rule (NPRM), not final law**, and this is an **AI-assisted extraction** intended for
> navigation and review. Every item is labeled by regulatory status. Verify each obligation against the official
> Federal Register text before relying on it. The rule may change before — or may never be — finalized.

## Regulatory-status labels
| Label | Meaning |
|---|---|
| `proposed` | Proposed new requirement |
| `modification` | Proposed modification of an existing requirement (includes the many "addressable" specs being made mandatory) |
| `existing` | Existing requirement restated / carried forward |
| `conditional` | Applies only when a trigger or condition is met |
| `ambiguous` | Ambiguous candidate — routed for human review, not asserted as binding |

Counts: proposed 123 · modification 86 · existing 62 · conditional 32 · ambiguous 2.

## Files
| File | What it is |
|---|---|
| [`index.html`](index.html) | The searchable single-page app (self-contained; data embedded) |
| [`requirements.csv`](requirements.csv) | Master inventory — one row per requirement (ID, requirement, status, party, trigger, deadline, exceptions, documentation, source, quote, notes) |
| [`data.json`](data.json) | The same inventory as JSON, enriched with named-section / standard / domain fields |
| [`domain-index.md`](domain-index.md) | Requirement IDs grouped under 16 cybersecurity domains |
| [`ambiguous.md`](ambiguous.md) | The ambiguous-candidate rows, for human adjudication |
| [`manifest.md`](manifest.md) | The 28 source section files and their classification |
| [`qc-report.md`](qc-report.md) | QC summary: counts, coverage, spot-check, limitations |
| [`qc-findings.md`](qc-findings.md) | Detailed independent QC findings (5-section deep re-read) |
| [`raw-rows.jsonl`](raw-rows.jsonl) | Full pre-merge extraction (507 rows + 7 attestations) for traceability |

## Method
Acquire the full rule XML → split into 28 section files (11 operative 45 CFR sections + 17 preamble chunks) →
one extraction subagent per section (atomic, qualifier-preserving) → orchestrator merge (fold duplicate preamble
descriptions into the operative regulatory-text rows; never merge two operative rows) → independent QC subagent
(coverage, ID integrity, 5-section deep spot-check) → deliverables. QC verdict: **PASS-WITH-NOTES** (no gaps,
no misclassifications, no lost deadlines).

Requirement IDs (`CYBER-001` … `CYBER-305`) are stable and shared across every file.

---
*Source of truth is the [Federal Register](https://www.federalregister.gov/documents/2025/01/06/2024-30983/hipaa-security-rule-to-strengthen-the-cybersecurity-of-electronic-protected-health-information). Not legal advice.*
