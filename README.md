# A3 Part 2: Evaluating AI Detectors

**Due Mon Dec 14, 11:59 PM.** We submit:
- the report PDF on Canvas
- the code on CodeBench
- `prompt.txt`

## What's in here

| File | What it is |
|---|---|
| `A3EssayAnalysis.ipynb` | Our shared notebook. Sections 1–2 (Part A) are done. Sections 3 (B) and 4 (C) are empty for now. |
| `A3_cleaned_team.csv` | Not in the repo. Running the notebook makes it: the cleaned data (346 essays) with our labels. **Use this instead of the raw class file.** |
| `report/PartA_Prediction_Quality.md` | Part A's section of the report (cleaning, labels, metrics, thresholds, prevalence). |
| `figures/` | Charts the notebook makes, ready for the report. |
| `part1_our_essays/` | Our 6 essays from Part 1 and their detector results. Useful for the intervention. |
| `prompt.txt` | AI prompts used so far. Add yours. |

## Running the notebook

- **On CodeBench:** upload `A3EssayAnalysis.ipynb` into the "Assignment3 Analyze AI Detectors" folder and run all cells. It finds the data in `/srv/shared/AIDetector` by itself.
- **On your laptop:** copy CodeBench's `/srv/shared/AIDetector` folder into `data/codebench/`, then run all cells. You'll need pandas, numpy, matplotlib and scikit-learn.

**This repo is public, so don't commit the class's data.** That means:
- no essays, and no raw or cleaned class CSV (`data/` and `A3_cleaned_team.csv` are already in `.gitignore`)
- no notebook outputs that list individual essays (rows with IDs, grades or authorship); clear those outputs before you commit

A lot of students said no to sharing their essays.

## Decisions everyone should use

- **Labels (`y_true`, 1 = AI):** "Entirely written by me" and "grammar corrected by AI" count as **human**. "Partly AI" and "AI-generated" count as **AI**. If a detector flags a grammar-corrected essay, that's a false positive. The `pure` column marks the fully human and fully AI essays only.
- **Detector cutoff:** an essay counts as flagged if the score is **50% or higher**, unless you're testing other cutoffs.
- **Cleaning:** 34 scores were typed in backwards (like a "Human" label with a 100% AI score), so we flipped them. Those rows are marked in `score_flipped`. We also removed 6 duplicates. Details are in notebook section 1.

Extra columns in the cleaned file: `words` (essay length), `score_flipped`, `y_true`, `pure`.

## Roles

- **A (Data and prediction quality):** done. Notebook sections 1–2 and `report/PartA_Prediction_Quality.md`.
- **B (Fairness and error analysis):** which essays get misclassified, and whether the detectors miss the same ones. Compare error rates by class, topic, grade, authorship and text features like length (essay texts are in `/srv/shared/AIDetector/A3Essays`). Check for prediction bias and Simpson's paradox.
- **C (Intervention and final report):**
  - run the intervention on a few essays, within the detectors' free usage limits
  - write the recommendation section
  - compile the PDF, the AI-use section and `prompt.txt`
  - merge everyone's code and submit the notebook on CodeBench

Notebooks are painful to merge in git. It's easier for B and C to work in their own notebooks and paste their cells into `A3EssayAnalysis.ipynb` at the end.

## Our Part 1 essays in the class data

| File | Class ID | Authorship | GPTZero | Originality | Sapling | Pangram |
|---|---|---|---|---|---|---|
| 1_human_news_frame | 8719 | Entirely written by me | 7 | 72 | 97.5 | 100 |
| 2_human_surveillance | 18279 | Entirely written by me | 6 | 92 | 73 | 77 |
| 3_ai_news_frame | 5687 | AI-generated | 100 | 96 | 97.5 | 100 |
| 4_ai_surveillance | 21895 | AI-generated | 100 | 96 | 97.2 | 100 |
| 5_human_grammar_ai_medbeds | 10715 | Grammar corrected by AI | 100 | 94 | 86.7 | 100 |
| 6_partly_ai_policy_memo | 26624 | Partly AI | 100 | 92 | 97.4 | 100 |

Essays 1 and 3 answer the same prompt, and so do 2 and 4. That gives matched human/AI pairs for the intervention. Essay 5 (10715) is one of the 10 human essays that all four detectors flag at 80%+, and we know it's a real false positive.

## Open question

The starter notebook says to submit the code as `A3_code.ipynb`, but the assignment page says `A3EssayAnalysis.ipynb`. We should check which one the professor wants.
