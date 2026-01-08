# 🐶🐱 Dog vs Cat Görüntü Sınıflandırma (CNN)

Bu projede, **Convolutional Neural Network (CNN)** kullanılarak görüntülerin **Köpek (Dog)** veya **Kedi (Cat)** olarak sınıflandırılması amaçlanmıştır.  
Projenin tüm adımları (veri yükleme, ön işleme, model eğitimi, değerlendirme ve görselleştirme) **Jupyter Notebook** içerisinde gerçekleştirilmiştir.

Bu çalışma, **Derin Öğrenme** ve **Bilgisayarlı Görü** alanlarında pratik bir uygulama sunmaktadır.

---

## 📌 Proje Özeti

- Problem Türü: İkili Görüntü Sınıflandırma (Binary Classification)
- Model: Convolutional Neural Network (CNN)
- Geliştirme Ortamı: Jupyter Notebook
- Amaç: Köpek ve kedi görüntülerini yüksek doğrulukla ayırt edebilmek

---

## 📂 Veri Seti

Bu projede kullanılan veri seti, köpek ve kedi görüntülerinden oluşmaktadır.

- Sınıflar:
  - 🐶 Dog
  - 🐱 Cat
- Görüntüler eğitim öncesinde yeniden boyutlandırılmış ve normalize edilmiştir.

📎 **Veri Seti Google Drive Linki:**  
> https://drive.google.com/drive/folders/1jbhGUyKX_CXv6_QKgTfGaT34kRChtk1Q?usp=sharing

Veri seti GitHub’a yüklenmemiştir. Bunun nedeni, dosya boyutunun büyük olması ve GitHub için önerilmemesidir.

---

## 🧠 Model Mimarisi (CNN)

Model aşağıdaki katmanlardan oluşmaktadır:

1. Giriş Katmanı (Input Image)
2. Convolution Katmanı + ReLU Aktivasyonu
3. Max Pooling
4. Convolution Katmanı + ReLU Aktivasyonu
5. Max Pooling
6. Flatten
7. Fully Connected (Dense) Katman
8. Çıkış Katmanı (Sigmoid)

- Çıkış katmanında **Sigmoid** aktivasyon fonksiyonu kullanılmıştır.
- Model, ikili sınıflandırma problemi için optimize edilmiştir.

---

## ⚙️ Eğitim Detayları

- Kayıp Fonksiyonu (Loss): Binary Crossentropy
- Optimizasyon Algoritması: Adam
- Değerlendirme Metriği: Accuracy
- Epoch Sayısı: Notebook içerisinde belirtilmiştir
- Batch Size: Notebook içerisinde belirtilmiştir

---

## 📈 Eğitim Grafikleri

Model eğitimi sırasında aşağıdaki grafikler elde edilmiştir:

- Eğitim ve doğrulama **accuracy** grafiği
- Eğitim ve doğrulama **loss** grafiği

Bu grafikler, modelin öğrenme sürecini ve overfitting durumunu analiz etmek için kullanılmıştır.

Grafikler **Jupyter Notebook** içerisinde görselleştirilmiştir.

---

## 📊 Başarı Metrikleri

Model performansı aşağıdaki metrikler ile değerlendirilmiştir:

- Eğitim Doğruluğu (Training Accuracy)
- Doğrulama Doğruluğu (Validation Accuracy)

Model, daha önce görmediği görüntüler üzerinde de başarılı sonuçlar üretmiştir.

---

## 📁 Proje Yapısı


- Tüm kodlar ve açıklamalar `dog_vs_cat.ipynb` dosyası içerisindedir.
- Veri seti harici bir kaynaktan (Google Drive) yüklenmektedir.

---

## 🚀 Geliştirme Fikirleri

- Data Augmentation eklenmesi
- Transfer Learning (VGG16, ResNet, MobileNet)
- Hiperparametre optimizasyonu
- Web veya mobil uygulama olarak yayınlama

---

## 👤 Geliştirici

**Sirayat Allahverdiyev**  
**Aytunc Gunes**
