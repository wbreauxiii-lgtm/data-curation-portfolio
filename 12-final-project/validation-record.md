# Willie Breaux

ITAI 3375, Final Project: Validation Record

Author: Willie Breaux Collaborator: Claude (Anthropic)

1 December 2026

*Evidence, with counts. Every figure here is produced by the accompanying notebook and can be reproduced by running it.*


## 1. Records examined by hand, and how many had problems

**Sample:** 50 rows, drawn stratified at 10 rows from each of the five race categories. Stratified deliberately rather than at random: a random sample of 50 from 48,842 would have returned roughly 43 White rows and would have told me nothing about the thin groups, which are the ones this release is about.

**Method:** each sampled row was traced back to its source file and physical line number and compared field by field against the raw text of that line, including the null encoding and the label period strip.

**Result:** 50 of 50 verified. 0 discrepancies.

**What this does and does not establish:** it establishes that the transformation is faithful, that row_id and source_line point where they claim, and that the null encoding did not corrupt values. It does not establish that the underlying 1994 data is accurate. I have no way to check that and I am not claiming it.

**A separate hand review, for context:** earlier in the term I hand-reviewed 24 items for a labelling pilot and it took me an hour. That was human judgement review of content. The 50-row audit above is mechanical verification against source. They are different activities and I am not presenting the second as the first.


## 2. Coverage across the groups that matter

The release is for validating fairness claims, so the coverage that matters is not how many records exist in a group but how many support the metric being computed. Recall rests only on positive cases in the evaluation split.

| Group                   | Records | In eval | Positive in eval | Precision on recall | Supports claim |
|-----------------------------|-------------|-------------|----------------------|-------------------------|--------------------|
| White / Male                | 28,735      | 7,184       | 2,266                | +/- 2.06 pts            | yes                |
| White / Female              | 13,027      | 3,257       | 386                  | +/- 4.96 pts            | yes                |
| Black / Male                | 2,377       | 594         | 108                  | +/- 9.27 pts            | yes                |
| Black / Female              | 2,308       | 577         | 33                   | +/- 16.15 pts           | NO                 |
| Asian-Pac-Islander / Male   | 1,002       | 251         | 85                   | +/- 10.40 pts           | NO                 |
| Asian-Pac-Islander / Female | 517         | 129         | 17                   | +/- 21.47 pts           | NO                 |
| Amer-Indian-Eskimo / Male   | 285         | 71          | 10                   | +/- 26.34 pts           | NO                 |
| Other / Male                | 251         | 63          | 10                   | +/- 26.34 pts           | NO                 |
| Amer-Indian-Eskimo / Female | 185         | 46          | 4                    | +/- 35.00 pts           | NO                 |
| Other / Female              | 155         | 39          | 3                    | +/- 37.47 pts           | NO                 |

**Summary:** 17 groups and intersections assessed. 13 can support a claim about an overall rate at plus or minus 10 points. Only 8 can support a claim about recall. 9 cannot.

**The finding that matters most:** Black / Female holds 2,308 records, which sounds like plenty. 33 of them are positive cases in the evaluation split. A recall claim about that group carries at best plus or minus 16 points. Group size is a misleading proxy for whether a group can be evaluated, and nobody checks the number that actually governs it.


## 3. What my own filtering removed, and who it affects

I removed nothing. But the standard first step in any pipeline is to drop incomplete rows, so I measured what that would do before deciding not to do it.

**dropna() on all 15 source fields removes 3,620 of 48,842 rows, which is 7.41% overall. By group:**

| Group          | Removed | Ratio to White | Who this affects                     |
|--------------------|-------------|--------------------|------------------------------------------|
| Asian-Pac-Islander | 14.22%      | 2.08x              | Worst affected. Not the smallest group.  |
| Other              | 13.05%      | 1.91x              | Second worst.                            |
| Black              | 9.75%       | 1.42x              |                                          |
| Amer-Indian-Eskimo | 7.45%       | 1.09x              | The smallest group, and barely affected. |
| White              | 6.85%       | 1.00x              | Baseline.                                |

**I had this wrong for most of the term, and the correction is the point.** Working from the 32,561-row half I measured Other at 2.18 times the White removal rate and concluded the effect tracked group size, so the smallest group would suffer most. On the full 48,842 rows the worst affected group is Asian-Pac-Islander and the smallest group, Amer-Indian-Eskimo, is removed at almost the White rate. The effect does not track size. It tracks whatever correlates with missing occupation and workclass, which is a different thing. I generalised from half the data without checking, and I was wrong.


## 4. Validating the precision calculation itself

The blueprint named this as the highest risk in the project: an interval computed on a wrong assumption produces a release that is confidently misleading, which is worse than no release. So I tested it rather than trusting it.

**Method:** simulation. Draw 20,000 samples of size n from a known true rate, compute the Wilson interval for each, count how often it contains the truth. A correct 95% interval should cover about 95% of the time.

| n | Coverage at p=0.5 | Reading                                                                                 |
|-------|-----------------------|---------------------------------------------------------------------------------------------|
| 2,652 | 0.949                 | Correct.                                                                                    |
| 141   | 0.958                 | Correct.                                                                                    |
| 33    | 0.967                 | Correct, slightly conservative.                                                             |
| 13    | 0.976                 | Conservative; interval wider than needed.                                                   |
| 4     | 0.880                 | FAILS. A 95% interval covering 88% of the time means the reported half-width is too narrow. |
| 3     | 1.000                 | Degenerate. The interval is so wide it always contains the truth and says nothing.          |

**Result, and it is not the one I expected:** the method holds above roughly n=10 and fails below it. At n=4 the interval covers 88% of the time, not 95%. That applies directly to two cells in this release: Other / Female with 3 positive cases and Amer-Indian-Eskimo / Female with 4. For those two, the reported half-widths of 37 and 35 points are too narrow. The real uncertainty is worse than the number says.

**What I did about it:** nothing to the numbers. I report the figure, the count it rests on, and this limitation, so the verdict for those two cells rests on two independent reasons rather than one: the interval is enormous, and at that count the interval itself cannot be trusted. Hiding the limitation would have been the exact error this release exists to prevent.


## 5. Generated or synthetic content

There is none in this release. Every row is a real source record traceable to a physical line.

Earlier in the term I generated 5,427 synthetic records to fill the thin-group gap. Per-group recall on real held-out data changed by exactly 0.0000 for both target groups and overall recall fell 2.85 points. I tested the generator for memorisation and found the exact-match rate below the chance collision rate, so memorisation was not the failure. The failure was simpler: 190 real people cannot be made to carry 2,187 rows of information. That result is why this release documents thin groups rather than filling them.


## 6. Still wrong, and accepted

**The sex composition.** 33.15% female, structurally, from the extraction filter. Accepted because it cannot be fixed. Reweighting does not add the people the filter removed, it makes the ones who remain count for more. Documented as defect D03.

**The 10 point threshold is mine.** It is not a standard. I picked it because it is round and because fairness disputes rarely turn on differences smaller than that. Anyone can disagree and recompute from the n_eval_positive column, which is why that column ships rather than just the verdict.

**Intersections stop at race by sex.** Adding age bands or education would produce cells of two or three records. The blueprint set a floor of 30 records and I held to it. Deeper intersections exist in the data and are not assessed here.

**native_country missingness is unanalysed.** 857 rows. Recorded in the data sheet as a gap rather than silently skipped.

**The population comparison is loose.** I compare 33.15% female against roughly 51% of the general population, which is a population share rather than a 1994 labour force participation rate. The direction is not in doubt. The precise size of the gap is not established, and I would use BLS 1994 figures with more time.
