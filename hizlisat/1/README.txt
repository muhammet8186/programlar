HIZLI SATIS v74 - SATIS GECMISI INDEXEDDB SAYFALAMA

- Satış geçmişinin varsayılan görünümünde sayfa verileri IndexedDB satış indeksinden istenir.
- Arama ve kasiyer filtreleri IndexedDB sorgusuna aktarılır.
- Aktif/iptal durum filtrelerinde mevcut bellek tabanlı yöntem korunur.
- IndexedDB sorgusu başarısız olursa veya eski kayıtların dönem indeksi eksikse otomatik olarak mevcut bellek yöntemine dönülür.
- Asenkron sorgularda eski sonuçların yeni filtre görünümünü ezmesini önleyen çizim sıra kontrolü eklendi.
- Service Worker önbellek sürümü v74 olarak yenilendi.
- Mevcut LocalStorage uyumluluk katmanı, Firebase senkronizasyonu ve çevrimdışı açılış akışı değiştirilmedi.

Kurulum: ZIP'i çıkarın ve içindeki v60work dosyalarını mevcut uygulama dosyalarınızın yerine koyun.

Kontrol: Tüm satır içi JavaScript dosyaları node --check ile kontrol edildi. ZIP bütünlüğü ayrıca doğrulanmalıdır. Gerçek tarayıcı/Firebase ortam testi yapılmamıştır.
