# Quality audit

**The question:** is this dataset good enough, and good enough for whom?

**What I did.** Audited a census income dataset across seven quality dimensions (accuracy, completeness, consistency, timeliness, validity, uniqueness, representativeness) and four equity checks: who is in the data, who is thin or absent, whether quality is even across groups, and what filtering removed.

**The finding that changed how I work.** The profiling tool reported **zero missing values**. There were thousands. They were stored as a `?` character, which the software counted as ordinary text. Everything downstream of that report would have been wrong, and nothing would have warned anybody.

**The second finding.** Once encoded properly, the missing values were not evenly spread. Occupation was missing more often for women than men, and more often for every non-White group than for White respondents. That matters because the standard response to missing data is to drop those rows, which removes some groups faster than others.

**Files**
- `quality-audit.docx` - the written audit
- `quality-audit.ipynb` - the code behind every figure in it
