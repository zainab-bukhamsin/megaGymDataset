# megaGymDataset - Data Preprocessing & PCA

This repository contains a comprehensive data preprocessing and dimensionality reduction workflow applied to gym exercises data. The methodology follows the structured approach established in `Assignment2_megaGymDataset.ipynb` verbatim.

## 📌 Dataset Source
The dataset used in this project was retrieved from Kaggle:
👉 [Gym Exercise Data](https://www.kaggle.com/datasets/niharika41298/gym-exercise-data)[cite: 1]

---

## 📊 Dataset Overview
* **Number of Rows (Before Cleaning):** 2918
* **Number of Rows (After Cleaning):** 2909
* **Number of Columns:** 8 (After dropping the unnecessary index column)

---

## 📋 Features Description

| Feature Name | Data Type | Description |
| :--- | :--- | :--- |
| **Title** | Categorical | The name of the gym exercise |
| **Desc** | Text | Description of how to perform the exercise |
| **Type** | Categorical | The category of the exercise (e.g., `Strength`, `Cardio`) |
| **BodyPart** | Categorical | The target muscle group or body part (e.g., `Abdominals`, `Chest`) |
| **Equipment** | Categorical | The equipment required (e.g., `Bands`, `Barbell`, `Body Only`) |
| **Level** | Ordinal | Difficulty level mapped to ordinal integers (`1` = Beginner, `2` = Intermediate, `3` = Expert)] |
| **Rating** | Numerical | User rating score for the exercise, ranging from 0 to 10 |
| **RatingDesc** | Categorical | Qualitative description of the rating (e.g., `Average`) |

---

## 🎯 Purpose of the Assignment
The primary goal of this project is to perform a rigorous **Data Quality Assessment & Preprocessing** pipeline, broken down into the following operational tasks:

* **Task 1: Identify Data Quality Issues**
  * Examined data types of each column to uncover structural errors or inconsistencies.
  * Checked for missing values across all features and detected 9 duplicate rows.
  * Dropped the redundant `Unnamed: 0` index column.
  * Standardized text configurations and mapped the `Level` column from text to ordinal integers.

* **Task 2: Handle Missing Values**
  * Applied **Median Imputation** for the numerical `Rating` feature (filled with a median score of 7.9) to handle skewed entries safely.
  * Applied **Mode Imputation** for missing categorical features (`Desc`, `Equipment`, `RatingDesc`) using the most frequent configurations (e.g., filling missing equipment with `Body Only`).

* **Task 3: Detect and Handle Outliers Using IQR**
  * Utilized the **Interquartile Range (IQR)** method to safely isolate and manage potential anomalies or entry errors in the `Rating` metrics.
  * Generated boxplots before and after outlier detection to evaluate variance and potential data capping approaches.

* **Task 4: Normalize Numerical Features**
  * Pre-coded textual attributes (`Type`, `BodyPart`, `Equipment`) into numbers using **Label Encoding**.
  * Compared **Min-Max Normalization** (scaling features to a dynamic `[0, 1]` range) and **Z-score Standardization** (adjusting columns to `mean=0, std=1`) to eliminate scaling bias across different metrics.

* **Task 5: Apply PCA and Interpret Explained Variance**
  * Computed a correlation matrix heatmap before processing to analyze linear dependencies between features.
  * Applied **Principal Component Analysis (PCA)** on the Z-score standardized dataset to find the most informative independent components.
  * Plotted **Scree Plots** and cumulative variance charts to determine that PC1 and PC2 explain approximately **50.46%** of the total variance.
  * Visualized the final configuration via a 2D PCA projection scatter plot.
