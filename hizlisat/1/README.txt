HIZLI SATIŞ - KASA SAYFALAMA + AYRI YEREL VE FIREBASE YEDEKLEME

Bu sürüm yedekleme alanını iki bağımsız bölüme ayırır.

KASA HAREKETLERİ SAYFALAMA
- Kasa hareketleri varsayılan olarak sayfa başına 50 kayıt gösterir.
- Kullanıcı 50, 100 veya 250 kayıt seçebilir.
- Önceki/Sonraki kontrolleri ve sayfa bilgisi bulunur.
- Arama, işlem türü ve tarih filtreleri tüm hareketler üzerinde uygulanır; sayfalama filtrelenmiş sonucu böler.
- Sayfalama yalnızca ekrandaki satır sayısını sınırlar; kasa kayıtlarını silmez veya Firebase verisini değiştirmez.

1) YEREL YEDEKLEME
- IndexedDB içindeki bütün uygulama depolarını yedekler.
- Ürün, satış, müşteri, kasa, dönem, açık adisyon, kategori ve eşitleme kuyruğu kayıtlarını içerir.
- Kullanıcı hesapları/yetkileri ve yerel uygulama ayarları dahildir.
- Oturum ve geçici erişim anahtarları dışarı aktarılmaz.
- Geri yükleme yalnızca bu tarayıcının yerel IndexedDB veritabanını değiştirir; Firebase'e doğrudan yazmaz.
- Yerel yedek aynı IndexedDB şema sürümünü (6) gerektirir.

2) FIREBASE BULUT YEDEKLEME
- Uygulamanın Firebase Realtime Database içindeki seçili kök düğümünün tamamını okur ve JSON dosyasına kaydeder.
- Böylece dönemler ve uygulamanın bu kök altına yazdığı ek kayıtlar da korunur.
- Firebase yedeği yerel IndexedDB yedeğinden ayrıdır.
- Geri yükleme yalnızca seçili Firebase kök düğümüne yazılır. Kökün tamamı değiştirilir; bu kökü kullanan diğer cihazlar değişiklikleri eşitleme yoluyla alabilir.
- Farklı Firebase kökü veya farklı proje/databaseURL için yedek yüklenmesi engellenir.
- Geri yükleme öncesinde mevcut bulut kökünün otomatik geri dönüş JSON dosyası indirilir; yazma sonrası okuma/doğrulama yapılır. Hata durumunda eski kök geri yazılmaya çalışılır.

GÜVENLİK VE SINIRLAR
- Firebase yedeği Firebase Realtime Database erişim kurallarına tabidir. Okuma/yazma izni yoksa işlem başarısız olur.
- Firebase kökünde kullanıcı/parola gibi bilgiler varsa bulut JSON yedeğinde bunlar da bulunabilir. Dosyayı gizli ve güvenli saklayın.
- Firebase API yapılandırması dosyaya gizli erişim anahtarı olarak eklenmez; yedek yalnızca seçili kök verisini içerir.
- Yerel ve Firebase yedekleri birbirinden bağımsızdır. Firebase geri yüklemesi bağlı cihazların senkronizasyonu üzerinden onların yerel kopyalarını da güncelleyebilir.
- Yazıcı sürücüsü, işletim sistemi yazıcı kuyruğu, tarayıcı izinleri ve cihaza bağlı donanım eşleştirmeleri taşınmaz.
- Gerçek Firebase projesinde canlı okuma/yazma, iki cihazlı senkronizasyon ve geri dönüş testi yapılmamıştır. Önce test verileriyle deneyin.

KONTROL
- Uygulama JavaScript blokları Node.js --check ile kontrol edilmelidir.
- Bu paket gerçek Firebase erişimi olmadan hazırlanmıştır; canlı bulut işlemi doğrulanmış değildir.
