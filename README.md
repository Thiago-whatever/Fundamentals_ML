# Fundamentals_ML

Course repository for **MSIS 510 – Fundamentals of Machine Learning**. It holds in-class notebooks, homework assignments, case studies, and the datasets they use, all in Python (pandas, NumPy, scikit-learn, statsmodels, and a few others).

## Repository layout

| Folder | Topic | Contents |
|---|---|---|
| `Clustering/` | K-means and data normalization | `MovieRecommender_K-Means.ipynb` (movie clustering on MovieLens), `Normalization.ipynb` (scaling the WHO dataset), `BlackJackSimulation.ipynb` (Monte Carlo estimate of blackjack probability). Data: `WHO.csv`, `movieLens-2.txt`. |
| `LinearRegressions/` | Linear regression | `WinePrediction.ipynb` – predicting wine price from weather, vintage, and French population variables, including checks for multicollinearity and p-values. Data: `Wine-3.csv`, `WineTest-3.csv`. |
| `LogisticRegressions_CART_ClassificationTrees/` | Logistic regression and classification trees | `CART_Legal.ipynb` (predicting Supreme Court case outcomes), `Regression_Framingham.ipynb` (heart-disease risk, with a discussion of why accuracy alone is misleading). Data: `Framingham-2-1.csv`, `Stevens-2-1.csv`. |
| `Regularization_CrossValidation_Causality/` | Regularization, cross-validation, causal inference | `Regularization.ipynb` (Ridge and Lasso regularization on Framingham mortality data), `CrossValidation.ipynb` (cross-validation and random forests), `Causal.ipynb` (regression on smartphone sales to separate correlation from causation). Data: `Stevens-2-1.csv`, `smartphone_sales-1-1-1.csv`. |
| `NeuralNetworks/` | Neural networks | `NeuralNetwork.ipynb` – Fashion-MNIST classification comparing a majority-class baseline, one-vs-rest logistic regression, a dense network (128/64 sigmoid units), and a CNN (32/64 filters). Loads data through TensorFlow/Keras. |
| `Homework/` | Graded assignments and cases | Assignments 1–4 and Cases 1–4 (see below). |

### Homework

- **Assignment 1** – Basics of calculations, vectors, matrices and data frames, CSV handling, and basic statistics/plotting (`quiz-1-1-1.ipynb`, CEO compensation data).
- **Assignment 2** – Linear regression on CEO compensation (`quiz_2-3.ipynb`, using statsmodels).
- **Assignment 3** – Logistic regression on Titanic passengers, including train/test splitting (`quiz_3-2.ipynb`).
- **Assignment 4** – Classification on Titanic passengers with scikit-learn (`quiz_4 (1)-2.ipynb`).
- **Case 1 – Milagro** – Predicting store profitability for a fast-casual restaurant chain. Includes a walkthrough of the original model, follow-up analysis, and a sample notebook (`Case1.ipynb`, `sample/milagro-1.ipynb`). Data: train/test store data and site constants.
- **Case 2 – Parole violators** – Logistic regression on parolee data to predict violations of parole terms (`Case2.ipynb`). Data: `Parole-2-1.csv`.
- **Case 3 – Political persuasion** – Measuring whether a campaign flyer moved voters, and which predictors explain who was persuaded (`Case3.ipynb`). Data: `Voter-Persuasion-1.csv`.
- **Case 4 – Consumer segmentation and fish-market pricing**
  - `Case4_BathSoap.ipynb` (Part 1): segmenting bath soap households by purchase behavior and brand loyalty.
  - `Case4_FultonFishMarket.ipynb` (Part 2): Fulton Fish Market (Graddy 1995) – exploring price and quantity over time and estimating demand with instrumental variables (linearmodels).

Each case folder also contains the original case PDF and question sheet, plus an HTML export of the notebook where one was provided.

## Setup

The conda environment is defined in [`environment.yml`](environment.yml):

```bash
conda env create -f environment.yml
conda activate FundamentalsML
```

Most notebooks read their data with relative paths such as `./data/...`, so open them from their own folder (or run Jupyter from the repository root and adjust the path). Two notebooks download their data from URLs instead: `Regularization.ipynb` and `Homework/Assignment 2/quiz_2-3.ipynb`.

## Notes

- `Homework/Case 1/sample/milagro-1.ipynb` has a hard-coded local path (`/Downloads/...`) and needs that path changed before it runs.
- Some notebooks contain commentary in Spanish and English.
