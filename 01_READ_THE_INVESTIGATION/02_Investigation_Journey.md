# 02 — How the investigation progressed

The work went through multiple analytical stages rather than immediately producing one polished diagram.

## Stage A — Reconstruct two cases and test the model

The earlier presentation studied **HT Wills Real Estate** and the **Northern Territory Government contractor-impersonation case**. Both involved payee-related manipulation, but their evidence supported different trust-establishment routes. One featured a compromised genuine mailbox; the other involved a fraudulent contractor identity and vendor-identification documents. These were not safely reducible to a single phishing scenario.

I constructed manual trees and assessed LLM-proposed branches. The model generated plausible-sounding mechanisms (for example phishing and weak MFA), but those details were not proven by public records. Those claims were questioned, relabelled or removed. The [LLM candidate trees](../03_ATTACK_TREES_AND_EVIDENCE/05_LLM_Candidate_Trees.png) and [intermediate synthesis](../03_ATTACK_TREES_AND_EVIDENCE/06_Intermediate_Two_Case_Tree.png) preserve this stage.

## Stage B — Add different and contrary evidence

The final report extends the sample to **Burrell/Bevan Lisle** (contested sender provenance and verification) and **Casey Grogan** (legitimate mailbox compromise and a documented out-of-band challenge). These additional cases test whether the first two cases' model holds and whether defensive interruption can be represented honestly.

- **Burrell:** Do not force either mailbox compromise or spoofing as established when the public accounts differ.
- **Grogan:** A client challenged an unusual instruction through WhatsApp before sending payment, showing the importance of channel separation.

The cross-case comparison therefore distinguishes proven mechanism, alternative hypotheses, results and evidence gaps before building the final four-case model.

## Stage C — Quantify and make the result actionable

The final [numbered attack-defence tree](../03_ATTACK_TREES_AND_EVIDENCE/07_Final_Four_Case_Attack_Defence_Tree.png) uses an AND structure across TRUST, MANIPULATE and ACCEPT/AUTHORISE, with OR alternatives within the first stages. It treats independent verification/dual approval as a control that disrupts the common decision point.

The final report then applies:

- MITRE ATT&CK to classify plausible behaviours without pretending it is forensic evidence;
- NIST CSF 2.0 to organise GOVERN, IDENTIFY, PROTECT, DETECT, RESPOND and RECOVER questions;
- a likelihood × consequence matrix (risk scenarios R1–R4);
- proposed owners, controls, milestones and further-investigation requests.

## Stage D — Retrospective lessons

The written reflection explains the shift from attempting a complete linear compromise story to preserving uncertainty and evaluating controls at the specific branch or workflow decision that they interrupt. In particular: *a missing public record is not proof that a security control was absent.*

Full technical reasoning remains in the [final report](../05_FINAL_REPORT_AND_PRESENTATION/Full_Investigation_Report_23_pages.pdf); this path is a guided index to real artefacts, not a replacement for them.
