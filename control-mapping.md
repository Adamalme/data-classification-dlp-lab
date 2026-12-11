# Control Mapping (draft, approximate)

> **DRAFT.** First-pass mapping from this project to common frameworks. Control names are written from memory and **must be checked against the official texts** before anyone relies on them. A mapping is a judgement, and two people can map the same activity differently.

| Project part | What it does | SOC 2 (TSC) | ISO/IEC 27001:2022 Annex A | NIST SP 800-53 Rev. 5 |
|---|---|---|---|---|
| Classification policy | Defines levels and who decides | C1.1 | A.5.12 Classification of information | RA-2 Security categorization |
| Labels on files and email | Marks data with its level | C1.1 | A.5.13 Labelling of information | MP-3 Media marking |
| DLP rules block or warn on outside sharing | Stops or records sensitive data leaving | C1.1, CC6.1 | A.8.12 Data leakage prevention | AC-4 Information flow enforcement |
| Alert review (five questions, decision grid) | Reviews activity and decides | CC7.2, CC7.3 | A.8.16 Monitoring activities, A.5.25 Assessment and decision on information security events | SI-4 System monitoring, IR-4 Incident handling |
| Hand-off to incident response | Starts incident handling | CC7.4 | A.5.26 Response to information security incidents | IR-4, IR-6 Incident reporting |
| Alert records | Keeps evidence | CC7.3 | A.5.28 Collection of evidence | IR-5 Incident monitoring, AU-6 Audit record review |
| Exceptions and quarterly review | Keeps the control working | CC4.1 | A.5.35 Independent review of information security | CA-7 Continuous monitoring |

## Qatar PDPPL

Not mapped yet. I want to read Qatar's Personal Data Privacy Protection Law first, so that I only claim what I understand. I do not claim to have implemented it.

## Notes

- Some rows could map to more controls. This table lists the closest ones, not all of them.
- Breach notification duties are for the privacy officer and legal counsel.
