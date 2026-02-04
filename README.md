# Sampling Techniques on Imbalanced Credit Card Dataset

## 📌 Objective
The objective of this assignment is to understand the importance of sampling
techniques in handling highly imbalanced datasets and to analyze how different
sampling strategies affect the performance of various machine learning models.

---

## 📊 Dataset
- **Name:** Credit Card Fraud Detection Dataset  
- **Source:** GitHub  
- **Link:**  
  https://github.com/AnjulaMehto/Sampling_Assignment/blob/main/Creditcard_data.csv  

### Target Variable
- **Class**
  - `0` → Normal Transaction  
  - `1` → Fraud Transaction  

The dataset is highly imbalanced, with fraudulent transactions forming a very
small fraction of the overall data.

---

## ⚙️ Sampling Techniques Used
To convert the imbalanced dataset into balanced datasets, the following five
sampling techniques were applied:

| Sampling Name | Technique |
|--------------|----------|
| Sampling1 | Random Under Sampling |
| Sampling2 | Random Over Sampling |
| Sampling3 | SMOTE |
| Sampling4 | NearMiss |
| Sampling5 | SMOTEENN |

---

## 🤖 Machine Learning Models Used
Five different machine learning models were trained on each sampled dataset:

| Model ID | Algorithm |
|--------|-----------|
| M1 | Logistic Regression |
| M2 | Decision Tree |
| M3 | Random Forest |
| M4 | K-Nearest Neighbors |
| M5 | Naive Bayes |

---

## 📈 Accuracy Results
||Sampling1|Sampling2|Sampling3|Sampling4|Sampling5|
|---|---|---|---|---|---|
|M1|60\.0|90\.97|92\.26|92\.26|90\.32|
|M2|58\.71|99\.35|98\.71|99\.35|98\.71|
|M3|65\.16|99\.35|98\.71|99\.35|99\.35|
|M4|69\.03|96\.77|92\.26|92\.26|91\.61|
|M5|52\.26|95\.48|96\.13|96\.13|95\.48|
---

## 🧠 Observations & Discussion
- Random Forest performs exceptionally well with Random Under Sampling.
- SMOTE and SMOTEENN provide balanced and relatively stable performance across
  multiple models.
- NearMiss significantly reduces performance for most models due to aggressive
  removal of majority class samples.
- Oversampling techniques generally help linear models such as Logistic
  Regression.
- The choice of sampling technique strongly influences overall model accuracy.

---

## ✅ Conclusion
Sampling techniques play a critical role in improving model performance on
imbalanced datasets. SMOTE-based approaches are generally effective in handling
class imbalance, while ensemble models such as Random Forest remain robust even
under undersampling conditions.

---

## 🛠️ Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Imbalanced-learn  
