# Alert Handling Guide: DLP alert for sensitive data leaving Nimbus

> **DRAFT. Fictional company "Nimbus SaaS Co."** Written in my own words from general security operations practice. It has not been tested by a real team.

| | |
|---|---|
| Version | 0.1 (draft) |
| Owner (role) | Security lead |
| Applies to | Alerts from the DLP tool about email or file sharing |
| Review | Monthly while new, then quarterly |

## 1. Goal

Help the analyst on duty decide quickly and in the same way as a colleague would, know when to hand the alert to incident response, and leave a clear record.

## 2. Five questions to answer first

| # | Question | Where to look |
|---|---|---|
| 1 | Which rule fired, and what did it do (block, warn, audit)? | The alert |
| 2 | Who sent it, and what is their role? | The alert and the directory |
| 3 | What kind of data was it? | The DLP console only |
| 4 | Where did it go, and is that place approved? | The alert and the approved destination list |
| 5 | Was it stopped? | The alert action |

Take ownership of the alert as you start. That marks the time to acknowledge.

## 3. Decision grid

| Data | Stopped? | Destination | What to do |
|---|---|---|---|
| Restricted | Yes | Any outside place | Keep the block. Tell the sender what happened and the approved way to share. Record it |
| Restricted | No | Outside, not approved | Hand off to incident response now (section 4) |
| Confidential | Yes or warned | Outside, approved business reason | Record the reason. Close |
| Confidential | Not stopped | Outside, no clear reason | Ask the sender privately. Hand off if the answer does not fit |
| Not sensitive | Any | Any | Close as a false positive. Note the rule that fired so it can be tuned |

If the same alert already has a ticket, link it and close it as a duplicate. If it was a planned test, close it as a test.

## 4. Hand off to incident response when

- Restricted data reached an outside place and was not stopped.
- Passwords, keys or tokens were involved.
- The sender's explanation does not match the data or the destination.
- The sender is not the person who owns the account or device.
- You are not sure. Handing off early and downgrading later is fine.

## 5. Talking to the sender

- Contact them privately and keep the tone neutral. Most alerts are people trying to get work done.
- Tell them the outcome and the approved alternative.
- If a team needs a tool or a path regularly, suggest an exception request to the Security lead.

## 6. What to write down

```
Alert:        <rule name and time>
Sender:       <role, and whether contacted>
Data:         <described in words, never pasted>
Destination:  <place, approved or not>
Stopped?:     <yes / no / warned>
Decision:     <close / keep block / hand off>
Result:       <confirmed leak / false positive / duplicate / test>
Follow-up:    <rule to tune, gap to fix, ticket links>
```

## 7. Handling rules

- The data stays in the DLP console. It does not go into tickets, chat, email or screenshots.
- Keep notes factual and free of blame.
- Do not talk about an open incident outside the incident channel.
- If you think regulated data left the company, tell the Security lead right away. They decide about notification duties.

## 7a. Alerts about AI tools

For alerts about data pasted or uploaded into an AI tool, use the [AI tool leak playbook](ai-tool-leak-playbook/playbook.md). It has its own decision table, escalation triggers and worked examples.

## 8. Tuning

- Each false positive is a chance to tune a rule. Record the rule name.
- Each gap, such as a leak path no rule covers, becomes a task for the Security lead.

## 9. Measures to record in the lab

Time to acknowledge, time to close, how many alerts end in each result, and how many are handed off. See [test-results.md](test-results.md).

## 10. Limits of this draft

- Not tested by a real team. Real volumes and real users will change the details.
- Legal and privacy decisions belong to the privacy officer and legal counsel, not the analyst.
- Tool menus and names differ in every product. The guide is about decisions, not buttons.
