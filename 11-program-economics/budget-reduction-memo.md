# MEMORANDUM

**To:** Program Director, AI and Robotics Program

**From:** Willie Breaux, Data Curator

**Date:** 14 November 2026

**Subject:** Risk accepted under a 50 percent reduction to the quality assurance budget, and a proposed alternative

I am documenting what this reduction buys and what it does not, so the decision is on record. I am not asking you to reverse it.


### What the reduced budget covers

The year one quality assurance line is \$8,000, which is about 267 hours at our blended \$30 rate. Halved, it is \$4,000, or about 133 hours.

Structured review runs 20 hours per dataset release. The eight releases planned for year one need 160 hours. The halved budget cannot cover the planned schedule at current review depth, before any re-auditing of datasets already held.


### What specifically fails

Three checks would be dropped or thinned. Each has already caught something real in our own holdings.

Missing value encoding. Our main benchmark stores 4,262 missing values as the text character "?", which standard profiling software counts as zero missing. Without this check we publish datasets whose documentation says they are complete when they are not.

Post-filter group comparison. On that same file, a routine step for dropping incomplete records removes the smallest racial category at 2.18 times the rate it removes the largest. Without this check, processing silently changes who a dataset represents and the release notes say nothing about it.

Pre-release limits check. Our thinnest group holds 311 records, which cannot support a per-group estimate tighter than roughly plus or minus 17 points. Without this check we ship a benchmark that students and outside researchers use to validate fairness claims it cannot carry.

The first two are invisible to whoever downloads the file. They do not produce an error message. They produce a confident wrong answer.


### Alternative reduction

Take the \$4,000 and reduce throughput rather than depth. Release five datasets in year one instead of eight, each at full review. That is 100 hours, leaving 33 hours for re-audit and defect response, and it fits inside the reduced line.

Also move re-auditing of stable holdings from annual to every two years. These are static files from 1994. They do not drift, and the annual cadence was set by habit rather than by evidence.

This keeps every check above intact on everything we publish. Three datasets slip to next year. I would rather hold three than publish eight we have not checked.


### The decision I need, and when

Confirm by 1 December whether you approve the reduced release count of five, or direct me to publish eight at reduced review depth.

The date matters because the spring release schedule publishes on 1 December and instructors build course materials against it. If eight are announced and only five are checked, the shortfall is found by a student rather than by us.

If you choose eight at reduced depth, I will record which checks were not performed on which datasets and state it in each release record, so the gap is documented rather than discovered.
