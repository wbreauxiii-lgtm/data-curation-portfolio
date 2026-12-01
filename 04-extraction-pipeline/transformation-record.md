# Willie Breaux

ITAI 3375, Lab 06: Build a Small Extraction Pipeline

Transformation record

Author: Willie Breaux Collaborator: Claude (Anthropic)


### Source and permission

**Source:** 14 federal job postings copied from USAJOBS as plain .txt files.

**Why not a commercial job board:** I checked Indeed first. Its terms prohibit users from crawling, scraping, extracting data from, reproducing, duplicating or copying any part of the site, and separately prohibit accessing the site for the development, training or fine-tuning of any machine learning model or AI system. Neither clause is limited to automated access. I did not use it.

**USAJOBS:** its terms and conditions page covers authorized system access and monitoring only and says nothing about content reuse. Federal job announcements are works of the US government and are not subject to copyright under 17 U.S.C. 105, which is consistent with the absence of a copying clause. I could not locate a separate content-use policy, so I am relying on the statutory position rather than an explicit grant.

**What I am submitting:** the extracted CSV, the notebook and this record. I am not redistributing the source postings.


## 1. What went in

**Files:** 14 .txt files, all UTF-8, all readable. Sizes range from 6,127 to 23,139 bytes, roughly a fourfold spread for the same document type. The variation is boilerplate about benefits, veterans' preference and required documents, not job content.

**Condition:** consistent in structure, inconsistent in content. Every posting opens with the job title on line 1 and the department on line 2, then a labelled Overview block using the same field names. What sits inside those fields varies: 12 postings give an annual salary and 2 give an hourly rate; most give a city and state but one is remote with no city and one lists 21 overseas locations across six countries; pay grades span GS, WG, NF, VM, VN, ND, GP, ES, FV and SV.

**Collection error:** I misnumbered a file while collecting, leaving a gap at posting_05 and making me believe I had 15 files. The Step 2 inventory caught it. The real count is 14. This is the argument for inventorying before extracting, demonstrated on my own work.


## 2. The schema decision

Three questions the output is meant to answer:

1\. What do these federal roles pay, and does pay differ by grade?

2\. Which agencies are hiring and for what kinds of work?

3\. Where are these jobs located, including remote and overseas?

**Fields chosen:** job_title, organization, location, pay, pay_grade, plus source_file carried automatically.

**Change from the provided schema:** the notebook ships with a skills field extracted by searching for the word "Requires". No USAJOBS posting in my set contains that word, so that field would have returned null on all 14 rows. I replaced it with pay_grade, which appears in every posting under a labelled heading and is the field federal hiring actually runs on.


## 3. Normalization rules applied

The notebook provides no normalization step. The pay_grade pattern took four versions before it worked, and each failure is worth recording because the first version looked successful.

**Version 1:** \[A-Z\]{2}\s\*\d+ . Captured 12 of 14. Returned null for posting_04 and posting_06. The rule assumed every federal pay grade ends in a number. FAA uses FV F - J and TSA uses SV D, both letter bands. Two agencies were silently dropped and nothing in the output said so.

**Version 2:** widened to accept letters after the scale code. Captured 14 of 14, but \s matched newlines, so every value ran onto the next line and picked up a stray P from "Promotion potential". All 14 values were contaminated.

**Version 3:** restricted whitespace to literal spaces. Returned null on all 14. Overcorrected.

**Version 4, used:** kept the greedy version 2 match and trimmed it in code to the first line only. Captured all 14 cleanly, numeric and letter grades both.

**Rule recorded:** pay_grade is the first line following the "Pay scale & grade" heading, trimmed of whitespace. No other field was normalized. job_title and organization are taken as lines 1 and 2 verbatim, which is why two titles carry embedded grade codes.


## 4. What came out

**Output:** 14 rows, 6 columns, saved as curated_output.csv. Every row carries source_file, so every value can be checked against the document it came from.

**Measured accuracy:** 66 of 70 field values correct, 94 percent. Measured by opening all 14 source files and comparing each extracted value against the original text. This is a full check rather than a sample, since 14 files is small enough to read completely.

| Field    | Correct       | What went wrong                                                                    | Rate         |
|--------------|-------------------|----------------------------------------------------------------------------------------|------------------|
| source_file  | 14 of 14          | Nothing. Every row traces to its source file.                                          | 100%             |
| job_title    | 14 of 14 captured | 2 contaminated: "(Title 32)" and "NF-1" embedded in the title. Captured but not clean. | 100% / 86% clean |
| organization | 14 of 14          | Nothing.                                                                               | 100%             |
| location     | 10 of 14          | 1 null (remote posting), 3 wrong (see below).                                          | 71%              |
| pay          | 14 of 14 captured | 12 annual and 2 hourly share one column with no unit field.                            | 100%             |
| pay_grade    | 14 of 14          | Required four regex versions. See normalization rules.                                 | 100%             |


## 5. What failed

**The headline:** the pipeline reported "Extracted: 14 of 14 files. Failed: 0." That line is true and misleading. Zero exceptions were raised because no file was malformed. The failures are in the values, not the files, and the failure counter cannot see them.

**Location, 4 of 14 wrong:** posting_01 returned null, because the posting says "Anywhere in the U.S. (remote job)" and the pattern requires City, ST. posting_03 returned a sentence fragment, "Texas Air National Guard located in San Antoni...". posting_04 returned "FAA Airway Transportation Systems Specialist, FV", a job title fragment that happened to end in two capitals. posting_07 returned "CTAP, IC", a fragment of "Interagency Career Transition Assistance Plan" from the eligibility boilerplate; the real posting lists 21 locations across six countries.

**Why that last one is the worst:** a null tells you something is missing. "CTAP, IC" sits in the CSV looking like a place. Anyone querying by location gets a wrong answer with no indication it is wrong.

**Pay units:** 2 hourly rates and 12 annual salaries occupy the same column. \$15 and \$350,000 are not comparable figures and nothing in the data distinguishes them. The regex captures "per year" and "per hour" inside the string, so the information survives, but it is not in a queryable field.

**Job title contamination:** posting_03 carries "(Title 32)" and posting_15 carries "NF-1" inside the title, because the rule takes line 1 verbatim. The NF-1 duplicates the pay_grade field.

**Pay range meaning:** posting_14 shows \$36,950 - \$98,530 for a GS 4 student trainee, a far wider range than any other GS posting. The upper figure is most likely promotion potential rather than starting pay. The extraction captures ranges without capturing what a range means, so this value is not comparable to the others.


## 6. What the schema discards

The fields I chose keep what a job is and what it pays, and discard everything that determines whether a person can actually get it.

**Closing date.** Every posting carries an open and close date; one in my set runs 09/30/2026 to 10/12/2026, a two-week window. My schema keeps no dates, so the CSV presents 14 jobs as if all are currently open. Some have closed.

**Who the job is open to.** Postings state this explicitly and it varies: "The public", "Federal employees - Competitive service", "Internal to an agency". posting_12 is restricted to current employees of the hiring agency. My CSV shows it identically to every other row.

**Qualifications.** Every posting states required experience, education and licensure. The radiologist posting requires a medical degree, a full unrestricted licence and completed residency. None of it survives extraction, so the CSV cannot answer whether a reader is eligible.


## 7. Who could be misrecorded

**Group:** non-citizens. Most of these postings state citizenship requirements explicitly, and several specify that non-citizens may only be appointed when it is not possible to recruit qualified citizens. My schema has no eligibility field, so every row looks equally open. A non-citizen using this output would have no way to tell which jobs they can realistically apply for.

**Complication:** eligibility is not binary. The overseas posting is open to family members of overseas federal employees, a narrower category than citizenship, which is an argument for capturing the field rather than inferring it.

**What I would change:** add an eligibility field capturing the "This job is open to" block, which appears in every posting and already states this in plain language.


## 8. What I would fix first

**Location.** It is the only field that produces values that are actively wrong rather than merely absent, and the wrong values are indistinguishable from correct ones. I would anchor the pattern to the "Location" heading rather than searching the whole document for a City, ST shape, and add a separate field for remote and multi-location postings so those cases are recorded rather than lost.

**Second:** a pay_unit column, so hourly and annual figures stop sharing one column.

**Third:** the eligibility field from section 7.


### Status of this output

This is a draft dataset, not a finished one. It answers question 1 reasonably well: within the GS scale, pay rises with grade, from \$36,950 at GS 4 to \$121,785 at GS 13. It cannot answer question 3 reliably, because 4 of 14 location values are wrong or missing. Question 2 is answerable at the department level only, since the schema keeps the department but discards the sub-agency and office.
