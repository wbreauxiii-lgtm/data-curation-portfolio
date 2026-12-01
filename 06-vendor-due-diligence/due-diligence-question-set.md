# Dataset Due Diligence Question Set

**Use before adopting any dataset you did not build.**

Work top to bottom. Any question you cannot answer is a risk you are accepting whether or not you have noticed it. Write the unanswered ones down; that list is the deliverable, not this checklist.

Compiled from the dataset assessments, quality audits and governance work in this repository. The failures that produced each question are noted where they are instructive.

---

## 1. May we use it?

- [ ] What licence applies, **at the original source** rather than at the mirror you downloaded from?
- [ ] Do the source and the mirror agree? *They often do not. One dataset in this repository carries CC BY 4.0 upstream and CC0 on its most popular mirror. Anyone relying on the mirror does not attribute, and is out of compliance without knowing it.*
- [ ] Who applied that licence, and on what authority? Is there a record?
- [ ] Does the licence permit **your specific use**? Commercial use, model training and redistribution are each separate permissions.
- [ ] If the data was scraped, what did the source site's terms of service say **at the time of collection**? *Check this before you design the pipeline, not after. It is the cheapest check available and the one most often done last.*
- [ ] Did the people in the data consent to this use? If the data predates the use, they could not have.

## 2. Where is it from?

- [ ] Can you trace it to a primary source, or does the trail stop at an uploader?
- [ ] Who collected it, when, and for what original purpose?
- [ ] Is the **selection rule** documented? What was filtered out before you received it?
- [ ] *Ask this one specifically:* does any filter correlate with a protected attribute? *One dataset here is a third female because of a single clause excluding anyone reporting zero hours worked. The clause is documented. Almost nobody reads it.*
- [ ] Are there multiple versions in circulation? Which one do you have? Do you have all of it? *Verify your row count against the source documentation. Mirrors sometimes host only part of a dataset.*
- [ ] Record a checksum of exactly what you downloaded.

## 3. Is it any good?

- [ ] How are missing values encoded? *Check the raw bytes, not the profiling report. A `?`, `N/A`, `-1`, `999` or empty string is counted as data by most tools, which then report zero missing.*
- [ ] Does your missing-value count from the raw file match what your loader reports? If not, your encoding is wrong.
- [ ] Is missingness **evenly distributed across groups**? If not, dropping incomplete rows changes who the dataset is about.
- [ ] Which fields are top-coded or capped? Maxima that are suspiciously round are usually disclosure controls, not real values.
- [ ] Are there duplicates, and is duplication even across groups?
- [ ] How old is it, and has the world it describes changed since?

## 4. Who is covered?

- [ ] What are the group counts, for every group you intend to report on?
- [ ] **How many records support the metric you will actually compute?** *This is the question nobody asks. Recall is computed only from positive cases in the evaluation split. A group with 2,308 records can easily have 33 usable cases, which supports no claim tighter than plus or minus 16 points.*
- [ ] What margin of error does each group's count imply? Compute it before you run the analysis, not after.
- [ ] Which groups are too thin to report on at all? Decide the threshold in advance and write it down.
- [ ] Does your train/test split preserve group representation, or can a small group land almost entirely on one side?
- [ ] Is the population composition a property of the world or an artefact of the collection?

## 5. Is it contaminated?

- [ ] Could this data appear in the training set of a model you intend to evaluate with it?
- [ ] Is any of it synthetic or machine-generated, and is that labelled?
- [ ] Has it been through another pipeline before reaching you, and what did that pipeline change?
- [ ] Does it contain anything that should not be redistributed?

## 6. Can anyone identify a person in it?

- [ ] Removing names is not anonymisation. What **combinations** of fields could single someone out?
- [ ] What is the smallest group, and could a rare combination of attributes within it be unique?
- [ ] Did the original publisher apply disclosure controls? *If they capped extreme values, they judged the re-identification risk real. Take that as evidence rather than reassurance.*
- [ ] If a subject asked to see or delete their record, could you find it? If there is no identifier, the answer is no, and that is worth stating.

## 7. Who maintains it?

- [ ] Is there a named maintainer, or is it abandoned?
- [ ] When was it last updated? Is there a schedule?
- [ ] **How would you find out if a defect were discovered?** For most public datasets there is no mechanism, and no way to notify people who already downloaded it.
- [ ] If you find a defect, who do you tell?
- [ ] If this dataset disappeared tomorrow, do you have what you need to reproduce your work?

---

## Before you sign off

Three questions that decide whether the work above was worth doing.

1. **What is this dataset not suitable for?** Name at least two things specifically. If you cannot, you have not finished the assessment.
2. **What could not be determined?** List it with where you looked. A documented gap is a managed risk; an undocumented one is a surprise waiting.
3. **What would change this decision?** If you are adopting it conditionally, say what evidence would reverse that.

---

## On declining

An assessment that ends in "do not adopt" is a successful assessment. One audit in this repository ended that way, not because the data was poor but because the licensing position could not be established with enough confidence to carry the intended use.

"Probably fine" is not a basis for putting something into a pipeline other people will rely on.
