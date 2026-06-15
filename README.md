# Kalp Hastalığı Risk Faktörleri Analizi 🫀

**Büyük Veri Analizi — Final Projesi**
Hazırlayan: **Emircan Karagöz**

Bu projede, 327 bireye ait demografik, davranışsal ve klinik bilgileri içeren `Heart_Dataset_Cleaned.csv` veri seti kullanılarak kalp hastalığı ile ilişkili risk faktörleri incelenmiş ve bireyin kalp hastası olup olmadığını tahmin eden sınıflandırma modelleri geliştirilmiştir.

---

## 📂 Depo İçeriği

| Dosya | Açıklama |
|-------|----------|
| `Kalp_Hastaligi_Analizi.ipynb` | Tüm analizin yer aldığı Google Colab / Jupyter not defteri (kod + çıktılar + grafikler) |
| `Kalp_Hastaligi_Analiz_Raporu.docx` / `.pdf` | Ayrıntılı analiz raporu (18 sayfa, grafik ve tablolar dahil) |
| `Kisa_Sonuc_Ozeti.docx` / `.pdf` | Ana bulguların maddeler halinde sunulduğu 1 sayfalık özet |
| `Heart_Dataset_Cleaned.csv` | Analizde kullanılan veri seti |

---

## 🔧 Kullanılan Teknolojiler

- **Python 3** (Google Colab)
- **pandas**, **NumPy** — veri işleme
- **Matplotlib**, **Seaborn** — görselleştirme
- **SciPy** — Ki-kare bağımsızlık testi
- **scikit-learn** — makine öğrenmesi modelleri

---

## ▶️ Nasıl Çalıştırılır?

1. `Kalp_Hastaligi_Analizi.ipynb` dosyasını Google Colab'da açın.
2. `Heart_Dataset_Cleaned.csv` dosyasını Colab oturumuna yükleyin (sol menü → Dosyalar → Yükle).
3. Hücreleri sırayla çalıştırın (`Runtime → Run all`).

Not defteri herhangi bir özel kurulum gerektirmez; tüm kütüphaneler Colab'da hazır gelir.

---

## 📊 Yöntem

Analiz, aşağıdaki adımları sırasıyla içermektedir:

1. **Veri Tanıma** — boyut, değişken tipleri, eksik değer ve tekrar kontrolü
2. **Tanımlayıcı İstatistikler** — sayısal özetler ve frekans tabloları
3. **Görselleştirme** — 15 grafik (bar chart, histogram, boxplot, scatter, ısı haritası vb.)
4. **Risk Faktörü Analizi** — 14 değişken için Ki-kare testi
5. **Makine Öğrenmesi** — 4 model (Lojistik Regresyon, Karar Ağacı, Random Forest, KNN)
6. **Model Değerlendirme** — Accuracy, Precision, Recall, F1, ROC-AUC, karışıklık matrisi

---

## 🔑 Öne Çıkan Bulgular

- Veri setinde **eksik değer ve tekrar eden kayıt yoktur**; katılımcıların **%33,0'ü (108 kişi) kalp hastasıdır**.
- Kalp hastalığı ile **en güçlü ilişkili faktörler** (Ki-kare, p < 0,001): **yaş, kan basıncı, diyabet ve ilaç kullanımı**.
  - Yaş: kalp hastası oranı `< 35` grubunda **%11,5**, `> 50` grubunda **%51,1**.
  - Kan basıncı: `Normal` grupta **%19,7**, `Hypertension` grubunda **%58,1**.
- Sigara, aile öyküsü ve bazı yaşam tarzı değişkenleri bu örneklemde **anlamlı ilişki göstermemiştir** (küçük örneklem ve beyana dayalı veri etkisi).
- En başarılı model **Random Forest**'tır: **Doğruluk %77,3**, **ROC-AUC 0,82**.
- **Doğruluk tek başına yeterli değildir:** Karar Ağacı %71,2 doğruluğa rağmen 22 gerçek kalp hastasından yalnızca 4'ünü yakalayabilmiştir. Bu nedenle sağlık verilerinde **duyarlılık (recall)** ölçütü kritiktir.

> Grafiklerin tamamı `Kalp_Hastaligi_Analizi.ipynb` not defterinin çıktılarında ve PDF/DOCX raporlarda yer almaktadır.

---

## ⚠️ Sınırlılıklar

Veri seti küçük (327 kişi), kesitsel ve büyük ölçüde **kişisel beyana (self-reported)** dayalıdır. Kolesterol, HbA1c, EKG gibi nesnel klinik ölçümler içermez. Bu nedenle sonuçlar **eğitim ve keşif amaçlıdır** ve gerçek hayatta klinik karar için kullanılmamalıdır.
