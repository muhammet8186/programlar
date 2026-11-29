HIZLI SATIS v63 - YEREL ONCELIKLI BASLANGIC

Bu surumde uygulama acilis sirasinda Firebase yanitini beklemeden yerel verilerle arayuzu hazirlar.
Kullanici ve donem listeleri ilk olarak mevcut localStorage onbelleklerinden yuklenir.
Firebase baslangic okuması arayuz hazirlandiktan sonra arka planda baslatilir.
Ilk bulut okumasinda 5 saniyelik arayuz bekleme siniri uygulanir; zaman asimi yerel girisi durdurmaz.
Canli Firebase dinleyicileri basarili ilk bulut okumasindan sonra baslatilir.
Service Worker onbellek surumu v63 olarak yenilenmistir.

Kurulum: ZIP'i cikarin ve icindeki dosyalari mevcut uygulama dosyalarinin yerine koyun.
Test: Once internet acikken giris yapin ve cikis yapin. Ardindan interneti kesin, sayfayi yenileyin.
Kullanici ve donem seceneklerinin gorunmesini ve yerel girisin tamamlanmasini kontrol edin.

Not: Bu paket kaynak kodu ve statik JavaScript sozdizimi kontrolunden gecirilmistir. Gercek tarayici/Firebase ortami testi yapilmamistir.
