# B3 data: Women's E-Commerce Clothing Reviews

The dataset is not committed to GitHub (assignment rule). Download it yourself.

- Source: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- File needed: `Womens Clothing E-Commerce Reviews.csv` (23,486 rows, 10 columns plus an index column)

## Google Colab (recommended)

1. Download the CSV from the Kaggle page above (free Kaggle account needed).
2. In Google Drive create this folder and put the CSV in it:
   `My Drive / AI101-ML-Assignment-70177391 / B3_Clothing_Reviews / data /`
3. Open `B3_notebook.ipynb` in Colab and choose Runtime, then Run all. Allow the Google Drive permission popup.
4. If the CSV is not found, the notebook tries `kagglehub`, which can ask for a Kaggle login. Placing the file in Drive avoids this.

## Local machine

Put `Womens Clothing E-Commerce Reviews.csv` in this `data/` folder and run the notebook from the `B3_Clothing_Reviews` folder.

## Kaggle API alternative

```
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
```

## Leakage note

The column `Recommended IND` is never used as an input. The customer fills it in together with the star rating, so it would not be known when the prediction is needed.
