# HT Wills Real Estate — June 2024

**Problem:** Fraudulent bank details were introduced into an active payment conversation.

**Established:** On 13 June 2024 a client supplied legitimate bank details. Within six minutes, an almost identical message arrived from her compromised mailbox with attacker-controlled details. A further fraudulent account was provided after a query on 17 June, and approximately A$26,000 was transferred.

**Reasoned inference:** The timing suggests access to or observation of the live conversation.

**Unknown:** Credential acquisition, MFA, mailbox forwarding rules, authentication history, exact approvals or callback practices. These are not assumed absent.

**Investigation path:** Reconstruct the timeline (final report Table 2), test the three sender hypotheses (Table 3), identify the decisive payee-verification point and specify what logs/records would settle unknowns.

**Control outcome proposed:** Independent verification of changed/conflicting beneficiary details using a pre-existing trusted contact and dual approval for high-risk changes.

**Where in original:** Final report pp. 3–4 and Appendix A1.

![Manual HT Wills attack tree](../03_ATTACK_TREES_AND_EVIDENCE/01_HT_Wills_Manual_Tree.png)

[Back to investigation overview](../README.md)
