# ML Practice Notebooks

Smaller practice projects and from-scratch implementations. Not production work --
each subfolder is one notebook exploring a specific technique or dataset.

| Notebook | Description |
|---|---|
| [`calories-tracker`](calories-tracker/) | Calories burned, from exercise data |
| [`cnn-from-scratch`](cnn-from-scratch/) | CNN layers in NumPy, forward and backward |
| [`customer-churn`](customer-churn/) | Telco churn data cleaning and EDA |
| [`decision-trees`](decision-trees/) | Gini and entropy worked through by hand |
| [`house-prices`](house-prices/) | House price regression |
| [`linear-regression-pytorch`](linear-regression-pytorch/) | Linear regression, from raw tensors to `nn.Linear` |
| [`linear-regression-easy`](linear-regression-easy/) | Gradient descent for one feature, in plain Python |
| [`linear-regression-scratch`](linear-regression-scratch/) | A NumPy linear regression class |
| [`logistic-regression-pytorch`](logistic-regression-pytorch/) | Binary classification with a custom `nn.Module` |
| [`neural-net-from-scratch`](neural-net-from-scratch/) | Placeholder for a NumPy digit classifier |
| [`sales-forecasting`](sales-forecasting/) | Placeholder for store sales forecasting |
| [`sentiment-analysis-incomplete`](sentiment-analysis-incomplete/) | IMDB text cleaning with spaCy |
| [`sentiment-analysis`](sentiment-analysis/) | Product review loading and labeling |
| [`stock-prediction`](stock-prediction/) | S&P 500 direction with walk-forward backtesting |

## Setup

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

The spaCy model is only needed for `sentiment-analysis-incomplete`. Some notebooks were written in Google Colab and expect you to supply the CSV file they load.
