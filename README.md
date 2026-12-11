# Yapay Sinir Ağları Yüksek Lisans Ara Sınav Projesi
**MLP ile Sınıflandırma: EDA, Ön İşleme, Hiperparametre Optimizasyonu ve Nested Cross-Validation**

- **Öğrenci Numarası (Son 5 Hane):** `12041`
- **Temel Seed (`12041 + 2026`):** `14067`
- **Veri Seti:** UCI Bank Marketing (`bank-additional.csv`, N=4.119, DOI: `10.24432/C5K306`)

## Ortam ve Kitaplık Sürümleri
- **Python:** `3.10.16` (Linux-4.19.0-gvisor-x86_64-with-glibc2.36)
- **PyTorch:** `2.2.2+cu121`
- **scikit-learn:** `1.4.0`
- **NumPy / pandas:** `1.26.3` / `2.0.0`

## Çalıştırma Sırası
1. `01_eda.ipynb`: Veri yükleme, `duration` çıkarımı, %80/%20 stratified ayrım (`results/dataset_split.csv`) ve Development-only EDA.
2. `02_nested_cv.ipynb`: Kat-içi ön işleme (`ColumnTransformer`), 3x3 Nested CV (`M1–M6` manuel ve `R1–R6` otomatik arama), referans modeller (`DummyClassifier`, `LogisticRegression`) ve tam Development iç CV seçimi (`M5`).
3. `03_final_test.ipynb`: 3 farklı seed (`14077, 14087, 14097`) ile nihai eğitim, etiket içermeyen `results/test_predictions_locked.csv` kilitlemesi, %95 Bootstrap güven aralıkları ve test değerlendirmesi.
