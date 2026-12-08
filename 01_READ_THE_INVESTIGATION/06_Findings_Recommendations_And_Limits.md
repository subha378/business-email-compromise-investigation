# 06 — Findings, action plan and what remains unknown

## Investigative conclusion

The strongest common pathway across the four reported BEC incidents is:

**TRUST / CHANNEL → MANIPULATE → ACCEPT / AUTHORISE → [possible financial loss]**

The investigation rejects a single universal phishing route: the cases have different trust mechanisms, and public reporting does not prove initial-access methods, approval settings or all monitoring controls. The important shared decision is allowing apparent communication credibility to become financial authority.

The final risk prioritisation scores the beneficiary-change/authorisation scenario (R1) at **20/25, Extreme**. Account/identity resilience and supplier governance matter, but the immediate recommendation is independent transaction verification using a previously established trusted channel plus dual approval where appropriate.

## Evidence to request in an authorised follow-on investigation

- Full email headers, message traces and provider authentication/session/token logs.
- Inbox rules, forwarding/delegation and connected-app changes.
- MFA, legacy authentication, conditional-access and risky-sign-in monitoring evidence.
- Vendor-master/payee-change audit trail, approvals, recorded callbacks and contact provenance.
- Relevant transaction timestamps, bank recall/response chronology and client notification evidence.
- In Burrell/Lisle specifically, message provenance, account-change sequence and disputed verification timeline.
- In Grogan, exact entry path, persistence, replacement-mailbox compromise and impact scope.

These are **requested artefacts**, not materials the investigation possessed.

## Planned controls and validation

The report's Tables 13–14 put independent verification first, account/email controls next, third-party change governance after that, and response readiness/assurance throughout. Suggested evidence includes signed approval logs, MFA/conditional-access coverage, change records, incident timelines and tabletops. Owners, targets and deadlines are **recommendations requiring client confirmation**.

## Limitations

- Four selected public cases are not a statistically representative sample of every BEC type.
- Source coverage varies; not all reports have independent first-hand forensic corroboration.
- LLM and MITRE ATT&CK hypotheses must not be silently converted into evidence.
- Residual risk targets are planning assumptions, not tested control outcomes.
- Public reporting cannot verify whether a control was absent simply because it was unmentioned.

**Full methods, tables, reporting sources and appendices:** [complete submitted report](../05_FINAL_REPORT_AND_PRESENTATION/Full_Investigation_Report_23_pages.pdf).
