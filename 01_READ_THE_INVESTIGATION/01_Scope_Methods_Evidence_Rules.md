# 01 — Scope, methods and evidence rules

**Problem investigated:** Business Email Compromise (BEC) can convert an apparently trustworthy communication into a fraudulent payee or transaction change. The investigation asks *which parts of that chain are actually supported by evidence and where controls should interrupt it*. Its scope is Australian payment-redirection/transaction-redirection incidents, not every form of BEC.

## The actual method

The 18-slide presentation identifies six stages:

1. **Incident evidence.** Establish what public reporting, police material and authoritative sources actually confirm.
2. **Evidence boundaries.** Distinguish established facts, reasonable inferences, missing evidence, assumptions and disputed accounts.
3. **Incident modelling.** Identify the trusted identity/channel, target assets, payment workflow and plausible alternative routes.
4. **Cross-case comparison.** Separate incident-specific mechanisms from stages recurring across cases.
5. **LLM validation.** Use AI-generated hypotheses as candidates, then test each against sources; remove or relabel unsupported claims.
6. **Synthesis and action.** Build an attack-defence tree, score risks, map controls to specific nodes and define further evidence needed.

This process appears in **slide 3** of the [investigation presentation](../05_FINAL_REPORT_AND_PRESENTATION/Investigation_Presentation_18_slides.pdf); the final report explains it in greater depth in sections 1–6.

## Evidence taxonomy used throughout

| Code | Meaning | How applied |
|---|---|---|
| **E** | Established evidence | A concrete claim directly supported by the cited source |
| **I** | Reasonable inference | Supported by timing/context but not directly demonstrated |
| **A** | Explicit assumption | An analytical assumption, not a verified organisational fact |
| **U** | Unresolved / information required | The report identifies records needed to settle the question |
| **C** | Competing/disputed explanation | Relevant accounts or technical hypotheses are in tension |

**Example:** An ABC account reports a compromised mailbox used to send altered bank details. That supports the compromised-mailbox observation, **not** the exact initial-access route. Phishing, missing MFA, inbox forwarding and attacker persistence each require independent evidence before being marked as fact.

## Sources and investigation materials

- **Primary public accounts of the incidents:** Australian ABC reporting and the Australian Federal Police case material identified in the report's references.
- **Controls/frameworks:** MITRE ATT&CK, NIST CSF 2.0, Australian Signals Directorate and relevant Australian regulatory guidance.
- **Developed artefacts:** Manual attack trees, LLM candidate-tree critique, two-case intermediate synthesis, four-case final tree, evidence matrix, risk matrix and control/information register.
- **Not available:** Private mailbox/email headers, authentication/endpoint/session logs, payment-system or vendor-master audit trails, privileged access or live interview evidence from the affected organisations.

The exact bibliography, incidents and evidence limitations are documented in the [complete 23-page report](../05_FINAL_REPORT_AND_PRESENTATION/Full_Investigation_Report_23_pages.pdf). This repository does not claim that the public-source analysis was a live incident response engagement.
