# ml-credit-default
Classification, regression and clustering on the UCI credit card default dataset 
# Kredi Kartı Temerrüt Tahmini

BMM4111 Makine Öğrenmesi dönem ödevi, Balıkesir Üniversitesi.
Meltem Keser, 202313709035

Aynı veri seti üzerinde üç problem: sınıflandırma, regresyon ve kümeleme.

## Veri seti
Default of Credit Card Clients (UCI), Yeh, 2009.
https://doi.org/10.24432/C55S3H
30.000 müşteri, 23 özellik. Hedef: ertesi ay temerrüt (`default payment next month`).

## İçerik
- `ML_Kredi_temerrut_projesi.ipynb`: tüm kod ve çıktılar
  - Sınıflandırma: Baseline, Lojistik Regresyon, ANN, Random Forest, Gradient Boosting
  - Regresyon (hedef: LIMIT_BAL): Baseline, Doğrusal, Random Forest, ANN, Gradient Boosting
  - Kümeleme: K-means++ (k=2), PCA ve t-SNE ile görselleştirme

## Çalıştırma
1. 1. Veri dosyası depoda mevcuttur: `default_of_credit_card_clients.xls` (indirip kullanın). Kaynak: UCI, DOI yukarıda.
2. Defteri Google Colab'da açın.
3. Çalışma zamanı → Tümünü çalıştır. İlk hücre veri dosyasını yüklemenizi ister.

Notlar: Rastgelelik `random_state=42` ile sabittir. Regresyon bölümündeki ilk Random Forest hücresinin çalışması fazla sürebilir.

---

# Credit Card Default Prediction (English)

Term project for BMM4111 Machine Learning, Balikesir University.
Meltem Keser , 202313709035

Three problems on the same dataset: classification, regression and clustering.

## Dataset
Default of Credit Card Clients (UCI), Yeh, 2009.
https://doi.org/10.24432/C55S3H
30,000 customers, 23 features. Target: default payment next month (`default payment next month`).

## Contents
- `ML_Kredi_temerrut_projesi.ipynb`: all code and outputs
  - Classification: Baseline, Logistic Regression, ANN, Random Forest, Gradient Boosting
  - Regression (target: LIMIT_BAL): Baseline, Linear, Random Forest, ANN, Gradient Boosting
  - Clustering: K-means++ (k=2), visualized with PCA and t-SNE

## How to run
1. The data file is included in this repo: `default_of_credit_card_clients.xls` (download it and use it). Source: UCI, DOI above.
2. Open the notebook in Google Colab.
3. Runtime -> Run all. The first cell asks you to upload the data file.

Notes: All randomness is fixed with `random_state=42`. The first Random Forest cell in the regression section may take more time.

