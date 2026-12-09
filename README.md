# YAPAY-Sinir Agları ders
# Banka Pazarlama Kampanyasında Müşteri Yanıtının Tahmini

Bu projede, banka pazarlama kampanyasına müşterilerin olumlu yanıt verip vermeyeceği sınıflandırma modelleriyle tahmin edilmiştir.

## Dosyalar
- `bank_marketing_mlp.py`: Analiz ve modelleme kodu
- `rapor.docx`: Proje raporu
- `figures/`: Analiz grafikleri
- `results/`: Model ve değerlendirme sonuçları

## Kullanılan yöntemler
DummyClassifier ve Lojistik Regresyon referans olarak değerlendirilmiş; ayrıca farklı yapılandırmalardaki MLP modelleri karşılaştırılmıştır. Değerlendirmede stratifiye çapraz doğrulama ve bootstrap güven aralıkları kullanılmıştır.

## Veri
UCI Bank Marketing veri seti kullanılmıştır. Veri kaynağı: [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)
