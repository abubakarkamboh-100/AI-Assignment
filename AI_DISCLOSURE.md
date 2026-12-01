# AI Use Disclosure
## A1 — Breast Cancer Diagnosis

I used Claude (Anthropic) for building the notebook structure and boilerplate code (data loading, pipelines, grid search, threshold study, plotting helpers) and for debugging environment errors. The following parts were substantially assisted by AI: the A1 notebook code cells and the data/README.md. I verified this content by running the notebook with Restart & Run All, reading each output, checking the pipeline for leakage (scaler fitted inside the Pipeline on training data only, test set used once, best model chosen by CV F1, threshold chosen on training out-of-fold predictions), and checking the code against the scikit-learn documentation. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## A2 — Concrete Compressive Strength

I used Claude (Anthropic) for building the notebook structure and boilerplate code (data loading with a fallback, pipelines, grid search, plotting helpers) and for debugging environment errors. The following parts were substantially assisted by AI: the A2 notebook code cells and the data/README.md. I verified this content by running the notebook with Restart & Run All, reading each output, checking the pipeline for leakage (scaler and feature engineering fitted inside the Pipeline on training data only, test set used once, best model chosen by CV RMSE), and checking the code against the scikit-learn documentation. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## A3 — Dry Bean Variety Recognition

I used Claude (Anthropic) for building the notebook structure and boilerplate code (data loading with a fallback, pipelines, validation-set tuning, class-weight comparison, PCA study, plotting helpers) and for debugging environment errors. The following parts were substantially assisted by AI: the A3 notebook code cells and the data/README.md. I verified this content by running the notebook with Restart & Run All, reading each output, checking the pipeline for leakage (scaler and PCA fitted on training data only, hyperparameters tuned on the validation set, test set used once, best model chosen by validation macro-F1), and checking the code against the scikit-learn documentation. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## B1 — Detecting Fraudulent Job Postings

I used Claude (Anthropic) for building the notebook structure and boilerplate code (data loading, feature construction, ColumnTransformer and TF-IDF setup, validation-set tuning, threshold selection, ablation, plotting helpers) and for debugging environment errors. The following parts were substantially assisted by AI: the B1 notebook code cells and the data/README.md. I verified this content by running the notebook with Restart & Run All, reading each output, checking the pipeline for leakage (scaler, one-hot encoder and TF-IDF fitted on the training split only, hyperparameters and the decision threshold chosen on the validation set, test set used once, best model chosen by validation PR-AUC), and checking the code against the scikit-learn and LightGBM documentation. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## B2 - Predicting Wine Critic Scores

I used Claude (Anthropic) to draft the B2 notebook structure and code (data cleaning, feature pipeline, model tuning, ablation, error analysis), to help debug errors, and later to draft and format the report. The following parts were generated or substantially assisted by AI: the notebook cells and the report sections. I verified this content by running the notebook in Google Colab, reading each output, and checking every number in the report against the notebook output and the saved CSV tables. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

# AI Use Disclosure: Task B3 (Predicting Star Ratings of E-Commerce Clothing Reviews)

Student: Muhammad Abubakar | Roll No. 70177391 | Section C

I used Claude (Anthropic, Sonnet 5.5) to generate the first version of the B3 notebook code (data cleaning, TF-IDF and structured feature pipeline, model tuning on the validation set, class-weight comparison, ablation, 3-class re-framing, plots and summary tables) and to write the data README and requirements file. The following parts were generated or substantially assisted by AI: all code cells of `B3_notebook.ipynb`, `data/README.md`, `requirements.txt`.

I verified this content by [EDIT THIS: for example, running the notebook on Google Colab from top to bottom, reading each cell, and checking the code against the scikit-learn documentation and course slides]. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

Note: the Analysis, Conclusion and report text are written by me, [EDIT THIS: confirm this is true, or state which parts AI helped with].

## C1 — English-to-Urdu Neural Machine Translation

I used Claude (Anthropic) for building the notebook structure and boilerplate code (data loading with a fallback, cleaning filters, SentencePiece tokenisation, the GRU encoder-decoder with attention, the training loop with checkpoints and early stopping, greedy and beam-search decoding, evaluation with sacreBLEU/chrF, plotting helpers) and for debugging environment errors. The following parts were substantially assisted by AI: the C1 notebook code cells and the data/README.md. I verified this content by running the notebook with Restart & Run All on Google Colab with a GPU, reading each output, checking the pipeline for leakage (cleaning and tokenizer training on the training data only, training sources that appear in validation/test removed, early stopping on validation loss, test set used only for final evaluation), and checking the code against the PyTorch, SentencePiece, sacreBLEU and Hugging Face documentation. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## C2 — Abstractive Summarisation of BBC News Articles (XSum)

I used Claude (Anthropic) for generating and debugging the notebook code (data loading, the GRU encoder-decoder with attention, the t5-small fine-tuning loop, the evaluation code) and the Colab run instructions, and for drafting and typesetting the C2 report from the result tables produced by my notebook. The following parts were generated or substantially assisted by AI: the code cells of `C2_notebook.ipynb` and the text of the C2 report. I verified this content by running the notebook with Restart & Run All on Google Colab, reading each output, reading 20 of the generated summaries myself, and checking every number in the report against the saved CSV outputs in `figures/`. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## C3 — Image Captioning with a CNN Encoder and an LSTM Decoder (Flickr8k)

I used Claude (Anthropic) for generating and debugging the notebook code (data loading and split by image, CNN feature extraction, the merge-architecture LSTM decoder, greedy and beam search decoding, BLEU evaluation) and the Colab run instructions, and for drafting and typesetting the C3 report from the result tables produced by my notebook. The following parts were generated or substantially assisted by AI: the code cells of `C3_notebook.ipynb` and the text of the C3 report. I verified this content by running the notebook with Restart & Run All on Google Colab, reading each output, looking at the generated captions and example images myself, and checking every number in the report against the saved CSV outputs in `figures/`. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.


