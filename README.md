
**Experiment-14**
**Name:** Shreyanshu Swastik Behera
**PRN:** 25070123149
**Batch:** ENTC A1

### **Title**
Python Implementation for Data Normalization and Type Conversion

### **Aim**
To explore and apply data preprocessing methods—specifically Data Normalization and Type Conversion—using Pandas and NumPy to standardize numerical ranges and maintain structural consistency across datasets.

### **Objectives**
* To understand the significance of Data Normalization when scaling numerical features.
* To execute various scaling methods, including Simple Feature Scaling, Min-Max Scaling, and Z-score Normalization.
* To carry out Data Type Conversion to guarantee data compatibility for mathematical computations.
* To detect and resolve inconsistent or incorrect data types within imported datasets.

---

### **Theory: Data Normalization**
Data Normalization is an essential preprocessing phase that adjusts the numeric values in a dataset to a uniform scale without altering the fundamental differences in their ranges. This step is critical because many machine learning models struggle to perform accurately when features operate on drastically different scales (for instance, comparing an "Age" range of 0–100 against a "Salary" range of 0–1,000,000).

**Normalization Techniques**
* **Simple Feature Scaling:** Divides every value by the maximum value present in that column, confining the output to a range between 0 and 1. 
  * Formula: $x_{new} = \frac{x_{old}}{x_{max}}$
* **Min-Max Scaling:** Rescales the dataset to a specific, fixed range (typically 0 to 1) by subtracting the minimum value and dividing by the overall range. 
  * Formula: $x_{new} = \frac{x_{old} - x_{min}}{x_{max} - x_{min}}$
* **Z-score Normalization (Standardization):** Transforms the data so that it possesses a mean ($\mu$) of 0 and a standard deviation ($\sigma$) of 1. 
  * Formula: $x_{new} = \frac{x_{old} - \mu}{\sigma}$

---

### **Theory: Data Type Conversion**
Data Type Conversion, also known as Type Casting, involves transforming data from one format to another to maintain data integrity and optimize computational speed. Frequently, data imported from CSV files is incorrectly parsed as "Object" (string) types even when it contains numerical values, which actively blocks mathematical analysis.

**Common Conversion Tasks**
* **Object to Float/Integer:** Translating string-formatted numbers into true numerical data types to facilitate statistical operations like `.mean()` or `.sum()`.
* **Integer to Float:** Maintaining numerical precision during normalization or division tasks.
* **Boolean/Categorical Conversion:** Shifting text-based labels into categorical types to conserve memory and accelerate processing times.

---

### **Data Wrangling Operations**
Based on the logic executed in the notebook, the following wrangling procedures were implemented:

* **Scaling Numerical Columns:** In both the Student Database and Cars93 datasets, variables like "CGPA", "Marks", and "Price" were normalized. This intervention prevents features with naturally high magnitudes (like Price) from skewing the analysis and overpowering smaller-magnitude features (like CGPA).
* **Standardizing Data Types:** The `.dtypes` attribute was utilized to audit the dataset's structure. Following this, the `.astype()` function was deployed to correct columns that were mistakenly loaded as objects, converting them into actionable numerical formats so the normalization formulas could be successfully applied.

---

### **Key Applications**
* **Machine Learning:** Preparing and scaling features for scale-sensitive algorithms, such as K-Nearest Neighbors (KNN) and Support Vector Machines (SVM).
* **Data Integration:** Harmonizing mismatched data types from disparate sources (e.g., merging SQL database exports with raw CSV files).
* **Statistical Analysis:** Guaranteeing that all variables sit on a comparable mathematical scale prior to calculating variance or correlation coefficients.

### **Conclusion**
This experiment highlights that Normalization and Type Conversion are indispensable for maintaining high data quality. Normalization ensures that all numeric features share a standardized scale for unbiased comparison, while Type Conversion guarantees that the data structure can support complex mathematical operations. Together, these processes form the foundation of a robust and accurate data analysis pipeline.
