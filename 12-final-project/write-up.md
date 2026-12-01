# Willie Breaux

ITAI 3375, Final Project: Write Up

Author: Willie Breaux Collaborator: Claude (Anthropic)

1 December 2026


### What this is

Adult Census Income is a set of records about 48,842 people, taken from a US census survey run in 1994. It lists things like age, education, job, race, sex and hours worked, and whether the person earned more than \$50,000 a year.

It is one of the most heavily used test datasets in the field. For thirty years people have used it to check whether their software treats different groups of people fairly. If you read a claim like "our system performs equally well across racial groups," there is a reasonable chance it was checked against this file.

My project is not a new dataset. It is a repackaged version of this one that tells you what it can and cannot be used to prove.


### The problem I was solving

The file has real problems, and none of them produce an error message. That is what makes them dangerous. A person runs their analysis, gets a number, and the number looks fine.

One example. The file is one third women. The population it came from was about half women. That is not an accident of sampling. Whoever built the file in 1996 filtered out anyone who reported working zero hours in the survey week, and in 1994 that removed far more women than men. The filter is documented, but it sits in a plain text file most people never open, and nothing in the data itself says so.

A second example, and this is the one the project is built around. Suppose you want to check whether a hiring tool treats Native American women fairly. The file has 185 of them. That sounds workable. But the measurement you actually need is computed only from the ones who earned over \$50,000 and who landed in your test set, and that is four people. A conclusion drawn from four people is not a conclusion. It just looks like one, because it comes out as a percentage.


### Who would use this and what decision it improves

Anyone about to make a fairness claim using this benchmark: a researcher, a student, a company checking its own hiring or lending software before release.

The decision it improves is a narrow one, and that is the point. Before you run the analysis, you can look up the group you care about and see whether the data can support a claim about it at all. Today that question has no easy answer, so people skip it and report a number instead. My release answers it in a file a program can read, so the check can be automatic rather than depending on somebody remembering to think about it.


### What I built

**The base table.** All 48,842 records, with missing values marked properly instead of hidden behind a question mark character, and every row stamped with the exact line of the original file it came from.

**A group precision table.** For every group and combination of groups: how many records exist, how many are usable for the measurement, and how wide the margin of error would be. It says plainly which groups support a claim and which do not.

**A defect register.** Eight known problems with the data, each with the evidence behind it, in a format software can read rather than a paragraph a person has to find.

**Defined test splits.** Pre-built, with the group counts published, so nobody accidentally runs an evaluation where a group is almost entirely missing from one side.


### What I checked, and what I found

**I verified 50 records by hand against the original files. All 50 matched, no discrepancies.** I picked them deliberately rather than at random: 10 from each racial group. A random 50 would have been about 43 White records and would have told me nothing about the small groups, which are the ones this project is about.

**Of 17 groups and combinations, only 8 can support the measurement people actually use.** The most surprising case is Black women: 2,308 records, which sounds like plenty, but only 33 of them are usable for the measurement, giving a margin of error of plus or minus 16 percentage points. Group size looks like it tells you whether you can evaluate a group. It does not.

**The standard first step in cleaning data removes some groups twice as fast as others.** Dropping incomplete records removes 7% overall, but 14% of Asian-Pacific Islander records against 7% of White records. One routine line of code quietly changes who the dataset is about.

**I was wrong about that last finding for most of the term, and checking it is how I found out.** Working from half the file, I had concluded the effect hit the smallest group hardest. On the full file the smallest group is barely affected and a mid-sized group is worst hit. I had generalised from half the data.

**My own measurement method failed at the smallest sizes, and I only know because I tested it.** I tested the margin-of-error calculation by simulation and found that below about ten records it is unreliable: it reports a margin narrower than the truth. So for the two smallest groups, my own numbers understate the problem. I left the numbers in and documented the limitation rather than quietly dropping those rows.


### What I would do differently with more time

**Start on the full dataset.** I spent the term on one half of the file without realising it, because that is the version the popular download site hosts. Several figures I was confident about changed when I used all of it. The lesson is cheap to state and I learned it expensively: check what you have before you build on it.

**Measure the re-identification risk instead of describing it.** I established that the combination of age, sex, race, country and occupation can narrow someone down, and that the Census Bureau clearly thought so too, because they capped the extreme values. I never ran an actual attempt to re-identify anyone, so I say the risk exists rather than claiming it is small.

**Get a proper comparison figure for the sex imbalance.** I compared the file's 33% women against roughly half the population, which is the wrong comparison. The right one is the 1994 workforce participation rate. The gap is real either way, but I cannot state its size precisely and I should be able to.

**Build the check into something that runs.** Right now my precision table is a file someone has to decide to open. It should be a function that refuses to report a per-group result when the group cannot support one. The difference between documentation and enforcement is the difference between a warning people can ignore and one they cannot.


### The honest summary

This project did not fix the dataset. It cannot be fixed. The people removed in 1996 are not in the file and no technique recovers them, which I also demonstrated the hard way by generating 5,427 artificial records earlier in the term and measuring that they improved the result by exactly zero.

What the project does is make the limits visible to whoever picks it up next, in a form they cannot easily skip. That is a smaller claim than I expected to be making when I started, and I think it is the honest one.
