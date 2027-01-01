# Policy Mapping Sample (AI-Assisted Sandbox)

> **Sandbox disclosure:** This is an AI-assisted learning sample built by Jonathan Suero with Akane (Meta Muse). The company is fictional, the policies are invented, and no client work or professional expertise is claimed. Mappings are indicative study notes — verify against the source framework texts before relying on them for any real audit.

## Scenario

A fictional 60-person Atlanta SaaS company ("Peachtree Cloud" — invented for this sample, same fictional company as the [risk register](../risk-register/README.md)) has 12 draft policies. This sample maps each policy to five frameworks so one policy set can answer questions from different auditors and customers:

1. **NIST Cybersecurity Framework (CSF) 2.0** — the anchor framework
2. **NIST Risk Management Framework (RMF)** — represented by its SP 800-53 control catalog
3. **ISO/IEC 27001:2022** — Annex A controls
4. **SOC 2** — Trust Services Criteria (Security + Availability)
5. **NIST AI Risk Management Framework (AI RMF 1.0)** — only where a policy actually touches AI

## Mapping

| # | Policy (fictional) | NIST CSF 2.0 | SP 800-53 (RMF) | ISO 27001 Annex A | SOC 2 | NIST AI RMF | Gap / status |
|---|---|---|---|---|---|---|---|
| 1 | Information Security Policy | GV.OC, GV.PO | PL-1, PM-1 | 5.1 | CC1.1, CC2.2 | GOVERN 1.1 | Draft — no approval signature or review date yet |
| 2 | Access Control Policy | PR.AA | AC-2, AC-3, AC-6 | 5.15, 8.2 | CC6.1, CC6.3 | — | MFA enforced for admins only; gap for all-staff MFA |
| 3 | Password & Authentication Standard | PR.AA | IA-5 | 5.17 | CC6.1 | — | No phishing-resistant MFA option documented |
| 4 | Acceptable Use Policy | GV.RR, PR.AT | PL-4 | 5.10, 6.2 | CC1.4 | GOVERN 6.1 (AI tool use) | AI-tool clause added; staff attestation not yet collected |
| 5 | Security Awareness Training Policy | PR.AT | AT-2, AT-3 | 6.3 | CC1.4, CC2.2 | GOVERN 2.2 | Completion tracked, but no phishing-simulation program |
| 6 | Data Classification & Handling Policy | ID.AM, PR.DS | RA-2, SC-28 | 5.12, 5.13 | CC6.5, CC6.7 | MAP 2.3 (training data) | Labels defined; DLP tooling not yet deployed |
| 7 | Incident Response Plan | RS.MA, RS.AN, RC.RP | IR-4, IR-5, CP-2 | 5.24, 5.26 | CC7.3, CC7.4, CC7.5 | MANAGE 2.3 | Tabletop exercise never run — biggest honest gap |
| 8 | Vulnerability Management Policy | ID.RA, ID.IM | RA-5, SI-2 | 8.8 | CC7.1 | — | Scans monthly; patch SLA defined but not measured |
| 9 | Change Management Policy | PR.PS | CM-3, CM-6 | 8.32 | CC8.1 | MEASURE 2.4 (model changes) | Emergency-change path undocumented |
| 10 | Vendor / Third-Party Risk Policy | GV.SC | SA-9, SR-3 | 5.19, 5.20, 5.21 | CC9.2 | GOVERN 6.1, MAP 4.1 | Vendor inventory exists; risk tiers not yet assigned |
| 11 | Logging & Monitoring Standard | DE.CM, DE.AE | AU-6, SI-4 | 8.15, 8.16 | CC7.2 | MEASURE 3.1 | Logs retained 90 days; no SIEM alerting rules tuned |
| 12 | Backup & Recovery Policy | PR.DS, RC.RP | CP-6, CP-9, CP-4 | 8.13 | A1.2, A1.3 | — | Backups run; restore test overdue by two quarters |

## How to read this

- **One policy, many audiences.** Policy 2 (Access Control) is the same document whether a customer asks in SOC 2 language (CC6.1), an ISO auditor asks for Annex A 5.15, or a federal partner asks for AC-2. The mapping is the translation layer — the policy itself is written once.
- **"—" is an honest answer.** Most policies have no meaningful AI RMF mapping. Forcing one would be decoration, not governance. AI RMF appears only where the policy genuinely governs AI use, data, vendors, or model change.
- **Gaps are the point.** Every row names a real weakness in the fictional program. A mapping with no gaps is marketing; a mapping with dated, owned gaps is a work plan. (Owners and due dates are the next increment for this sample.)

## Method and limits

- CSF 2.0 categories, SP 800-53 Rev. 5 control IDs, ISO 27001:2022 Annex A numbering, SOC 2 criteria IDs, and AI RMF function/category IDs are cited from memory of the published frameworks and should be checked against the source texts — ISO and AICPA texts are paywalled, which is itself a real-world GRC constraint worth noting.
- This is a study exercise by an entry-level GRC student (Per Scholas Atlanta, completing March 2027), produced with AI assistance and labeled as such. It demonstrates workflow, not certified expertise.

## Next increments

- [ ] Add owner + due date to each gap
- [ ] Add evidence column (what artifact proves each policy operates)
- [ ] Split into a CSV so the mapping is machine-readable
