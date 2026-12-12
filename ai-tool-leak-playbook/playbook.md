# Playbook: Alert for sensitive data pasted or uploaded to an AI tool

> **DRAFT. Fictional company "Nimbus SaaS Co."** Written in my own words from common security operations practice. Not a real company's procedure. Part of the [Data Classification and DLP Lab](../README.md).

| | |
|---|---|
| Version | 0.1 (draft) |
| Owner (role) | ISSM |
| Last reviewed | 2026-12-05 |
| Next review | 2027-01-04 |
| Applies to | Alerts from the data loss prevention (DLP) tool about content sent to AI tools |

## 1. Purpose

Staff use AI tools to work faster. Some of those tools are approved by Nimbus SaaS Co. and some are not. This playbook tells the analyst on duty how to triage an alert fast, make the same call as a colleague would, and know when to hand off to incident response.

Scenario assumption: Nimbus also holds customer data that includes patient information from healthcare clients, so patient data is treated as the most sensitive class here.

## 2. Key terms

| Term | Meaning here |
|---|---|
| Sensitive data | Patient health information, personal data, customer data, credentials, keys, tokens, and other data the data policy protects |
| Approved tool | An AI tool on the approved list, bought under contract, with training on our data switched off. Example: Helio |
| Unapproved tool | Any other AI tool or site. Examples: QuickChatAI, PDFPal |
| Block | The DLP tool stopped the paste or upload |
| Warn / Allow | The DLP tool showed a warning, or let it through |
| Data owner | The person who owns the data or system that was affected |

## 3. Triage steps

| # | Step | What to do | Ticket status |
|---|---|---|---|
| 1 | Take ownership | Assign the ticket to yourself. This stops the acknowledgement clock. | Triaging |
| 2 | Gather context | Run the triage report (or look up by hand): the person's role, their device, past tickets, other signals. | Triaging |
| 3 | Read the alert | Note the policy that fired, the destination, whether it was blocked, and any reason the user gave. | Triaging |
| 4 | Look at the content in the DLP console | The content is only visible there. Check what was really pasted. Describe it in words on the ticket. | Triaging |
| 5 | Check the destination | Is it on the approved list? Is it a site this person's role needs? | Triaging |
| 6 | Decide | Use the decision table below. | Triaging |

## 4. Decision table

| Usually nothing more to do when | Otherwise, do this |
|---|---|
| The tool is approved and the data is allowed in it | Close as false positive or true positive (benign). Consider tuning the rule |
| The alert is a duplicate | Link it to the first ticket and close as duplicate |
| The alert is a planned test | Close as test |
| The item is a report, not an alert | Close as report |
| A user asks to unblock a paste into an unapproved tool | **The block stands.** Tell the user the tool is not approved and name the approved alternative |
| Escalation trigger in section 6 | Open an incident |

## 5. Respond and contain

1. Answer the user's request: keep the block, or approve it for a site the role really needs.
2. If a team uses a tool regularly for work, ask the ISSM to review an **exception request** for it, and say so in the closing note.
3. When you need more context, contact the user **privately**. Tell them the outcome and the approved alternative.
4. Never copy content, DLP links, or personal details into the ticket, chat, or any other tool. Describe it instead. Example: "spreadsheet with patient names and dates of birth", not the rows.

## 6. Escalate to an incident when

- Sensitive or regulated data reached an unapproved destination and the DLP tool did **not** block it.
- Credentials, keys, or tokens were in the content.
- The user's explanation does not match the content or the destination.
- The transfer was made by someone other than the device's assigned user.
- You are not sure. Escalating and downgrading later is fine.

## 7. Close the alert

Choose one outcome:

| Outcome | Use when |
|---|---|
| True positive | The detection fired on real activity, even if the activity was harmless or expected |
| False positive | The detection was wrong: it did not happen as the alert says, or it was misclassified |
| Duplicate | Another ticket already tracks the same alert. Link it |
| Test | A planned test alert |
| Report | A report to read, not an alert to triage |

Then add a closing note:

```
Outcome:     <True positive / False positive / Duplicate / Test / Report>
Who:         <person (role) and whether they were contacted>
Destination: <tool or site, approved or unapproved>
Data:        <described in words, no content>
Action:      <block stands / exception requested / incident opened / none>
Links:       <incident ID or duplicate ticket ID>
```

## 8. Handling rules

- Content stays in the DLP console. It does not go into tickets, chat, email, or screenshots.
- Keep notes factual and free of blame. Most alerts are people trying to work faster.
- Do not discuss an open incident outside the incident channel.
- If you think regulated data left the company, tell the ISSM right away. They decide about notification duties.

## 9. Measures

See `metrics.md`: time to acknowledge, time to close, outcome mix, and escalation rate.

## 10. Tuning and review

- Every false positive is a chance to tune a rule. Record the rule name in the ticket.
- Every policy gap (like T-003, the file upload path) becomes a task for the ISSM.
- Review this playbook monthly while it is new, then quarterly.

## 11. Limits of this draft

- It has not been tested by a real team.
- Legal and HIPAA notification decisions belong to the privacy officer and legal counsel, not the analyst.
- Tool menus and names differ in every product. The steps are about the decision, not the buttons.

Author: Adam Alme.
