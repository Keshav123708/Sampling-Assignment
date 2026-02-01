# Sampling Assignment – Credit Card Dataset

## Objective
The objective of this assignment is to study the importance of sampling
techniques while handling imbalanced datasets and to analyze how different
sampling strategies affect the performance of various machine learning models.

---

## Dataset
The dataset used in this assignment is a highly imbalanced credit card
transaction dataset, where:
- Class 0 represents non-fraudulent transactions
- Class 1 represents fraudulent transactions

The dataset contains numerical features and a binary target variable named
`Class`.

---

## Methodology

### 1. Data Exploration
- The dataset was loaded and inspected.
- Class distribution was analyzed and found to be highly imbalanced.

### 2. Dataset Balancing
- SMOTE (Synthetic Minority Over-sampling Technique) was applied to convert
  the imbalanced dataset into a balanced dataset.

### 3. Sample Creation
- Five different samples were created from the balanced dataset using
  different train-test split ratios.

### 4. Sampling Techniques Used
The following five sampling techniques were applied:
- Sampling1: Random Under Sampling
- Sampling2: Random Over Sampling
- Sampling3: SMOTE
- Sampling4: NearMiss
- Sampling5: SMOTE + Tomek Links

### 5. Machine Learning Models Used
The following five machine learning models were trained:
- M1: Logistic Regression
- M2: Decision Tree Classifier
- M3: Random Forest Classifier
- M4: K-Nearest Neighbors
- M5: Support Vector Machine

---

## Results

The accuracy obtained for each machine learning model using different
sampling techniques is shown below:

| Model | Sampling1 | Sampling2 | Sampling3 | Sampling4 | Sampling5 |
|------|-----------|-----------|-----------|-----------|-----------|
| M1 (Logistic Regression) | 90.18 | 89.85 | 90.18 | 90.18 | 90.02 |
| M2 (Decision Tree) | 97.05 | 97.05 | 97.22 | 97.05 | 96.89 |
| M3 (Random Forest) | 99.51 | 99.02 | 99.35 | 99.02 | 99.02 |
| M4 (KNN) | 82.16 | 83.31 | 82.82 | 82.65 | 82.82 |
| M5 (SVM) | 64.32 | 63.99 | 64.48 | 63.99 | 64.48 |


---

## Observations
- Random Forest achieved the highest accuracy across most sampling techniques.
- Oversampling and hybrid techniques generally performed better than
  under-sampling.
- Logistic Regression showed consistent performance across sampling methods.
- KNN and SVM were more sensitive to changes in sampling techniques.
- No single sampling method was optimal for all models.

---

## Conclusion
This assignment demonstrates that handling class imbalance using appropriate
sampling techniques is crucial for improving machine learning model
performance. The choice of sampling method significantly influences model
accuracy and reliability.

---

## How to Run the Project
1. Clone the repository
2. Install required libraries using:
   pip install -r requirements.txt

3. Open `sampling_assignment.ipynb`
4. Run all cells sequentially


---

## Author
**Keshav Sharma**  
Third Year Undergraduate Student  
Sampling Assignment – Machine Learning
