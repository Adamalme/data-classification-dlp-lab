# Data Classification and DLP Lab (Microsoft Purview, synthetic data)

> **This is a learning and portfolio project. Nimbus SaaS Co., every data sample and every result are fictional or synthetic. No real personal data, customer data or company data is used.**

> **Status: draft.** The lab has not been run yet. Every result field is empty until I test it myself.

I act as the security and compliance analyst for **Nimbus SaaS Co.**, the same fictional company as in my [GRC risk register](https://github.com/Adamalme/grc-risk-register) and [third-party risk assessment](https://github.com/Adamalme/third-party-risk-assessment). Nimbus stores customer data and wants to stop sensitive data from leaving by email and file sharing. I design a data classification scheme, design DLP (data loss prevention) rules, plan tests with fake data, write a short guide for handling the alerts, and record what worked and what did not.

## Summary

| Item | Detail |
|---|---|
| Company | Nimbus SaaS Co. (fictional) |
| Goal | Classify data, then reduce accidental leaks by email and file sharing |
| Tool | Microsoft Purview in my own lab tenant (licence or trial to be confirmed) |
| Data used | Synthetic only (fake card numbers, fake IDs) |
| Classification levels | 4: Public, Internal, Confidential, Restricted |
| DLP rules designed | 5 |
| Tests planned | 10 |
| Tests run | 0 so far |
| Main finding | Not available until the lab is run |

## How I did it

1. **Define the classification scheme**: levels, owner, labelling and handling rules. See [classification-policy.md](classification-policy.md).
2. **Map data types to levels**, such as customer email, payment card number and national ID number.
3. **Design the DLP rules**: what is detected, the action (audit, warn, block) and why. See [dlp-design.md](dlp-design.md).
4. **Plan and run tests with synthetic data**, and keep screenshots. See [test-results.md](test-results.md).
5. **Write the alert handling guide** for the analyst on duty. See [alert-handling-guide.md](alert-handling-guide.md).
6. **Map the controls** to common frameworks. See [control-mapping.md](control-mapping.md).
7. **Propose two risk register entries.** See [risk-register-additions.md](risk-register-additions.md).

## Classification scheme (summary)

| Level | Meaning | Example |
|---|---|---|
| Public | Safe to share with anyone | Marketing page |
| Internal | Staff only | Internal process notes |
| Confidential | Business or customer harm if leaked | Customer lists |
| Restricted | Serious harm if leaked | Payment card numbers, national ID numbers |

## Limits of this project

- Lab tenant and synthetic data only. Nothing here was tested on a real company.
- The lab has not been run yet, so there are no results to report.
- A real rollout would also need user training, a pilot group, tuning of false positives and an approved exception process.
- The classification scheme and risk scores are my own simple models, not standards.
- Framework mappings are a first draft and need checking against the official texts.
- Endpoint and browser DLP need extra licences and a managed test device. If I cannot run those parts, I will say so in the results.

## Files

| File | What it is |
|---|---|
| [classification-policy.md](classification-policy.md) | Data classification policy (draft) |
| [dlp-design.md](dlp-design.md) | DLP rule design |
| [test-results.md](test-results.md) | Test plan and results table |
| [alert-handling-guide.md](alert-handling-guide.md) | How an analyst handles a DLP alert (draft) |
| [control-mapping.md](control-mapping.md) | Mapping to SOC 2, ISO 27001 and NIST 800-53 |
| [risk-register-additions.md](risk-register-additions.md) | Two proposed risk register entries |

## Related projects

- [GRC Risk Register & Control Mapping](https://github.com/Adamalme/grc-risk-register)
- [Third-Party Risk Assessment](https://github.com/Adamalme/third-party-risk-assessment)
