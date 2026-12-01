# B1 – Answers to the task's analysis questions
All numbers are from the B1 notebook run (test set, fraud = positive class).

**Q1. Why is accuracy a poor metric here? What accuracy does an "always real" model get?**
Only 4.84% of postings are fraudulent (866 of 17,880). A model that always says "real" gets accuracy 0.9515 on the test set (0.9516 on all data) but catches no fraud: recall 0, F1 0. Accuracy rewards the majority class, so a high value says little. LightGBM reaches 0.9907, only about 4 points above the trivial rule. F1 (fraud) and PR-AUC are used instead. A no-skill model has PR-AUC of about 0.048, so LightGBM's 0.9585 is a real gain.

**Q2. Does combining text and structured features beat either alone? By how much?**
Yes (LightGBM, same hyperparameters, test set):

| Features | Precision | Recall | F1 | PR-AUC | Missed frauds |
|---|---|---|---|---|---|
| Structured only | 0.8763 | 0.6538 | 0.7489 | 0.8686 | 45 |
| Text only | 0.9189 | 0.7846 | 0.8465 | 0.9179 | 28 |
| Combined | 0.9412 | 0.8615 | 0.8996 | 0.9585 | 18 |

Combined F1 is +0.151 over structured-only and +0.053 over text-only. PR-AUC rises by 0.090 and 0.041. Text gives most of the signal; structured fields add a smaller gain on top.
Caveat: one split and 130 test frauds, and the ablation was not re-tuned per feature set.

**Q3. Which words and structured features indicate fraud? Show a few false positives and explain them.**
- Fraud words (Logistic Regression coefficients): "link urltoken" 12.46, "accion" 9.53, "money" 8.50, "timejob" 8.26, "phonetoken" 7.78, "earn" 6.07. These posts push the reader to a link or phone number and stress earnings.
- Genuine words: "reliable", "english", "client", "experience", "software".
- Structured features pointing to fraud: Accounting industry 3.22, Oil & Energy 2.86, missing description 2.55, missing company profile 1.30. Pointing away: Health Care Provider function -5.30, Internet industry -4.21, Temporary type -3.06, missing requirements -2.44.
- Raw rates: no company logo 15.93% fraud vs 1.99% with logo; no screening questions 6.78% vs 2.84%; telecommuting 8.34% vs 4.69%.
- Country and industry coefficients come from small groups; read them with care. They are from Logistic Regression, not LightGBM.

False positives: LightGBM flags 7 real postings. All 7 have no company logo and no company profile, the pattern with the highest fraud rate.
- Receptionist, San Antonio (score 0.856): no logo and no profile.
- Sales Consultant, SF Bay Area (0.661): part-time, sell a clothing line, commission pay. This wording resembles direct-sales scams.
- Researcher, Philippines (0.586): the description is corrupted ("#NAME?"), so the model has almost no text to judge.
The labels say "real", but the model's evidence looks like fraud. These are mistakes of the model, and also show that logo and profile are strong but not perfect signals.

**Limitations to state in the viva:** single split; 130 test frauds (one post = 0.8 recall points); 2,188 repeated cleaned texts (12.2%) kept, which may sit in both train and test and inflate scores; the three models are within noise (val PR-AUC 0.9626 / 0.9623 / 0.9618).
