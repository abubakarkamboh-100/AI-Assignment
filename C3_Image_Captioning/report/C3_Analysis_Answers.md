# C3 Analysis Answers — Image Captioning with CNN Encoder and LSTM Decoder

**Student:** Muhammad Abubakar  
**SAP ID:** 70177391  
**Section:** C

## 1. Does beam search improve BLEU, and does it make captions more generic?

Yes. Beam search with k=3 improved test BLEU-4 over greedy decoding for both models. ResNet-50 increased from 15.16 to 18.24, and EfficientNet-B0 increased from 15.18 to 17.64. Beam k=5 produced 17.83 for ResNet-50 and 17.92 for EfficientNet-B0. Thus, k=3 gave the best test BLEU-4 for ResNet-50, while k=5 was slightly better than k=3 for EfficientNet-B0.

However, beam search did not remove generic captions. The most common dog-running caption appeared dozens of times. Larger beam width did not consistently increase diversity: EfficientNet-B0 had 468 distinct captions with k=3 but 418 with k=5. This suggests that beam search can improve n-gram overlap while still favouring high-probability, familiar sentence patterns.

## 2. Why do models produce safe, repetitive captions? What does the distinct-word count show?

The decoder learns frequent caption patterns from the training set. When image features do not provide enough discriminative information, the language model can prefer common, safe phrases such as descriptions of a dog running through grass. These phrases are linguistically plausible and have high learned probability, even when they do not capture all image details.

The generated captions use only 171–198 distinct words, depending on model and decoding, whereas the five human references together contain 3,359 distinct words. Generated distinct-caption percentages range from 38.31% to 44.73%, compared with 99.82% for the human references. The most common generated caption occurs 69–108 times. These figures show substantially lower lexical and sentence diversity than the references.

## 3. Which errors are common: counting, colours, actions, or biased assumptions (e.g. gender)?

The word-group statistics point to two notable issues. First, generated captions rarely include number words: the reported rates are 0.00–0.55%, compared with 19.93% in human references. This suggests weak counting or number grounding. Second, colour words appear in 65.54–71.22% of generated captions, compared with 35.14% of references, suggesting that the models may overuse colour descriptions.

There is also a gender-word skew. “Man” occurs in 37.40–39.05% of greedy captions, compared with 20.26% of human references. “Woman” and “girl” are generally less frequent in generated captions than in references. This is evidence of an aggregate tendency and should not be interpreted as proving that every individual caption makes a biased assumption. The supplied table does not separately measure action errors, so their frequency cannot be quantified from these results alone.

## Key test results

- Best test BLEU-4: ResNet-50 + beam k=3 = **18.24**.
- Best validation BLEU-4: EfficientNet-B0 + beam k=3 = **18.31**.
- Training time: ResNet-50 **1.84 min**; EfficientNet-B0 **1.82 min**.
- Training/validation loss at epoch 30: ResNet-50 **2.8104 / 2.7300**; EfficientNet-B0 **2.8365 / 2.7540**.

## Limitations

The experiment uses a relatively small caption dataset and a restricted vocabulary. Both CNN encoders are frozen, and the decoder uses a merge architecture rather than spatial attention. BLEU measures n-gram overlap and does not fully assess factual grounding or semantic correctness. The supplied outputs do not include reference captions for the six example rows in the text, so the report discusses their provided quality labels and generated captions without inventing reference wording.
