# labeling-cost-model

## Labeling Cost

# ITAI 3375  Lab 09  Labeling Pipeline Cost Sheet


### Your name: Willie Breaux

**Labeling task: Defect classification of instruction-response pairs, Stanford Alpaca, for an adopt-or-decline decision**


### HOW TO USE THIS SHEET

**Type your own numbers into the yellow cells only. Everything else calculates itself.**

**Row 22 shows an example so you can see the expected format. Replace it with your own figures.**

**Every assumption you make goes in column D. An unstated assumption costs marks.**

| Input | Your number | Unit | Your assumption and where it came from |
|---|---|---|---|
| Total items to label | 1000 | items | Audit sample, not the full 52,002 rows. A sample of 1,000 estimates a defect rate near 25 percent to roughly plus or minus 3 points at 95 percent confidence, which is precise enough for an adopt-or-decline call. Labelling all 52,002 would cost about 52 times this and change no decision. |
| Minutes per item, first pass | 2.4 | minutes | MEASURED, not estimated. I labelled 25 items against guideline v1.0 in one hour during the pilot on 23 Oct 2026. Caveat: no verification lookups were performed, so this is the rate for judgement-only review. v1.1 forbids lookup and routes unverifiable claims to adjudication, which keeps this rate valid. |
| Labelers needed | 2 | people | Two labellers. At 1,000 items this finishes inside one week and keeps the team small enough that both can be trained in the same session, which the pilot showed matters. |
| Hourly rate per labeler | 22 | dollars per hour | Policy choice, not a market quote. Module 09 slide 23 warns that underpricing is what pushes reviewers to rush. $22/hr is well above the Texas minimum of $7.25 and above common Houston living-wage estimates. I could not source a verified market rate for this task, so this is set deliberately rather than observed. |
| Percent of items double labeled for quality | 25 | percent | Pilot agreement was 29 percent under v1.0, so 20 percent double labelling would be far too thin to detect a problem. 25 percent is the steady-state figure AFTER v1.1. For the first week every item should be double labelled until agreement stabilises above 80 percent. The sheet accepts only one number, so 25 is entered and the ramp is documented here. |
| Percent of items sent to adjudication | 15 | percent | Target after v1.1, not the observed rate. The pilot sent 71 percent to adjudication: 17 disagreements plus 3 UNSURE out of 24. That rate is what v1.1 exists to fix. 15 percent assumes the revisions work. If the first week comes in above 30 percent, the guideline is still broken and labelling should stop rather than continue. |
| Minutes per adjudication | 4 | minutes | Adjudicator reads the item, both labels, and the relevant guideline rule, then decides and records why. Four minutes is longer than a first-pass label because the reasoning has to be written down for the next guideline revision. |
| Hourly rate for adjudicator | 35 | dollars per hour | Senior reviewer. Set above the labeller rate because adjudication requires knowing the guideline well enough to amend it, not just apply it. |
| Guideline writing and training | 16 | hours | Actual time on v1.0 drafting, running the 25-item pilot, analysing disagreements, and writing v1.1, plus a 2-hour training session for both labellers. The pilot alone consumed about 2 hours across both reviewers. This line is usually underestimated; the pilot is what prevents paying for a thousand bad labels. |
| Hourly rate for guideline author | 45 | dollars per hour | Carried from the sheet's example. I have no sourced figure for this role and am not presenting it as one. |
| The yellow cells above are filled with an example so you can see the expected format. Replace every one with your own figures. |  |  |  |
| Hours available per labeler per week | 30 | hours | Carried from the sheet's example. Allows for breaks, meetings and fatigue. The pilot supports this: the one undiagnosed label, item 25, was the last item of the session. |
| CALCULATED COST |  |  |  |
| Cost line | Formula result |  |  |
| First pass labeling hours |  |  |  |
| First pass labeling cost |  |  |  |
| Double labeling hours |  |  |  |
| Double labeling cost |  |  |  |
| Adjudication hours |  |  |  |
| Adjudication cost |  |  |  |
| Guideline and training cost |  |  |  |
| TOTAL COST |  |  |  |
| Cost per item |  | dollars per item |  |
| Total hours across all three passes divided by team capacity per week. |  |  |  |
| Weeks to complete, with your team size |  | weeks |  |
| Total labeling hours divided by your team capacity per week. |  |  |  |

