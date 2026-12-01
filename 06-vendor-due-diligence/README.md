# Vendor due diligence

**The question:** someone wants you to adopt a dataset you did not build. What do you ask before you say yes?

**What is here.** `due-diligence-question-set.md` is a reusable checklist, written to be used rather than read. `instruction-dataset-audit.docx` is the worked example it came from: an audit of a widely used public instruction-tuning dataset that ended in a recommendation **not** to adopt it.

**Why the audit ended in a decline.** Not because the data was bad. Because the licensing position could not be established with enough confidence to carry the intended use, and "probably fine" is not a basis for adopting something into a production pipeline.

**How to use the question set.** Work it top to bottom before adoption. Any question you cannot answer is a risk you are accepting, whether or not you have noticed. Write the unanswered ones down.

**Files**
- `due-diligence-question-set.md` - the reusable checklist
- `instruction-dataset-audit.docx` - the audit it was derived from
