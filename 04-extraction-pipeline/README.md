# Extraction pipeline

**The question:** how do you pull structured data out of unstructured text, and how do you know it worked?

**What I did.** Built a pattern-matching extraction pipeline over job postings, through four versions, documenting what each version changed and why.

**The mistake, which is the most useful thing here.** I designed the pipeline against a commercial job site and only afterwards read its terms of service, which explicitly prohibited extraction and use for AI training. I rebuilt it against a government source that permits the use.

I check the licence before the design now. It is the cheapest check in the process and I did it in the wrong order.

**The measurement trap.** The pipeline reported `Extracted 14 of 14. Failed: 0`. Completely true and completely useless: it counted what it found, never what it should have found. A success rate computed against your own output is not a success rate.

**Files**
- `transformation-record.docx` - four versions, what changed, and the sourcing decision
- `extraction-pipeline.ipynb`
