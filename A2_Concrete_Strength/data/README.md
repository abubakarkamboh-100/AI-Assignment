# A2 data: Concrete Compressive Strength

Source: UCI Machine Learning Repository, dataset id 165
https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

The notebook downloads it automatically with:

    from ucimlrepo import fetch_ucirepo
    concrete = fetch_ucirepo(id=165)

If the download fails, get the data manually and save it as `data/concrete.csv`:

1. Open the UCI link above and click Download.
2. Open the Excel file, keep the single header row, and save as CSV.
3. The CSV must have 9 columns in this order: cement, slag, fly ash, water, superplasticizer, coarse aggregate, fine aggregate, age, strength. Column names do not matter, the order does.
4. Put it at `A2_Concrete_Strength/data/concrete.csv`.

Do not commit the dataset to GitHub.
