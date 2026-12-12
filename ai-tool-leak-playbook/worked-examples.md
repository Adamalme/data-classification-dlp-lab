# Worked examples (fictional)

> Three of the nine sample tickets, worked through the playbook. All people, tools, and data are made up.

---

## T-001: Billing clerk asks to unblock a paste (block stands)

| Step | What the analyst did |
|---|---|
| 1 Take ownership | Assigned at 09:10, eight minutes after the alert |
| 2 Context | Billing clerk, no past tickets, normal laptop |
| 3 Read the alert | Policy "Patient data to AI tools". Destination QuickChatAI. Action: blocked. User asked to unblock |
| 4 Content | Fictional patient list with names and visit dates |
| 5 Destination | QuickChatAI is **not** on the approved list |
| 6 Decide | No escalation trigger. The block stands |

Closing note:

```
Outcome:     True positive
Who:         Billing clerk, contacted privately
Destination: QuickChatAI (unapproved)
Data:        Patient list with names and visit dates
Action:      Block stands. User pointed to Helio (approved)
Links:       none
```

Why: the user probably meant well, but patient data should only go to an approved tool.

---

## T-003: Upload was not blocked (escalate)

| Step | What the analyst did |
|---|---|
| 1 Take ownership | Assigned five minutes after the alert |
| 2 Context | Support analyst, no past tickets |
| 3 Read the alert | Destination PDFPal. Action: **allowed** |
| 4 Content | Spreadsheet with patient names and dates of birth |
| 5 Destination | PDFPal is **not** on the approved list |
| 6 Decide | Trigger: sensitive data reached an unapproved tool and was not blocked. Open an incident |

Closing note:

```
Outcome:     True positive
Who:         Support analyst, contacted privately, cooperative
Destination: PDFPal (unapproved)
Data:        Spreadsheet with patient names and dates of birth
Action:      Incident opened. Rule gap: file upload path not covered
Links:       INC-101, duplicate T-004
```

Why this one matters: the finding is about the **control**, not the person. The DLP rule missed a file upload, so the fix is a policy change.

---

## T-007: "It's only a test key" (explanation does not match)

| Step | What the analyst did |
|---|---|
| 1 Take ownership | Assigned six minutes after the alert |
| 2 Context | Software engineer, no past tickets |
| 3 Read the alert | Destination QuickChatAI. Action: blocked. User said it was a test key |
| 4 Content | Code snippet with an API key. The key's format and prefix matched a live key |
| 5 Destination | Unapproved |
| 6 Decide | Triggers: credentials in the content, and the explanation did not match what the console showed. Open an incident |

Closing note:

```
Outcome:     True positive
Who:         Software engineer, contacted privately
Destination: QuickChatAI (unapproved)
Data:        Code snippet containing an API key
Action:      Incident opened. Key rotated by the data owner
Links:       INC-102
```

Link to the register: this is the same kind of risk as R-008 (secrets exposed), reached through an AI tool instead of a code repository.

Why: the block worked, but a key that was shown to anyone outside the company should still be rotated. "Not sure" is a good reason to escalate.
