# Part A: Data Cleaning and Prediction Quality

All numbers below come from `A3EssayAnalysis.ipynb` (sections 1 and 2). Figures are in the `figures/` folder.

## Data cleaning

The class file had 352 essays. Before computing anything we checked it for errors and found two problems.

**Scores typed in backwards.** GPTZero and Originality give both a label and a percentage, and in 34 rows the two contradicted each other. For example, an essay labeled "Human" by GPTZero had an AI score of 100. Both tools show two numbers on screen (Originality shows "% likely AI" and "% likely original," and GPTZero shows an AI/Mixed/Human breakdown), so it looks like people copied the wrong one. In those rows we kept the label and flipped the score to 100 minus the score. We could check this rule on one essay that was in the data twice under different IDs. Its raw Originality scores were 96 and 4, and after flipping both are 4. This fix matters a lot: without it, GPTZero's false positive rate would be 20% instead of 9%.

**Duplicates.** Two submissions were entered twice, and four essays appear twice with identical text under different IDs. We kept the first copy of each, which left **346 essays**. One of the duplicated essays got a Sapling score of 55 in one copy and 1 in the other (Pangram: 78 vs. 1). So either a number was entered wrong, or the same essay can get very different scores.

## Labels

To build confusion matrices, every essay needs a true label. We counted "Entirely written by me" and "Written by me, but grammar was corrected by AI" as **human**, and "Partly written by me, partly by AI" and "AI-generated" as **AI**. Grammar fixes count as human because the student still wrote the essay, the same as using Grammarly. That gives 172 human and 174 AI essays, so about 50% of our data is AI.

For the detectors' side we used a cutoff of **50%**: an essay is flagged if the tool says it's more likely AI than not. This is Sapling's documented threshold. GPTZero doesn't publish a cutoff, Originality lets the user choose one, and Pangram reportedly uses 80% for its "AI" label (we couldn't confirm that on Pangram's site). Using 50% for all four lets us compare them on equal terms, and we look at other cutoffs below.

## Results at the 50% cutoff

| | Accuracy | PPV | NPV | TPR (sensitivity) | TNR (specificity) | FPR |
|---|---|---|---|---|---|---|
| GPTZero | 0.79 | 0.89 | 0.73 | 0.67 | 0.91 | 0.09 |
| Originality | 0.76 | 0.72 | 0.82 | 0.86 | 0.66 | 0.34 |
| Sapling | 0.77 | 0.78 | 0.76 | 0.76 | 0.79 | 0.22 |
| Pangram | 0.80 | 0.78 | 0.81 | 0.82 | 0.77 | 0.23 |

(Confusion matrices: `figures/confusion_matrices_50.png`)

All four tools have about the same accuracy, between 76% and 80%. The 95% confidence intervals all overlap, so we can't say one is more accurate than another. What really separates them is the kind of mistake they make. GPTZero is cautious: it only wrongly flags 9% of human essays, but it misses a third of the AI ones. Originality is the opposite: it catches 86% of AI essays, but it flags a third of human essays too. Sapling and Pangram are in between, each flagging about 1 in 5 human essays. The FPR difference between GPTZero (5–14%) and Originality (28–42%) is large enough that it's not just noise.

GPTZero and Originality also give their own labels, but those include "Mixed," which has to count as either flagged or not. If "Mixed" counts as not flagged, GPTZero's false positive rate drops to 7%. If it counts as flagged, Originality's false positive rate goes up to 44%. So how a school reads "Mixed" changes the results a lot.

## Where the errors come from

Most errors come from the essays in between fully human and fully AI (`figures/flag_rate_by_authorship.png`). Share of essays flagged at 50%:

| | GPTZero | Originality | Sapling | Pangram |
|---|---|---|---|---|
| Entirely written by me | 4% | 27% | 16% | 18% |
| Grammar corrected by AI | 22% | 56% | 38% | 38% |
| Partly AI | 29% | 60% | 40% | 55% |
| AI-generated | 85% | 97% | 92% | 95% |

Essays where AI only fixed the grammar get flagged almost as often as essays that were partly written by AI. The detectors can't really tell grammar help from AI writing. When we only use the fully human and fully AI essays, accuracy goes up to 85–91% for all four tools. So the tools work much better on the easy cases than on the ones a school would actually have to decide.

## Thresholds

The ROC curves (`figures/roc_curves.png`) show how each tool trades catching AI against wrongly flagging humans as the cutoff changes. The AUCs are close: GPTZero 0.84, Originality 0.87, Sapling 0.83 and Pangram 0.86. Overall, they're about equally good at ranking essays.

The cutoff matters less than you might expect, because most essays get a score near 0% or near 100%. Only 8–20% of essays score between 20% and 80%. The real problem is human essays that get scores near 100%. For example, Pangram gave 14 of the 172 human essays (8%) a score of exactly 100%, so no cutoff can get Pangram's false positive rate below 8%.

Are the 50% defaults good? For GPTZero, roughly yes: moving to 80% barely changes anything. For the other three, 50% is too low if false accusations are costly. Moving Originality to 80% cuts its false positive rate from 34% to 16% and actually raises accuracy (0.76 to 0.80). Its best balanced cutoff is around 92%. Sapling (22% to 15%) and Pangram (23% to 17%) also improve at 80%.

But a stricter cutoff always means missing more AI essays. To get the false positive rate down to 5%, Originality needs a 96% cutoff and then only catches 46% of AI essays. Sapling needs 97.5% and catches 41%. GPTZero gets there at 100% and still catches 59%, which is the best of the four.

## Prevalence

In our data about half the essays are AI, but that's not realistic for a real class. TPR and FPR don't change with prevalence, but PPV does. PPV is the chance that a flagged essay really is AI. Our main concern is students who get flagged even though they wrote their essay themselves, so PPV is the number to watch (`figures/ppv_npv_vs_prevalence.png`).

| Share of essays that are AI | GPTZero PPV | Originality PPV | Sapling PPV | Pangram PPV |
|---|---|---|---|---|
| 5% | 0.29 | 0.12 | 0.16 | 0.16 |
| 10% | 0.46 | 0.22 | 0.28 | 0.28 |
| 25% | 0.72 | 0.45 | 0.54 | 0.54 |
| 50% (our data) | 0.89 | 0.71 | 0.78 | 0.78 |

If 10% of a class used AI, then out of 1,000 essays, Originality would catch 86 of the 100 AI essays but also flag 309 honest students. Even GPTZero would flag 78 honest students to catch 67 AI essays, so a GPTZero flag would be right less than half the time. NPV stays above 96% for every tool at 10% prevalence, so a "human" result is pretty reliable. An "AI" result isn't. (Sapling's and Pangram's PPV lines overlap in the figure because their TPR-to-FPR ratios are almost the same.)

## What if some "written by me" labels are wrong?

The professor noted that the false positive rates seem high, and that some self-reports might not be accurate. As a check, we found the human-labeled essays that all four detectors scored at 80% or higher. There are 10, and 6 of them are grammar-corrected essays. One of them is our own essay (ID 10715), which we know was written by a teammate with AI only fixing the grammar, so at least that one is a real false positive. Even if all 10 were mislabeled and we removed them, the false positive rates would only drop to 3% (GPTZero), 30% (Originality), 17% (Sapling) and 19% (Pangram). So the high false positive rates aren't just caused by bad labels.

## What this means for the recommendation

* None of the four detectors is accurate enough to be used as proof. Their accuracy is 76–80%, and in a realistic class most flags from Originality, Sapling and Pangram would be wrong.
* If a school uses one anyway, GPTZero is the safest choice because it has the fewest false positives. It should be used with a high cutoff (or its own label, counting "Mixed" as not flagged), and only as a reason to talk to the student, never as evidence by itself.
* Students who use AI grammar tools are at the highest risk of being wrongly flagged. Schools that allow tools like Grammarly need to know that the detectors will treat those essays as AI a lot of the time.
