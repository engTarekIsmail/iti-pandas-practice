# 📊 ITI Dataset — Pandas Practice Task

> Hands-on pandas practice covering data imputation, visualization, groupby, indexing, and feature engineering on an ITI student dataset.

---

## 🗂️ Repository Structure

```
iti-pandas-practice/
│
├── data/
│   └── iti_dataset.csv         # Dataset
│
├── images/
│   ├── histograms.png          # Score, Salary, Age distributions
│   └── boxplots.png            # Outlier detection — Score & Salary
│
├── analysis.ipynb              # Full solution notebook
│
├── requirements.txt
└── README.md
```

---

## 📋 Dataset Description

The dataset contains ITI student records with the following columns:

| Column | Description |
|--------|-------------|
| `Group` | Student group number |
| `Track` | Learning track (e.g. Data Analysis) |
| `Name` | Student name |
| `Score` | Exam score |
| `Salary_EGP` | Salary in Egyptian pounds |
| `Age` | Student age |
| `Attendance` | Attendance status |

> ⚠️ The dataset contains missing values (`NaN`) that are handled as part of the analysis.

---

## ❓ Questions Covered

### 1. Data Imputation & Missing Values
- Identify all `NaN` values in the dataset
- Fill `Score` → median | `Salary_EGP` → mean | `Age` → median

### 2. Data Visualization
- Histograms for `Score`, `Salary_EGP`, and `Age`
- Boxplots to detect outliers in `Score` and `Salary_EGP`

### 3. GroupBy & Business Questions
- Which **group** has the highest total salary?
- Average score of **students who attended**, grouped by track

### 4. Indexing & Conditional Access
- `loc` — students with score above 85
- `iloc` — first 10 rows
- Conditional `loc` — Data Analysis track + salary above 10,000 EGP

### 5. Feature Engineering
- New column `Performance` based on score:
  - **High** → Score > 80
  - **Medium** → Score 60–80
  - **Low** → Score < 60

---

## ⚙️ Setup & Usage

### 1. Clone the repo
```bash
git clone https://github.com/your-username/iti-pandas-practice.git
cd iti-pandas-practice
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Open the notebook
```bash
jupyter notebook analysis.ipynb
```

---

## 📦 Requirements

```
pandas
numpy
matplotlib
seaborn
jupyter
```

---

## 📄 License

This project is for educational purposes as part of the ITI Data Analysis & Visualization using Python course.
