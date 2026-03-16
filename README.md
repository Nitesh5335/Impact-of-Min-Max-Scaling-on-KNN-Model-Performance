# Impact-of-Min-Max-Scaling-on-KNN-Model-Performance
The project shows that Min-Max Scaling does not change the inherent properties or distribution of the dataset, but it can significantly improve the performance of machine learning algorithms that rely on distance calculations


## 🎯 Objectives

The main objectives of this project are:

* To understand the concept of **Min-Max Scaling**
* To visualize data **before and after scaling**
* To verify that scaling **does not change the distribution of the data**
* To analyze how scaling affects the performance of the **KNN algorithm**
* To compare model accuracy **with and without feature scaling**

---

## 📊 Dataset

The dataset used in this project contains numerical features that allow us to demonstrate the impact of scaling on machine learning models.

Typical features include variables with different ranges, which makes the dataset suitable for studying the importance of scaling.

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Plotly
* Jupyter Notebook

---

## 📈 Project Workflow

### 1️⃣ Data Loading

The dataset is loaded using Pandas and basic exploratory analysis is performed.

### 2️⃣ Data Visualization (Before Scaling)

Visualization techniques such as **KDE plots ** are used to observe the distribution of features before scaling.

### 3️⃣ Min-Max Scaling

Min-Max Scaling is applied to transform feature values into the range **[0,1]**.

Min-Max Scaling formula:

X_scaled = (X - X_min) / (X_max - X_min)

### 4️⃣ Data Visualization (After Scaling)

The scaled data is visualized again to verify that:

* The **shape of the distribution remains unchanged**
* Only the **scale of the data changes**

### 5️⃣ Machine Learning Model (KNN)

The **K-Nearest Neighbors (KNN)** classifier is applied to the dataset in two scenarios:

1. **Without Feature Scaling**
2. **With Min-Max Scaling**

### 6️⃣ Model Evaluation

The performance of both models is compared using **accuracy score**.

---

## 📊 Results

| Model                    | Accuracy        |
| ------------------------ | --------------- |
| KNN without scaling      | Lower accuracy  |
| KNN with Min-Max scaling | Higher accuracy |

The results demonstrate that scaling significantly improves the performance of the KNN model.

---

## 🧠 Why Scaling Improves KNN

KNN is a **distance-based algorithm**. It calculates the distance between data points to determine the nearest neighbors.

If features have very different ranges, the feature with the **larger scale dominates the distance calculation**, which negatively impacts the model performance.

Min-Max Scaling ensures that all features contribute equally to the distance calculation.

---

## 📷 Visualizations

The project includes visualizations such as:

* KDE plots
* Distribution plots
* Model performance comparison

These plots help illustrate the effect of scaling on the dataset.

---

## 🚀 Key Learnings

* Feature scaling is essential for **distance-based algorithms**
* Min-Max Scaling changes the **range of values but not the distribution**
* Proper preprocessing can significantly improve **model performance**

---

## 📁 Project Structure

```
MinMaxScaling-KNN-Project
│
├── data
│   └── dataset.csv
│
├── notebooks
│   └── minmax_scaling_knn.ipynb
│
├── images
│   └── visualization_plots.png
│
├── README.md
│
└── requirements.txt
```

---

## 👨‍💻 Author

**Nitesh Kumar**

Data Science Student interested in:

* Machine Learning
* Financial Data Analysis
* AI Applications in Stock Markets
