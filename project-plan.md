# Extended Project Plan (draft)

> **DRAFT. Fictional company, synthetic data, nothing built yet.** This page holds the longer plan behind the [Data Classification and DLP Lab](README.md): the goals, severity levels, metrics, AI governance ideas and future integrations. Nothing here has been tested or deployed. Items are proposals until the lab is run.

## 1. Business problem and objectives

Nimbus SaaS Co. (fictional) holds sensitive customer records, payment information, national identifiers, healthcare information and confidential business documents. These can be disclosed through unapproved applications or by accidental employee actions. That creates privacy, financial, operational and reputational risk.

The project aims to:

- Define information classification, ownership, labelling and handling requirements.
- Design risk-based DLP policies for email, file sharing and AI tool use.
- Validate audit, warning and blocking behaviour in my own Microsoft Purview lab tenant, if the licence allows.
- Set up consistent alert triage, escalation, containment and closing procedures.
- Link findings to risk treatment, control mappings and sanitized evidence.
- Explore secure, human-supervised security automation.

## 2. AI security and governance (proposed)

The AI part of the scope covers sensitive information typed or uploaded into generative AI tools, including prompts and attachments.

Proposed safeguards:

- An approved AI tool list, kept by the security lead.
- Limits by data classification. For example, Restricted data is never sent to AI tools, even approved ones.
- Documented, time-limited exceptions that the ISSM reviews.
- Monitoring of pastes and uploads (rule DLP-06, which needs browser or endpoint DLP).
- Human approval for any sensitive action.

An approved tool alone does not make a transfer allowed. A real decision would also look at who sent it, why, who owns the data, where it goes, how long it is kept and which rules apply. The [AI tool leak playbook](ai-tool-leak-playbook/playbook.md) covers the analyst side.

## 3. Proposed severity levels

| Severity | Example | Response |
|---|---|---|
| Critical | Confirmed unauthorized exposure of Restricted information | Contain at once and escalate |
| High | Suspected exposure of sensitive customer information | Investigate first and escalate |
| Medium | Blocked unauthorized transfer of Confidential information | Investigate and document |
| Low | Harmless activity or a minor policy violation | Review and close, or monitor |

Severity depends on context. A blocked event may still need urgent investigation. These are lab levels, not an approved response policy.

## 4. Proposed metrics

| Metric | Definition |
|---|---|
| MTTA | Mean time from alert created to alert acknowledged |
| MTTR | Mean time from incident declared to documented resolution |
| False-positive rate | False positives divided by reviewed alerts that were not real leaks, when the true answer is known |
| Policy violations | Count by channel and classification level |
| Confirmed exposures | Count of verified unauthorized disclosures |
| Remediation completion | Actions completed divided by actions due |

No real performance is claimed. I will define the time window and the counts before I report any number. The only numbers so far are in the fictional [sample metrics](ai-tool-leak-playbook/metrics.md).

## 5. Evidence I plan to collect

Policy screenshots, synthetic test records, sanitized alerts, closing notes, risk treatment records and a short findings report. I will exclude credentials, tenant IDs, email addresses, device names, real personal data and any company's internal documents.

## 6. Ideas for later (not started)

| Idea | What it would do | Before I would build it |
|---|---|---|
| Local Python policy simulator | Evaluate fake events (data level, destination, channel) and print allow or block decisions with no raw content in the output | Write it, write tests, run them, and record the real results |
| Jira tickets for alerts | Create a ticket with an owner and status for each alert | Use a free test project and human approval |
| Microsoft Sentinel | Ingest DLP alerts and correlate them | Check cost and licensing, and set a budget alert |
| Read-only AI assistant for alert summaries (for example through MCP) | Summarize sanitized alerts for a human to review | Test access limits, least privilege, logging and prompt injection. Treat anything it reads as untrusted. No automatic containment, policy changes or outside sharing |

I will only add one of these if I can build it, test it and show real results. Until then it stays on this list.

## 7. More control topics to review

I have not mapped these yet. I will read the official texts first and claim nothing I don't understand.

- ISO/IEC 27001:2022 A.5.24 (incident management planning) and NIST SP 800-53 AU-2 (event logging)
- ISO/IEC 27701 (privacy information management)
- ISO/IEC 42001 and the NIST AI Risk Management Framework (AI governance)
- Qatar PDPPL and Qatar's national data classification policy (applicability to be assessed)

The current draft mapping is in [control-mapping.md](control-mapping.md).

## 8. Official references

- [Microsoft Purview DLP documentation](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp)
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [Qatar National Cyber Security Agency](https://www.ncsa.gov.qa/)

Author: Adam Alme.
