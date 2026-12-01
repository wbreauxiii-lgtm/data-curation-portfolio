# Labelling pipeline

**The question:** how do you get consistent labels out of multiple people, and what does it cost?

**What I did.** Wrote annotation guidelines, ran a pilot on real items, revised the guidelines based on the disagreements, then built a cost model from the measured times rather than from guesses.

**What the pilot showed.** I labelled the pilot items myself and it took about an hour for 24 items, which is 2.4 minutes each. That measured figure is what drives the cost model. Estimating it would have been faster and would have been fiction.

**The failure worth reading.** A third of the pilot items reached the reviewer **truncated**, because I had built the review set by copying from a web viewer that cuts long fields with an ellipsis. Nine of the seventeen disagreements traced back to that, not to the guidelines. I spent real time diagnosing a guidelines problem that was a copy-paste problem.

The lesson generalises: before concluding that people disagree, confirm they were looking at the same thing.

**Files**
- `pipeline-design.docx` - platform selection, guidelines, QA mechanisms, disagreement analysis
- `annotation-guidelines-v1.txt` and `-v1-1.txt` - before and after the pilot
- `labeling-cost-model.xlsx` - costed from the measured 2.4 minutes per item
