HIZLI SATIŞ - TAM SİSTEM YEDEKLEME / GERİ YÜKLEME

Bu sürüm, önceki IndexedDB yedekleme özelliğini genişletir.

Yedek kapsamı:
- IndexedDB içindeki tüm uygulama depoları (appState, ürün, satış, müşteri, kasa, dönem, açık adisyon, eşitleme kuyruğu, kullanıcılar vb.)
- appState içindeki pos_* ayarları ve mutfak tercihleri
- pos_* dışında kalan yerelStorage uygulama ayarları (oturum/token/auth/credential benzeri anahtarlar hariç)
- Kullanıcı hesapları ve yetkileri

Güvenlik:
- Uygulamanın kullanıcı kayıtlarında parola alanı bulunduğundan yedek dosyası parolaları da içerebilir.
- JSON yedeğini güvenli yerde saklayın; herkese açık bağlantılara yüklemeyin ve başkalarıyla paylaşmayın.
- Oturum ve geçici erişim anahtarları dışa aktarılmaz.
- Firebase veritabanının kendisi bu dosyaya dahil değildir; yalnızca yerel Firebase bağlantı/uygulama ayarları varsa taşınır. Bulut verileri Firebase üzerinden eşitlenir.
- Yazıcı sürücüsü, işletim sistemi yazıcı kuyruğu, tarayıcı izinleri ve cihaza bağlı donanım eşleştirmeleri tarayıcı güvenlik modeli nedeniyle garanti edilmez; hedef cihazda yeniden seçilmesi gerekebilir.

Geri yükleme:
- Aynı IndexedDB şema sürümü (6) gereklidir.
- Geri yükleme hedef cihazdaki yerel işletme verilerinin ve kullanıcı kayıtlarının üzerine yazar.
- Önce hedef cihazda ayrı bir yedek alın.
- Firebase etkinse geri yükleme sonrası bulutla eşitlemeyi kontrol edin. Eski/yeni cihazın bekleyen eşitleme kuyruğu verileri yeniden gönderebilir.

Kontrol:
- Bu paket statik kod kontrolleri için hazırlanmıştır.
- Gerçek iki cihazlı IndexedDB aktarımı, Firebase canlı eşitlemesi ve yazıcı donanımı testi yapılmamıştır.
