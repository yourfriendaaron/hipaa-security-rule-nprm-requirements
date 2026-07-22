# Ambiguous-candidate requirements (for human review)

These 2 rows were routed to status "ambiguous candidate": the source language is not clearly a binding requirement, or its scope/obligation is genuinely unclear. Each is preserved here rather than asserted as a requirement or silently dropped.

## CYBER-005 — covered entity or business associate

- **Requirement (candidate):** Where encryption is required or deployed to protect ePHI, it must use an algorithmic process that transforms data into a form for which there is a low probability of assigning meaning without use of a confidential process or key.
- **Source:** Proposed 45 CFR § 164.304 (definition of "Encryption") [REG-03-164-304-definitions]
- **Why ambiguous / notes:** Ambiguous candidate: this is a term definition rather than a standalone obligation, but it embeds a quality/strength threshold ("low probability of assigning meaning without ... a key") that a compliant encryption control must satisfy when encryption is invoked by operative provisions. Included per instruction to route embedded-criterion definitions rather than silently omit. | Cross-refs: 45 CFR § 164.312
- **Quote:** "Encryption means the use of an algorithmic process to transform data into a form in which there is a low probability of assigning meaning without use of a confidential process or key."

## CYBER-301 — covered entity or business associate

- **Requirement (candidate):** Regulated entities must be prepared to identify, mitigate, and remediate the risks and vulnerabilities to ePHI (and to the information systems that create, receive, maintain, or transmit it) introduced by new and emerging technologies such as AI, quantum computing, and biological data storage.
- **Source:** Preamble Part III.B (Justification for This Proposed Rulemaking), sentence following fn 202-206 discussion of emerging technologies [PRE-05-iii-justification-for-this-proposed-rulemaking-iii]
- **Why ambiguous / notes:** Preamble rationale rather than operative CFR text; phrased with mandatory 'must' but generic and forward-looking, so routed to ambiguous. Functionally overlaps with the risk analysis/risk management obligations in the proposed reg text; captured here only because it is stated as a standalone expectation on regulated entities in the emerging-technology discussion. Not a new binding requirement on its own. | Cross-refs: 45 CFR 164.306; 45 CFR 164.308(a) (risk analysis / risk management)
- **Quote:** "Accordingly, regulated entities must be prepared to identify, mitigate, and remediate such risks and vulnerabilities."

