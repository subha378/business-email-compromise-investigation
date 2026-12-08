# 04 — Attack-tree development, AI validation and synthesis

This investigation did not use an LLM output as the final evidence. The report and slides explicitly preserve and criticise the candidate trees, then construct a bounded final model.

## Step 1 — Manual incident-specific reconstructions

- [HT Wills](../03_ATTACK_TREES_AND_EVIDENCE/01_HT_Wills_Manual_Tree.png)
- [Northern Territory government](../03_ATTACK_TREES_AND_EVIDENCE/02_NT_Government_Manual_Tree.png)
- [Burrell/Bevan Lisle](../03_ATTACK_TREES_AND_EVIDENCE/03_Burrell_Lisle_Manual_Tree.png)
- [Casey Grogan](../03_ATTACK_TREES_AND_EVIDENCE/04_Casey_Grogan_Manual_Tree.png)

The drawings record incident-specific steps and evidentiary boundaries. The final report retains these as Appendices A1–A4.

## Step 2 — Generate candidate branches with an LLM, then critically review

![Original LLM candidate trees from Appendix B](../03_ATTACK_TREES_AND_EVIDENCE/05_LLM_Candidate_Trees.png)

The early LLM suggested familiar BEC techniques. The report documents the analyst's decision to reject or reclassify unsupported initial access, weak MFA and other conjectures. The useful role of AI was **generating testable alternatives**, with human review, source validation and transparent uncertainty—not automatic fact creation.

## Step 3 — Produce an intermediate two-case synthesis

![Original Appendix C1 two-case tree](../03_ATTACK_TREES_AND_EVIDENCE/06_Intermediate_Two_Case_Tree.png)

The two-case model identifies the shared sequence: appear trusted, alter payment data and have the organisation accept it. It retains alternative ways of becoming credible.

## Step 4 — Expand to four cases and preserve disagreement

![Original Appendix C2 final numbered tree](../03_ATTACK_TREES_AND_EVIDENCE/07_Final_Four_Case_Attack_Defence_Tree.png)

The final AND/OR model (Appendix C2) has:

1. **TRUST / CHANNEL** — compromised legitimate account, external-party impersonation and other labelled hypotheses;
2. **MANIPULATE** — substitute beneficiary details or alter transaction/settlement instructions;
3. **ACCEPT / AUTHORISE** — a workflow executes a fraudulent instruction;
4. **DEFENSIVE CONTROLS** — account/sender controls, independent transaction verification and detection/response actions shown separately from attacker branches;
5. **BLOCKED PATH** — the Grogan client challenge retained as a documented interruption, rather than a fabricated success.

The key control **CM2** interrupts the common MANIPULATE → ACCEPT transition. It remains relevant whether the initiating technique was a compromised mailbox or credible impersonation.

### Framework use

MITRE ATT&CK supplies vocabulary for technical hypotheses (including compromised accounts, impersonation, valid accounts, phishing and financial theft). **It does not prove** which technique occurred. NIST CSF 2.0 structures the assessment, evidence requests and control outcomes. See full mapping in **Table 7** of the report.

**Source-file note:** The original editable final-four-case draw.io file was not recovered among the provided files. The PNG above is the **actual final figure** published in the report, not a new fabricated or editable diagram. An earlier `.drawio` recovered from prior files represents other exercises and is not passed off as this final diagram.
