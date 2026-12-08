# Cyber Incident Investigation | Business Email Compromise in Australia

**Evidence-based comparison of four real Australian payment-redirection incidents**  
**Subha Tasnia · Investigation developed and refined through 2026**

> **Investigation question:** How does communication that appears legitimate become an authorised fraudulent transaction—and where can an organisation interrupt that sequence?

This is an investigation of **publicly reported incidents**, not a claim of privileged forensic access to the organisations. It includes reconstructed incident timelines, competing technical hypotheses, manual and AI-assisted attack-tree modelling, a four-case synthesis, risk prioritisation, evidence gaps, and actionable control recommendations. The submitted report and presentation are here in full.

### At a glance

| Investigation | Evidence-based result |
|:--|:--|
| Four incident cases | HT Wills; Northern Territory government contractor impersonation; Burrell/Bevan Lisle; Casey Grogan |
| Observed outcomes | Approximately **A$26k**, **A$3.583m**, and **A$50k** diverted in three cases; a documented independent-channel challenge in the fourth |
| Core finding | **TRUST → MANIPULATE → ACCEPT/AUTHORISE**; different routes to apparent trust converge on the payment decision |
| Highest-priority scenario | **R1: 4 × 5 = 20/25 (Extreme)** — changed beneficiary details accepted for payment |
| Proposed strongest control | Verify account/payee changes via a **pre-existing independent channel**, with additional approval for high-risk changes |
| Analysis frameworks | **MITRE ATT&CK; NIST CSF 2.0; likelihood × consequence matrix; evidence-status taxonomy** |

## The finding — see the actual final model

![Final four-case BEC attack-defence tree, extracted from Appendix C2](03_ATTACK_TREES_AND_EVIDENCE/07_Final_Four_Case_Attack_Defence_Tree.png)

*Original Appendix C2 figure from the submitted 23-page investigation report. Blue boxes show countermeasures, purple branches show alternative mechanisms, and the report identifies which elements are evidenced, disputed or hypotheses.*

The central finding is **not** that every attack started with phishing, missing MFA, or the same compromise technique. The public material does not establish those causes. The strongest supported common failure point is that an instruction presented through an apparently trusted channel could reach a business process that accepted it. The Casey Grogan case shows a documented interruption by checking with the purported sender through a separate channel.

## Start with the investigation notebook

The case files, original diagrams and report remain the evidence base. The notebook explains how the investigation progressed from early hypotheses to the final risk and control decisions.

## Investigation notebook — what changed as I worked

My original idea of an attack tree was too linear: I tried to reconstruct every technical step from entry to payment. The case evidence and later comparison showed why that was unsafe. Missing MFA, phishing or forwarding rules might be **possible**, but public reports did not prove those steps for every incident. I revised the model around the point supported by all successful cases: **trusted-looking communication led to a manipulated transaction instruction being authorised**.

- **[Read the investigation notebook](01_READ_THE_INVESTIGATION/00_INVESTIGATION_NOTEBOOK_FROM_INITIAL_HYPOTHESES_TO_FINAL_MODEL.md)** — first assumptions, problems encountered, the change from two cases to four, AI-tree validation, and why I chose independent verification as a control.
- **[View the model decision log](03_ATTACK_TREES_AND_EVIDENCE/Analyst_Model_Decision_Log.md)** — evidence versus inference, competing hypotheses, rejected shortcuts and the records needed to decide unresolved questions.

These are retrospective notes derived from the original report and reflection; they are not fabricated timestamps from a live incident response.

## Explore the investigation

Use the numbered folders to follow the investigation from its original evidence and four case files to the attack trees, risk assessment and final deliverables.

- **[01 — Investigation method and reasoning](01_READ_THE_INVESTIGATION/)** — evidence rules, investigation sequence, competing hypotheses and findings.
- **[02 — Individual case investigations](02_CASE_FILES/)** — four separate incidents and unresolved questions.
- **[03 — Attack trees and evidence](03_ATTACK_TREES_AND_EVIDENCE/)** — original case diagrams, AI-assisted model comparisons and final synthesis.
- **[04 — Risk assessment and controls](04_RISK_AND_CONTROLS/)** — risk matrix, evidence workbook and corrective controls.
- **[05 — Full report and slide presentation](05_FINAL_REPORT_AND_PRESENTATION/)** — original substantive results and references.

## Follow the investigation in order

| Stage | What I did | Original evidence / results |
|:--|:--|:--|
| **01 — Scope & evidence** | Selected four Australian payment-redirection cases; separated established facts from inference, assumptions, unknowns and competing claims | [Methods & evidence rules](01_READ_THE_INVESTIGATION/01_Scope_Methods_Evidence_Rules.md), [evidence matrix](03_ATTACK_TREES_AND_EVIDENCE/08_Four_Case_Evidence_Matrix.png) |
| **02 — Incident reconstruction** | Reconstructed timelines, identity/trust mechanisms, manipulated instructions and impacts, including unresolved questions | [Case files](02_CASE_FILES/) and [manual trees](03_ATTACK_TREES_AND_EVIDENCE/) |
| **03 — Hypothesis testing** | Compared account compromise, impersonation, spoofing, forwarding and other hypotheses against available records | [Hypotheses & missing evidence](01_READ_THE_INVESTIGATION/03_Competing_Hypotheses.md) |
| **04 — Attack-tree development** | Developed manual trees; critically evaluated LLM candidate trees; built a two-case intermediate tree and final four-case attack-defence tree | [Tree evolution](01_READ_THE_INVESTIGATION/04_Attack_Tree_Evolution.md) and [actual diagram collection](03_ATTACK_TREES_AND_EVIDENCE/) |
| **05 — Risk and governance** | Prioritised four scenarios R1–R4, scored likelihood × consequence, mapped control ownership and proposed residual targets | [Risk analysis](01_READ_THE_INVESTIGATION/05_Risk_Register_And_Controls.md), [risk matrix](04_RISK_AND_CONTROLS/09_Prioritised_Risk_Matrix.png), [workbook](04_RISK_AND_CONTROLS/BEC_Evidence_Risk_and_Controls_Workbook.xlsx) |
| **06 — Decisions & recommendations** | Mapped payment verification, identity controls, third-party governance and response procedures to the model’s specific weak points | [Findings and roadmap](01_READ_THE_INVESTIGATION/06_Findings_Recommendations_And_Limits.md), [controls figure](04_RISK_AND_CONTROLS/10_Controls_Investigation_Register.png) |

### Investigative progression

![Initial two-case tree, retained from an earlier stage](03_ATTACK_TREES_AND_EVIDENCE/06_Intermediate_Two_Case_Tree.png)

*The 18-slide presentation reflects the **earlier two-case analysis**. The submitted final report then adds two more cases, explicitly tests alternative sender-control explanations, and produces the final four-case model. This evolution is documented, rather than hiding intermediate work.*

## Read the actual submitted work

- **[Full investigation report — 23 pages](05_FINAL_REPORT_AND_PRESENTATION/Full_Investigation_Report_23_pages.pdf)** — executive summary; case evidence; timeline; competing hypotheses; ATT&CK/CSF mapping; four quantified risks; proposed owners; roadmap; full appendices; citations.
- **[Investigation presentation — 18 slides](05_FINAL_REPORT_AND_PRESENTATION/Investigation_Presentation_18_slides.pdf)** — earlier two-case evidence-based investigation and manual versus LLM-tree comparison.
- **[Case files](02_CASE_FILES/)** — individual problem → facts → investigation → gaps → proposed controls, with links to original tree figures.
- **[Risk and evidence workbook](04_RISK_AND_CONTROLS/BEC_Evidence_Risk_and_Controls_Workbook.xlsx)** — formatted navigation of tables and artefacts, with source references and calculated scores.

## Important evidence boundary

These are real reported incidents, **analysed using public records**. No email-header, session-log, internal approval-trail or endpoint-forensic evidence was available for independent forensic verification. The report distinguishes **[E] established, [I] inference, [A] assumption, [U] unresolved and [C] disputed/competing**. Proposed controls are recommendations, and residual scores are illustrative targets—not an assertion that organisations implemented them or measured improvement.

The workbook was **prepared from the submitted report for portfolio navigation**; it is not represented as an original, contemporaneous Excel workbook. The ten figure PNGs are extracts of the report's original appendix graphics. Earlier non-BEC draw.io experiments and files with embedded personal recordings are not mislabelled as final BEC source diagrams.

**Key sources and full references:** see the complete report (notably pp. 3–12 and the references section). The report cites incident reporting, government cyber guidance, standards and technical literature; the README does not replace that bibliography.
