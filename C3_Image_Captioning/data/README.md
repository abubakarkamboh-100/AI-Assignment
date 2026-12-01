# C3 data: Flickr8k

8,091 images with 5 captions each (40,455 captions).
Source: https://www.kaggle.com/datasets/adityajn105/flickr8k
Paper: M. Hodosh, P. Young, J. Hockenmaier, JAIR 47, 2013.

## Automatic download (default)
The notebook looks for the data in this order:
1. this `data/` folder (images + `captions.txt`),
2. the Kaggle input folder `/kaggle/input/...` (Kaggle Notebooks: `Add Input` -> `adityajn105/flickr8k`),
3. a download with `kagglehub` (`kagglehub.dataset_download("adityajn105/flickr8k")`).

## Manual download (if the automatic download fails)
1. Open the Kaggle link above (free account), click Download.
2. Unzip it. You need the `Images` folder (the .jpg files) and `captions.txt` (columns `image,caption`).
3. Put both inside this `data/` folder (on Colab: `My Drive/AI101-ML-Assignment-70177391/C3_Image_Captioning/data`).

## Do not commit
Images, cached features (`features/`) and checkpoints (`checkpoints/`, `*.pt`, `*.npy`) must not be committed to GitHub.
