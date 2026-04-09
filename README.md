# data-cleaning-preprocessing-task
Data cleaning and preprocessing using Python (handling missing values, encoding, scaling, and outlier removal)

# Titanic Data Preprocessing Project

## 📌 Objective
To clean and preprocess the Titanic dataset by handling missing values, encoding categorical features, scaling numerical data, and removing outliers.

---

## 📂 Dataset
- File: Titanic-Dataset.csv
- Contains passenger details such as age, sex, fare, etc.

---

## ⚙️ Steps Performed

### 1. Handling Missing Values
- Numerical columns: Filled using median
- Categorical columns: Filled using most frequent value

### 2. Encoding Categorical Features
- Used Label Encoding to convert categorical data into numerical format

### 3. Feature Scaling
- Applied StandardScaler to normalize numerical features

### 4. Outlier Detection & Removal
- Used boxplots for visualization
- Removed outliers using IQR method

---

## 📊 Output Files
- cleaned_titanic.csv → Missing values handled
- encoded_titanic.csv → Categorical encoded
- standardized_titanic.csv → Scaled features
- titanic_no_outliers.csv → Final cleaned dataset

---

## 🧰 Libraries Used
- pandas
- numpy
- matplotlib
- scikit-learn

---

## ✅ Conclusion
The dataset is now clean, structured, and ready for machine learning tasks.
