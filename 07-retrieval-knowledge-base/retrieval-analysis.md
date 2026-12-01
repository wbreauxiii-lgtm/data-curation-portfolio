# Willie Breaux

ITAI 3375, Lab 08: Build and Evaluate a Small Knowledge Base

Author: Willie Breaux Collaborator: Claude (Anthropic)


### What I built

**Domain:** 14 federal job postings collected from USAJOBS, reused from Lab 06. Chosen because I already knew what was in them, which is what makes it possible to write evaluation questions with known correct sources rather than guessing at answers afterward.

**Pipeline:** load 14 plain text documents, chunk them two ways, index each with TF-IDF over unigrams and bigrams with English stop words removed, retrieve the top 3 chunks per query by cosine similarity, and print the retrieved passages rather than only a final answer.

**Why the passages are printed:** Module 08 slide 21 says to look at what was retrieved, not only the final answer, because a good answer can come from the wrong source. That instruction turned out to drive the main finding of this lab.

**Retrieval method:** keyword only. No embeddings. This is a limitation and it shapes several results below, particularly question 1.


### The evaluation questions

Ten questions were written and fixed before any chunking or retrieval code existed. They are stored in the notebook as a data structure, each with the document that contains the answer, so the order of work is visible rather than claimed.

Six have a single known source. Two require information spread across documents. Two were written as deliberate absences, because a system that is never asked an unanswerable question cannot be said to work.


### Two of my questions were wrong, and that is the main finding

**Questions 9 and 10 were written as absences. Both have answers in the collection, and both are in posting_06, the Transportation Security Officer announcement.**

**Question 9, minimum age:** structural retrieval returned posting_06, Conditions of Employment: "You must possess U.S. Citizenship or be a U.S. National. You must have reached the minimum age (18) at the time of application." The answer is stated explicitly.

**Question 10, dress code:** fixed length retrieval returned posting_06, words 1725-1800: "TSO Dress and Appearance Responsibilities: TSOs must adhere to the current Master Collective Bargaining Agreement (CBA)." Structural did not find it.

**Why I got it wrong:** the question set was drafted against 4 of the 14 postings and I generalised from that sample to the whole collection. I assumed an absence I had not verified.

**What it demonstrates:** the retrieval system was more correct about the contents of the collection than its own evaluation set was. Module 08 slide 24 says the curator decides what users can find, and what was never collected can never be cited. This is the same failure one layer up: I decided what the system would be judged on, and I was wrong about my own corpus. An evaluation set is a curation artifact and it can be defective.

**What I would do differently:** verify every claimed absence by searching the raw text before fixing the question set, not after running retrieval against it.


### The two chunking approaches


### A: structural

Splits on the headings USAJOBS uses in every posting: Summary, Overview, Location, Salary, Pay scale & grade, Announcement number, Duties, Requirements, Qualifications, Education and so on. Module 08 slide 11 recommends structural for content that is well structured with headings, on the basis that the author already marked the meaningful boundaries.


### B: fixed length

Splits every 75 words regardless of content. Slide 10 notes this routinely cuts sentences and tables in half.


### Why 75 words, and why it matters

The median structural chunk is 9 words, because these postings are full of one-line metadata fields. Setting fixed length to the median would have made chunks tiny and the comparison would have measured chunk SIZE rather than boundary PLACEMENT. I used the mean, 67.1 words, rounded to 75.

The result is a controlled comparison. Chunk count and average size are held within 10 percent across both approaches, so any difference in retrieval is attributable to where the boundaries fall.

| Measure       | Structural | Fixed length | Comment             |
|-------------------|----------------|------------------|-------------------------|
| Chunks            | 461            | 419              | Within 10 percent       |
| Average words     | 67.1           | 73.9             | Within 10 percent       |
| Median words      | 9              | 75               | Structural is bimodal   |
| Smallest          | 3              | 10               |                         |
| Largest           | 1,113          | 75               | The variable under test |
| Dropped by filter | 22             | 0                | Chunks under 3 words    |


### Structural chunking on this collection is extremely bimodal

| Chunk size   | Count | Share of structural index |
|------------------|-----------|-------------------------------|
| Under 10 words   | 241       | 52 percent                    |
| 10 to 25 words   | 89        | 19 percent                    |
| 25 to 50 words   | 31        | 7 percent                     |
| 50 to 100 words  | 24        | 5 percent                     |
| 100 to 250 words | 34        | 7 percent                     |
| Over 250 words   | 42        | 9 percent                     |

More than half the structural index is chunks under 10 words, and 42 chunks are over 250 words with the largest at 1,113. Slide 9 describes two opposite failure modes: chunks too large make retrieval imprecise, chunks too small separate the answer from its context. This collection produces both at once, in one index, because the source documents are themselves half metadata fields and half long prose.

**The nuance worth stating:** the tiny chunks are not automatically bad. A three-word chunk reading "Announcement number 79012" is ideal for exact lookup, and it scored 0.975 on question 2. The same strategy produced a 1,113-word blob that buried the answer to question 5. One strategy, two opposite quality profiles, determined by the shape of the source document rather than by the strategy.


### Results

| Q | Question                                        | Structural  | Fixed     | Outcome                 |
|-------|-----------------------------------------------------|-----------------|---------------|-----------------------------|
| 1     | Which job can be done entirely from home?           | FAIL            | FAIL          | Both missed posting_01      |
| 2     | What position is announcement number 79012?         | PASS 0.975      | PASS 0.231    | Structural 4x confidence    |
| 3     | How much weight must a recreation attendant lift?   | PASS            | SPLIT         | Fixed cut the answer out    |
| 4     | Which positions are open only to federal employees? | PASS rank 3     | FAIL          | Fixed diluted the block     |
| 5     | What medical credentials does the radiologist need? | SOURCE ONLY     | SOURCE ONLY   | No credentials retrieved    |
| 6     | Which overseas locations hire food service workers? | SOURCE ONLY     | SOURCE ONLY   | Location list not retrieved |
| 7     | Which job pays the most?                            | FAIL            | FAIL          | No salary figures returned  |
| 8     | Which jobs require a security clearance?            | PARTIAL         | PARTIAL       | Field found, value ignored  |
| 9     | What is the minimum age to apply?                   | ANSWER EXISTS   | ANSWER EXISTS | My question was wrong       |
| 10    | What is the dress code?                             | correct absence | ANSWER EXISTS | My question was wrong       |


### Two metrics, not one

Scoring only whether the correct document appeared in the top 3 produces a misleading picture, because several questions returned the right document and a passage that did not contain the answer. Both metrics are reported, across the six single-source questions.

| Metric                       | Structural | Fixed length |
|----------------------------------|----------------|------------------|
| Correct source in top 3          | 5 of 6         | 4 of 6           |
| Answer present in retrieved text | 3 of 6         | 1 of 6           |

**The gap is the finding.** Structural scores 5 of 6 on finding the right document and 3 of 6 on actually returning the answer. A reviewer who checked only the first number would conclude the system works. Reading the retrieved passages shows it answered half as many questions as it appeared to.


### Failure analysis against the four causes

Module 08 slide 22 lists four causes: the content was never there, the chunk split the answer, the wording never matches, and stale content outranks current. Three failures map cleanly.

| Q | Cause                      | Evidence                                                                                                                                                                                    |
|-------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1     | 3\. The wording never matches  | Query says "from home". Documents say "Remote job" and "Anywhere in the U.S." Fixed matched "home leave", which is an overseas relocation benefit.                                              |
| 3     | 2\. The chunk split the answer | Fixed length only. Chunk words 600-675 of posting_15 retrieved the Qualifications text but the 75-word boundary cut before "lift and carry objects up to 20lbs". Verified by reading the chunk. |
| 4     | 2\. The chunk split the answer | Fixed length only. The "This job is open to" block was merged with announcement numbers and financial disclosure text, diluting the signal below three other documents.                         |

**Cause 4 did not occur.** Nothing in this collection is superseded. All 14 postings are current announcements with open application windows, so stale content outranking current had no opportunity to happen. Reporting that a listed cause did not apply seems more useful than forcing a failure into it.


### Three failures the four causes do not cover

Forcing these into the taxonomy would misdescribe them, so they are reported as what they were.


## 1. The chunk swallowed the answer (questions 5 and 6)

Cause 2 is the chunk splitting an answer. These are the opposite. Question 5 asks what medical credentials the radiologist position requires. Structural retrieval returned posting_01 at ranks 1 and 2, the correct document both times, and the two chunks were the title line and "Position sensitivity and risk: Non-sensitive/Low Risk". Neither contains a credential. The real answer, a doctor of medicine degree, a current full and unrestricted licence, and completed residency training, sits in a Qualifications section long enough that query terms appearing once in roughly a thousand words scored near zero against short metadata chunks.

Question 6 repeats the pattern. All three structural hits came from posting_07, the correct document, and none contained the 21-location list the question asked for.

**The mechanism:** TF-IDF normalises by document length, so a very long chunk dilutes any individual term. Oversized chunks do not fail loudly. They return the right document and the wrong passage, which is harder to notice than returning nothing.


## 2. The field matched and the value was ignored (questions 1 and 8)

Question 1 asks which job can be done entirely from home. Structural retrieval returned three chunks reading "Remote job No", from postings 03, 06 and 02, all at identical similarity of 0.125. It identified exactly the right field. Every posting contains that field, the field name is identical across all 14, and the retrieval has no way to prefer the one document whose value is Yes. posting_01, the only remote position, did not appear in the top 3.

Question 8 behaves the same way. Structural returned "Security clearance Other", "Security clearance Other" and "Security clearance Not Required". The third result is the opposite of what was asked.

**Why this is not cause 3:** the wording did match, exactly, on the field. What failed is that similarity between a query and a field label says nothing about the value stored in that field. For structured metadata expressed as text, this is a structural limit of similarity-based retrieval, not a vocabulary mismatch.


## 3. The question required computation, not retrieval (question 7)

I predicted before running that question 7 would return salary chunks in an order unrelated to the amounts. That prediction was wrong, and the real behaviour is worse.

**Structural:** returned three "Remote job No" chunks. No salary content at all.

**Fixed length:** returned three chunks containing the phrase "Pay scale and grade determines the salary of the job". That sentence is USAJOBS help text and appears in all 14 postings. It outranked every actual dollar figure in the collection, because the query word "pays" is closer to that boilerplate than to a string like "\$350,000 - \$400,000 per year".

**Why no retrieval strategy fixes this:** the answer is not in any document. No passage states which job pays the most. Fourteen documents each contain one salary figure and the comparison exists nowhere. Retrieval returns passages that exist. It does not read, compare or compute, and there is no comparison operator anywhere in the five stages from collect to answer.

**Closest cause:** 1, the content was never there, with a qualification. The ingredients are all present. The answer is not. That is a different situation from a document that was never collected, and the taxonomy has no slot for it.


### Which approach worked better, and why

**Structural won.** 5 of 6 against 4 of 6 on finding the right document, and 3 of 6 against 1 of 6 on returning the answer. It won both metrics with chunk count and average size held constant, so the difference is attributable to boundary placement.

**Where it won most clearly:** question 2. Structural isolated "Announcement number 79012" as its own three-word chunk and scored 0.975. Fixed length buried the same number inside 75 words of unrelated metadata and scored 0.231. For exact-identifier lookup, a chunk that contains only the field and its value is close to ideal.

**Question 3 is the clean demonstration of cause 2.** Both approaches retrieved posting_15. Structural kept the Qualifications section whole, so the lift requirement came back with it. Fixed length cut at 75 words and the boundary fell before "lift and carry objects up to 20lbs", so the correct document was retrieved without the answer in it.

**Where fixed length won:** question 10 and part of question 8. Fixed found the TSO dress and appearance text that structural missed, and found the Sensitive Compartmented Information clearance that structural missed. Both are passages buried inside long sections that structural kept whole and therefore diluted. The approach that loses overall still found two things the winner did not, which is an argument for the hybrid pattern in slide 18 rather than for picking one.

**A problem structural created:** near-duplicate boilerplate. Chunks like "Federal service type: This job is in the Competitive Service" are byte-identical across documents, so retrieval returned three copies of the same text from three different postings, consuming the entire top 3 with one piece of information.


### What I would change

1\. Add vector search alongside keyword search. Question 1 is a pure paraphrase problem, "from home" against "Remote job", which is what embeddings are for. Slide 18 notes production systems run both and merge the results, and questions 2 and 10 in this run show keyword and vector would win different questions.

2\. Handle metadata and prose differently. The bimodal distribution argues for treating one-line fields and long sections as separate indexes rather than one, since the retrieval behaviour that suits each is opposite.

3\. Split oversized chunks. A 1,113-word chunk dilutes to the point of invisibility. Sections over roughly 250 words should be subdivided, with overlap, so the answer is not buried.

4\. Deduplicate boilerplate before indexing, so identical help text across 14 documents cannot occupy the whole result list.

5\. Score on whether the answer was retrieved, not on whether the right document was. The gap between 5 of 6 and 3 of 6 is the difference between a system that looks like it works and one that does.

6\. Verify every claimed absence in the evaluation set against the raw text before fixing the questions.


### What I could not determine, and what went wrong

**Whether vector search would fix question 1.** Not tested. The notebook contains an optional embedding section that was not run, so the claim that embeddings would handle the paraphrase is reasoning from slide 14 rather than from a measurement I took.

**Why question 4 is ambiguous.** I recorded posting_12 as the correct source. Structural returned posting_02 at rank 1, which is open to the public and is wrong, and posting_04 at rank 2, which reads "Internal to an agency, Current federal employees of the hiring agency" and is arguably a better answer than the one I designated. My answer key may be imprecise for this question.

**The file-size filter.** My first version dropped chunks under 5 words. That silently removed every "Announcement number" chunk from the index, because those are 3 words, and question 2 failed for a reason that had nothing to do with chunking strategy. The threshold is now 3 and the notebook prints how many chunks it drops, 22 in this run, so the decision is visible. A curation filter I wrote created failure cause 1 in my own system.

**A cosmetic bug.** Step 3 prints "median: -" followed by the correct median of 9. A leftover print statement from an earlier revision. It does not affect any result.

**Sample scope.** Ten questions against 14 documents. The failures identified are real. The rates are not generalisable to a larger collection, and no question was repeated with reworded phrasing to test stability of the retrieval.
