# Test Plan and Results

> **NOT RUN YET. NO REAL RESULTS.** Every `[FILL IN]` stays empty until I run the test myself. Do not publish this page as evidence until it is filled in with my own results.

## Before I start

- [ ] Check what my tenant licence or trial allows. Email and file sharing DLP, and endpoint DLP, need different licences. If I cannot run a test, I write that down.
- [ ] Use **synthetic data only**. Never real personal data, not even my own.
- [ ] Use a test user and a mailbox I own outside the tenant as the "outside" recipient.
- [ ] For T-11 to T-13, use a harmless test page I control, not a real AI site, and paste only synthetic strings.
- [ ] Set a budget alert on the Azure subscription.
- [ ] Put each policy in test or simulation mode first, scoped to the test user.

## Test plan

| ID | Test | Expected result | Rule |
|---|---|---|---|
| T-01 | Send an email with one synthetic card number to an outside address | Blocked, policy tip shown, alert created | DLP-01 |
| T-02 | Send the same email to an internal address | Allowed, no alert | DLP-01 |
| T-03 | Send an email with a synthetic national ID number to an outside address | Blocked, alert created | DLP-02 |
| T-04 | Send an email with a 16-digit order number that is not a card number | Allowed (checks for false positives) | DLP-01 |
| T-05 | Share a file labelled Restricted with an outside person | Blocked | DLP-03 |
| T-06 | Share a file labelled Confidential with an outside person | Warning shown, reason recorded | DLP-04 |
| T-07 | Share an Internal file with an outside person | Allowed (checks that the rules are not too broad) | DLP-03, DLP-04 |
| T-08 | Send an email with ten synthetic customer addresses to an outside address | Audit alert created, not blocked | DLP-05 |
| T-09 | Send a card number inside a password-protected attachment | Record whether it is detected | DLP-01 |
| T-10 | Handle one alert with the alert handling guide and record how long it took | A complete alert record | Guide |
| T-11 | Paste one synthetic card number into a test page that stands in for an unapproved AI site | Blocked or warned, alert created (needs browser or endpoint DLP) | DLP-06 |
| T-12 | Paste the same synthetic string into a test page that stands in for the approved AI tool | Allowed, no alert | DLP-06 |
| T-13 | Triage the T-11 alert with the [AI tool leak playbook](ai-tool-leak-playbook/playbook.md) and write the closing note | A complete closing note and timings | Playbook |

## Results

| ID | Date | Policy mode | Actual result | Pass or fail | Notes and screenshot name |
|---|---|---|---|---|---|
| T-01 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-02 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-03 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-04 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-05 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-06 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-07 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-08 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-09 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-10 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-11 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-12 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |
| T-13 | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] | [FILL IN] |

## Summary of results

| Item | Value |
|---|---|
| Tests run | [FILL IN] |
| Passed | [FILL IN] |
| Failed | [FILL IN] |
| False positives found | [FILL IN] |
| Gaps found | [FILL IN] |
| Rule changes I made | [FILL IN] |

## What I would improve

[FILL IN after the tests]

## Before I publish any screenshot

- [ ] Hide the tenant ID, email addresses, device names and IP addresses
- [ ] No real personal data anywhere
- [ ] Label it "lab, synthetic data"
