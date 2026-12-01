# Willie Breaux

ITAI 3375, Final Project Blueprint

Author: Willie Breaux Collaborator: Claude (Anthropic)

11 November 2026 Individual project


## 1. The dataset and how I will obtain it

**Dataset:** Adult, also listed as Census Income, from the UCI Machine Learning Repository (dataset 2 and dataset 20 are the same data under two names). 48,842 instances, 14 features plus the income label, distributed as adult.data (32,561 rows) and adult.test (16,281 rows).

**How I obtain it:** direct download from UCI. I already hold the 32,561-row half, which I have worked with all term through a Kaggle mirror. For this project I will take both halves from UCI so the collection is complete and sourced from the upstream distribution rather than a mirror.

**Why both halves:** I am defining my own evaluation splits, so the original split is not binding. Using all 48,842 rows raises Amer-Indian-Eskimo from 311 records to roughly 470 and Other from 271 to roughly 406. That does not fix those groups, but leaving half the data unused while complaining about small groups would be hard to defend.


## 2. Why this dataset, with the five checks applied

| Check   | What I found                                                                                                                                                                                                                                                                                                                                                                                                               | Verdict                                                                                          |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| License     | UCI distributes it under CC BY 4.0, requiring attribution. The Kaggle mirror I used all term carries CC0, requiring nothing, with blank Provenance fields and no recorded author for the dedication. A user trusting the Kaggle terms would be out of compliance upstream. The 1994 CPS records are a US government work, but the field selection, filter and derived income band are Becker's, and that is what CC BY covers. | Usable, with a correction. I will source from UCI rather than Kaggle and attribute under CC BY 4.0.  |
| Provenance  | Documented, and better than most public datasets. UCI states the extraction verbatim: ((AAGE\>16) && (AGI\>100) && (AFNLWGT\>1) && (HRSWK\>0)). Creators Barry Becker (Silicon Graphics) and Ronny Kohavi, donated 30 April 1996, extracted from the 1994 Census database.                                                                                                                                                     | Strong. The filter is also the source of the main defect, which is useful rather than disqualifying. |
| Quality     | Measured. 4,262 values stored as the string "?", which standard profiling reports as zero missing. Occupation missing at 7.8 percent for women against 4.6 percent for men, and above the White rate for every non-White group. Top-coded at age 90, hours 99, capital gain 99,999.                                                                                                                                            | Defective in known, documented ways. That is the point.                                              |
| Coverage    | In the 32,561-row half: White 27,816, Black 3,124, Asian-Pac-Islander 1,039, Amer-Indian-Eskimo 311, Other 271. 33.1 percent female against roughly 51 percent of the 1994 population, caused by the HRSWK\>0 clause rather than by sampling.                                                                                                                                                                                  | Uneven, and the unevenness is the subject of the project.                                            |
| Maintenance | None. Static since 1996. No maintainer, no update schedule, no defect reporting channel, no mechanism to notify anyone who already downloaded it.                                                                                                                                                                                                                                                                              | Zero. This is the gap the deliverable is built to address.                                           |

**The reason I chose it:** not because it is clean. Because I have already found what is wrong with it, and because those defects are invisible to anyone who downloads the file. It is one of the most heavily used benchmarks for fairness work, and it cannot support the per-group claims people make with it. That gap is the project.


## 3. What my curated dataset will let someone answer

A user picks this up to decide whether a fairness evaluation they are planning is supportable by this data. Four questions, and the structure follows them rather than following the source layout:

| Artifact                                                                                                   | What question it answers                                              |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| adult_base.csv, with missing values encoded as null rather than "?", fields typed, and a row identifier added  | Which defects must be handled before use, and where are they              |
| group_power.csv, one row per group and bounded intersection, carrying n and the achievable precision at that n | Can a per-group claim be made about this group, and how precise can it be |
| splits/, defined evaluation splits with per-group counts in each                                               | Does my evaluation silently omit a group                                  |
| defects.csv, machine-readable defect register: field, defect, evidence, effect                                 | What is wrong with this data and how do I know                            |

**The design idea in one sentence:** the limits of this dataset currently exist only in prose, in documents nobody reads, so I am building a release where the limits travel with the data in a form a program can check.


## 4. Lifecycle workflow and tool categories

**Workflow:** acquire from UCI and record the license and a file checksum; profile and encode missing values; measure coverage per group and bounded intersection; compute achievable precision at each group size; generate stratified splits and record per-group counts; emit the defect register; validate; document.

**Tool categories and what I expect to use in each:** dataframes and profiling (pandas), statistical computation for the precision intervals (numpy and scipy), splitting (scikit-learn), notebook environment for a runnable record (Jupyter), and version control for the release (Git and GitHub). All free and all inside one notebook session, as the assignment requires.

**Traceability:** every output row carries a row identifier that maps back to its source row, so the requirement that every output record traces to its source is satisfied structurally rather than by assertion.


## 5. Known risks

**Licensing, medium and already partly resolved:** the CC BY against CC0 conflict above, mitigated by sourcing from UCI and attributing. Residual and unresolved: whether Title 13 confidentiality covering 1994 CPS respondents reaches a research extract. I identified that during my asset assessment, still cannot answer it, and it is recorded in my governance plan with an escalation route rather than guessed at.

**Access, low:** the file is public, I already hold half of it, and UCI is a stable institutional host. This is the risk the assignment warns about most and it is the one I have least of.

**Correctness, high and this is the real risk:** the precision calculation is the novel part and the part most likely to be wrong. An interval computed on a wrong assumption produces a release that is confidently misleading, which is worse than no release. I will validate it by simulation against known group sizes before shipping.

**Scope, medium:** the power index could expand without limit across intersections. Bounded explicitly in section 6.

**Time, medium:** 14 working days before the Thanksgiving week, with four other deliverables due in the same window. The fallback in section 7 exists for this.


## 6. What I am deliberately excluding

**Synthetic augmentation.** Tested earlier this term. Generating 5,427 synthetic records to fill the thin-group gap changed per-group recall by 0.0000 for both target groups and cost 2.85 points of overall recall. It failed, and the write up reports that rather than hiding it.

**Correcting the sex imbalance.** It cannot be corrected. Reweighting 33.1 percent toward 51 percent does not add the people HRSWK\>0 removed, it makes the ones who remain count for more. Documented, not fixed.

**Intersections below 30 records.** The power index will state that such a cell exists and is too small to support a claim, rather than report a precision figure for it. Reporting a number there would be the exact error the project exists to prevent.

**Quantified re-identification risk.** My governance plan records that quasi-identifiers exist and that no formal attempt has been run. Doing it properly needs auxiliary 1994 data and is out of scope. It stays an open item.

**Model building.** This is a dataset project. Any model I train exists only to validate the data, not as a deliverable.


## 7. Fallback if the first choice fails

**The most likely failure:** not the dataset falling through, since I hold it. It is the precision calculation failing validation in the time available.

**The fallback:** ship the base table, defect register and splits without the power index, documenting it as attempted and not completed with what went wrong. The package still answers three of the four questions. It loses its most distinctive piece, which is a real cost I would rather state now than discover on 1 December.

**What would make me abandon the dataset entirely:** nothing I can foresee. It is public, in hand, and the discovery work is done. An adverse answer on Title 13 would change what I may publish, not whether I can build it.
