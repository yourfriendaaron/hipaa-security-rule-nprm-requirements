# QC Findings — HIPAA Security Rule NPRM Cybersecurity Extraction

Reviewer: QC pass over `output/requirements.csv` (305 rows), `output/manifest.md` (28 sections),
`output/coverage.json`, against `source/sections/*.txt`.
Source: Federal Register 2024-30983 (90 FR 898, Jan 6 2025), 45 CFR Parts 160 & 164.

Verdict: **PASS-WITH-NOTES** (notes are cosmetic; no gaps, no misclassifications, no lost deadlines).

---

## Check 1 — Coverage (28 section files)

**Result: PASS. Zero uncovered files.**

- `coverage.json` `raw_counts` contains all 28 section basenames (17 PRE + 11 REG). None absent.
- Exactly 7 files have `raw_count == 0`: PRE-01, PRE-02, PRE-14, PRE-16, PRE-17, REG-01, REG-11.
- The `attestations` list contains exactly those same 7 basenames. Set-equal, verified programmatically.
- Therefore every file either contributed >=1 raw row OR is attested no-requirements. **No 0-count-without-attestation gap exists.**

Merge sanity: for the REG files, the count of CSV rows whose *primary* bracketed source is that file
equals its `raw_counts` value exactly (REG-05=98, REG-06=17, REG-07=65, REG-08=13, REG-09=6, REG-10=6,
REG-04=7, REG-02=1, REG-03=2). For the preamble section-by-section files (PRE-07..PRE-13) the number of
rows *referencing* the file (source+notes) is at or slightly below `raw_counts` (e.g. PRE-09 raw 53 →
51 referenced; PRE-12 raw 51 → 44 referenced), consistent with the described merge folding duplicate
preamble descriptions into operative REG-* rows. Every preamble file with raw>0 still surfaces in the
merged CSV, so no section's contribution was lost in the merge.

## Check 2 — ID integrity

**Result: PASS.**

- 305 data rows, IDs `CYBER-001`..`CYBER-305`, continuous, no missing numbers, no duplicates.
- No blank `requirement`; no blank `status`.
- All `status` values fall within the 5 allowed tokens. Distribution:
  proposed 123, modification 86, existing 62, conditional 32, ambiguous 2.
- The 2 `ambiguous` rows (CYBER-005 encryption definition applicability; CYBER-301 general
  identify/mitigate/remediate duty) are appropriately routed rather than asserted.
- Zero requirement-text hits for request-for-comment language (request/seek/invite/solicit comment)
  and zero hits for recommendation phrasing used as an operative verb (should consider / we
  encourage / we recommend). No RFC or "should" recommendation was smuggled in as a binding requirement.

## Check 3 — Spot-check of 5 sections (re-read in full, compared to citing rows)

### REG-05 — § 164.308 Administrative safeguards (98 primary rows, CYBER-030..135)
**Complete. No missing operative obligation. No misclassification. No lost qualifier/deadline.**
Every provision in the section text maps to a distinct row:
- (a) chapeau → 030; (a)(1) inventory/network map/maintenance → 031,033,034,035,036;
  (a)(2) risk analysis general + 8 assessment items + maintenance → 037..046;
  (a)(3) evaluation → 047,048,049; (a)(4) patch mgmt general/specs/exceptions → 050,052-060;
  (a)(5) risk mgmt → 061-065; (a)(6) sanction → 066-069; (a)(7) activity review → 070-076;
  (a)(8) assigned security responsibility → 077; (a)(9) workforce security → 078-085;
  (a)(10) information access management → 086-093; (a)(11) training → 095-103;
  (a)(12) security incident procedures → 105-113; (a)(13) contingency plan → 114-122;
  (a)(14) compliance audit → 124; (b)(1)-(3) BA contracts/verification/delegation → 126-135.
- Deadlines preserved verbatim: 1-hour workforce termination (CYBER-082), 24-hour cross-entity
  notification (CYBER-084), 72-hour disaster recovery (CYBER-118), 15/30-day patch windows
  (CYBER-055/056).
- Addressable-made-mandatory handled correctly: specs that were "addressable" in the current rule
  and are now mandatory are labeled `modification` (e.g. sanction application 069, activity review
  071-073, workforce clearance 080), not asserted as pre-existing mandatory `existing`.
- (a)(4)(ii)(D)(1)-(2) exception prongs are folded into one row (CYBER-058) rather than split; both
  conditions are present in the requirement text. Defensible (they are conditions of one exception,
  not standalone obligations).

### REG-07 — § 164.312 Technical safeguards (65 primary rows, CYBER-166..250)
**Complete. No missing operative obligation. No misclassification. No lost qualifier/deadline.**
Full map verified: intro (166); (a) access control general+8 specs (168-181); (b) encryption
general/spec/3 exception tiers incl. FDA-device sub-tiers/alt-measures/maintenance (182-195);
(c) configuration mgmt (197-204); (d) audit trail & system log (205-211); (e) integrity (213-214);
(f) authentication incl. MFA + FDA exceptions + compensating controls (218-232); (g) transmission
security (233-234); (h) vulnerability mgmt scan/monitor/pentest/patch-install (236-243);
(i) data backup & recovery (244-248); (j) info systems backup (249-250).
- Correct atomic splits of combined "control … and review/test" sentences into two rows:
  (e)→213/214, (g)→233/234, (j)→249/250.
- Deadlines preserved: 6-month vuln scans (237), 48-hour backup currency (245), monthly restore test
  (248), 6-month info-systems-backup test (250), 12-month effectiveness reviews.
- MFA (f)(2)(ii) correctly labeled `proposed` (net-new); encryption (b)(1)/(b)(2) correctly labeled
  `modification` (addressable→mandatory), not `existing`.

### REG-08 — § 164.314 Organizational requirements (13 primary rows, CYBER-252..271)
**Complete. No gaps.**
(a)(1)→252; (a)(2)(i)(A)-(D)→253-256; (a)(2)(ii)→262; (a)(2)(iii)→263; (b)(1)→265;
(b)(2)(i)-(v)→267-271. The new 24-hour contingency-plan-activation report is correctly `proposed`
(CYBER-256/271) while carried-over BA-contract terms are `existing`. 24-hour deadline preserved.

### PRE-09 — preamble section-by-section (§164.308(a)(4) patch mgmt onward)
**No missing obligation; no RFC/example asserted as binding.**
The operative proposals discussed here (patch mgmt, risk mgmt, sanction, activity review, assigned
security responsibility, workforce security, info access management) are all captured via the REG-05
rows above. Only 5 rows carry PRE-09 as primary source — these are preamble-derived obligations or
redesignations (CYBER-025 document reasonable-and-appropriate control decisions; 051 patch-mgmt
standard; 087 info-access-mgmt redesignation; 094 clearinghouse isolation as `conditional`;
104 training on material technology changes). The extensive "should"/bulleted sanction-policy
considerations, NIST-guidance pointers, and enforcement anecdotes in this file were correctly NOT
extracted as requirements.
- Minor note (not a gap): CYBER-104 is cited to (a)(11)(ii)(B)(3), which in the regulatory text is a
  *timing* spec (30-day window, captured separately as CYBER-101); the content-of-training obligation
  in CYBER-104 aligns more naturally with (a)(11)(ii)(A)(2). Citation precision only; obligation is
  captured and distinct from 101.
- Minor note: CYBER-104 requirement text embeds an illustrative example ("e.g., a new EHR system")
  inline. It is flagged in the notes column, but would read cleaner stripped to the notes field.

### PRE-12 — preamble section-by-section (§164.312(f) authentication onward)
**No missing obligation; no misclassification.**
Operative authentication/vuln-management/BA-contract proposals are captured in REG-07/REG-08 rows.
PRE-12-primary rows add genuine preamble-derived detail: password-sharing prohibition (CYBER-220),
exception-documentation rationale (230/231), periodic + qualified-person penetration testing (241/242),
and BA-agreement provisions restated with existing/proposed status split (257-264). The 24-hour
contingency-activation reporting is correctly `proposed` and propagated to the subcontractor tier
(CYBER-261) via 164.314(a)(2)(iii).
- Note: CYBER-235 ("must take appropriate action if a newly discovered vulnerability affects an older
  application/device") is labeled `existing` — defensible as flowing from the current risk-management
  duty; the accompanying "additional safeguards should be implemented" is correctly demoted to a
  recommendation in the notes column (qualifier preserved).

---

## Summary of notes (all cosmetic; none require re-extraction)
1. CYBER-104 citation points to the timing spec (a)(11)(ii)(B)(3) rather than the content spec
   (a)(11)(ii)(A)(2); obligation itself is captured and distinct.
2. CYBER-104 carries an illustrative example inline in the requirement text (flagged in notes).
3. CYBER-058 folds the two patch-exception prongs (D)(1)/(D)(2) into one row (defensible).

## Concrete counts
- Files: 28 total; 28 covered (21 with rows, 7 attested); **0 gaps**.
- IDs: 305/305 present, continuous, unique; **0 blank** requirement/status; **0** out-of-vocabulary status.
- Spot-check provisions verified present: REG-05 = 98/98, REG-07 = 65/65, REG-08 = 13/13
  operative provisions all mapped; PRE-09 & PRE-12 preamble obligations captured with 0 RFCs/examples
  mislabeled as binding.

## Overall verdict: PASS-WITH-NOTES
Coverage, ID integrity, and the 5-section deep spot-check are all clean. No missing operative
obligation, no status misclassification (including the addressable→mandatory trap, handled correctly),
and no lost deadline or legally-meaningful qualifier were found. The only items are three cosmetic
citation/formatting nits that do not affect completeness or legal meaning.
