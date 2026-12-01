# Willie Breaux

ITAI 3375, Final Project: Data Sheet

Author: Willie Breaux Collaborator: Claude (Anthropic)

1 December 2026

*Written for a stranger arriving with no context and no one to ask.*


### Dataset identification

| Field                | Value                                                                                                         |
|--------------------------|-------------------------------------------------------------------------------------------------------------------|
| Your name                | Willie Breaux                                                                                                     |
| Date                     | 1 December 2026                                                                                                   |
| Dataset name             | Adult Census Income, fairness-evaluation release v1.0. Derived from UCI "Adult" (also listed as "Census Income"). |
| Publisher                | Source: UCI Machine Learning Repository. This derived release: Willie Breaux, ITAI 3375.                          |
| Web address              | https://archive.ics.uci.edu/dataset/2/adult                                                                       |
| Version or date accessed | Source files accessed 30 November 2026. Source file checksums recorded in build_report.json.                      |


## 1. Motivation

**What task was it created for?** Predicting whether a person's annual income exceeds \$50,000 from census attributes. It was donated as a benchmark for classification algorithms, not for studying inequality.

**Who created it and who funded it?** Barry Becker (Silicon Graphics) extracted the records; Ronny Kohavi is listed as co-creator. Donated to UCI on 30 April 1996. The underlying data is the 1994 Current Population Survey, collected by the US Census Bureau and funded publicly. No funder is recorded for the extraction itself.

**What gap was it meant to fill?** In 1996 there were few realistically sized, mixed categorical and numeric datasets available for benchmarking classifiers. It filled that gap and has been used for thirty years since.

**Why this derived release exists.** Adult Census is now one of the most heavily used benchmarks for algorithmic fairness research. It is used to validate claims about how models treat demographic groups. It cannot support many of those claims, and nothing distributed with the file says so. This release makes the limits machine-readable so they travel with the data instead of living in prose nobody reads.


## 2. Composition

**What does one row represent?** One survey respondent from the 1994 Current Population Survey who met the extraction conditions.

**How many rows and how many fields?** 48,842 rows. The source has 14 attributes plus the income label. This release adds three provenance fields (row_id, source_file, source_line), giving 18 columns in adult_base.csv. The source ships as two files, adult.data (32,561 rows) and adult.test (16,281 rows); this release combines them, because the original split is a modelling convention rather than a property of the data and this release defines its own splits.

**What does each field mean?** age in years; workclass, employer type; fnlwgt, the Census sampling weight, which is a survey design artefact and not a property of the person; education and education_num, the same fact as a label and as a number; marital_status; occupation; relationship, position within the household; race and sex as recorded in 1994; capital_gain and capital_loss in 1994 dollars; hours_per_week; native_country; income, a two-class label above or at-or-below \$50,000.

**Does it contain data about people?** Yes. Demographic, employment and income data about roughly 48,842 US residents, who would now be in their fifties to nineties or deceased. There is no name, address or identifier. It is not anonymous. Age, sex, race, native country, education and occupation together form a quasi-identifier, and two race categories hold only 470 and 406 records, so rare combinations are close to unique. The Census Bureau's own top-coding is evidence it judged this risk real in 1994.

**What is missing, and is it random or patterned?** Patterned, which is the part that matters.

| Field      | Nulls | Share of rows | Pattern                                                                                            |
|----------------|-----------|-------------------|--------------------------------------------------------------------------------------------------------|
| occupation     | 2,809     | 5.75%             | Not random. 7.86% for women against 4.70% for men, and above the White rate for every non-White group. |
| workclass      | 2,799     | 5.73%             | Tracks occupation almost exactly; the two are missing together.                                        |
| native_country | 857       | 1.75%             | Not analysed by group.                                                                                 |


## 3. Collection

**How was it gathered, and by whom?** By the US Census Bureau through the Current Population Survey, a monthly household survey conducted by interview. Becker then extracted a subset.

**Over what time period?** 1994. The extract was donated in April 1996.

**Was anyone asked for consent?** Not for this use. CPS respondents answered a government survey under Title 13 confidentiality protections. Machine learning as a use did not exist in any form they could have consented to. Whether Title 13 protections extend to a research extract is a question I could not resolve; see the final section.

**What was left out of collection?** The extraction is documented verbatim by UCI as ((AAGE\>16) && (AGI\>100) && (AFNLWGT\>1) && (HRSWK\>0)). The last clause is the consequential one: it removes anyone reporting zero hours worked in the reference period, and in 1994 that fell disproportionately on women. That single clause is why this file is one third female.


## 4. Processing


### What was done before I received it

The four extraction filters above. Income was collapsed into a two-class label at \$50,000. Age was top-coded at 90 (55 rows), hours per week at 99 (137 rows) and capital gain at 99,999 (244 rows). Missing values were written as the character '?' rather than left empty.


### What I removed, and why

Nothing. I removed no rows and no fields. That is a deliberate choice: this release exists to make defects visible, and removing defective rows would hide the thing it is documenting. Specifically I did not apply dropna(), which would have removed 3,620 rows (7.41%) at rates ranging from 6.85% for White respondents to 14.22% for Asian-Pac-Islander respondents. That step is documented as defect D05 rather than performed.


### What I changed

Four things, all reversible from the source. The '?' character was encoded as a true null so profiling tools report it. The trailing period on income labels in adult.test, present on all 16,281 rows, was stripped; without this, concatenating the two halves yields four label classes instead of two. Leading whitespace was stripped from categorical values. A row_id plus source_file and source_line were added so every output row points at the physical line it came from.


### What I added

group_power.csv, stating for each group and intersection how many records exist, how many fall in the evaluation split, how many of those are positive, and the resulting precision. defects.csv, a machine-readable register of eight defects with the evidence for each. splits/, a stratified train and evaluation split with per-group counts.

**Is the raw version still available?** Yes, unchanged, at the UCI address above. Checksums of the exact files used are in build_report.json.

**What cannot be reversed?** Nothing I did. But the original extraction cannot be reversed by anyone: the people removed by HRSWK\>0 are not in the file and cannot be recovered from it.


## 5. Uses

**What has it already been used for?** Thirty years of classification benchmarking, and more recently as a standard testbed for algorithmic fairness methods. That second use is the one this release is concerned with.

**What is it well suited to?** Teaching data curation, which is how I used it. Benchmarking classification algorithms where the question is relative performance between methods rather than an absolute claim about people. Fairness work on the groups that have the records to support it: White, Black, Asian-Pac-Islander at the race level, and White and Black males at the intersection level. group_power.csv says which, rather than leaving it to the reader to guess.


### What would be unsafe or misleading?

| Not suitable for                                                                          | Why, specifically                                                                                                                                                                                                                                       |
|-----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Any claim about women in the 1994 population                                                  | The file is 33.15% female against roughly 51% of the population. The documented extraction requires HRSWK\>0, which excluded people reporting zero hours worked. This is a filter artefact, not sampling, and it cannot be corrected by reweighting.        |
| Per-group fairness claims about Other, Amer-Indian-Eskimo, or any female intersection of them | Other / Female has 3 positive cases in the evaluation split. A recall estimate there carries a half-width of at least 37 points, and my own coverage check shows the interval is unreliable at that count, so the true uncertainty is worse than 37 points. |
| Anything about income levels today                                                            | The data is from 1994. Dollar amounts, occupational categories and the income threshold are all over thirty years old.                                                                                                                                      |
| Tail or extreme-value analysis on age, hours, or capital gain                                 | Those fields are top-coded at 90, 99 and 99,999 respectively. The maxima are disclosure controls, not real values.                                                                                                                                          |
| Training a deployed decision system of any kind                                               | It is a teaching and benchmarking artefact built from thirty-year-old survey data about identifiable-in-combination individuals who never consented to this use.                                                                                            |

**Which groups does it represent badly?** Women, structurally, through the HRSWK\>0 filter. Amer-Indian-Eskimo (470 records) and Other (406 records) by volume. Every female intersection of a non-White group once you reach the counts that per-group metrics are actually computed from. 9 of the 17 groups and intersections assessed cannot support a recall claim at plus or minus 10 points.


## 6. Distribution and maintenance

**What licence applies?** UCI distributes the source under Creative Commons Attribution 4.0 (CC BY 4.0), which permits sharing and adaptation with attribution. A finding worth recording: the widely used Kaggle mirror carries CC0, which requires nothing, and its provenance fields are blank with no recorded author for that dedication. The two conflict. A user relying on the mirror's terms would not attribute and would be out of compliance upstream. I sourced from UCI and attribute accordingly. This derived release is offered under the same CC BY 4.0 terms.

**Who owns it and who do you contact?** The source is held by the UCI Machine Learning Repository; the creators are named above. The underlying survey data belongs to the US Census Bureau. For this derived release, contact me.

**Will it be updated?** The source will not. It has been static since 1996, with no maintainer, no update schedule and no defect reporting channel. That absence is the gap this release was built to address. This derived release is versioned (v1.0) and I would reissue it if a defect were found in my processing.

**What happens if an error is found?** In the source, nothing. There is no mechanism to correct it and no way to notify the thirty years of people who already downloaded it. For this release, the governance plan accompanying this project defines a defect disclosure procedure: contain, assess, notify every identified recipient, record.


### What I could not determine

**Whether Title 13 confidentiality reaches this extract.** CPS participation carries statutory confidentiality. Whether a research extract released in 1996 sits inside or outside those protections I could not establish. I looked at the UCI dataset page, the adult.names documentation and the Census Bureau's public material on CPS confidentiality. The governance plan escalates this to institutional counsel rather than guessing.

**Who applied the CC0 dedication on the Kaggle mirror, and on what authority.** The provenance fields on that page are blank. I could not find any record of who made that dedication. This is why I sourced from UCI instead.

**The actual re-identification risk.** I established that quasi-identifiers exist and that the Census Bureau applied disclosure controls. I ran no formal re-identification attempt, which would require auxiliary 1994 data I do not have. I will not claim the risk is low.

**Whether native_country missingness is patterned.** 857 rows are affected. I did not analyse it by group because the field is itself a group marker and the analysis would need care I did not have time for. Recorded rather than silently skipped.

**What the 1994 female labour force participation rate actually was.** I compared the file's 33.15% against 'roughly 51%' of the general population, which is a population share and not a labour force participation rate. The right comparison would be against 1994 BLS participation figures. The direction of the finding is not in doubt; the precise size of the gap is not established.
