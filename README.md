# Cebirci Öğretmen

Öğretmenler için geliştirilen **Kelebek Dağıtım**, **Sınav Analiz** ve **Not&Performans%Proje** uygulamalarını tek bir masaüstü/mobil çatı altında toplayan, **%100 çevrimdışı** çalışan çok platformlu uygulama paketi.

[![Sürüm](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FCebirci68%2Fcebirci-ogretmen%2Fmain%2Fversions.json&query=%24.version&prefix=v&label=S%C3%BCr%C3%BCm&color=0f766e&style=for-the-badge)](https://github.com/Cebirci68/cebirci-ogretmen/releases/latest)
[![Güncelleme](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FCebirci68%2Fcebirci-ogretmen%2Fmain%2Fversions.json&query=%24.updatedAt&label=G%C3%BCncelleme&color=2563eb&style=for-the-badge)](https://github.com/Cebirci68/cebirci-ogretmen/blob/main/versions.json)
[![Toplam İndirme](https://img.shields.io/github/downloads/Cebirci68/cebirci-ogretmen/total?label=%C4%B0ndirme&color=16a34a&style=for-the-badge)](https://github.com/Cebirci68/cebirci-ogretmen/releases/latest)

[![Son Not](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FCebirci68%2Fcebirci-ogretmen%2Fmain%2Fversions.json&query=%24.message&label=Son%20Not&color=4f46e5&style=flat-square)](https://github.com/Cebirci68/cebirci-ogretmen/releases/latest)

<!-- CEBIRCI_VERSION_START -->
> **Güncel Sürüm:** `v1.0.2` · **Tarih:** `2026-12-09T18:58:22Z`  
> **Sürüm Notu:** Çevrimdışı çok platformlu sürüm ve birleşik yedekleme altyapısı hazırlandı.
<!-- CEBIRCI_VERSION_END -->

---

## İndirme Bağlantıları

| Platform | Paket | Doğrudan İndirme |
| :--- | :--- | :--- |
| **Windows (64-bit)** | Taşınabilir `.zip` (`.exe`) | [cebirci-ogretmen.zip](https://github.com/Cebirci68/cebirci-ogretmen/releases/latest/download/cebirci-ogretmen.zip) |
| **Linux / Pardus (64-bit)** | `AppImage` | [cebirci-ogretmen.appimage](https://github.com/Cebirci68/cebirci-ogretmen/releases/latest/download/cebirci-ogretmen.appimage) |
| **Android** | İmzalı `.apk` | [cebirci-ogretmen.apk](https://github.com/Cebirci68/cebirci-ogretmen/releases/latest/download/cebirci-ogretmen.apk) |

Tüm sürümler ve sürüm metadata dosyası: [Releases](https://github.com/Cebirci68/cebirci-ogretmen/releases/latest) · [`versions.json`](https://raw.githubusercontent.com/Cebirci68/cebirci-ogretmen/main/versions.json)

---

## İçerdiği Uygulamalar

### 1. Kelebek Dağıtım
- E-Okul Excel listelerinden hızlı öğrenci ve şube aktarımı
- Gömülü **HiGHS WASM** matematiksel çözüm motoru ile çevrimdışı kelebek dağıtımı
- Salon listesi, sınıf listesi, öğretmen gözüyle oturma planı ve dağıtım özeti çıktıları

### 2. Sınav Analiz
- Genel, TDE, Türkçe ve Yabancı Dil ağırlık modlarıyla kapsamlı sınav analizi
- Kazanım / öğrenme çıktısı bazlı grafikler (`Chart.js`) ve öğrenci eksik kazanım raporları
- Sınıf seçmeli yazdırma paneli ve tek tıkla PDF kaydetme

### 3. Not&Performans
- Maarif Modeli ve klasik ders içi performans değerlendirme çizelgeleri
- E-Okul Öğretmen Puan Çizelgesi ile tam Excel (`xlsx`) uyumu
- 1. ve 2. dönem ayrı şube yönetimi ve toplu yazdırma

---

## Öne Çıkan Özellikler

- **%100 Çevrimdışı:** İnternet bağlantısı olmadan Excel içe/dışa aktarma, grafik çizimi, PDF oluşturma ve kelebek dağıtım motoru tam performansla çalışır.
- **Tek Dosyada Birleşik Yedekleme:** Üst menüdeki **Yedekle** merkezi üzerinden 3 uygulamanın tüm verileri tek bir `.json` dosyasında yedeklenir ve geri yüklenir; eski tekil Blogger yedekleri de otomatik tanınır.
- **Hazır Dosya Adıyla PDF Kaydetme:** Yazdırma sırasında *PDF Olarak Kaydet* seçildiğinde `İndirilenler` klasörü ve sayfanın ürettiği rapor/sınav dosya adı otomatik hazır gelir.
- **Akıllı Hafıza & Tek Kopya:** Son açılan program hatırlanır; uygulama zaten açıksa ikinci kopya açmak yerine mevcut pencere öne getirilir.
- **Uygulama İçi Güncelleme Kontrolü:** Üst menüdeki **Güncelle** butonu `versions.json` üzerinden yeni sürümleri kontrol eder.

---

## Kurulum Notları

- **Windows:** `cebirci-ogretmen.zip` arşivini klasöre çıkarıp çalıştırın. İlk açılışta Windows SmartScreen uyarısı çıkarsa *"Ek bilgi → Yine de çalıştır"* yolunu izleyin.
- **Linux / Pardus:** İndirilen `cebirci-ogretmen.appimage` dosyasına çalıştırma izni verin:
  ```bash
  chmod +x cebirci-ogretmen.appimage
  ./cebirci-ogretmen.appimage
  ```
- **Android:** `cebirci-ogretmen.apk` dosyasını cihazınıza kurun.

---

© 2026 [Cebirci.com.tr](https://www.cebirci.com.tr) — Gökhan AKÇAYIR
