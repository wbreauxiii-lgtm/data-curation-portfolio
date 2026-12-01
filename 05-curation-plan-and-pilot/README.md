# Curation plan and pilot

**The question:** before committing weeks to curating a dataset, can you test the plan cheaply enough to find out it is wrong?

**What I did.** Wrote a curation plan for adopting a census income dataset as a teaching and benchmarking resource, then ran a small pilot to test one specific claim in it.

**The pilot question.** Does dropping rows with missing values make the dataset less representative? This is the most routine cleaning step there is, and almost nobody measures its effect on group composition.

**The answer.** Yes, and unevenly. The step removed some racial groups at roughly twice the rate of others. One line of standard code quietly changes who the dataset is about.

**Note on a later correction.** A figure in this plan was computed on part of the dataset rather than all of it, and the conclusion I drew from it turned out to be wrong when I later used the complete data. That correction is documented in `12-final-project/validation-record.docx` and in `REFLECTIONS.md`. I have left this document as submitted rather than quietly fixing it.

**Files**
- `curation-plan.docx`
- `pilot.ipynb`
