# akilli-ofis-enerji-tahmin
Akıllı ofis için günlük enerji tüketimi tahmini (UCI Appliances Energy Prediction)
Bir binanın ertesi günkü toplam elektrik tüketimini (kWh) tahmin eden bir çalışma. Veri: UCI Appliances Energy Prediction.

## Sonuç özeti

Final testte (5-26 Mayıs 2016, 22 gün) seçilen model, "geçen haftanın aynı günü" yöntemine göre ortalama hatayı %8, büyük hataları öne çıkaran ölçümü (RMSE) %23,5 azalttı.

| Ölçüm | Ridge modeli | Baseline (geçen haftanın aynı günü) |
| --- | --- | --- |
| Ortalama hata (MAE) | 3,28 kWh | 3,57 kWh |
| RMSE | 4,14 kWh | 5,42 kWh |
| Yüzde hata (WAPE) | %24,1 | %26,2 |

- Seçilen model: Ridge (alpha = 0,1), yalnızca geçmiş tüketimden üretilen 6 özellik.
- Hava, aydınlatma ve hafta sonu bilgisi doğruluğu artırmadı. Ağaç tabanlı model (RandomForest) baseline'ı geçemedi.
- Model yüksek tüketimli günleri az tahmin ediyor (testteki 3 yüksek günde ortalama 7,8 kWh).
- Fark küçük ve test kısa (22 gün). Sonuç "küçük bir fayda" olarak okunmalı.

## Veri

- Kaynak: Candanedo, L. (2017). Appliances Energy Prediction [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5VC8G
- Lisans: CC BY 4.0
- 19.735 ölçüm, 10 dakikalık aralık, 11 Ocak - 27 Mayıs 2016. Günlüğe çevrilince 138 gün, eksik ölçümlü 2 gün çıkarılınca 136 gün.
- Veri dosyası bu depoda yok. Not defteri veriyi UCI sitesinden kendisi indirir (`energydata_complete.csv`).
- Önemli not: Veri bir konuttan geliyor, ofisten değil. Bu çalışma yöntemi gösterir, ofis davranışını temsil etmez.

## Yöntem

- Günler zamana göre bölündü: eğitim 86 gün (19 Ocak - 13 Nisan), doğrulama 21 gün (14 Nisan - 4 Mayıs), final test 22 gün (5 - 26 Mayıs).
- Model ve ayar seçimi yalnızca eğitim ve doğrulama günleriyle yapıldı. Final test bir kez çalıştırıldı.
- Ön işleme (ölçekleme) yalnızca eğitim verisinden öğrenildi.

## Nasıl çalıştırılır

1. Google Colab'da `akilli_ofis_enerji_tahmin.ipynb` dosyasını aç.
2. **Çalışma zamanı > Tümünü çalıştır** de. Veri otomatik indirilir.
3. Paket sürümleri: Python 3.13.18, pandas 2.2.3, numpy 2.4.6, scikit-learn 1.6.1, matplotlib 3.10.0.

## Dosyalar

| Dosya | İçerik |
| --- | --- |
| `akilli_ofis_enerji_tahmin.ipynb` | Tüm kod |
| `Akilli_Ofis_Enerji_Raporu.pdf` | Proje raporu |
| `01-05, 07-10 numaralı .png dosyaları` | Rapordaki görseller |
| `gunluk_tablo.csv` | Günlük özellik tablosu |
| `deney_tablosu.csv` | Doğrulama dönemindeki tüm denemeler |
| `final_test_sonuclari.csv` | Final test günlerinin gerçek, tahmin ve hata değerleri |
| `final_metrikler.csv` | Final test ölçümleri |
