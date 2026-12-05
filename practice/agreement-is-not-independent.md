# Agreement is not independent evidence

An assistant drafted this public line: “The venue was open for six hours.” A one-row table also reads “Venue open: 6 hours.” The script output shows the same number. There is no discrepancy among the three outputs. Should all three be trusted?

This 15-minute exercise is fictional. Do it without AI first. Treat the register below as authoritative **for this exercise**. It records realized staffing. Public access is available exactly when at least one of these rooms is staffed; there are no separate venue closures. All times are on one day and ranges include their start but not their end.

| Register locator | Room | Start | End |
| --- | --- | --- | --- |
| R1 | A | 09:00 | 12:00 |
| R2 | B | 11:00 | 14:00 |

The table and the public line both pull from the same displayed result:

```text
staffed_minutes = (12:00 - 09:00) + (14:00 - 11:00)
staffed_minutes = 360
reported_venue_hours = staffed_minutes / 60
```

## Your check

1. Draw the outward reports and intermediate total as a lineage: where does each number come from? Name a check that would agree even if the public statement were wrong.
2. Write two ledger rows: one for staffed room-hours, one for distinct hours with public access. State the quantity and the unit for each. Cite the relevant source rows and show the calculation.
3. Choose what to publish, revise or hold. If the register instead logged only a planned schedule, what wording must change? If you don't know whether the venue was accessible when a room was staffed, what cannot be established?
4. Fresh record: A 09:00–11:00; B 12:00–14:00. How much time was the venue open? What goes wrong if you subtract the first start from the last close?

Optional AI critique: have an assistant propose a counterexample using these fictional times, then recompute from the intervals yourself. Record the suggestion, the check and whether you used it. The calculator and the model can repeat the same definition error, so have your check use the actual public claim rather than ask a second system to agree.

After submitting, compare against the [open worked key](agreement-worked-key.md). For an independent class assessment, substitute an unseen register with at least one overlap or gap.
