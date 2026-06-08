# GetFood Android App

GetFood, Pupilica Android Bootcamp bitirme projesi olarak hazirlanan yemek
siparis akisi uygulamasidir. Kullanici yemekleri listeler, detay sayfasindan
sepete ekler, favorilerini yonetir, adres secimi yapar ve odeme ekranina ilerler.

## Ozellikler

- Yemek listesi ve detay sayfasi
- Sepete ekleme, adet guncelleme ve sepet temizleme
- Favorilere ekleme/cikarma
- Adres ekleme, silme ve secme
- Odeme ve profil ekranlari
- Retrofit tabanli API entegrasyonu

## Ekranlar

| Giriş | Ana Sayfa | Favoriler | Adresler | Sepet | Odeme | Profil |
| --- | --- | --- | --- | --- | --- | --- |
| ![](docs/login.png) | ![](docs/home.png) | ![](docs/favorites.png) | ![](docs/address.png) | ![](docs/cart.png) | ![](docs/payment.png) | ![](docs/profile.png) |

## Teknolojiler

- Kotlin
- Android XML layout
- Retrofit ve Gson
- Kotlin Coroutines
- Glide
- SharedPreferences
- Material Components

## Kurulum

```bash
git clone https://github.com/vamos99/Pupilica-Android-Bootcamp.git
cd Pupilica-Android-Bootcamp/BitirmeProjesi
```

1. Klasoru Android Studio ile acin.
2. Gradle sync islemini tamamlayin.
3. `local.properties` dosyasinin Android SDK yolunu gosterdiginden emin olun.
4. Uygulamayi emulator veya fiziksel cihazda calistirin.

## Proje Notlari

- API: Kasim Adalan yemekler servisi
- Kullanici adi: `halil_kiyak`
- Veri saklama: sepet/favori/adres gibi akislarda lokal yardimci siniflar
- Mimari: activity tabanli sade Android proje yapisi

Bu proje egitim amaclidir; kimlik dogrulama, canli odeme, hata izleme ve
production release surecleri kapsama dahil degildir.
