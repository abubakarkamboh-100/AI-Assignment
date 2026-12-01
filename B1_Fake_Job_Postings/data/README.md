# B1 data: Real or Fake Job Posting Prediction (EMSCAD)

Source: Kaggle, shivamb/real-or-fake-fake-jobposting-prediction
https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

File needed: `fake_job_postings.csv` (17,880 rows, 18 columns, 866 fraudulent).

Put it at `B1_Fake_Job_Postings/data/fake_job_postings.csv`.

Option 1 (easiest, no code): open the Kaggle link in your browser (a free Kaggle account is needed), click Download, unzip, and copy `fake_job_postings.csv` into the `data` folder. On Google Colab, upload it to Google Drive at:
`My Drive/AI101-ML-Assignment-70177391/B1_Fake_Job_Postings/data/`
(the notebook creates this folder the first time it runs; you can also create it yourself).

Option 2 (command line, needs a Kaggle API token):

    kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/

The notebook also tries `kagglehub` automatically if the file is missing, but this may need Kaggle login on some accounts, so Option 1 is the safe way.

Do not commit the dataset to GitHub.
