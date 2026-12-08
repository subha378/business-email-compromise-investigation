# Investigation notebook — how my BEC analysis changed

**Research basis:** the [submitted 23-page investigation](../05_FINAL_REPORT_AND_PRESENTATION/Full_Investigation_Report_23_pages.pdf), the original slides, and my written reflection on the development of the analysis.  
**Provenance:** Organised for GitHub from completed 2026 work and reflection. It is **not** a fabricated dated response log or evidence of internal access to affected organisations.

## 1. Where I began: trying to reconstruct an entire technical attack

At first, I expected a good attack tree to move neatly from **initial access** to **financial loss**. My instinct was to supply common BEC steps—phishing, stolen credentials or missing MFA—when an incident description didn't state exactly how the compromise occurred. I also assumed that a successful fraud probably meant a particular security control had failed.

This made the tree look complete, but I realised that “technically plausible” is not the same as “demonstrated by the case evidence”. My report and reflection therefore introduced **[E] evidence, [I] inference, [A] assumption, [U] unresolved, [C] competing explanation** to make each important step defendable or visibly uncertain.

## 2. The first obstacle: public reporting leaves forensic gaps

### HT Wills

The public account established that a legitimate email account was compromised during a bank-detail conversation and that approximately A$26,000 was misdirected. It **didn't** disclose the initial credential theft route, MFA status, inbox forwarding rules or full payment approval record. Six-minute timing suggested attacker visibility, not a proven entry technique.

**Analyst decision:** keep the visible sequence and request headers, authentication/session logs, mailbox rules, payment-change and verification records before claiming how it happened.

### Northern Territory government

The public record supported contractor impersonation, fabricated identities/business artefacts and a fraudulent vendor-bank-change request. It did not prove which internal callback, approval or supplier-master controls existed or were absent.

**Analyst decision:** treat unknown controls as unanswered questions—not as “control failures” inferred from the successful transfer.

## 3. Why a single linear attack tree was not enough

Comparing the first two incidents changed the model. HT Wills involved a **compromised legitimate mailbox**. The NT case relied on **impersonating an apparently authorised contractor**. If I forced both into “phishing → credentials → payment,” the model would misrepresent at least one case.

I revised the common structure to **TRUST → MANIPULATE → ACCEPT/AUTHORISE → FINANCIAL OUTCOME**, with alternative **OR branches** for the different ways trust was obtained. I then added the **Burrell/Bevan Lisle** dispute and **Casey Grogan** case: the former required competing sender-control explanations; the latter demonstrated an actual blocked payment pathway when a client verified through WhatsApp.

The final tree preserves both successful diversions and the stopped branch rather than making the cases look identical.

[Intermediate two-case tree](../03_ATTACK_TREES_AND_EVIDENCE/06_Intermediate_Two_Case_Tree.png) · [Final four-case model](../03_ATTACK_TREES_AND_EVIDENCE/07_Final_Four_Case_Attack_Defence_Tree.png).

## 4. Where AI helped—and where I had to challenge it

I used LLM-generated candidate branches to explore possible methods. AI could quickly list phishing, forwarding rules, valid-account abuse and spoofing. The failure mode was that it could **fill missing steps with familiar attack patterns**, which looked convincing in a diagram even when the case record didn't establish them.

My decision process was to check each branch: **retain** when supported; **label as a hypothesis** when plausible but unproven; **remove** when it misrepresented a case. MITRE ATT&CK supplied vocabulary for hypotheses, not proof of occurrence. NIST CSF 2.0 structured questions about risk, controls and response; it didn't prove whether any unnamed control was present.

[Original LLM candidate trees](../03_ATTACK_TREES_AND_EVIDENCE/05_LLM_Candidate_Trees.png) · [Attack-tree evolution analysis](04_Attack_Tree_Evolution.md).

## 5. The decision that changed my recommendations

Initially I wanted to stop the attacker as early as possible, especially at account compromise. That remains useful but is not universal. Even strong MFA doesn't resolve impersonation of a vendor or a financial instruction accepted through an already trusted account.

Across the cases, the **shared point** was the business decision to authorise a changed beneficiary or transaction destination. This is why the final model prioritised **independent out-of-band verification using a pre-existing contact channel and dual approval** for high-risk changes. It interrupts the manipulation-to-authorisation transition even when earlier identity protection fails.

The investigation's top risk scenario **R1** scored **4 × 5 = 20/25 (Extreme)** in the submitted matrix. Other proposed controls, including phishing-resistant MFA, monitoring, supplier governance and rehearsed response, address different branches and reduce residual exposure, but no single control guarantees prevention.

## 6. What I deliberately did not claim

- I did not have direct access to client mailboxes, logs, bank systems or forensic images in these real incidents.
- I did not prove that missing MFA or a phishing email was the initial cause of every case.
- I did not prove the sender-control mechanism in the Burrell/Lisle dispute; alternatives remain open.
- I did not attribute all cases to the same threat actor or a specific criminal group.
- I did not treat an AI-generated diagram as verified evidence or proposed residual-risk scores as measured outcomes.

## 7. What I would change if I repeated the investigation

I would start the comparison with a **case evidence matrix**, label each node's evidence status immediately, gather competing explanations earlier, and make a list of exact missing materials (headers, session data, forwarding rules, verification logs). I would still use AI for testable possibilities, but require human evaluation and explicit source support before using a branch in the final model.

**My biggest lesson:** an investigation isn't stronger because it tells the most complete technical story. It is stronger when it shows **what can be proved, what remains uncertain and why the recommended controls interrupt the supported attack path**.
