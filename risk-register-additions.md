# Proposed Risk Register Entries (Nimbus SaaS Co., fictional)

> **PROPOSED.** These two entries are drafts for my [GRC risk register](https://github.com/Adamalme/grc-risk-register). Check the IDs and the scoring scale against the register before adding them, and revisit the scores after the lab is run.

Scoring follows the register's [methodology](https://github.com/Adamalme/grc-risk-register/blob/main/methodology.md): Likelihood x Impact, each 1 to 5. Low is 1 to 6, Medium is 7 to 14, High is 15 to 25. The review date follows the **residual** rating: High every 30 days, Medium every 90, Low every 180.

| ID | Risk | Inherent (L x I) | Treatment | Residual (L x I) | Owner (role) | Review |
|---|---|---|---|---|---|---|
| R-013 | Sensitive data (patient, customer, credentials) leaves Nimbus by email, file sharing, or by being pasted or uploaded into an unapproved AI tool | 16 High (4 x 4) | Mitigate: classification policy, labels, DLP rules DLP-01 to DLP-06, approved AI tool list, exception path, staff awareness | 8 Medium (2 x 4) | Security lead (ISSM) | Every 90 days |
| R-014 | A DLP rule gap or a slow, inconsistent alert response leaves a leak path uncovered or a real leak missed | 9 Medium (3 x 3) | Mitigate: alert handling guide, AI tool leak playbook, time to acknowledge target, closing notes, monthly rule review, shift handover note | 6 Low (2 x 3) | Security lead (ISSO) | Every 180 days |

## Why these scores

- **R-013:** staff share files, send email and use AI tools every day, and some of the data is Restricted, so a leak is plausible (likelihood 4) and serious (impact 4). Blocking, labels and an approved tool list should lower the likelihood but not the impact.
- **R-014:** a DLP tool covers only the paths it is set up for. A gap or a slow response lets a leak through unnoticed.

## How they connect to the existing register

| Existing item | Link |
|---|---|
| Control mapping row "Logging & monitoring" | The playbook and alert guide are that control in daily operation |
| R-008 Secrets committed to a public repository | Sample ticket T-007 is the same kind of risk by another path: a key pasted into an AI tool |
| R-011 Insider accesses customer data beyond their role | Sample ticket T-008 (a transfer made by someone other than the device's owner) is a related insider signal |
| R-009 Missing or stale evidence | Closing notes and metrics are audit evidence |

## What would change these scores

The lab results. If the tests show that important paths are not covered, the residual scores go up.
