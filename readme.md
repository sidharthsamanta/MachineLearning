# 🤖 Machine Learning Practice Book

A curated, hands-on repository for learning and practicing core **Machine Learning methods**.

This repository is designed as a structured **practice book** rather than a simple collection of lab experiments. Each topic will be developed as an individual practice sheet with explanations, implementation steps, exercises, analysis tasks, and reflection questions.

The goal is to transform lab-style machine learning experiments into self-contained learning materials that are useful for revision, teaching, practice, and portfolio building.

---

## 📌 Purpose

This repository is created to help learners:

- Understand core Machine Learning concepts step by step.
- Practice important supervised and unsupervised learning algorithms.
- Learn how to preprocess data, train models, evaluate results, and interpret outputs.
- Convert basic laboratory experiments into structured practice sheets.
- Build a reusable Machine Learning reference for future study and projects.

---

## 🧭 Learning Roadmap

| No. | Topic | Practice Sheet | Status |
|---:|---|---|---|
| 1 | Data Preprocessing | [Open](practice_sheets/01_data_preprocessing.md) | Planned |
| 2 | Linear Regression | [Open](practice_sheets/02_linear_regression.md) | Planned |
| 3 | Polynomial Regression | [Open](practice_sheets/03_polynomial_regression.md) | Planned |
| 4 | Logistic Regression | [Open](practice_sheets/04_logistic_regression.md) | Planned |
| 5 | k-Nearest Neighbors | [Open](practice_sheets/05_knn.md) | Planned |
| 6 | Support Vector Machine | [Open](practice_sheets/06_support_vector_machine.md) | Planned |
| 7 | Decision Tree and Random Forest | [Open](practice_sheets/07_decision_tree_random_forest.md) | Planned |
| 8 | K-Means Clustering | [Open](practice_sheets/08_kmeans_clustering.md) | Planned |
| 9 | DBSCAN Clustering | [Open](practice_sheets/09_dbscan_clustering.md) | Planned |
| 10 | PCA and LDA | [Open](practice_sheets/10_pca_lda.md) | Planned |

---

## 📂 Repository Structure

The repository is organized as follows:

```text
machine-learning-practice-book/
├── README.md
├── practice_sheets/
│   ├── 01_data_preprocessing.md
│   ├── 02_linear_regression.md
│   ├── 03_polynomial_regression.md
│   ├── 04_logistic_regression.md
│   ├── 05_knn.md
│   ├── 06_support_vector_machine.md
│   ├── 07_decision_tree_random_forest.md
│   ├── 08_kmeans_clustering.md
│   ├── 09_dbscan_clustering.md
│   └── 10_pca_lda.md
├── notebooks/
│   ├── 01_data_preprocessing/
│   ├── 02_linear_regression/
│   ├── 03_polynomial_regression/
│   ├── 04_logistic_regression/
│   ├── 05_knn/
│   ├── 06_support_vector_machine/
│   ├── 07_decision_tree_random_forest/
│   ├── 08_kmeans_clustering/
│   ├── 09_dbscan_clustering/
│   └── 10_pca_lda/
├── datasets/
│   └── README.md
├── results/
│   └── README.md
├── src/
│   ├── preprocessing.py
│   ├── metrics.py
│   └── visualization.py
└── requirements.txt
```

---

## 📘 Practice Sheet Format

Each topic will be written as a structured practice sheet using the following format:

```text
1. Objective
2. Concept Overview
3. Key Terms
4. Required Theory
5. Dataset Description
6. Step-by-Step Implementation
7. Model Training
8. Model Evaluation
9. Result Analysis
10. Practice Tasks
11. Reflection Questions
12. Summary
13. Further Improvements
```

This format helps learners move beyond simply running code and encourages them to understand the method, analyze the results, and practice independently.

---

## 📚 Topics Covered

### 1. Data Preprocessing

Data preprocessing is the foundation of every Machine Learning workflow.

This topic covers:

- Loading datasets
- Handling missing values
- Encoding categorical variables
- Feature scaling
- Train-test splitting
- Outlier handling
- Basic exploratory data analysis

---

### 2. Linear Regression

Linear Regression is used to model the relationship between input features and a continuous target variable.

This topic covers:

- Simple Linear Regression
- Multiple Linear Regression
- Regression line
- Cost function
- Prediction
- Mean Squared Error
- Root Mean Squared Error
- R² score
- Residual analysis

---

### 3. Polynomial Regression

Polynomial Regression is used when the relationship between input features and the target variable is non-linear.

This topic covers:

- Polynomial feature transformation
- Non-linear regression
- Degree selection
- Overfitting and underfitting
- Model comparison with Linear Regression
- Visualization of fitted curves

---

### 4. Logistic Regression

Logistic Regression is a classification algorithm used for binary and multiclass classification problems.

This topic covers:

- Sigmoid function
- Decision boundary
- Binary classification
- Multiclass classification
- Confusion matrix
- Accuracy
- Precision
- Recall
- F1-score

---

### 5. k-Nearest Neighbors

k-Nearest Neighbors, or kNN, is a distance-based supervised learning algorithm.

This topic covers:

- Euclidean distance
- Choosing the value of `k`
- Classification using nearest neighbors
- Regression using nearest neighbors
- Effect of feature scaling
- Model evaluation
- Decision boundary visualization

---

### 6. Support Vector Machine

Support Vector Machine, or SVM, is a supervised learning algorithm commonly used for classification.

This topic covers:

- Hyperplanes
- Margins
- Support vectors
- Linear SVM
- Kernel SVM
- Polynomial kernel
- RBF kernel
- Classification performance analysis

---

### 7. Decision Tree and Random Forest

Decision Trees and Random Forests are tree-based learning methods used for classification and regression.

This topic covers:

- Decision Tree structure
- Root node, internal node, and leaf node
- Entropy
- Gini impurity
- Information gain
- Overfitting in Decision Trees
- Random Forest ensemble learning
- Feature importance
- Model interpretation

---

### 8. K-Means Clustering

K-Means is an unsupervised learning algorithm used to group similar data points into clusters.

This topic covers:

- Cluster centers
- Centroids
- Within-cluster distance
- Choosing the number of clusters
- Elbow method
- Cluster visualization
- Limitations of K-Means

---

### 9. DBSCAN Clustering

DBSCAN is a density-based clustering algorithm that can detect clusters of arbitrary shape and identify noise points.

This topic covers:

- Density-based clustering
- Core points
- Border points
- Noise points
- `eps`
- `min_samples`
- Comparison with K-Means
- Handling noisy datasets

---

### 10. PCA and LDA

PCA and LDA are dimensionality reduction techniques used to reduce feature dimensions while preserving useful information.

This topic covers:

- Dimensionality reduction
- Feature projection
- Principal Component Analysis
- Explained variance
- Linear Discriminant Analysis
- Supervised vs unsupervised projection
- Visualization of high-dimensional data

---

## 🛠️ How to Use This Repository

Clone the repository:

```bash
git clone https://github.com/your-username/machine-learning-practice-book.git
cd machine-learning-practice-book
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

For Windows:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open Jupyter Notebook:

```bash
jupyter notebook
```

---

## 📦 Requirements

The repository may use the following Python libraries:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
notebook
```

Example `requirements.txt`:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
notebook
```

---

## 🎯 Learning Goals

By completing this repository, learners should be able to:

- Explain the basic workflow of Machine Learning.
- Preprocess datasets for model training.
- Implement common supervised learning algorithms.
- Implement common unsupervised learning algorithms.
- Evaluate models using suitable metrics.
- Visualize data, model behavior, and results.
- Compare different algorithms.
- Identify overfitting and underfitting.
- Understand the strengths and limitations of each method.
- Build a strong foundation for advanced topics such as Deep Learning, Computer Vision, and Natural Language Processing.

---

## ✅ Progress Tracker

| No. | Topic | Practice Sheet | Notebook | Completed |
|---:|---|---|---|---|
| 1 | Data Preprocessing | Not Started | Not Started | ❌ |
| 2 | Linear Regression | Not Started | Not Started | ❌ |
| 3 | Polynomial Regression | Not Started | Not Started | ❌ |
| 4 | Logistic Regression | Not Started | Not Started | ❌ |
| 5 | kNN | Not Started | Not Started | ❌ |
| 6 | Support Vector Machine | Not Started | Not Started | ❌ |
| 7 | Decision Tree and Random Forest | Not Started | Not Started | ❌ |
| 8 | K-Means Clustering | Not Started | Not Started | ❌ |
| 9 | DBSCAN Clustering | Not Started | Not Started | ❌ |
| 10 | PCA and LDA | Not Started | Not Started | ❌ |

---

## 🧪 From Lab Experiment to Practice Sheet

The original idea of this repository comes from laboratory-style Machine Learning experiments.

Each experiment will be transformed into a more complete learning resource by adding:

- Clear objectives
- Concept explanations
- Required theory
- Step-by-step implementation
- Code explanations
- Result interpretation
- Practice tasks
- Conceptual questions
- Additional challenges

This makes the repository more useful as a self-learning book, teaching resource, and practical ML revision guide.

---

## 🔮 Future Additions

Planned future topics may include:

- Naive Bayes
- Gradient Descent
- Regularization
- Cross Validation
- Model Selection
- Hyperparameter Tuning
- Gradient Boosting
- XGBoost
- LightGBM
- Neural Networks
- Deep Learning Basics
- Computer Vision Practice
- Natural Language Processing Practice

---

## 🤝 Contributing

Suggestions, corrections, and improvements are welcome.

You can contribute by:

- Improving explanations
- Adding examples
- Fixing code
- Adding datasets
- Adding exercises
- Improving visualizations
- Suggesting better practice tasks
- Reporting errors or unclear sections

Please open an issue or submit a pull request.

---

## 📄 License

This repository is intended for educational and practice purposes.

Code and written materials in this repository may be shared under an open-source license chosen by the repository owner.

Datasets used in examples may have their own licenses and usage restrictions. Please check the original dataset source before using or redistributing any dataset.

---

## 👤 Author

Maintained by **Your Name**.

You may replace this section with your name, institution, website, email, or portfolio link.

---

## 🙏 Acknowledgement

This repository is inspired by common Machine Learning laboratory exercises, classroom practice tasks, and self-learning workflows.

The main objective is to convert short lab experiments into a complete, structured, and beginner-friendly Machine Learning practice book.
