# Data Curation Portfolio

**Willie Breaux** | Houston Community College, AI and Robotics | Autumn 2026

This repository holds a term of work on one question: **how do you decide whether a dataset is fit for the use someone intends to put it to, and how do you prove it?**

If you are hiring, the short version is that each folder contains a decision I made, the evidence I made it on, and the places I got it wrong. The failures are deliberately included. They are the part that shows what I actually learned.

---

## Start here

| If you have | Open |
|---|---|
| **5 minutes** | [`12-final-project/write-up.docx`](12-final-project/) - the final project explained in plain language, no jargon |
| **15 minutes** | [`12-final-project/`](12-final-project/) - the full project: a dataset rebuilt so its limits travel with it |
| **You want the honest part** | [`REFLECTIONS.md`](REFLECTIONS.md) - what was hard and what I would do differently |
| **You want a working artifact** | [`06-vendor-due-diligence/`](06-vendor-due-diligence/) - a question set for evaluating a third-party dataset before adopting it |

---

## The thread running through all of it

One idea turned up in nearly every piece of work here, and I did not expect it at the start:

> **Automated profiling hides defects, and the way you set up a measurement decides what you are able to see.**

Four times this term a tool told me everything was fine when it was not:

- A dataset reported **zero missing values**. It had 6,465, stored as a `?` character that the software counted as ordinary text.
- An extraction reported **"14 of 14 extracted, 0 failed."** True, and useless, because it never counted what it should have found.
- A model reported **84% accuracy** on a fairness task. It was predicting a single class and getting credit for the class imbalance.
- A privacy test reported a **10.5% match rate** as evidence of memorisation. The chance rate was 22-27%, so the result was *below* random and meant the opposite.

Each one looked like a passing result. None of them were.

---

## What is in here

| Folder | What it is |
|---|---|
| [`01-dataset-assessment`](01-dataset-assessment) | Tracing a dataset's licence and origin to the primary source, and what happens when you cannot |
| [`02-data-documentation`](02-data-documentation) | A full data sheet: what a dataset contains, where it came from, what it must not be used for |
| [`03-quality-audit`](03-quality-audit) | Auditing a dataset across seven quality dimensions and four equity checks |
| [`04-extraction-pipeline`](04-extraction-pipeline) | Building an extraction pipeline, and the licensing mistake that forced a change of source |
| [`05-curation-plan-and-pilot`](05-curation-plan-and-pilot) | A curation plan with a small pilot run to test it before committing |
| [`06-vendor-due-diligence`](06-vendor-due-diligence) | A reusable question set for assessing someone else's dataset before you adopt it |
| [`07-retrieval-knowledge-base`](07-retrieval-knowledge-base) | Building a retrieval system and diagnosing why retrieval fails |
| [`08-labeling-pipeline`](08-labeling-pipeline) | Annotation guidelines, a measured labelling pilot, and a cost model built from the measurements |
| [`09-synthetic-data-evaluation`](09-synthetic-data-evaluation) | Generating synthetic data to fix an imbalance, and measuring that it did not work |
| [`10-governance-and-compliance`](10-governance-and-compliance) | A governance plan: regulatory mapping, named roles with decision rights, incident response |
| [`11-program-economics`](11-program-economics) | A three-year cost model for a curation programme, and defending it under a budget cut |
| [`12-final-project`](12-final-project) | **The main piece.** A widely used benchmark rebuilt so that its limits are machine-readable |

Folders are numbered in the order the work was done, so the sequence shows how the thinking developed. The numbers are not course assignment numbers.

---

---

## A note on file formats

Every document appears twice. The **`.md`** version renders in your browser, so you can read it without downloading anything. The **`.docx`** or **`.xlsx`** beside it is the formatted original, for anyone who wants to print or edit it. Notebooks (`.ipynb`) and data (`.csv`) render natively on GitHub.

The links in each folder point at the version that renders.

## Licence and attribution

Work in this repository is mine unless stated otherwise. Datasets referenced belong to their publishers and each folder records the licence that applies.

The final project uses the **Adult** dataset from the UCI Machine Learning Repository (Becker, B. and Kohavi, R., 1996), distributed under **CC BY 4.0**. <https://archive.ics.uci.edu/dataset/2/adult>

These artifacts were produced for a university course. They were written with Claude (Anthropic) as a working collaborator, which is disclosed on each document. The decisions, the investigation and the errors are mine.
