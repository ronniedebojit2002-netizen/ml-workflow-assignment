# ML Workflow Assignment

## Task 1

**Label Column:**
repeat_purchase_flag
This is the target variable because it indicates whether the customer made a repeat purchase within 30 days, which is what the model is predicting.

**Data Leakage Column:**
discount_used_on_repeat_order
This column contains information from the repeat purchase event itself, which happens after the prediction point, causing data leakage if used as a feature.

---

## Task 2

**1. Exploratory Data Analysis (EDA)**
EDA helps understand the dataset structure, distributions, missing values, and relationships between variables before modeling.

**2. Data Preprocessing & Feature Engineering**
This step ensures the data is clean and properly formatted (handling missing values, scaling, splitting into train/test sets), which is essential for building a reliable model.
