# A3 data: Dry Bean Dataset

Source: UCI Machine Learning Repository, dataset id 602
https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

The notebook downloads it automatically with:

    from ucimlrepo import fetch_ucirepo
    dry_bean = fetch_ucirepo(id=602)

If the download fails, get the data manually and save it as `data/dry_bean.csv`:

1. Open the UCI link above and click Download.
2. Open the Excel file (Dry_Bean_Dataset.xlsx), keep the single header row, and save as CSV.
3. The CSV must have 17 columns: the 16 numeric features first and the class name (Barbunya, Bombay, Cali, Dermason, Horoz, Seker, Sira) as the LAST column.
4. Put it at `A3_Dry_Bean/data/dry_bean.csv`.

13,611 samples, 16 features, 7 classes. Do not commit the dataset to GitHub.
