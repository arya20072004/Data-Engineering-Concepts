# Data Engineering Concepts

Lab notebooks on cleaning data, exploring it and finding patterns in it.

| Notebook | What it covers |
|---|---|
| `DEC_Lab_2.ipynb` | Cleaning hotel bookings: missing values, duplicates, types and sorting |
| `DECLab3.ipynb` | Scaling, a correlation heat map, charts and binning on the same data |
| `Market Basket Analysis Using apyori  package.ipynb` | Products often bought together, using the Apriori algorithm. It finds 48 rules in 7,500 shop transactions |
| `clustering.ipynb` | K-Means and hierarchical clustering on diabetes data |
| `classification.ipynb` | Loads and checks a dataset for classification. Unfinished, see below |

You can read the saved results on GitHub without running anything.

## Run them

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn scipy apyori
jupyter notebook
```

The datasets aren't in this repo. Put your own copies in this folder under the names the notebooks use: `hotel_booking.csv`, `store_data.csv`, `diabetes.csv`, `KNNAlgorithmDataset.csv`, `train_clean.csv` and `test_clean.csv`.

The last cell of `DEC_Lab_2.ipynb` only works in Google Colab.

## Known problem

In `classification.ipynb`, the KNN step was never written and the Naive Bayes cell stops with an error, so there are no classification results.

---

Made by Arya Borhade. More projects on [my portfolio](https://arya-borhade.vercel.app/).
