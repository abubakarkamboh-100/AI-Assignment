# C4 — Answers to the Analysis Questions

## 1. Why does Lead-1 do relatively poorly on XSum compared with other news datasets?
XSum references are highly abstractive: journalists write a short summary of the central event rather than simply copying the opening sentence. The first sentence may provide background, context or a hook instead of the main point. Therefore, Lead-1 often has low word overlap with the reference, which reduces ROUGE-1, ROUGE-2 and ROUGE-L.

## 2. Read 20 of Model 2's summaries: how many contain a fact that is not in the article?
The supplied experiment material does not contain the 20 article-summary pairs or a completed manual audit. The exact number cannot be determined from the available metrics and must not be guessed. Complete `figures/hallucination_check_20.csv` by reading 20 T5 summaries against their original articles and recording unsupported claims. Then count rows marked `yes` in `unsupported_fact`.

## 3. What does truncating the input cost? Do repeated phrases appear in Model 1's output, and why?
43.10% of test articles exceed 400 tokens. Reference word-type coverage is 62.48% when using the full article and 59.49% using only the first 400 tokens: a reduction of 2.99 percentage points. The GRU output has repeated trigrams in 19.3% and repeated bigrams in 46.6% of summaries; 40.5% contain `<unk>`. Repetition can arise from autoregressive decoding errors, limited training data/model capacity and exposure bias. The unknown-token rate also indicates vocabulary coverage limitations. T5-small has lower repetition (0.7% repeated trigrams; 8.6% repeated bigrams).

## Important evidence limitation
The five row-level examples and the 20-summary factuality audit were not present in the supplied results. Their CSV files are blank templates rather than invented examples or fabricated audit decisions.
