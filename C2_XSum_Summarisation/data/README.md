# C2 data: XSum (Extreme Summarisation)

No manual download is needed. The notebook loads the data with

    from datasets import load_dataset
    load_dataset("EdinburghNLP/xsum")

and then draws **20,000 train / 1,000 validation / 1,000 test** articles from the official splits with seed 42.

Source: https://huggingface.co/datasets/EdinburghNLP/xsum
Paper: S. Narayan, S. B. Cohen, M. Lapata, EMNLP 2018.

## Fallback (only if the Hugging Face download fails)
Save the three official splits in this folder as `xsum_train`, `xsum_validation` and `xsum_test`
(`.parquet` or `.jsonl`) with the columns `document` and `summary`.

## Do not commit
Data files and model checkpoints (`checkpoints/`, `*.pt`) must not be committed to GitHub (files over 50 MB).
