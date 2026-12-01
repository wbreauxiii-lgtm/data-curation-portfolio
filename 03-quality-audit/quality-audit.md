# Willie Breaux

ITAI 3375, Lab 05: Run a Full Quality Audit

September 25, 2026


### The dataset

**Source:** Adult Census Income, Kaggle, published by the UCI Machine Learning account 10 years ago under CC0. Extracted from the 1994 US Census Bureau Current Population Survey by Ronny Kohavi and Barry Becker at Silicon Graphics.

**Purpose:** predicting whether a person earns more than \$50,000 a year.

**Scope audited:** 32,561 rows, 15 columns via notebook profiling, plus 50 rows read by hand.

**Extraction filter:** ((AAGE\>16) && (AGI\>100) && (AFNLWGT\>1) && (HRSWK\>0)). HRSWK\>0 drops anyone who worked zero hours. This drives the representativeness and equity findings below.


### The seven dimensions

*The notebook covers six of the seven dimensions from the module. It does not cover Accuracy. It adds Traceability, which is not one of the seven. I have added an Accuracy section below so all seven are here.*


## 1. Completeness

**Scan result:** no missing values. Incorrect. Missing data is stored as ?, not blank, so isna() reads it as an ordinary string. Reloading with na_values="?" exposes gaps in workclass, occupation and native.country. 4 of 50 hand-read rows carried them.

**Most consequential:** occupation. The dataset exists to predict income and occupation is among the strongest income predictors. These rows are not missing at random, as equity check 3 shows.

*\[PASTE IMAGE HERE: Step 3 missing-values chart, run after reloading with na_values\]*

*Figure 1. Percent missing by column once ? is read as a null. The first scan on this same file reported nothing.*


## 2. Uniqueness

**Duplicates:** 24 exact duplicate rows, 0.07 percent.

**Larger finding:** no identifier column exists. No person ID, household number or record number in 15 columns, so the 24 duplicates cannot be classified as two people sharing every value or one person entered twice. Verified by listing distinct-value counts per column; the highest is fnlwgt at 21,648, and fnlwgt is a sampling weight, not an ID.


## 3. Validity

**Top-coded values:** capital.gain max 99,999 against a mean of 1,077 with most records at zero; hours.per.week max exactly 99; age max exactly 90 with 47 records in the top band. These are placeholders meaning "at or above the cap," not measurements.

**Cause:** Census Bureau disclosure limits, not entry errors. Extreme values are cut off so unusual individuals cannot be identified. The cap lands on the highest earners, which is the group this dataset exists to predict.


## 4. Consistency

No problems found. Every text column returns the same distinct-value count as stored and after normalising case and whitespace, so nothing is recorded two ways. Expected, since the data came from a census extraction with fixed categories rather than free typing.


## 5. Representativeness

**Sex:** 21,790 male (66.9 percent), 10,771 female (33.1 percent) against roughly 51 percent female in the 1994 population.

**Race:** White 27,816 (85.4 percent), Black 3,124 (9.6), Asian-Pac-Islander 1,039 (3.2), Amer-Indian-Eskimo 311 (1.0), Other 271 (0.8).

**Cause of the sex gap:** the HRSWK\>0 filter. In 1994 far more women than men were outside paid employment, so the filter removed women at a higher rate. The imbalance was built in at extraction.

*\[PASTE IMAGE HERE: Step 7 bar chart, Representation by sex\]*

*Figure 2. Records by sex. 21,790 male against 10,771 female, in a population that was roughly half female.*


## 6. Timeliness

**Age:** 32 years. Collected 1994, uploaded to Kaggle 10 years ago. Temporal Coverage Start and End are both blank in the metadata, so only the description text identifies the collection year.

**Fitness:** expired long ago. \$50,000 was a high income in 1994 and is close to average now, so the threshold the dataset is built around no longer means the same thing. Still downloaded roughly 1,595 times a month, 129,000 total, with 7 users reporting LLM fine-tuning use.


## 7. Accuracy

Unverifiable, and that is the finding. Accuracy requires comparing a record against the source it came from. No identifier and no link back exist, so the dataset traces to the 1994 CPS but no individual row traces to any individual person. The notebook provides no step for this dimension.


### What I read by hand

**Sample:** 50 records selected at random with a fixed seed, reproducible.

**Result:** 4 of 50 had problems, 8 percent, all ? values. Three had workclass and occupation missing together, never one alone, with hours per week of 40, 20 and 50. These were working people who did not answer the question; one earns over \$50K with no recorded workclass or occupation.

**Checks that passed:** education matched education.num in all 50 rows. No top-coded values appeared, meaning they are rare enough to miss at this sample size. Sampling shows a problem exists; it cannot prove one does not.


### The four equity checks


## 1. Who is in the data

Sex: 66.9 percent male, 33.1 percent female. Race: White 85.4, Black 9.6, Asian-Pac-Islander 3.2, Amer-Indian-Eskimo 1.0, Other 0.8. native.country has 42 values, overwhelmingly United-States.


## 2. Who is thin or absent

**Thin:** Amer-Indian-Eskimo 311 rows and Other 271 rows, each under 1 percent, too few to support reliable performance. Women are the largest thin group at a third of the file.

**Absent entirely:** anyone not working in 1994, removed by the HRSWK\>0 filter. Covers the unemployed, retirees, students and people unable to work. Significant for a dataset about income.


## 3. Is quality even across groups

**No.**

**Missing occupation by sex:** Female 7.8 percent, Male 4.6 percent.

**By race:** Other 8.5, Amer-Indian-Eskimo 8.0, Black 6.9, Asian-Pac-Islander 6.3, White 5.4.

*\[PASTE IMAGE HERE: missing occupation by race chart\]*

*Figure 3. Percent missing occupation by race. Every non-White group sits above White, and the two smallest groups carry the highest rates.*

**Consequence:** women are missing occupation at nearly 70 percent the higher rate, and every non-White group exceeds White. Dropping incomplete rows is the standard first cleaning step, so it removes women and every minority group faster than white men. The file becomes less representative each time it is cleaned. The two thinnest groups also carry the highest missing rates.


## 4. What did filtering remove

**Filter:** ((AAGE\>16) && (AGI\>100) && (AFNLWGT\>1) && (HRSWK\>0)), stated in the source documentation.

**Removed:** HRSWK\>0 excludes everyone who worked zero hours. AGI\>100 excludes everyone under \$100 adjusted gross income. A dataset built to predict income therefore excluded people with no job and people with almost no income.

**Assessment:** the clearest case of a cleaning decision creating a bias. Nobody set out to under-represent women; someone decided to keep only working people.

**Downstream effect:** a model trained here treats being female as a predictor of earning under \$50K, because in this data it is. Not because women produce less, but because women were paid less in 1994 and the file contains only women who were working. The model cannot separate those. It would also run on a 32-year-old labor market, which is drift.


### Remediation plan

Ranked by how much damage each one would cause, not by how easy it is to fix.

| Problem                                                                                | How bad | The fix                                                                                                          | Who does it         | Effort                            |
|--------------------------------------------------------------------------------------------|-------------|----------------------------------------------------------------------------------------------------------------------|-------------------------|---------------------------------------|
| Data is from 1994, 32 years old                                                            | Critical    | Cannot be fixed. Document the age and restrict use to teaching and practice only                                     | Curator                 | 1 hour to document                    |
| 33.1% female against about 51% of the population, caused by the HRSWK\>0 extraction filter | Critical    | Cannot add back the removed records. Reweight female records, or re-extract from the original CPS without the filter | Data engineer           | Days to reweight, weeks to re-extract |
| Top-coded values: capital.gain 99999, hours.per.week 99, age 90                            | High        | Flag these as censored rather than real numbers so models treat them separately                                      | Data engineer           | 1 day                                 |
| No identifier column, no way to trace a row                                                | Medium      | Cannot be fixed, the identifiers were removed before release. Document that rows cannot be traced                    | Curator                 | 1 hour to document                    |
| Missing data stored as "?" so scans report zero missing                                    | Medium      | Load with na_values="?" so the gaps actually show up                                                                 | Anyone loading the file | 1 line of code                        |


### What I would leave alone, and why

**The 24 duplicate rows.** 0.07 percent of the file, and with no ID column they cannot be classified as real duplicates or distinct people. Deleting them risks removing real records to solve a problem that may not exist. Document and leave.

**fnlwgt.** Not broken. It is a census sampling weight and correct for what it is. The risk is misuse as a per-person feature, which is a documentation problem rather than a data problem. Document rather than delete a column with legitimate use.


### What I audited and what I could not check

**Audited:** 32,561 rows and 15 columns via notebook profiling, plus 50 rows read by hand. I did not read all 32,561 rows.

**Could not check:** whether the 24 duplicates are real, no identifier; whether any value is accurate against the source record, no traceability; Accuracy as a dimension, same reason.

**What went wrong:** the first completeness scan reported zero missing values, which sent me the wrong direction until I noticed the ? characters in the preview. I also re-ran the original load cell partway through, which restored the ? values, so some checks ran on uncorrected data until I reloaded.

**Materials gap:** the notebook does not cover Accuracy, one of the seven dimensions. It covers Completeness, Uniqueness, Validity, Consistency, Representation and Timeliness, plus Traceability, which is not one of the seven. I added Accuracy myself.
