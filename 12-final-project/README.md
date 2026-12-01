# Final project: a benchmark rebuilt so its limits travel with it

**Start with `write-up.docx` if you want this in plain language with no jargon.**

## The problem

The Adult Census Income dataset is one of the most heavily used benchmarks in algorithmic fairness research. For thirty years people have used it to check whether their systems treat demographic groups equally. It cannot support many of those checks, and nothing distributed with the file says so.

## What I built

Not a new dataset. A rebuilt release of an existing one, structured so a program can check its limits instead of a person having to find them in a document.

| File | What it answers |
|---|---|
| `package/adult_base.csv` | All 48,842 records, missing values properly encoded, every row traceable to its source line |
| `package/group_power.csv` | For each group: how many records, how many are usable for the measurement, and the resulting margin of error |
| `package/defects.csv` | Eight known defects with the evidence for each, machine-readable |
| `package/splits/` | Pre-defined evaluation splits with published per-group counts |

## The finding that justifies the whole thing

Of 17 groups and intersections, **only 8 can support the measurement people actually use.**

The clearest case: **Black women hold 2,308 records**, which sounds like plenty. But recall is computed only from positive cases in the evaluation split, and that is **33 people**, giving a margin of error of plus or minus 16 percentage points. Group size looks like it tells you whether a group can be evaluated. It does not, and the number that does is not published anywhere.

## Two things I got wrong, both documented

**I worked on 67% of the dataset for most of the term** without noticing, because the popular download mirror hosts only one of the two source files. When I used the complete data, a finding reversed: I had concluded that dropping incomplete rows hit the smallest group hardest, and on full data the smallest group is barely affected.

**My own margin-of-error calculation fails at the smallest counts, and I only know because I tested it.** Simulation showed that below about ten observations the interval covers the truth 88% of the time rather than 95%. So for the two thinnest groups, my own published numbers understate the problem. I left them in and documented the limitation rather than dropping the rows.

## Files

- `write-up.docx` - plain language, start here
- `blueprint.docx` - the plan, written before the build
- `notebook.ipynb` - the full pipeline, runs top to bottom, with outputs
- `data-sheet.docx` - complete documentation record
- `validation-record.docx` - what was checked and what was found, with counts
- `governance-plan.docx` - rules for holding and distributing it
- `package/` - the release itself

## Source and licence

UCI Machine Learning Repository, *Adult* (Becker, B. and Kohavi, R., 1996), **CC BY 4.0**.
<https://archive.ics.uci.edu/dataset/2/adult>

A note recorded in the data sheet: the widely used Kaggle mirror of this dataset carries CC0, which requires nothing, while the upstream source requires attribution. Anyone relying on the mirror's terms is out of compliance upstream without knowing it.

## Running it

Put `adult.data`, `adult.test` and `adult.names` from the link above beside `notebook.ipynb` and run it top to bottom. Requires pandas, numpy and scikit-learn.
