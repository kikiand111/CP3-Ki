# Customer Churn Prediction – E-Commerce

## Project Overview
Project ini bertujuan untuk membangun model *machine learning* yang dapat memprediksi pelanggan yang berpotensi melakukan **churn** (berhenti menggunakan layanan e-commerce). Dengan mengidentifikasi pelanggan berisiko tinggi, perusahaan dapat menjalankan strategi retensi yang lebih tepat sasaran untuk mengurangi kehilangan *revenue*.

---

## Business Problem
Customer churn berdampak langsung pada:
* **Penurunan revenue** secara signifikan.
* **Meningkatnya biaya akuisisi** pelanggan baru (CAC).
* **Turunnya Customer Lifetime Value (CLV)**.

**Tujuan Utama:**
1. Mengidentifikasi pelanggan berisiko churn.
2. Mengoptimalkan strategi retensi melalui data.
3. Meminimalkan kerugian finansial akibat churn.

---

## Dataset Information
Dataset ini mencakup berbagai fitur perilaku pelanggan, antara lain:
* **Tenure** (Lama menjadi pelanggan)
* **WarehouseToHome** (Jarak gudang ke rumah)
* **NumberOfDeviceRegistered**
* **PreferedOrderCat**
* **SatisfactionScore**
* **MaritalStatus**
* **NumberOfAddress**
* **Complain**
* **DaySinceLastOrder**
* **CashbackAmount**
* **Churn** → *Target variable* (0 = Tidak churn, 1 = Churn)

---

## Data Preprocessing
Tahapan yang dilakukan untuk memastikan kualitas data:
1. **Handling Missing Values:** Perbandingan antara *Robust Imputer* vs *KNN Imputer*.
2. **Encoding:** Transformasi variabel kategorikal.
3. **Feature Scaling:** Standardisasi nilai fitur.
4. **Handling Class Imbalance:** Implementasi SMOTE, *Random Over Sampling*, dan *Random Under Sampling*.
5. **Train-Test Split:** Pemisahan data latih dan data uji.

---

## Modeling & Evaluation
Beberapa model klasifikasi yang diuji:
* Logistic Regression
* Random Forest
* Gradient Boosting / XGBoost
* Ensemble Methods

### Evaluation Metrics
Model dievaluasi menggunakan:
* **Accuracy & Recall** (Fokus utama pada Recall untuk meminimalkan *False Negative*).
* **F1-Score & ROC-AUC**.
* **Confusion Matrix**.



---

## Risk Segmentation
Menggunakan probabilitas prediksi (`predict_proba`) untuk membagi pelanggan ke dalam tingkat risiko:
1. **Very High Risk**
2. **High Risk**
3. **Medium Risk**
4. **Low Risk**

---

## Retention Strategy
Strategi yang diusulkan berdasarkan segmen risiko:

| Risk Level | Strategy |
| :--- | :--- |
| **Very High** | Diskon besar + personal follow-up |
| **High** | Voucher kategori favorit |
| **Medium** | Reminder + cashback kecil |
| **Low** | Loyalty reward & upselling |

---

## Business Impact Simulation
Project ini menyertakan simulasi finansial untuk menghitung:
* Estimasi *revenue* yang berhasil diselamatkan.
* Estimasi biaya promosi/retensi.
* **Net Profit** dari strategi retensi.
* **ROI (Return on Investment)**.

---

## Tools & Libraries
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Imbalanced-learn, Matplotlib, Seaborn, XGBoost.

---

## Conclusion
Model ini membantu perusahaan beralih dari pengambilan keputusan berbasis intuisi ke **pengambilan keputusan berbasis data**. Dengan fokus pada *Recall* dan *ROI*, strategi retensi menjadi lebih efisien dan terukur secara finansial.
