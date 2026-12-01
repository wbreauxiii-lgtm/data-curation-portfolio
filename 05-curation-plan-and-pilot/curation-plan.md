# Midterm Project: Curation Plan and Pilot

ITAI 3375 Curating Data for AI Optimization

Author: Willie Breaux Collaborator: Claude (Anthropic)

Working solo. Date: October 8, 2026.


### Section 1. Problem framing

**The user:** a data curator at a university AI program, deciding whether to approve Adult Census Income as a teaching and benchmarking dataset for coursework in fairness and classification.

**The decision:** approve it, approve it with stated limits, or reject it. This is a real decision, because the dataset is used constantly. The Kaggle copy alone has 129,000 downloads, roughly 1,595 a month, and 7 users publicly report using it for LLM fine-tuning.

**Who is worse off without this work:** students, who learn fairness techniques on a file whose own bias is undocumented in the course materials that use it; and anyone subject to a model whose fairness claims were validated against this benchmark. If a dataset is the standard test for whether an algorithm is fair, the dataset's own distortions become the definition of fair.

**What the curator can do afterward that they could not before:** state in writing what the dataset may be used for, what it may not, and which cleaning steps change who is in it. Before this work the available documentation describes the file's contents. It does not describe its filter, its missingness pattern, or what routine cleaning does to its composition.


### Section 2. Dataset selection

Three candidates, all of which I had already worked with during the term, assessed against the five checks from Module 03.

| Check   | Adult Census Income (chosen)                                                                        | Spotify 2023 (rejected)                                                                                                                                  | USAJOBS postings (rejected)                                                                                    |
|-------------|---------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| License     | CC0: Public Domain, stated on the Kaggle page. Underlying data is a US federal work.                    | Field reads "Other (specified in description)." The description specifies no licence. No terms exist to evaluate.                                            | No explicit content licence. Federal works, not subject to copyright under 17 U.S.C. 105, but no stated grant.     |
| Provenance  | Named extractors (Kohavi and Becker), named source (1994 CPS), stated extraction filter, citable paper. | Sources field reads "multiple data sources." Collection Methodology reads "Python." A public question asking for provenance went unanswered for three years. | Known exactly, since I collected the files myself, but that makes the sample mine rather than a published dataset. |
| Quality     | Real, documented problems: missing values stored as ?, top-coded values, uneven missingness by group.   | Real problems but destructive ones: 8 to 30 percent of rows carry corrupted text, two track names erased entirely.                                           | 14 files only. Too small to audit meaningfully or to run equity checks on.                                         |
| Coverage    | 32,561 rows, 15 columns, explicit race and sex fields. Supports all four equity checks.                 | 953 rows, no demographic fields. Group structure is implicit in artist name language, not a column.                                                          | 14 rows. No demographic data at all.                                                                               |
| Maintenance | Last updated 10 years ago, no stated cadence. Stale but stable.                                         | Annual updates promised, none in three years, publisher unreachable.                                                                                         | Not maintained. A one-off collection by me.                                                                        |


### Why the alternatives lost

**Spotify 2023 rejected on licence and coverage.** The licence field promises terms in the description and the description contains none, so there is nothing to evaluate in a governance section. More decisively, it has no demographic columns, so the four equity checks cannot be run on it. Its bias is real but implicit, visible only as encoding damage concentrated on non-English artist names.

**USAJOBS postings rejected on size.** 14 files is too small for a quality audit to produce meaningful counts, and there are no group fields at all, so Section 4 would have had nothing to measure.

**Adult Census chosen** because it is the only candidate with a readable licence, documented provenance, explicit race and sex fields, and real documented problems. The slides warn that a spotless dataset produces a thin audit. This one is the opposite: its problems are well known in the literature and still largely absent from the places it is distributed.


### Section 3. Lifecycle plan

**Appraisal.** Already done, and it is what produced this project. The dataset is 32 years old, so its predictive value is gone, but its value as a documented example of filter-induced bias is high and rising with its download count. I am curating it as an artifact to be understood, not as data to be modelled on.

**Ingest.** Load from CSV with na_values="?". This single argument is the whole ingest rule and it is non-negotiable. Without it, pandas reports zero missing values on a file containing 4,262 of them. Any ingest that omits it produces a silently wrong dataset.

**Processing.** Deliberately minimal. I do not impute, drop, or standardise anything in the curated output. The pilot runs dropna() only to measure its effect, not to produce a cleaned file. Processing decisions are the thing under examination here, so applying them would destroy the evidence.

**Preservation.** Keep the raw CSV unmodified, alongside the audit numbers, the pilot notebook, and the three pilot output CSVs. The raw file is the only thing that cannot be regenerated, so it is the only thing that must be preserved byte-for-byte.

**Access.** The curated output is the raw file plus documentation, not a transformed file. Access is governed by CC0, so there is no restriction to enforce. What is restricted is appropriate use, which is handled by documentation rather than by permissions.

**Reuse.** Publish the audit and the pilot result alongside the file so the next user sees what routine cleaning does before they do it. The reuse I am trying to prevent is someone running dropna() as a first step without knowing it removes some groups at twice the rate of others.

**What I decided not to keep.** I am not producing a cleaned version of the dataset. A cleaned file would embed exactly the decision this project exists to question, and whoever received it would inherit the bias without the reasoning.


### Section 4. Quality audit

Full audit conducted in Lab 05 across all seven quality dimensions. The findings that bear on this project are below, with counts.


### Profiling versus reading

**The automated scan reported zero missing values.** That is wrong. Missing data in this file is stored as the string ?, not as a blank, so isna() reads it as an ordinary value. Reloading with na_values="?" exposes 4,262 missing values across workclass, occupation and native.country.

**Hand sample:** 50 records selected at random with a fixed seed. 4 of 50 had problems, 8 percent, all of them ? values. Three had workclass and occupation missing together, never one alone, with hours per week of 40, 20 and 50, so these were working people who declined to answer. One earns over \$50K with no recorded workclass or occupation. I checked education against education.num in all 50 rows and every pair matched.

**Other findings:** 24 exact duplicate rows (0.07 percent) that cannot be classified because no identifier column exists. Top-coded values in three columns: capital.gain capped at 99,999, hours.per.week at 99, age at 90, all placeholders rather than measurements.


### The four equity checks

**1. Who is in the data.** Sex: 66.9 percent male, 33.1 percent female, against roughly 51 percent female in the 1994 population. Race: White 85.4, Black 9.6, Asian-Pac-Islander 3.2, Amer-Indian-Eskimo 1.0, Other 0.8.

**2. Who is thin or absent.** Amer-Indian-Eskimo 311 rows and Other 271 rows, each under 1 percent, too few to support reliable performance. Absent entirely: anyone not working in 1994, removed by the extraction filter.

**3. Is quality even across groups.** No. Missing occupation by sex: Female 7.8 percent, Male 4.6 percent. By race: Other 8.5, Amer-Indian-Eskimo 8.0, Black 6.9, Asian-Pac-Islander 6.3, White 5.4. Every non-White group exceeds White.

**4. What filtering removed.** The extraction condition is stated in the source documentation: ((AAGE\>16) && (AGI\>100) && (AFNLWGT\>1) && (HRSWK\>0)). HRSWK\>0 excludes everyone who worked zero hours, which removes the unemployed, retirees, students and people unable to work. AGI\>100 excludes the lowest-income records. A dataset built to predict income excluded people with no job and people with almost no income. The 33 percent female figure is a direct consequence: in 1994 far more women than men were outside paid employment.


### Section 5. Governance review


### Licence, as stated

**Kaggle licence field:** "CC0: Public Domain". Creative Commons CC0 is a waiver, under which the applier "overtly, fully, permanently, irrevocably and unconditionally waives, abandons, and surrenders all of Affirmer's Copyright and Related Rights".

**Underlying position:** the data originates from the 1994 US Census Bureau Current Population Survey. Works of the US government are not subject to copyright protection under 17 U.S.C. 105. The CC0 tag is therefore consistent with the source rather than in conflict with it, which distinguishes this case from the Spotify dataset I rejected, where a CC0 tag had been applied to platform-sourced data the uploader did not own.


### Gaps I could not resolve

**1. Who applied the CC0 tag and on what authority.** The Kaggle page lists the UCI Machine Learning account as owner with Kaggle Team Bot as admin. The Authors field is blank, the Provenance fields (Sources, Collection Methodology, Citations) are all empty, and there is no DOI. The description carries the original UCI text, so the structured metadata is empty while the free text is detailed.

**2. Whether the 1994 CPS respondents' terms permit this redistribution.** CPS participation carries confidentiality protections under Title 13 of the US Code. Whether an extract released for machine learning research sits inside those protections is a question I identified and could not answer from the available pages.

**3. Retention.** No retention policy is stated anywhere. Expected update frequency is "Not specified" and the file has not been touched in 10 years. There is no stated end of life and no stated custodian.

**What I would escalate and to whom.** Gap 2 to institutional counsel or an IRB, since it is a legal and human-subjects question rather than a technical one. Gap 1 to the Kaggle dataset owner through the discussion tab, with the caveat that the equivalent approach on my rejected candidate went unanswered for three years. Nothing here is legal advice and I am not attempting to resolve either question.


### Section 6. Responsible data practice


### Consent

CPS respondents answered a government survey about their employment and income. They were not asked whether their records could be extracted, posted to a commercial platform, and used to train machine learning models, because in 1994 that use did not exist. Nothing in the Kaggle page, the UCI documentation or the original paper addresses consent for this use.

Withdrawal is impossible in practice and not merely difficult. There is no identifier column, no household key and no record number, so no individual could locate their own row even if they wanted it removed. The same de-identification that protects them removes any mechanism for them to act. 129,000 downloads have already occurred.


### Bias

Covered with counts in Section 4. The decisive point is that the main imbalance was manufactured, not sampled. The file is 33 percent female because someone chose to keep only people who worked more than zero hours, and in 1994 that removed women at a far higher rate than men. A model trained here learns that being female predicts earning under \$50K, because in this data it does, and it cannot distinguish "women were paid less in 1994" from "women earn less".


### Privacy

**What identifying information exists:** no direct identifiers. No names, addresses, SSNs or record numbers. The file carries age, sex, race, education, marital status, relationship, occupation, workclass, hours per week, native country and income band.

**What I removed:** nothing. I deliberately produce no modified file, for the reasons in Section 3.

**What could still be recombined:** this is the live risk. The combination of age, sex, race, native country, education and occupation is a quasi-identifier. A 90-year-old Amer-Indian-Eskimo woman with a doctorate working 20 hours a week is likely unique in the 1994 CPS, and there are only 311 Amer-Indian-Eskimo records in the file. Census top-coding at age 90 and capital.gain 99,999 exists precisely to blunt this, which is evidence that the Census Bureau considered re-identification a real risk in 1994. Whether that protection still holds against 2026 linkage methods and auxiliary datasets is a question I cannot answer and would escalate.


### Stakeholder impact

**People whose records are in the file.** Roughly 32,561 individuals, now in their fifties to nineties or deceased. They were not asked, cannot withdraw, and their records continue to be downloaded. Their 1994 earnings are being used to shape systems affecting people who were not born then.

**Job applicants and employees subject to screening or pay-setting tools.** If a tool was validated as fair against this benchmark, its fairness claim rests on a file that is 33 percent female by construction and in which every non-White group carries higher missingness. Women and minority applicants are the people who absorb the error.

**Students, including me.** Adult Census is a teaching standard. Learning fairness methods on a file whose own bias is undocumented in the materials that use it teaches the technique and omits the judgment. I used this dataset for two assignments before I knew about the HRSWK\>0 filter.

**Downstream model builders.** 7 users publicly report LLM fine-tuning on this file. A 1994 labour-market snapshot inside a 2026 model is drift at a scale nobody is tracking, and the file's Kaggle page carries no warning of any kind.


### The pilot

**What it tests.** The Lab 05 audit established that missingness is uneven across groups. From that I claimed that dropping incomplete rows, the standard first cleaning step, would make the dataset measurably less representative. That was a claim, not a measurement. The pilot measures it.

**Method.** Load the full file with na_values="?", record group shares, apply dropna(), record group shares again, compare. Then measure the removal rate per group directly.


### Result 1: representation before and after

| Measure        | Before cleaning | After dropna() | Change      |
|--------------------|---------------------|--------------------|-----------------|
| Rows               | 32,561              | 30,162             | -2,399 (-7.37%) |
| Female             | 33.08%              | 32.43%             | -0.65           |
| White              | 85.43%              | 85.98%             | +0.55           |
| Black              | 9.59%               | 9.34%              | -0.25           |
| Asian-Pac-Islander | 3.19%               | 2.97%              | -0.22           |
| Amer-Indian-Eskimo | 0.96%               | 0.95%              | -0.01           |
| Other              | 0.83%               | 0.77%              | -0.06           |

Direction confirmed. Every non-White group fell, White rose, female fell. Six categories, all moving as predicted. But the magnitudes are under one percentage point, which is smaller than the claim implied.


### Result 2: removal rate by group

| Group          | Rows removed (%) | Relative to White (6.77%) |
|--------------------|----------------------|-------------------------------|
| Other              | 14.76                | 2.18x                         |
| Asian-Pac-Islander | 13.86                | 2.05x                         |
| Black              | 9.83                 | 1.45x                         |
| Amer-Indian-Eskimo | 8.04                 | 1.19x                         |
| White              | 6.77                 | 1.00x                         |
| Female             | 9.18                 | 1.42x vs Male                 |
| Male               | 6.47                 |                               |


### What the pilot actually found

**The claim was directionally right and measured the wrong quantity.** Removal rates differ by more than a factor of two. Other and Asian-Pac-Islander lose more than twice the share of rows that White loses, and women lose 42 percent more than men. But overall composition barely moves, because the groups removed fastest are the smallest. Removing 14.76 percent of 271 Other records deletes about 40 people and shifts the percentage by 0.06. Removing 6.77 percent of 27,816 White records deletes about 1,880 people and shifts it by 0.55 the other way.

**The finding, stated properly.** Aggregate representation statistics hide uneven harm. A curator checking only before-and-after percentages would conclude that cleaning this file is nearly harmless. The removal rate shows it is removing some groups at twice the rate of others. The right metric for this question is per-group removal rate, not composition shift, and I chose the wrong one in my original claim.

**What surprised me.** I expected a visible representation collapse and got a consistent drift of under a point. The real effect was hiding in a number I had not thought to compute.


### What failed and what the pilot cannot tell me

My Lab 05 claim overstated the effect because it measured composition rather than removal rate. I am reporting that rather than restating the claim as though it held.

pandas raised DeprecationWarnings on the groupby().apply() calls in the removal-rate cells. The results are unaffected but the code will need include_groups=False in a future version.

The pilot cannot tell me whether these removals change model behaviour, since no model was trained. It cannot tell me why native-country is missing more often for some groups, though the pattern suggests it correlates with being born outside the US. And it tests one cleaning strategy only; imputation and group-aware handling were not compared.


### Scope deliberately excluded

No model trained. No imputation tested. No comparison of alternative cleaning strategies. No work on the 2024 or other versions of the dataset. One cleaning decision, one dataset, measured properly. These exclusions are stated rather than hidden, and each is a candidate for the final project.
