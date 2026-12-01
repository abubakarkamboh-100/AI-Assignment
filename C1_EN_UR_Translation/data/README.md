# C1 data: OPUS-100 English-Urdu

Source: Hugging Face, Helsinki-NLP/opus-100, config en-ur
https://huggingface.co/datasets/Helsinki-NLP/opus-100

The notebook downloads it automatically:

    from datasets import load_dataset
    en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")

About 1M training pairs, 2,000 validation pairs and 2,000 test pairs. A cleaned random subset (80,000 pairs) is used for training.

Pretrained model (Model 2): https://huggingface.co/Helsinki-NLP/opus-mt-en-ur (downloaded automatically by the notebook).

## If the automatic download fails

Save the three splits as tab-separated files with NO header and two columns (English, Urdu):

- `data/train.tsv`
- `data/validation.tsv`
- `data/test.tsv`

The notebook uses them automatically when the download is not possible.

## Do not commit to GitHub

Add these lines to the repository `.gitignore` (model checkpoints are larger than 50 MB):

    checkpoints/
    data/*.tsv
    models/train_*.txt
