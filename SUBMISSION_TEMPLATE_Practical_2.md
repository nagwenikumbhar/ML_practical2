# Practical 2: Data Preprocessing - Submission Template

**Student Name:** Nagweni Kumbhar
**Roll Number:** 2026IT011
**Date of Submission:** 15/07/2026
**Practical Number:** 2 - Data Preprocessing
**IDE Used:** ☑ VS Code ☐ Jupyter ☐ Anaconda ☐ Google Colab ☐ PyCharm

---

## ✅ Learning Outcomes Verification

* [x] **LO1:** Identified data quality issues
* [x] **LO2:** Handled missing values effectively
* [x] **LO3:** Detected and treated outliers
* [x] **LO4:** Scaled and normalized features
* [x] **LO5:** Encoded categorical variables
* [x] **LO6:** Created reusable pipelines
* [x] **LO7:** Validated preprocessing quality
* [x] **LO8:** Documented all steps

---

## 📊 Preprocessing Statistics

**Original Dataset:**

* Rows: 305
* Columns: 7
* Missing Values: 198
* Duplicates: 5

**After Cleaning:**

* Rows: 281
* Missing Values: 0
* Duplicates: 0
* Outliers Removed: 24

**Final Dataset:**

* Rows: 281
* Columns: 9 (after encoding)
* Data Types: All Numeric (✓)

---

## 🧪 Test Results

### Test 1: Data Loading

```text
Status: ✓ PASSED

Output:
Dataset loaded successfully.
Shape: (305, 7)
```

### Test 2: Missing Value Handling

```text
Strategy Used: Median Imputation (Numerical) and Mode Imputation (Categorical)

Status: ✓ PASSED

Missing Values Before: 198
Missing Values After: 0
```

### Test 3: Outlier Detection

```text
Method Used: IQR

Outliers Found: 24
Outliers Removed: 24

Status: ✓ PASSED
```

### Test 4: Feature Scaling

```text
Scaler Used: StandardScaler

Before Mean: Original Values
After Mean: ≈ 0

Before Std: Original Values
After Std: ≈ 1

Status: ✓ PASSED
```

### Test 5: Categorical Encoding

```text
Encoding Method: One-Hot Encoding

Categories Encoded: city
New Features Created: 4

Status: ✓ PASSED
```

---

## 📁 Files Submitted

* [x] Practical_2_Complete_Notebook.ipynb
* [x] SUBMISSION_TEMPLATE_Practical_2.md
* [x] Cleaned Dataset (CSV)
* [x] Screenshots (3-4)

---

**Submission Status:** ✓ Complete
