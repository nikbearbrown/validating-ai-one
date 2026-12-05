# Worked key: Agreement is not independent evidence

All three outputs descend from one derived total, the sum of durations in R1 and R2. Rerunning the script or checking that the prose matches the table confirms consistency or reproducibility. Neither confirms that the script computed the quantity named in the prose.

| Claim | Evidence and calculation | Verdict |
| --- | --- | --- |
| Six staffed room-hours | R1 = 3 room-hours and R2 = 3 room-hours; sum = 6 room-hours | Supported |
| Six hours of public access | R1 and R2 overlap 11:00–12:00; counting each distinct minute once gives 3 + 3 − 1 = 5 hours | Contradicted under the exercise assumptions |

Revise the public line to “The venue was open for five hours.” If the register is a planned schedule and the same staffing-to-access rule applies, “scheduled to be open for five hours” is warranted instead. Without evidence linking staffing to access, the observed open-hours claim is not established; keep the narrower staffing fact and seek access evidence.

In the fresh case, the union has two separate intervals, 09:00–11:00 and 12:00–14:00, for four hours open. First start to last close is five elapsed hours but includes one closed hour. Six room-hours vs five access hours in the first case and four room-hours vs four access hours in the second are both consistent under these definitions. The overlap-aware calculation does not subtract anything when there is no overlap.

An independent replay can count minute-by-minute whether **any** source interval covers each minute. A separate merge calculation sorts intervals by start, merges overlaps and touching boundaries, and sums the merged durations. Use a gap case to catch an implementation that simply uses the outer endpoints.

## Quick assessment

Give one point each for identifying shared lineage, separating the units and source locators, finding 5 and 4 hours with the overlap and gap explained, and using the right verb for the evidence available. Do not award the scope point if the learner turns planned staffing into observed public access.
