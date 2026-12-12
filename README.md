<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/2f818d82-0320-42e9-ba23-b78786e1092c" />


# Data Classification and DLP Lab (Microsoft Purview, synthetic data)

By Adam Alme | Gaashaan Cyber

![Status](https://img.shields.io/badge/Status-Draft-orange)
![Data](https://img.shields.io/badge/Data-Synthetic%20only-blue)
![Tool](https://img.shields.io/badge/Tool-Microsoft%20Purview-purple)
![Lab](https://img.shields.io/badge/Lab-Not%20run%20yet-lightgrey)

> **This is a learning and portfolio project.** Nimbus SaaS Co., every data sample and every result are fictional or synthetic. No client systems, real personal data or company data are used. It is not a Gaashaan Cyber service and not client work.

> **Status: draft.** The classification policy, DLP rule designs, test plan, alert guide and AI tool playbook are written. The lab has **not been run yet**, so there are no results. Every result field stays empty until I test it myself.

## What this project is

I act as the security and compliance analyst for **Nimbus SaaS Co.**, the same fictional company as in my [GRC risk register](https://github.com/Adamalme/grc-risk-register) and [third-party risk assessment](https://github.com/Adamalme/third-party-risk-assessment). Nimbus stores customer data and wants to stop sensitive data from leaving by email, file sharing and generative AI tools.

I design a data classification scheme, design DLP (data loss prevention) rules, plan tests with fake data, write guides for handling the alerts, and propose two new risk register entries. When I run the lab, I will record what worked and what did not.

## Summary

| Item | Detail |
|---|---|
| Company | Nimbus SaaS Co. (fictional) |
| Goal | Classify data, then reduce accidental leaks by email, file sharing and AI tools |
| Tool | Microsoft Purview in my own lab tenant (licence or trial to be confirmed) |
| Data used | Synthetic only (fake card numbers, fake IDs) |
| Classification levels | 4: Public, Internal, Confidential, Restricted |
| DLP rules designed | 6 (5 for email and file sharing, 1 for AI tools) |
| Tests planned | 13 (T-01 to T-13) |
| Tests run | 0 so far |
| Main finding | Not available until the lab is run |

## How data flows through the design

![Design overview](architecture.png)

```mermaid
flowchart TD
  A[User sends or shares data] --> B[Email, file sharing or AI tool]
  B --> C[Classify the data]
  C --> D[DLP rule checks it]
  D --> E[Allow]
  D --> F[Warn and record a reason]
  D --> G[Block and create an alert]
  F --> H[Analyst triage]
  G --> H
  H --> I[Escalate or close with a note]
  I --> J[Update risk register and metrics]
```

This is the design, not a deployed system.

## Classification scheme

| Level | Meaning | Example |
|---|---|---|
| Public | Safe to share with anyone | Marketing page |
| Internal | Staff only | Internal process notes |
| Confidential | Business or customer harm if leaked | Customer lists |
| Restricted | Serious harm if leaked | Payment card numbers, national ID numbers |

Data owners decide the level. The scheme is my own lab model, not a standard. See [classification-policy.md](classification-policy.md).

## DLP rule designs

| ID | What it detects | Action |
|---|---|---|
| DLP-01 | Payment card numbers in email to outside recipients | Block, policy tip, notify |
| DLP-02 | National ID numbers in email to outside recipients | Block, policy tip, notify |
| DLP-03 | Files labelled Restricted shared with outside people | Block |
| DLP-04 | Files labelled Confidential shared with outside people | Warn and record a reason |
| DLP-05 | Ten or more customer email addresses in one message | Audit only and notify |
| DLP-06 | Card numbers, national IDs or keys pasted or uploaded to an unapproved AI site | Block and alert (needs browser or endpoint DLP) |

Rules start in test or simulation mode. What can be enforced depends on supported workloads, licensing and test results. See [dlp-design.md](dlp-design.md).

## AI tool leak playbook

Staff paste text and upload files into AI tools every day. Some tools are approved and some are not. The [playbook](ai-tool-leak-playbook/playbook.md) shows how an analyst triages the resulting DLP alert, decides when to escalate, and writes a clean closing note.

Main ideas:

- **Describe, never paste.** Sensitive content stays in the DLP console. Tickets and chat only get a description.
- **A block stands** when someone asks to unblock a paste into an unapproved tool. The answer is the approved alternative, or an exception request.
- **Escalate when unsure.** Downgrading later is fine.
- **Findings about controls beat findings about people.** In sample ticket T-003 the lesson was a missing rule for file uploads.

The folder also has [worked examples](ai-tool-leak-playbook/worked-examples.md), nine [sample tickets](ai-tool-leak-playbook/sample-tickets.csv) and [sample metrics](ai-tool-leak-playbook/metrics.md). All of it is fictional and shows a method, not real results.

## Test plan

Thirteen tests with synthetic data: email and file sharing (T-01 to T-09), alert handling (T-10), AI tool pastes (T-11 and T-12) and playbook triage (T-13). Each has an expected result. The results table is empty. See [test-results.md](test-results.md).

For each test I will record the date, policy mode, actual result, pass or fail, and a sanitized screenshot name. A scenario I cannot run is written down as "not tested", never as "passed".

## Risk register additions

Two proposed entries for my GRC risk register, scored Likelihood x Impact (1 to 25):

| ID | Risk | Inherent | Residual | Review |
|---|---|---|---|---|
| R-013 | Sensitive data leaves Nimbus by email, file sharing or AI tools | 16 High | 8 Medium | Every 90 days |
| R-014 | A DLP rule gap or slow, inconsistent alert response leaves a leak path uncovered | 9 Medium | 6 Low | Every 180 days |

I will revisit the scores after the lab is run. See [risk-register-additions.md](risk-register-additions.md).

## Control mapping

A first-pass mapping to SOC 2, ISO/IEC 27001:2022 Annex A and NIST SP 800-53 Rev. 5 (for example A.5.12, A.8.12, AC-4, IR-4). It is a draft written from memory and must be checked against the official texts. Qatar's PDPPL and national data classification policy are not mapped yet. I want to read them first and only claim what I understand. See [control-mapping.md](control-mapping.md).

## Repository guide

| File | What it is |
|---|---|
| [classification-policy.md](classification-policy.md) | Data classification policy (draft) |
| [dlp-design.md](dlp-design.md) | DLP rule design |
| [test-results.md](test-results.md) | Test plan and results table (empty) |
| [alert-handling-guide.md](alert-handling-guide.md) | How an analyst handles a DLP alert (draft) |
| [ai-tool-leak-playbook/playbook.md](ai-tool-leak-playbook/playbook.md) | Triage playbook for data pasted into AI tools (draft) |
| [ai-tool-leak-playbook/worked-examples.md](ai-tool-leak-playbook/worked-examples.md) | Three fictional tickets walked through the playbook |
| [ai-tool-leak-playbook/sample-tickets.csv](ai-tool-leak-playbook/sample-tickets.csv) | Nine fictional tickets with timings and outcomes |
| [ai-tool-leak-playbook/metrics.md](ai-tool-leak-playbook/metrics.md) | Sample metrics worked out from the tickets |
| [control-mapping.md](control-mapping.md) | Mapping to SOC 2, ISO 27001 and NIST 800-53 (draft) |
| [risk-register-additions.md](risk-register-additions.md) | Two proposed risk register entries |
| [project-plan.md](project-plan.md) | Longer plan: goals, AI governance ideas, severity levels, metrics, future ideas (draft) |

## Roadmap

- [x] Write the classification policy and six DLP rule designs
- [x] Write the 13-test plan
- [x] Write the alert handling guide and the AI tool leak playbook
- [x] Draft the control mapping and risk register additions
- [ ] Confirm Purview licensing or trial, and set an Azure budget alert
- [ ] Run the tests with synthetic data and fill in the results
- [ ] Capture sanitized screenshots and handle one real lab alert with the playbook
- [ ] Tune the rules and document what failed
- [ ] Check every control mapping against the official texts
- [ ] Revisit the risk scores with the lab results

Ideas for later, not started: a small local Python simulator for the rule logic, Jira ticket creation for alerts, and Microsoft Sentinel integration. They are described in [project-plan.md](project-plan.md). I will only add them if I can build and test them, and I will label them clearly.

## Limits of this project

- Lab tenant and synthetic data only. Nothing here was tested on a real company.
- The lab has not been run yet, so there are no results to report.
- A real rollout would also need user training, a pilot group, tuning of false positives and an approved exception process.
- The classification scheme and risk scores are my own simple models, not standards.
- Framework mappings are a first draft.
- Endpoint and browser DLP (needed for DLP-06 and tests T-11 to T-13) need extra licences and a managed test device. If I cannot run those parts, I will say so.
- The AI tool playbook uses a nine-ticket fictional sample. Its metrics show a method only.
- Breach notification and legal decisions belong to a privacy officer and legal counsel, not an analyst.

## Acknowledgments

Thanks to Faris for feedback on this project and for sharing a [public example playbook](https://github.com/aboutfaris/Cybersecurity-Projects/tree/main/07-ir-playbooks/IRP-DataLoss). The playbook and files here are my own version. No confidential organizational playbooks are reproduced.

I used Claude (an AI assistant) to help draft the files. I am editing them into my own words and will check the documentation and results before anything is presented as finished.

## Related projects

- [GRC Risk Register and Control Mapping](https://github.com/Adamalme/grc-risk-register)
- [Third-Party Risk Assessment](https://github.com/Adamalme/third-party-risk-assessment)

## About

**Adam Alme** | Founder, Gaashaan Cyber | [GitHub](https://github.com/Adamalme)

Gaashaan Cyber is an early-stage cybersecurity initiative focused on ... Horn of Africa.

This repository is a personal learning project, not a Gaashaan Cyber service.

**Protecting Data · Managing Risk · Building Trust**


