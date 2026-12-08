# Model decision log — hypotheses accepted, restricted or rejected

| Question / possible step | Evidence in the analysed cases | Decision in the final model | What would verify the unknown |
|---|---|---|---|
| Was a real mailbox compromised? | HT Wills and Grogan reporting establish compromised work/client mailboxes | **[E] Established for those two cases**, not automatically every case | Full provider sign-in, audit and message trace records |
| Was phishing the initial access technique? | A common BEC route, but no incident-specific proof for these cases | **[U]/[A] Investigation possibility**; not claimed as the cause | Phishing artefacts, identity-provider logs, forensic chain of events |
| Were forwarding rules or hidden inbox rules used? | The technique could explain monitoring or persistence; no public case-specific rule evidence | **Hypothesis only** | Mailbox rule audit, message traces, deleted items, authentication history |
| Was the Burrell/Lisle sender legitimate or spoofed? | Public accounts differ on sender origin and verification | **[C] Competing explanations** retained | Raw headers, access history, delegate permissions, original communications |
| Was the NT case a vendor-identity and bank-change manipulation? | Public report documents impersonated contractor identity, false artefacts and transferred funds | **[E] Supported pathway**; internal approval-control operation unknown | Vendor-master history, callback and payment approval records |
| Did the Grogan case prove a preventative check can interrupt a pathway? | Client challenged the changed banking details using a separate channel | **[E] Blocked-path evidence** in the final model | Internal follow-up notes could provide additional timing, but public challenge is documented |
| Is missing MFA the single root cause of BEC? | The four cases have distinct mechanisms and unreported technical controls | **Rejected as universal explanation** | Control configuration and initial-access evidence for each separate incident |
| What breaks the common successful path? | Each fraudulent transfer depended on acceptance of manipulated payment/transaction instructions | **CM2 — independent verification and high-risk approval** chosen as shared control point | Test known-channel callbacks and authorisation logs in live organisational workflows |

**Source:** [Original final report](../05_FINAL_REPORT_AND_PRESENTATION/Full_Investigation_Report_23_pages.pdf), especially pp. 3–12 and Appendices A–F. [Actual final tree image](07_Final_Four_Case_Attack_Defence_Tree.png). Status tags are drawn from the report's evidence taxonomy.
