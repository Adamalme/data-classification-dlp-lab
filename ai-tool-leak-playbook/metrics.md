# Sample metrics (fictional data)

> **SAMPLE DATA.** These numbers come from the nine made-up tickets in `sample-tickets.csv`. They show how the metrics are worked out. They are not real results.

## Definitions

| Metric | How it is measured |
|---|---|
| Time to acknowledge (TTA) | Minutes from alert created to alert assigned (status Triaging) |
| Mean time to acknowledge (MTTA) | Average TTA across real alerts |
| Time to close | Minutes from alert created to alert closed with an outcome |
| Outcome mix | Count of tickets per closing outcome |
| Escalation rate | Escalated tickets divided by real alerts |

Test and Report tickets are left out of MTTA and time to close, because nobody needs to respond to them quickly.

## Results from the sample

| Metric | Value |
|---|---|
| Real alerts in sample | 7 |
| MTTA (mean) | 7.3 minutes |
| MTTA (median) | 6 minutes |
| Example target | Acknowledge within 15 minutes |
| Alerts over target | 1 (T-008) |
| Mean time to close | 39.6 minutes |
| Escalated | 3 of 7 (43%): T-003, T-007, T-008 |

## Outcome mix (all 9 tickets)

| Outcome | Count |
|---|---|
| True positive | 5 |
| False positive | 1 |
| Duplicate | 1 |
| Test | 1 |
| Report | 1 |

## What I would say about it

- The mean is pulled up by one slow acknowledgement (T-008), so the median is the fairer number for a typical alert.
- The slow ticket happened at a shift change. In a real team that would lead to a handover step, not a lecture.
- 3 of 7 real alerts needed an incident. One of those (T-003) shows a policy gap, which is the most useful kind of finding because it leads to a rule fix.
- With only 7 alerts, none of this says anything about a real organisation. It shows the method.
