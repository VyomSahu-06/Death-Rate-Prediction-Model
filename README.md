# 💀 Death Rate and Causes Analysis

## 📌 Project Overview

This project focuses on analyzing **death rates and their causes** across different countries, age groups, and genders.
Using data analysis and visualization techniques, the project uncovers patterns and insights related to mortality.

---

## 📂 Dataset

The dataset used in this project contains information such as:

* Country
* Year
* Age Group
* Sex
* Disease Name
* Death Count
* Death Rate

> Note: The dataset includes missing values and extra columns, which are handled during preprocessing.

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 🔍 Project Workflow

### 1. Data Loading

* Dataset is loaded using Pandas.
* Initial inspection of data structure.

### 2. Exploratory Data Analysis (EDA)

* Shape, columns, and summary statistics
* Mean, standard deviation, variance
* Correlation between numerical features

---

### 3. Data Cleaning

* Removed unnecessary columns:

  * `Extra_Col1`, `Extra_Col2`, `ICD_Version`, `Data_Source`, `Income_Group`, `Region`
* Handled missing values:

  * Numerical → filled with mean
  * Categorical → filled with mode
* Fixed inconsistencies in `Age_Group`

---

### 4. Data Visualization 📊

The following visualizations were created:

* 📌 Death Count per Country (Bar Chart)
* 📌 Distribution of Death Rate (Histogram)
* 📌 Gender-wise Death Count per Year (Count Plot)
* 📌 Death Count by Age Group (Bar Chart)
* 📌 Disease Contribution to Death Count (Pie Chart)
* 📌 Death Rate vs Death Count (Scatter Plot)

---

## 📈 Key Insights

* Certain countries have significantly higher death counts.
* Death rate distribution shows variability across the dataset.
* Gender-based trends vary over the years.
* Specific diseases contribute more heavily to total deaths.
* Age group plays a critical role in mortality patterns.

---

## 📁 Output

* Cleaned dataset is saved as:

  ```
  clean_data.csv
  ```

---

## 🚀 How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Install dependencies:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. Open the notebook:

   ```bash
   jupyter notebook
   ```

4. Run all cells to reproduce results.

---

## 🧠 Future Improvements

* Add predictive modeling (Machine Learning)
* Interactive dashboards (Power BI / Tableau)
* Time-series analysis for trends
* More advanced statistical insights

---

## 🙌 Author

**Vyom Sahu**

---

⭐ If you found this project useful, consider giving it a star!
