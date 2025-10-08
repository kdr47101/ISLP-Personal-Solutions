# ISLP (Python) — Exercise Solutions

A personal set of solutions for the **exercises and labs** in  
*An Introduction to Statistical Learning with Applications in Python* (ISLP).

> this repository is **not** affiliated with the authors. It’s a study resource that follows the book’s flow, recreates labs, and documents reasoning behind each solution.

---

## Book Roadmap (What Each Chapter Covers)

This repo mirrors the book’s structure so you can work chapter-by-chapter:

- **Ch 2 — Statistical Learning Basics & KNN**  
  Key terminology (features, response, training/test error), bias–variance trade-off, and the K-Nearest Neighbors classifier.

- **Ch 3 — Linear Regression**  
  Simple and multiple linear regression, diagnostics, inference, and extensions; the foundation for all regression methods.

- **Ch 4 — Classification (Logistic & LDA)**  
  Logistic regression, Linear Discriminant Analysis (LDA), and evaluation tools for classical classification.

- **Ch 5 — Resampling Methods**  
  Cross-validation and the bootstrap for estimating model accuracy and choosing among competing methods.

- **Ch 6 — Linear Model Selection & Regularization**  
  When linear still shines: subset/stepwise selection, ridge, lasso, principal components regression, and related improvements.

- **Ch 7 — Moving Beyond Linearity**  
  Non-linear methods for single-input problems and additive models for multiple inputs.

- **Ch 8 — Tree-Based Methods**  
  Decision trees, bagging, random forests, and boosting.

- **Ch 9 — Support Vector Machines**  
  Linear and non-linear SVMs for classification (and margins/kernels intuition).

- **Ch 10 — Deep Learning (Intro)**  
  Neural networks for regression/classification and practical considerations.

- **Ch 11 — Survival Analysis**  
  Models for censored outcomes (time-to-event).

- **Ch 12 — Unsupervised Learning**  
  PCA, K-means, hierarchical clustering, and accessing `USArrests` from Python.

- **Ch 13 — Multiple Testing**  
  Controlling error rates when testing many hypotheses.

> In the book, sections/exercises marked with a special symbol indicate more challenging content. We include those, too, with extra commentary.

---

## Labs & Reproducibility

Each chapter includes Python labs. Results can differ across Python/package versions. We pin dependencies and note any discrepancies versus the book’s reported outputs.

- Primary package: **`islp`** (book’s Python package)  
- One dataset (`USArrests`) comes from base R but is accessible in Python (see Ch 12).

---

## Datasets Used in Labs & Exercises

Most datasets are included in the **ISLP** package. `USArrests` ships with base R (we show how to load it from Python).

| Name        | Description                                                                 |
|-------------|------------------------------------------------------------------------------|
| Auto        | Gas mileage, horsepower, and other car attributes.                          |
| Bikeshare   | Hourly usage for a bike share in Washington, DC.                            |
| Boston      | Housing values and related census information for Boston tracts.            |
| BrainCancer | Survival times for patients diagnosed with brain cancer.                    |
| Caravan     | Individuals offered caravan insurance.                                      |
| Carseats    | Car seat sales across 400 stores.                                           |
| College     | USA college demographics, tuition, and related features.                    |
| Credit      | Credit card debt information for 400 customers.                             |
| Default     | Customer default records for a credit card company.                         |
| Fund        | Returns of 2,000 hedge funds over 50 months.                                |
| Hitters     | Baseball player records and salaries.                                       |
| Khan        | Gene expression for four cancer types.                                      |
| NCI60       | Gene expression for 64 cancer cell lines.                                   |
| NYSE        | Returns, volatility, and volume for the NYSE.                               |
| OJ          | Sales for Citrus Hill vs. Minute Maid orange juice.                         |
| Portfolio   | Past asset values for portfolio allocation.                                 |
| Publication | Time to publication for 244 clinical trials.                                |
| Smarket     | Daily % returns for S&P 500 over 5 years.                                   |
| USArrests   | Crime statistics per 100,000 residents in 50 US states.                     |
| Wage        | Income survey for men in the central Atlantic US region.                    |
| Weekly      | 1,089 weekly stock market returns over 21 years.                            |

---

## Repository Layout

