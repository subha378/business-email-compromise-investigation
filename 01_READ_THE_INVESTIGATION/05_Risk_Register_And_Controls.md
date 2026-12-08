# 05 — From evidence to a prioritised risk register

The risk register is an **analytical assessment**, not an assertion that an organisation had particular controls or that residual risk was measured. The report describes likelihood and consequence as scenario estimates calibrated to a generic 5×5 risk scale.

## Actual risk scenarios from Tables 9 and 11

| ID | Risk pathway | L | C | Inherent (L×C) | Rating | Target residual | Proposed owner |
|---|---|---:|---:|---:|---|---:|---|
| **R1** | Changed beneficiary/payment details are accepted for authorisation | 4 | 5 | **20** | Extreme | 10 (High) | Finance/operations lead |
| **R2** | Trusted identity/channel is compromised or convincingly impersonated | 4 | 4 | **16** | Very High | 8 (Moderate) | IT/MSP + business owner |
| **R3** | Persistent account compromise delays containment or enables repeat fraud | 3 | 4 | **12** | High | 8 (Moderate) | IT/MSP + incident lead |
| **R4** | Third-party/supply-chain payment trust is manipulated | 3 | 5 | **15** | Very High | 10 (High) | Finance/operations + vendor owner |

**Ratings:** 1–4 Low, 5–9 Moderate, 10–14 High, 15–19 Very High, 20–25 Extreme. The consequence bands, likelihood descriptions and R1 sensitivity test are in **Table 10** of the submitted report.

![Original prioritised matrix (Appendix E1)](../04_RISK_AND_CONTROLS/09_Prioritised_Risk_Matrix.png)

## Why R1 comes first

R1 describes the point where changed payment information is accepted. All four cases engage the trust/payment boundary; three reach an executed diversion, while Grogan's independent-channel challenge interrupts the path. Its high consequence and repeated opportunities justify placing it above any single assumed initial-access technique. The report explicitly warns that decreasing R1 likelihood from 4 to 3 still leaves it at 15/25 (Very High).

## Control selection follows the attack tree

| Priority | Control objective | Interrupted pathway | Planned horizon | Evidence of operation to request |
|---|---|---|---|---|
| **1** | Out-of-band trusted callback, independent payee verification, dual approval on changed details | MANIPULATE → ACCEPT / R1 | Immediate | Callback and approval trail, rejected exceptions |
| **2** | Phishing-resistant MFA, conditional access, legacy-auth removal, sign-in and mailbox-rule monitoring, SPF/DKIM/DMARC | TRUST / R2–R3 | 0–3 months | MFA/CA coverage, risky-sign-in alerts and DMARC reports |
| **3** | Verified supplier/client contact records, change approvals, segregation of duties and third-party escalation | TRUST/MANIPULATE / R4 | 0–6 months | Vendor change audit trail, contact verification, ownership checks |
| **4** | Rapid bank recall, evidence preservation, session/token revocation, incident escalation and anomaly detection | RESPOND/RECOVER / R1–R4 | Immediate readiness | Response and recall logs, timelines and tabletop results |
| **5** | Named risk ownership, risk register, CSF profiles, tabletop testing and control validation | All stages | Ongoing | Evidence of tested controls and action follow-up |

![Original controls and further-investigation register, Appendix F1](../04_RISK_AND_CONTROLS/10_Controls_Investigation_Register.png)

### Workbook

[BEC Evidence, Risk and Controls Workbook](../04_RISK_AND_CONTROLS/BEC_Evidence_Risk_and_Controls_Workbook.xlsx) converts the report's tables into a readable navigable spreadsheet with:

- **RISK_REGISTER** — risk scores calculated from the report's likelihood/consequence inputs, proposed residual targets and suggested control owners;
- **CASE_EVIDENCE** — supported case facts and distinct missing evidence;
- **CONTROL_ROADMAP** — report-grounded controls and suggested assurance evidence;
- **SOURCE_GUIDE** — traceability to final report sections/tables and the status of the workbook as a later presentation aid.

Unlike the appendix risk graphic, this workbook was created **after the report** to make the published analysis easier to inspect. It must not be represented as a contemporaneous original analytical file.
