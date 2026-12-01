# Reflections

Written honestly, because a portfolio claiming everything went well is a portfolio showing nothing was learned.

---

## The single biggest thing I got wrong

**I worked on half my dataset for most of the term without knowing it.**

The Adult Census dataset ships from its original source as two files, 32,561 rows and 16,281 rows, 48,842 in total. The popular download mirror I used hosts only the first file. I never checked the row count against the source documentation, so for about ten weeks every figure I produced was computed on 67% of the data while I described it as the whole thing.

When I finally pulled the original files, numbers changed:

- Missing values went from 4,262 to **6,465**
- More seriously, a finding reversed. I had measured that dropping incomplete rows removed the *smallest* racial group fastest, at 2.18 times the baseline rate, and I had concluded the effect tracked group size. On the full data the smallest group is barely affected and a **mid-sized** group is worst hit at 2.08 times. The effect does not track size at all.

The uncomfortable part is not the wrong number. It is that I had built an explanation on top of it and the explanation was persuasive. I had a mechanism, it was plausible, and it was wrong.

**What I do differently now:** before any analysis, reconcile what I have against what the source documentation says exists. It takes thirty seconds. I did not do it once this term until it cost me.

---

## Where I nearly shipped a confident wrong answer

**Three times, and in each case the tool reported success.**

**Synthetic data that did nothing.** I generated 5,427 synthetic records to improve representation for two thin groups, then measured per-group recall on real held-out data. It changed by exactly 0.0000. Not a small improvement. Zero.

I almost did not catch why. My first instinct was that the generator had memorised the training data, and my privacy test seemed to confirm it: a 10.5% exact-match rate. What made me look harder was an inconsistency in the arithmetic - the per-group figures summed to 21 against a headline of 570. Chasing that showed the headline was counting matches across groups that should not have been compared. I then ran a baseline on random data and found the chance collision rate was 22-27%. My "evidence of memorisation" was *below* random.

The generator was fine. The real answer was simpler and harder to accept: 190 real people cannot be made to carry 2,187 rows of information. Synthesis redistributes what is already there. It does not create information that was never collected.

**An 84% accuracy score on a degenerate model.** I nearly reported it. The model was predicting one class for almost everything and collecting credit for the class imbalance. I only found it because I checked how many positive predictions it had made at all.

**A pilot where a third of the items were silently truncated.** I built a review set by copying from a web viewer that cuts long fields with an ellipsis. Eleven of 25 items reached the reviewer incomplete, which produced 9 of the 17 disagreements I then spent time diagnosing as a guidelines problem. It was not a guidelines problem. It was a copy-paste problem.

**The pattern:** every one of these produced an output that looked like a result. None of them failed loudly. The skill that actually matters is not running the measurement. It is knowing what the measurement would look like if it were lying to you.

---

## What I found hardest

**Writing in my own voice about work I had done with help.**

I used Claude as a working collaborator throughout. The hard part was not the technical work. It was that early drafts came back sounding like someone with ten years in the field, and I had to keep pushing back until they sounded like a student who had just figured something out. I rewrote one document entirely because it referred to me in the third person and used planning vocabulary from our conversation that meant nothing to a reader.

The thing I had to learn is that a document with my name on it has to be defensible by me. If I could not explain a sentence under questioning, it did not belong in there, no matter how good it sounded.

**Working without an instructor.** This course ran largely on slide decks. Assignments used vocabulary the assignment itself never defined - "the five checks," "the four equity checks" - and the definitions were in a deck I had to go find. I learned to read the module material first and build a glossary before starting, which I should have been doing from week one.

---

## A mistake I made that had a real consequence

**I planned to scrape a job site without reading its terms of service.** I had the pipeline designed. Checking the terms afterwards showed it explicitly prohibited extraction and use for AI training. I switched to a government source that permits it.

What stays with me is the ordering. I designed first and checked second. Had I not checked at all, I would have built something technically correct and not permitted to exist. The licence check belongs before the design, not after it, and it is the cheapest check in the whole process.

---

## What I would change about the final project

**The precision table should be a function, not a file.** Right now it is a CSV somebody has to decide to open. It should be a function that refuses to return a per-group result when the group cannot support one. Documentation is a warning people can ignore. A function that will not run is not.

**I should have quantified the re-identification risk instead of describing it.** I established that age, sex, race, country and occupation together can narrow a person down, and that the original agency clearly agreed because it capped the extreme values. I never ran an actual re-identification attempt. So I say the risk exists rather than claiming it is small, which is honest but is not the same as knowing.

**My threshold is arbitrary and I should say so more loudly.** I call a claim supportable when the margin of error is 10 percentage points or less. That is my number. It is not a standard. I published the underlying counts so anyone can disagree and recompute, which I think is the right call, but the number itself has no authority behind it.

---

## What I would tell someone starting this course

Learn to distrust a clean result. Every genuinely useful thing I found this term came from a number that looked fine and was not: zero missing values that were really 6,465, a model with good accuracy that was predicting one class, a privacy test whose result meant the opposite of what I read into it.

A failing test tells you something is wrong. A passing test tells you nothing at all unless you know what it would have taken for it to fail.
