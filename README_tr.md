# Musteri Kayip Analizi - Final Proje Raporu

**Ders:** CENG4515 - Veri Bilimi ve Analitigi  
**Donem:** 2025-2026 Guz  
**Ogretim Uyesi:** Dr. Ogr. Uyesi Zeynep Filiz EREN

---

## Proje Ozeti

Bu proje, birden fazla musteri ile ilgili veri kaynagindan turetilmis entegre bir analitik veri seti olusturmaya odaklanmaktadir. Temel amac, makine ogrenimi siniflandirma teknikleri kullanarak **musteri durumunu** (Onboarding, Churn veya Retained) tahmin etmektir.

Veri seti, her musterinin cok boyutlu bir gorunumunu saglar:
- Urun etkilesim kaliplari
- Finansal gostergeler (MRR, Toplam Gelir)
- Destek aktiviteleri
- Memnuniyet metrikleri
- Demografik bilgiler
- Etkilesim davranisi

---

## Yazarlar

| Ad Soyad | Ogrenci No |
|----------|------------|
| Dogukan Taha Tiras | 210709004 |
| Yusuf Koksal | 210709043 |
| Seyfullah Korkmaz | 210709076 |

---

## Proje Yapisi

```
Ceng4515_/
├── CENG4515_Project.Rmd      # Ana R Markdown kaynak dosyasi
├── CENG4515_Project.html     # Render edilmis HTML raporu
├── README.md                 # Ingilizce versiyon
├── README_tr.md              # Bu dosya (Turkce)
└── data/                     # Veri seti dizini
    ├── directions.md         # Proje talimatlari
    ├── customer_status_level_train.csv
    ├── customer_status_level_test.csv
    ├── customer_demographics_train.csv
    ├── customer_demographics_test.csv
    ├── customer_monthly_recurring_revenue_train.csv
    ├── customer_monthly_recurring_revenue_test.csv
    ├── customer_revenue_history_train.csv
    ├── customer_revenue_history_test.csv
    ├── customer_satisfaction_scores_train.csv
    ├── customer_satisfaction_scores_test.csv
    ├── support_ticket_activity_train.csv
    ├── support_ticket_activity_test.csv
    ├── newsletter_engagement_train.csv
    ├── newsletter_engagement_test.csv
    ├── product_bug_reports_train.csv
    ├── product_bug_reports_test.csv
    ├── customer_region_and_industry_train.csv
    └── customer_region_and_industry_test.csv
```

---

## Veri Seti Aciklamasi

Proje, her biri musteri bilgisinin farkli bir boyutunu temsil eden 9 farkli veri kaynagi kullanmaktadir:

| Veri Seti | Aciklama | Anahtar Sutunlar |
|-----------|----------|------------------|
| **customer_status_level** | Hedef degisken dosyasi | Customer ID, Status, Customer Level |
| **customer_demographics** | Musteri sure verisi | CUS ID, Customer Age (Months) |
| **customer_monthly_recurring_revenue** | Aylik abonelik geliri | Customer ID, MRR |
| **customer_revenue_history** | Toplam yasam boyu geliri | Customer ID, Total Revenue |
| **customer_satisfaction_scores** | Zaman icindeki anket yanitlari | Birden fazla memnuniyet metrigi |
| **support_ticket_activity** | Destek etkilesim verisi | Ticket Count, Lead Time |
| **newsletter_engagement** | E-posta etkilesim metrikleri | Interaction Count |
| **product_bug_reports** | Sorun raporlama gecmisi | Bug Task Count |
| **customer_region_and_industry** | Cografi/sektor bilgisi | Region, Vertical, Subvertical |

---

## Metodoloji

### 1. Veri Kesfi ve Gorselleştirme
- Kapsamli kesifsel veri analizi (EDA)
- Hedef degisken dagilim analizi
- Ozellik korelasyon isi haritalari
- Finansal ve demografik gorsellestirmeler

### 2. Veri Temizleme ve On Isleme
- Veri sizintisi onleme (train/test arasindaki ortak IDlerin kaldirilmasi)
- Eksik deger isleme (imputation)
- Para birimi formatlama temizligi
- Sutun adi standardizasyonu

### 3. Ozellik Muhendisligi
- Memnuniyet skoru trend analizi (zamansal ozellikler)
- Gelir tabanli metrikler
- Destek aktivitesi toplamalari
- Kategorik kodlama (one-hot encoding)

### 4. Modelleme
Uc makine ogrenimi modeli uygulandi ve karsilastirildi:

| Model | Aciklama |
|-------|----------|
| **Lojistik Regresyon** | Temel dogrusal siniflandirici |
| **Random Forest** | Topluluk agac tabanli yontem |
| **XGBoost** | Gradient boosting (son teknoloji) |

Uygulanan ek teknikler:
- **SMOTE** (Sentetik Azinlik Asiri Ornekleme Teknigi) sinif dengesizligi icin
- **5-Fold Cross-Validation** ve Grid Search ile hiperparametre ayarlama

### 5. Performans Degerlendirmesi
- Accuracy, Precision, Recall, F1-Score metrikleri
- Confusion matrisleri
- ROC egrileri ve AUC skorlari
- **SHAP** (SHapley Additive exPlanations) model yorumlanabilirligi icin

### 6. Raporlama
- İcerik Tablosu ile interaktif HTML raporu
- ggplot2 kullanilarak profesyonel gorsellestirmeler
- Is icgoruler ve oneriler

---

## Gereksinimler

### R Paketleri
```r
# Temel
tidyverse, readr, janitor

# Gorsellestirme
ggplot2, corrplot, scales, gridExtra, knitr, reshape2

# Modelleme
caret, randomForest, e1071, rpart, rpart.plot, xgboost

# Sinif Dengesizligi
themis

# Model Yorumlanabilirligi
fastshap, shapviz

# Performans Metrikleri
pROC, PRROC
```

### Kurulum
```r
install.packages(c(
  "tidyverse", "readr", "janitor", "ggplot2", "corrplot", 
  "scales", "gridExtra", "knitr", "reshape2", "caret", 
  "randomForest", "e1071", "rpart", "rpart.plot", "xgboost",
  "themis", "fastshap", "shapviz", "pROC", "PRROC"
))
```

---

## Nasil Calistirilir

1. **Depoyu klonlayin:**
   ```bash
   git clone https://github.com/KULLANICI_ADINIZ/Ceng4515_.git
   cd Ceng4515_
   ```

2. **RStudio'da acin:**
   - RStudio'da `CENG4515_Project.Rmd` dosyasini acin

3. **Gerekli paketleri yukleyin** (henuz yuklenmemisse)

4. **Raporu render edin:**
   ```r
   rmarkdown::render("CENG4515_Project.Rmd")
   ```
   Veya RStudio'daki "Knit" butonuna tiklayin.

5. **Ciktiyi goruntulen:**
   - Tarayicinizda `CENG4515_Project.html` dosyasini acin

---

## Temel Bulgular

1. **Sinif Dengesizligi:** Veri seti, Churn'un en buyuk sinifi temsil ettigi onemli bir dengesizlik gostermektedir ve adil model egitimi icin SMOTE gerektirmektedir.

2. **Ozellik Onemi:** Musteri Yasi (sure) ve Musteri Seviyesi, durum siniflandirmasi icin en tahmin edici ozellikler arasindadir.

3. **Model Performansi:** Random Forest, yuksek doguruluk ve tum siniflar arasinda dengeli precision/recall ile en iyi genel performansi elde etmistir.

4. **Is Icgoruleri:**
   - Daha yuksek katmandaki musteriler daha iyi tutma oranlari gostermektedir
   - Yeni musteriler icin erken etkilesim kritik oneme sahiptir
   - Destek bileti cozum suresi kayip riski ile iliskilidir

---

## Lisans

Bu proje, universitede CENG4515 dersinin bir parcasi olarak akademik amaclarla gelistirilmistir.

---

## Iletisim

Sorular veya isbirligi icin lutfen proje yazarlariyla iletisime gecin.
