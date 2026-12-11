# Proposed Risk Register Entries (Nimbus SaaS Co., fictional)

> **PROPOSED.** These two entries are drafts for my [GRC risk register](https://github.com/Adamalme/grc-risk-register). Check the IDs and the scoring scale against the register before adding them, and revisit the scores after the lab is run.

Scoring: Likelihood x Impact, each 1 to 5. Low is 1 to 6, Medium is 7 to 14, High is 15 to 25.

| ID | Risk | Inherent (L x I) | Treatment | Residual (L x I) | Owner (role) | Review |
|---|---|---|---|---|---|---|
| R-013 | Sensitive data leaves Nimbus by email or file sharing | 16 High (4 x 4) | Mitigate: classification policy, labels, DLP rules DLP-01 to DLP-05 | 8 Medium (2 x 4) | Security lead | Every 90 days |
| R-014 | A DLP rule gap or a slow, inconsistent alert response leaves a leak path uncovered | 9 Medium (3 x 3) | Mitigate: alert handling guide, monthly rule review, gap tracking | 6 Low (2 x 3) | Security lead | Every 180 days |

## Why these scores

- **R-013:** staff share files and email every day, and some of the data is Restricted, so a leak is plausible (likelihood 4) and serious (impact 4). Blocking and labels should lower the likelihood but not the impact.
- **R-014:** a DLP tool covers only the paths it is set up for. A gap or a slow response lets a leak through unnoticed.

## What would change these scores

The lab results. If the tests show that important paths are not covered, the residual scores go up.
