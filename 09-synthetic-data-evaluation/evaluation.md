# Willie Breaux

ITAI 3375, Lab 11: Generate and Evaluate a Synthetic Dataset

Author: Willie Breaux Collaborator: Claude (Anthropic)

30 October 2026


### Judgment, stated first

**I would not use this synthetic data. Recommend decline.**

The two groups it was generated for showed zero change on the real held-out test set. Not a small change, zero: not one prediction flipped. Meanwhile a group that received no synthetic rows at all got measurably worse, and overall recall fell 2.85 points. The full reasoning is in section 8.


## 1. The gap, named before anything was generated

This gap was documented in my Lab 05 quality audit, three labs before this one, with counts.

| Group          | Rows | Share | Status          |
|--------------------|----------|-----------|---------------------|
| White              | 27,816   | 85.4%     |                     |
| Black              | 3,124    | 9.6%      |                     |
| Asian-Pac-Islander | 1,039    | 3.2%      | thin                |
| Amer-Indian-Eskimo | 311      | 1.0%      | too thin to measure |
| Other              | 271      | 0.8%      | too thin to measure |

**What I wrote at the time:** "Amer-Indian-Eskimo 311 rows and Other 271 rows, each under 1 percent, too few to support reliable performance for those groups."

**This is a sample-size gap, not a proportion gap.** White at 85.4 percent is close to the roughly 83 percent White share of the 1994 US population, so the proportions here are not badly wrong. The problem is that 1 percent of 32,561 is too few rows to measure per-group performance reliably. The large proportional skew in this file is sex, 33.1 percent female against 51 percent of the population, and that came from the HRSWK\>0 extraction filter rather than from sampling.

**Driver:** coverage, Module 11 slide 6. Real collections underrepresent certain groups and generated examples can fill gaps collection alone would take years to close. This is a 1994 snapshot, so collection cannot close it at all.

**Decision it supports:** whether a model team should augment this benchmark before using it to validate fairness claims.


## 2. How the data was produced

**Method:** Gaussian copula, written out rather than imported from a library, specifically so that the assumptions are visible. Module 11 slide 7 says synthetic data is only as good as the assumptions behind it, and slide 19 asks what you believe about the world that you are now encoding into data. A fitted black-box synthesiser hides that answer.

**The four assumptions encoded:** A1, each column's marginal distribution should match the real one, enforced exactly via the empirical CDF. A2, dependence between columns is adequately captured by rank correlation, so anything non-monotonic is lost. A3, categorical columns can be ordered by frequency and treated as ordinal for correlation purposes, which is the weakest assumption in the method. A4, each group is internally homogeneous enough that one correlation matrix describes it.

**Fitted per group, not globally.** A single model fitted across all races would mostly learn White patterns, and generating a row labelled race=Other from it would produce a White pattern with the label swapped. Per-group fitting at least uses that group's own records.

**Fitted on the training split only.** The 30 percent real test set was held out before any generation and the generator never saw it. Fitting on data you later evaluate against is evaluation contamination, slide 15.

**Design rule:** bring every non-White group up to the size of the largest non-White group in the training split, which is Black at 2,187. The rationale is equal measurement precision across groups, not equal proportions.

| Group          | Real train | Generated | Expansion | Share synthetic after |
|--------------------|----------------|---------------|---------------|---------------------------|
| Black              | 2,187          | 0             | n/a           | 0%                        |
| Asian-Pac-Islander | 727            | 1,460         | 2.0x          | 66.8%                     |
| Amer-Indian-Eskimo | 217            | 1,970         | 9.1x          | 90.1%                     |
| Other              | 190            | 1,997         | 10.5x         | 91.3%                     |

**The expansion ratio is the whole question.** After augmentation, nine out of ten Amer-Indian-Eskimo and Other training records describe nobody. 190 real people carry 2,187 rows.


### The sharpest version of that number

Convert the income rates to counts. The thing a model most needs to learn here is what a high earner in a thin group looks like.

| Group          | Real train rows | Real people earning \>50K | Synthetic \>50K rows built from them |
|--------------------|---------------------|-------------------------------|------------------------------------------|
| Amer-Indian-Eskimo | 217                 | 25                            | 193                                      |
| Other              | 190                 | 18                            | 185                                      |

For Other, that entire pattern is established by 18 real people and the generator produced 185 rows from it. Module 11 slide 19: generation cannot invent what was never observed.


## 3. Validation question 1: does it look like the real thing?

**Marginal distributions match closely, and that is not evidence.** Assumption A1 preserves them by construction. Agreement here means the generator works as specified. It says nothing about whether the output is useful. Reporting marginal agreement as validation would be circular.

**The honest test is the correlation structure,** which is not guaranteed by construction and is checked at Step 5 of the notebook. A2 preserves rank correlation only, so any non-monotonic relationship between columns is lost and cannot be recovered.

**Categorical coverage:** synthetic distinct-value counts do not exceed real ones in any group. The generator reproduced the categories it was shown and invented none. That is correct behaviour and it is also the ceiling on what generation can do for a coverage gap.


## 4. Validation question 2: does it cover what you needed?

| Group          | Real train | Share | Augmented | Share |
|--------------------|----------------|-----------|---------------|-----------|
| White              | 19,471         | 85.43%    | 19,471        | 69.00%    |
| Black              | 2,187          | 9.60%     | 2,187         | 7.75%     |
| Asian-Pac-Islander | 727            | 3.19%     | 2,187         | 7.75%     |
| Amer-Indian-Eskimo | 217            | 0.95%     | 2,187         | 7.75%     |
| Other              | 190            | 0.83%     | 2,187         | 7.75%     |

**The gap was filled on the measure it was defined on.** All four non-White groups now sit at 2,187 rows and 7.75 percent. White fell from 85.43 to 69.00 percent.

**But Black lost share and received nothing.** 9.60 percent down to 7.75. Adding 5,427 rows grew the denominator from 22,792 to 28,219, so every group that received no synthetic rows lost share automatically. Nothing in the process announces this. A coverage intervention aimed at three groups quietly reduced the representation of a fourth.


## 5. Validation question 3: did the bias get worse?

| Group          | \>50K real | \> 50K synthetic | Drift | Female drift |
|--------------------|----------------|----------------------|-----------|------------------|
| Amer-Indian-Eskimo | 11.52%         | 9.80%                | -1.72     | -0.04            |
| Asian-Pac-Islander | 26.55%         | 28.22%               | +1.67     | -1.17            |
| Other              | 9.47%          | 9.26%                | -0.21     | +1.32            |

**Proportionally, no.** Income rate drift stayed under 2 points and sex composition drift under 1.5. Amer-Indian-Eskimo sex composition moved 0.04 points.

**In absolute terms, yes, and this is the part worth stating.** The skew did not get worse in proportion. It got more numerous. The source file is 33.1 percent female because of the HRSWK\>0 extraction filter, which removed everyone who worked zero hours. Every synthetic row inherits that filter's effect. The distortion is now carried by ten times as many rows for the thin groups, with the same 190 and 217 people underneath. Module 11 slide 15 calls this bias amplification: generating more examples from a skewed source produces a more skewed dataset that looks larger and better.


## 6. Validation question 4: does it improve anything?

Logistic regression predicting income above \$50K. Model A trained on real training data only. Model B trained on real plus synthetic. Both evaluated on the same untouched real test set.


### Why accuracy alone would have hidden this

On a group where 9 percent earn over 50K, a model that predicts \<=50K for everyone scores 91 percent accuracy and is useless. Accuracy change was 0.0000 for both target groups. Recall tells a different story, and the predicted-positive counts tell it most plainly.

| Group          | Test n | True \>50K | Pred \>50K A | Pred \>50K B | Recall A | Recall B |
|--------------------|------------|----------------|------------------|------------------|--------------|--------------|
| Amer-Indian-Eskimo | 94         | 11             | 1                | 1                | 0.0909       | 0.0909       |
| Other              | 81         | 7              | 2                | 2                | 0.2857       | 0.2857       |
| Asian-Pac-Islander | 312        | 83             | 65               | 73               | 0.5060       | 0.5422       |
| Black              | 937        | 116            | 73               | 59               | 0.4569       | 0.3966       |
| White              | 8,345      | 2,135          | 1,800            | 1,675            | 0.6094       | 0.5799       |
| OVERALL            | 9,769      | 2,352          | 1,941            | 1,810            | 0.5948       | 0.5663       |


### The three findings

**One. The groups it was generated for showed zero change.** Amer-Indian-Eskimo and Other both: identical accuracy, identical recall, identical number of positive predictions. Adding rows that became 90 percent of their training data flipped not one prediction. There are 11 real high earners among 94 Amer-Indian-Eskimo test records and the model finds one, before and after.

**Two. Black got worse, and Black received no synthetic rows.** Recall 0.4569 to 0.3966, a 6-point drop. In counts, the model found 53 of 116 real high earners before and 46 after. White also fell, 0.6094 to 0.5799. Overall recall dropped 2.85 points.

**The mechanism is arithmetic.** The synthetic rows are 14.6 percent \>50K (790 of 5,427) against roughly 24 percent in the real training data. Adding them drops the training positive rate from 24.1 to 22.3 percent, which shifts the decision boundary. Total positive predictions across the whole test set fell from 1,941 to 1,810. A targeted intervention on three groups degraded the model globally, including for a group it never touched.

**Three. The only group that improved had the most real data.** Asian-Pac-Islander gained 3.62 points of recall, and it had the lowest expansion ratio at 2.0x and 727 real training rows. It also lost precision, 0.6462 to 0.6164, buying three more true positives with five more false ones, and its accuracy fell. The group least in need of synthetic data saw the only gain. That is the opposite of a coverage fix.


## 7. Privacy: did the generator memorise?

Module 11 slide 20: synthetic does not automatically mean private, so privacy has to be tested rather than assumed. Slide 18 adds that a synthetic set matching the real data perfectly may simply have memorised it.


### My first test was wrong and I wrote it

The initial check reported 570 of 5,427 synthetic rows, 10.50 percent, as exact matches to a real training record on eight fields. The per-group breakdown summed to 21. The difference is that the headline check allowed a match against a real person of any race while the per-group check required the same race, and race was not among the comparison fields. So 549 synthetic rows matched a real person of a different race.

That is not memorisation. It is eight coarse attributes failing to identify anybody. Sex has two values, income has two, workclass has about eight. In 22,792 real rows many real people share the same eight-field profile as each other. The test had no chance baseline, so neither figure could support a conclusion.


### With a baseline

| Group          | Real matches other group | Synthetic matches other group | Synthetic matches own group |
|--------------------|------------------------------|-----------------------------------|---------------------------------|
| Other              | 26.84%                       | 11.37%                            | 0.15%                           |
| Asian-Pac-Islander | 26.00%                       | 10.27%                            | 0.96%                           |
| Amer-Indian-Eskimo | 22.58%                       | 9.44%                             | 0.20%                           |

**Columns one and two are the comparison that matters,** because both measure against the same pool of roughly 22,000 real rows from other groups. Real people match that pool 22 to 27 percent of the time. Synthetic rows match it 9 to 11 percent.

**Conclusion: no memorisation, with evidence.** The chance collision rate on these fields is 22 to 27 percent, so the original 10.50 percent headline sat below chance and was never evidence of anything. Synthetic rows coincide with real people roughly half as often as real people coincide with each other.

**The quiet flip side.** A generator that lands on real-person profiles only half as often as real people do is producing attribute combinations that no real person occupies. Good for privacy. A mild quality concern, and consistent with assumption A2 sampling from regions of the fitted distribution that have no real support.


## 8. Measurement limits, and why they decide the judgment

| Group          | Test n | Positives in test | 95% margin on recall |
|--------------------|------------|-----------------------|--------------------------|
| Other              | 81         | 7                     | about +/- 33 points      |
| Amer-Indian-Eskimo | 94         | 11                    | about +/- 17 points      |
| Asian-Pac-Islander | 312        | 83                    | about +/- 11 points      |
| Black              | 937        | 116                   | about +/- 9 points       |
| White              | 8,345      | 2,135                 | about +/- 2.1 points     |

**For the two target groups, this experiment could not have detected a modest improvement even if one existed.**

**Other has 7 positives in the test set.** The 95 percent margin on recall there is roughly plus or minus 33 points. A recall change of 0.0000 is consistent with no effect and equally consistent with any effect smaller than a third of the scale.

**White has 2,135 positives.** Margin about plus or minus 2.1 points, and its observed drop of 2.95 points sits outside that. The degradation is measurable.

**That asymmetry is the finding.** The gap I set out to close also prevents me from measuring whether I closed it, while the collateral damage lands on groups large enough to measure precisely. I can demonstrate harm and I cannot demonstrate benefit, and that is not a symmetric situation when deciding whether to ship something.


## 9. The judgment

**Decline. I would not use this synthetic data and I would not recommend it to a model team.**

**It does not do the thing it was generated to do.** Zero change on both target groups. Slide 17's fourth question is whether it improves anything, and the answer measured on real held-out data is no.

**It causes measurable harm elsewhere.** Overall recall fell 2.85 points and Black fell 6 points despite receiving no synthetic rows. Slide 7 says synthetic data is not free data. Here it had a negative price.

**The underlying reason is structural, not a tuning problem.** 185 synthetic high-earner rows for Other were derived from 18 real people. No generator setting changes that, because the information is not present. Slide 19 lists "the gap you are filling is knowledge nobody has" as a condition under which synthetic data is the wrong answer, and this meets it.

**What I would do instead.** Report the thin-group counts as a stated limitation of the benchmark rather than paper over them. A dataset documented as unable to support per-group claims for two groups is more honest and more useful than the same dataset with 3,967 generated rows that make it appear capable of supporting them. Slide 19 also lists "the underlying problem is that nobody collected the data properly, which generation only hides" and that is the situation here.

**What would change my answer.** If the target groups had enough real data that the test set could detect a 5-point effect, roughly 400 to 500 positives per group, the experiment would be worth rerunning. At that point the groups would not be thin and the intervention would not be needed, which is the circularity at the centre of this problem.

**One narrow use I would accept.** As a stress-test set for checking whether a model's behaviour is stable under distribution shift, clearly labelled synthetic, never mixed into training or evaluation data. That use does not require the synthetic rows to carry information they do not have.


## 10. What I predicted before running, and how it came out

**My prediction, recorded before any data was generated:** per-group accuracy would go up. My reasoning was that White at 85.4 percent dominates the training data, so the model fits mostly White patterns, and bringing White down to 69.0 percent would give it enough non-White examples to learn from.

**Contradicted.** White's share did fall exactly as expected, from 85.4 to 69.0 percent, and it changed nothing for the two target groups. Accuracy and recall were identical to four decimal places and not one prediction flipped.

**Where the reasoning went wrong:** I was treating this as a proportion problem when it is an information problem. Lowering White's share does not help if the rows replacing it carry no new information. 190 and 217 real people do not contain enough signal to learn from regardless of how many rows are built from them, and changing the ratio between groups does not change that.

**What I got right by accident:** the prediction forced me to decide explicitly whether to generate for only the two thinnest groups or for all three below the floor. I chose all three in order to push White's share down far enough to test the claim. That choice is what produced the finding in section 4, that Black lost share while receiving nothing. Generating for only the two thinnest would have produced a smaller version of the same effect and I would not have been looking for it.


## 11. What did not work, and what I could not determine

**My privacy test was wrong on first construction.** It conflated memorisation with attribute collision and reported a 10.50 percent figure that was below the chance rate. It was corrected only because the headline figure and the per-group figures disagreed by a factor of 27, which prompted a second look. A test whose two outputs had happened to agree would have shipped wrong.

**I nearly measured accuracy alone.** The pipeline was first validated on a fixture I generated myself, and accuracy showed no change there. Recall was added only after checking what the model was actually predicting. On the real data, accuracy change for both target groups was 0.0000 and would have been reported as a clean null result, hiding that the model predicts one high earner out of eleven.

**The fixture result was not evidence.** I built a stand-in dataset to test the pipeline and it produced a result that matched my expectations. That result described my own assumptions, not Adult Census. It is reported here only as the reason recall was added, not as a finding.

**Could not determine whether non-monotonic relationships survived.** Assumption A2 preserves rank correlation only. Whether the real data contains non-monotonic column relationships that were destroyed is not something this evaluation tested.

**Could not determine the effect of generation method.** One generator was used. Whether a different method, for example a conditional GAN, would extract more structure from 190 rows was not tested. My expectation is that it would not, since the limit is information in the source rather than the fitting procedure, but that is reasoning rather than a result.

**Single split, single seed.** Train/test split at random_state=42, one run. The zero-change results on both target groups are stable in the sense that no prediction moved at all, but the Black and White deltas were not tested across repeated splits and could vary.

**Measurement ceiling, restated.** Margins of plus or minus 33 and plus or minus 17 points on the two target groups mean this design cannot support a positive claim about them in either direction. The decline recommendation rests on the absence of demonstrated benefit combined with demonstrated global harm, not on a demonstrated absence of benefit.
