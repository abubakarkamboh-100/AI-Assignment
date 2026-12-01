# A1 data: Breast Cancer Wisconsin (Diagnostic)

Source: UCI Machine Learning Repository, dataset id 17
https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

No manual download is needed. The notebook loads the same data with:

    from sklearn.datasets import load_breast_cancer

569 samples, 30 features, 212 malignant and 357 benign. In scikit-learn the target is 0 = malignant, 1 = benign; the notebook flips it so malignant = 1 (positive class).

Do not commit data files to GitHub.
