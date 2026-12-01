# C1 Analysis Answers — English-to-Urdu Neural Machine Translation

**Student:** Muhammad Abubakar  
**SAP ID:** 70177391  
**Section:** C  
**Dataset:** OPUS-100, English–Urdu (`Helsinki-NLP/opus-100`, `en-ur`)

## 1. How large is the gap between the trained model and the pretrained model, and why? Could the pretrained model have seen similar OPUS data during training?

On the 2,000-pair test set, the trained GRU-attention model with beam search achieved **5.607 BLEU** and **20.816 chrF**. The pretrained `Helsinki-NLP/opus-mt-en-ur` model achieved **25.727 BLEU** and **46.417 chrF**. The pretrained model is therefore ahead by **20.120 BLEU points** and **25.601 chrF points**. Beam search improved the trained model over greedy decoding (BLEU 4.781 to 5.607; chrF 20.090 to 20.816), but did not close the gap.

A likely explanation is that the pretrained Marian model benefits from a much larger and more diverse pretraining corpus and a stronger learned translation representation, while Model 1 was trained from scratch on only 80,000 selected pairs. OPUS-100 itself aggregates data from multiple sources. The pretrained model could have encountered related OPUS data or similar translations during pretraining, which may create overlap or contamination risk. The supplied results do not establish whether exact test examples were present in its training data, so contamination cannot be confirmed.

## 2. Which errors dominate: word order, untranslated/UNK words, repetition or hallucination?

The error indicators show that **repetition and untranslated/unknown output are prominent** in Model 1. Repeated-trigram rates were 22.15% for greedy decoding and 23.95% for beam search. Latin-letter content appeared in 13.05% and 11.30% of outputs, while UNK symbols appeared in 13.35% and 11.25%, respectively. Beam search improved the aggregate scores but did not reduce repetition. The pretrained model had much lower corresponding indicators: 8.20% repeated trigrams, 1.40% Latin letters and 0.00% UNK symbols.

The examples also show semantic errors and omissions. For example, the trained model produced an unrelated Urdu sentence for “Snowden is still in hiding,” and it failed to preserve much of the long passage about Jesus. These examples are consistent with hallucination or content omission. Word-order errors may also occur because English and Urdu have different typical word orders, but the supplied error table does not quantify word-order errors separately. Therefore, the strongest measured evidence is for repetition, Latin/UNK output, with qualitative examples of semantic errors and omissions.

## 3. How does quality change with sentence length, and does beam search help?

Beam search improved Model 1's BLEU in every reported source-length bucket. For example, BLEU increased from 1.74 to 5.00 for 1–5 words, from 7.16 to 8.30 for 16–20 words, and from 2.70 to 3.17 for 31+ words. Model 1's best beam BLEU was 8.30 for the 16–20-word bucket, while the 31+ bucket was much weaker at 3.17. This indicates that longer inputs are especially difficult for the trained model.

The pretrained model remained substantially stronger across all buckets, with BLEU values between 23.11 and 27.93. Beam search therefore helps the trained model modestly, but the improvement is small relative to the gap between the trained and pretrained systems.

## Limitations

The trained model used an 80,000-pair subset and a single fixed split. The test set contains 2,000 pairs. The reported metrics are corpus-level automatic measures and do not replace human assessment of meaning and fluency. The very low scores and high repetition/UNK indicators show that the trained model needs further improvement. The supplied log also reports 144.5 minutes of training time while the overall runtime is listed as 12.0 minutes; this discrepancy should be checked against the original notebook before final submission.
