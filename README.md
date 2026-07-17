# Breast Cancer Data Exploration & Dimensionality Reduction

This project focuses on the exploratory data analysis (EDA), preprocessing, and dimensionality reduction of the Breast Cancer dataset. It prepares the data for custom machine learning classification models (such as an SVM implemented from scratch).

## 🚀 Project Overview

The script performs a step-by-step pipeline to process high-dimensional medical data, making it easier to visualize and classify. It covers everything from loading the raw data to applying Principal Component Analysis (PCA) for 2D visualization.

## ✨ Features and Workflow

* **Data Loading:** The project utilizes the breast cancer dataset loaded directly via `scikit-learn`.


* **Data Dimensions:** The initial dataset consists of 569 samples and 31 dimensions.


* **Data Transformation:** The numeric target variables are mapped to descriptive Polish labels ('Złośliwy' for Malignant and 'Łagodny' for Benign) to improve chart readability.


* **Data Visualization (EDA):**
* A KDE (Kernel Density Estimate) histogram is plotted specifically for the 'mean radius' feature to analyze class distribution.


* A Seaborn pairplot is generated for the first 4 features to observe pairwise relationships and separability.




* **Data Splitting:** The dataset is divided into training and testing sets, allocating 20% of the data for testing with a `random_state` set to 42 for reproducibility.


* **Feature Scaling:** All features are standardized using `StandardScaler` to ensure uniform variance, which is a critical step before applying distance-based algorithms and PCA.


* **Dimensionality Reduction:** `PCA` is applied to the standardized data, successfully reducing the 30-dimensional feature space down to 2 principal components.



## 🛠️ Technologies Used

The project relies on the following Python libraries:

* **`pandas`** & **`numpy`**: For data manipulation and matrix operations.
* **`matplotlib.pyplot`** & **`seaborn`**: For generating statistical graphics and plots.
* **`scikit-learn`**: For datasets, data splitting, scaling, and PCA algorithms.

## ⚙️ How to Run

1. Ensure you have Python installed along with the required libraries. You can install them using pip:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn

```


2. Execute the Python script or run the Jupyter Notebook cell.
3. The script will output the data dimensions in the console and display two distinct exploratory plots before saving the preprocessed `X_train` and `X_test` matrices into memory.
