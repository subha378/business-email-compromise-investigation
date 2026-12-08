# 03 — Testing technical explanations instead of guessing

The report's **Tables 3 and 4** set competing explanations alongside their fit, contrary/missing evidence and exact records required. This is central to the investigation: a plausible security technique is not automatically an observed technique.

## HT Wills: how did the attacker control the message?

| Hypothesis in Table 3 | What it explains | Why it remains bounded | Evidence needed |
|---|---|---|---|
| **H1: compromised mailbox/session with active monitoring** | ABC reporting states mail came from a compromised account; timing fits a live conversation | Initial credential-acquisition mechanism and duration not public | Authentication/session/token logs; provider audit; complete messages |
| **H2: compromised mailbox with forwarding/rule-assisted visibility** | Would explain silent thread monitoring | No source establishes a forwarding or deletion rule | Inbox rule/forwarding history, deleted items, message trace |
| **H3: lookalike domain or spoofing without mailbox compromise** | Potential alternative BEC mechanism | Weaker fit because the account itself was reported compromised | Headers, SPF/DKIM/DMARC, domain history and complete trace |

**Finding:** compromised account involvement is evidenced; phishing, a forwarding rule or absent MFA are *not* established facts.

## Burrell/Bevan Lisle: what controlled the apparent sender?

| Hypothesis in Table 4 | Evidence fit | Unresolved question | Evidence to request |
|---|---|---|---|
| **H1: mailbox/session compromise or delegated sender access** | Reported same address and transaction-specific portfolio knowledge | Client said fraudulent messages were not visible in his account | Full message headers, auth/session and delegation logs |
| **H2: spoofing or lookalike-sender route** | Could reproduce sender identity without actual mailbox access | Does not itself explain contextual portfolio knowledge | SPF/DKIM/DMARC, Received headers, domain registration |
| **H3: another communication route or undisclosed record** | Public evidence does not exhaust all possibilities | Verification sequence and channel remain disputed | Calls, approvals, CRM/transaction trail, chronology |

**Finding:** impersonation and fraudulent instructions are evidenced; exact sender control is disputed. Selecting one technical route would overstate the public record.

## Why this changed the tree

The final attack tree retains alternatives where evidence does not distinguish them and labels hypotheses clearly. It avoids one-size-fits-all attack narratives. The purpose of asking for logs, forwarding rules and payment records is **to resolve evidence gaps if the work were repeated with authorised client access**, not to suggest those materials were obtained during this public-source investigation.

See the report's **Tables 2–4**, ATT&CK mapping (Table 7), and full [final four-case diagram](../03_ATTACK_TREES_AND_EVIDENCE/07_Final_Four_Case_Attack_Defence_Tree.png).
