# 🤖 50 Days of Machine Learning

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Days](https://img.shields.io/badge/Days-50-0A66C2)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

A free, structured, day-by-day roadmap that takes you from **Python and math foundations** to a **served, monitored, documented machine learning system** in 50 focused days.

Every day is a single markdown file with the same four sections: **Today's Tasks**, **Task Explanations**, **What You'll Gain**, and a **Dictionary for Developers**. No videos to buy, no course to enroll in — open a day, do the tasks, move on.

---

## 🎯 Who this is for

- Developers who can write basic Python and want a **real ML engineering path**, not a collection of tutorials.
- Bootcamp and university students who need a **sequenced curriculum** with practice checkpoints.
- Self-taught learners who want to finish with a **portfolio**, not just notebooks.

**Prerequisites:** basic programming ability and comfort with the command line. Everything else — NumPy, pandas, statistics, scikit-learn, PyTorch, MLOps — is taught inside the 50 days.

---

## 🗺️ The roadmap at a glance

| Days | Phase | What you learn |
| :---: | :--- | :--- |
| **1-5** | ML Foundations & Python Toolkit | ML types, the ML lifecycle, environments, NumPy, pandas |
| **6-10** | Math Foundations for ML | Linear algebra, calculus and gradients, probability, statistics |
| **11-15** | Data Wrangling & EDA | Data sources, SQL, cleaning, visualization, EDA reporting |
| **16-20** | Feature Engineering & Pipelines | Splits and leakage, scaling, encoding, selection, scikit-learn pipelines |
| **21-25** | Supervised Learning I — Regression | Linear models, bias-variance, regularization, regression metrics |
| **26-30** | Supervised Learning II — Classification | Logistic regression, KNN, Naive Bayes, SVM, thresholds and ROC-AUC |
| **31-35** | Ensembles, Validation & Tuning | Trees, random forests, XGBoost/LightGBM, cross-validation, tuning |
| **36-40** | Unsupervised Learning & Recommenders | Clustering, PCA/t-SNE/UMAP, anomaly detection, recommenders |
| **41-45** | Deep Learning & Modern Architectures | Neural nets, backprop, CNNs, RNN/LSTM, attention and transformers |
| **46-50** | MLOps, Responsible AI & Capstone | Serving, tracking, drift monitoring, explainability, capstone |

Full phase table with goals and content details → **[roadmap.md](./roadmap.md)**

---

## 📦 Practice checkpoints

Every fifth day is a build day. By Day 50 you have ten artifacts, not one.

| Day | Checkpoint |
| :---: | :--- |
| **5** | First dataset walkthrough and problem framing |
| **10** | Gradient descent implemented from scratch |
| **15** | Full EDA report on a real dataset |
| **20** | Leak-free scikit-learn preprocessing pipeline |
| **25** | End-to-end regression project with a model card |
| **30** | Metric-driven classification project with a chosen threshold |
| **35** | Competition-style tabular pipeline with tuned ensembles |
| **40** | Customer segmentation plus a recommender |
| **45** | Deep learning project via transfer learning |
| **50** | Capstone: served, monitored, documented ML system |

---

## 🚀 How to use this repo

1. **Set up once.** Create a virtual environment and install the stack on Day 2 (`numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyterlab`).
2. **Pick your domain on Day 1.** Health, finance, retail, energy — every practice project uses the same domain so your portfolio tells one story.
3. **One day at a time.** Open `days/N.md`, complete Today's Tasks in order, and read the explanations only when you get stuck.
4. **Write things down.** Findings, model cards and retrospectives are part of the tasks, and they are what turns the work into a portfolio.
5. **Don't skip the checkpoint days.** They are where the concepts consolidate.

Suggested pace: one day per weekday, checkpoint days on weekends. Slower is fine — skipping is not.

---

## 📅 Day index

| Day | Topic | Day | Topic |
| :---: | :--- | :---: | :--- |
| **1** | [ML Foundations - What Machine Learning Is and How Projects Actually Run](./days/1.md) | **26** | [Supervised Learning II - Logistic Regression and Decision Boundaries](./days/26.md) |
| **2** | [ML Foundations - Python Environment and Language Essentials](./days/2.md) | **27** | [Supervised Learning II - k-Nearest Neighbors and Naive Bayes](./days/27.md) |
| **3** | [ML Foundations - NumPy and Vectorized Computation](./days/3.md) | **28** | [Supervised Learning II - Support Vector Machines and Kernels](./days/28.md) |
| **4** | [ML Foundations - pandas for Real-World Datasets](./days/4.md) | **29** | [Supervised Learning II - Classification Metrics and Thresholds](./days/29.md) |
| **5** | [ML Foundations - Practice Project & Review](./days/5.md) | **30** | [Supervised Learning II - Practice Project & Review](./days/30.md) |
| **6** | [Math Foundations - Vectors, Matrices and Tensors](./days/6.md) | **31** | [Ensembles - Decision Trees and Random Forests](./days/31.md) |
| **7** | [Math Foundations - Determinants, Eigenvalues and SVD](./days/7.md) | **32** | [Ensembles - Boosting with XGBoost and LightGBM](./days/32.md) |
| **8** | [Math Foundations - Derivatives, Gradients and Gradient Descent](./days/8.md) | **33** | [Ensembles - Cross-Validation and Validation Strategy](./days/33.md) |
| **9** | [Math Foundations - Probability, Bayes and Distributions](./days/9.md) | **34** | [Ensembles - Hyperparameter Tuning and Experiment Tracking](./days/34.md) |
| **10** | [Math Foundations - Statistics & Practice Project](./days/10.md) | **35** | [Ensembles - Practice Project & Review](./days/35.md) |
| **11** | [Data Wrangling - Sources, Formats and APIs](./days/11.md) | **36** | [Unsupervised Learning - k-Means Clustering](./days/36.md) |
| **12** | [Data Wrangling - SQL for Machine Learning Datasets](./days/12.md) | **37** | [Unsupervised Learning - Hierarchical, Density-Based and Probabilistic Clustering](./days/37.md) |
| **13** | [Data Wrangling - Cleaning Missing Values, Outliers and Duplicates](./days/13.md) | **38** | [Unsupervised Learning - Dimensionality Reduction](./days/38.md) |
| **14** | [Data Wrangling - Exploratory Data Analysis and Visualization](./days/14.md) | **39** | [Unsupervised Learning - Anomaly Detection and Recommendation Systems](./days/39.md) |
| **15** | [Data Wrangling - Practice Project & Review](./days/15.md) | **40** | [Unsupervised Learning - Practice Project & Review](./days/40.md) |
| **16** | [Feature Engineering - Splitting Data and Preventing Leakage](./days/16.md) | **41** | [Deep Learning - Neural Network Basics and Forward Propagation](./days/41.md) |
| **17** | [Feature Engineering - Scaling, Normalization and Transformations](./days/17.md) | **42** | [Deep Learning - Backpropagation, Optimizers and Your First Framework Model](./days/42.md) |
| **18** | [Feature Engineering - Encoding Categorical, Datetime and Text Features](./days/18.md) | **43** | [Deep Learning - Convolutional Networks and Computer Vision](./days/43.md) |
| **19** | [Feature Engineering - Feature Selection and Imbalanced Data](./days/19.md) | **44** | [Deep Learning - Sequence Models and NLP Foundations](./days/44.md) |
| **20** | [Feature Engineering - Practice Project & Review](./days/20.md) | **45** | [Deep Learning - Attention, Transformers & Practice Project](./days/45.md) |
| **21** | [Supervised Learning I - Linear Regression and the scikit-learn API](./days/21.md) | **46** | [MLOps - Packaging and Serving a Model](./days/46.md) |
| **22** | [Supervised Learning I - Bias, Variance and Polynomial Regression](./days/22.md) | **47** | [MLOps - Experiment Tracking, Versioning and Reproducibility](./days/47.md) |
| **23** | [Supervised Learning I - Ridge, Lasso and ElasticNet Regularization](./days/23.md) | **48** | [MLOps - Monitoring, Drift and Continuous Delivery](./days/48.md) |
| **24** | [Supervised Learning I - Regression Metrics and Residual Analysis](./days/24.md) | **49** | [MLOps - Explainability, Fairness and Responsible AI](./days/49.md) |
| **25** | [Supervised Learning I - Practice Project & Review](./days/25.md) | **50** | [Capstone Project & Journey Review](./days/50.md) |

---

## 🔗 Recommended resources

| Source | Use it for |
| --- | --- |
| [roadmap.sh — Machine Learning](https://roadmap.sh/machine-learning) | Topic coverage checklist per phase |
| [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html) | Canonical API and algorithm docs |
| [Kaggle Learn & Competitions](https://www.kaggle.com/learn) | Datasets and competition practice |
| [UCI ML Repository](https://archive.ics.uci.edu/) | Small classic datasets |
| [Hugging Face Hub](https://huggingface.co/models) | Pretrained models for Days 44-45 |
| [KalyanM45/AI-Project-Gallery](https://github.com/KalyanM45/AI-Project-Gallery) | End-to-end project ideas |
| [ashishpatel26/500-AI-Agents-Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects) | Industry use cases for the capstone |
| [MasterFabric Academy](https://github.com/masterfabric/one-hundered-days) | Companion 100-day tracks (AI Agents, Go, DevOps and more) |

---

## 🤝 Contributing

Corrections, clearer explanations, extra exercises and translations are all welcome. See **[CONTRIBUTING.md](./CONTRIBUTING.md)** for the day-file format and PR conventions.

Good first contributions:

- Fix a typo or an unclear explanation in a day file.
- Add a dataset suggestion to a checkpoint day.
- Add a worked example notebook under `examples/` for a specific day.

---

## 📄 License

MIT — see [LICENSE](./LICENSE). Use it, fork it, teach from it.

## 🙏 Credits

The day-file structure and the phase-based roadmap format follow the open-source [MasterFabric Academy 100-day tracks](https://github.com/masterfabric/one-hundered-days) (MIT). Topic coverage is aligned with the [roadmap.sh Machine Learning roadmap](https://roadmap.sh/machine-learning).
