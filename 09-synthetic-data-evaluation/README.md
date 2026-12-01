# Synthetic data evaluation

**The question:** if a dataset under-represents a group, can you generate more of them?

**The answer I got: no, and the measurement is unambiguous.**

**What I did.** Wrote a Gaussian copula generator from scratch (the library would not install, which turned out to be the better outcome because I had to state every assumption explicitly). Generated 5,427 synthetic records to boost two thin groups. Then measured per-group recall on **real** held-out data, which is the only measurement that counts.

**The result.** Per-group recall changed by **exactly 0.0000** for both target groups. Overall recall fell 2.85 points. I had predicted it would improve, and I recorded that prediction before running it, which is why the contradiction is visible here instead of quietly edited out.

**Why it failed, which was not what I first thought.** My privacy test reported a 10.5% exact-match rate and I read that as the generator memorising its training data. An inconsistency in the arithmetic made me look again: a baseline on random data put the chance collision rate at 22-27%, so 10.5% was *below* random. The test had been measuring the wrong thing.

The real reason is harder to argue with: **190 real people cannot be made to carry 2,187 rows of information.** Synthesis redistributes information that already exists. It does not create information that was never collected.

**Files**
- `evaluation.docx` - the full evaluation including the prediction I got wrong
- `synthetic-data.ipynb` - the generator, with its four assumptions stated
