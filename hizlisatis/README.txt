HIZLI SATIŞ v75
==============================

1. PROGRAMIN AMACI
------------------
Hızlı Satış; işletmelerin ürün, satış, kasa, satış geçmişi, raporlama ve veresiye
işlemlerini tek bir web tabanlı uygulama üzerinden yönetmesi için geliştirilmiş
bir satış ve işletme takip programıdır. Bilgisayar, tablet ve telefon ekranlarında
kullanılabilecek şekilde tasarlanmıştır.

2. ANA BÖLÜMLER
---------------
• Satış: Barkod veya ürün listesinden ürün seçme, satış listesi oluşturma,
  miktar ve tutarları görüntüleme, ödeme alma ve satış kaydı oluşturma.
• Ürünler: Ürün kayıtlarını ve ürün bilgilerini yönetme. Ürün bilgileri arasında
  ad, barkod, kategori, alış/satış fiyatı, KDV ve stok bilgileri bulunabilir.
• Kasa: Kasa ve ödeme hareketlerini takip etme.
• Satışlar: Geçmiş satış kayıtlarını görüntüleme ve arama/filtreleme.
• Raporlar: İşletmenin satış ve işlem verilerini rapor ekranlarından inceleme.
• Veresiye: Müşteri bazında veresiye/borç takibi.

Ekranlarda sunulan işlemler, tanımlı kullanıcı yetkilerine ve programın mevcut
ayarlarına göre değişebilir.

3. SATIŞ İŞLEMİNİN GENEL AKIŞI
-----------------------------
1) Ürün barkodla okutulur veya ürün listesinden seçilir.
2) Ürün satış listesine eklenir; miktar ve tutar kontrol edilir.
3) Varsa indirim ve KDV hesaplamaları uygulanır.
4) Ödeme alınır ve satış kaydı oluşturulur.
5) İlgili satış/kasa ve stok verilerinin uygulama kayıtları güncellenir.

İşletmenin gerçek muhasebe ve stok süreçleri açısından satış, iade, iptal ve
kasa işlemleri ayrıca test edilmelidir.

4. VERİ SAKLAMA VE ÇEVRİMDIŞI ÇALIŞMA
------------------------------------
Uygulamada tarayıcı tarafında IndexedDB ve mevcut LocalStorage uyumluluk katmanı
kullanılır. Bu yerel katman, desteklenen verilerin cihazda saklanmasına ve internet
bağlantısı olmadığında uygulamanın bazı işlemlerine devam edebilmesine yardımcı olur.

Çevrimdışı kullanımın kapsamı, daha önce cihazda yüklenmiş uygulama/veriler ve
ilgili ekranın yerel veri desteğine bağlıdır. İlk kurulum, ilk veri yükleme, farklı
cihazda kullanım ve internet gerektiren işlemler bağlantı gerektirebilir.

5. FIREBASE VE SENKRONİZASYON
-----------------------------
Firebase, uygulamanın bulut veri bağlantısı ve cihazlar arasında veri aktarımı için
kullanılır. Yerel kayıtlar ile bulut kayıtlarının eşitlenmesi, internet bağlantısına
ve Firebase yapılandırmasının doğru olmasına bağlıdır. Uygulamada senkronizasyon
kuyruğu altyapısı da bulunur.

Firebase yapılandırması eksik veya hatalıysa bulut kayıtları ve senkronizasyon
çalışmayabilir. Yerel kayıtların bulunması, buluta başarıyla gönderildikleri anlamına
gelmez. Senkronizasyon durumu ve kayıtların Firebase tarafında oluştuğu ayrıca
kontrol edilmelidir.

6. MOBİL VE MASAÜSTÜ KULLANIMI
------------------------------
Uygulama farklı ekran boyutlarına uyumlu olacak şekilde tasarlanmıştır. Mobil görünümde
ana bölüm menüsü yatay kaydırılabilir biçimdedir. v75 sürümünde mobil bölüm menüsünün
konumu düzenlenmiştir; masaüstü görünümünün mevcut düzeni korunmuştur.

7. KURULUM
----------
1) ZIP dosyasını çıkarın.
2) Arşiv içindeki v60work klasöründe bulunan uygulama dosyalarını barındırma
   ortamınıza (mevcut kurulumunuzun dosya yapısına uygun şekilde) aktarın.
3) Firebase kullanacaksanız uygulamanın Firebase yapılandırmasını kontrol edin.
4) Uygulamayı tarayıcıdan açın ve giriş, ürün, satış ve senkronizasyon işlemlerini
   kendi ortamınızda test edin.

Mevcut çalışan kurulumun üzerine dosya kopyalamadan önce yedek alın.

8. SÜRÜM NOTLARI
----------------
v75:
• v74 tabanındaki satış geçmişi IndexedDB sayfalama iyileştirmeleri korunmuştur.
• Mobil bölüm menüsünün yeri düzenlenmiştir.
• Giriş ekranını etkileyen önceki düzenleme hatası düzeltilmiş sürüm esas alınmıştır.
• Bu paket hazırlanırken yalnızca README.txt güncellenmiştir; uygulama kaynak
  dosyalarında değişiklik yapılmamıştır.

ÖNEMLİ TEST NOTU
----------------
Bu README, programın genel kullanımını ve mevcut altyapı yaklaşımını açıklar.
Çevrimdışı tüm modüllerin eksiksiz çalıştığı, her Firebase kaydının başarıyla
senkronize edildiği veya tüm işletme senaryolarının test edildiği anlamına gelmez.
Canlı kullanımdan önce giriş, ürün ekleme/düzenleme, satış, iptal/iade, kasa,
veresiye ve internet kesintisi-sonrası senkronizasyon senaryolarını test edin.


RAPORLAR - ORTAK CİHAZ RAPORLAMA (v76)
- Raporlar ekranında Tüm cihazlar, Bu cihaz, Diğer cihazlar ve Cihazı bilinmeyen eski kayıtlar filtreleri bulunur.
- Yeni satışlara tarayıcı/kurulum bazlı kalıcı cihaz kimliği ve cihaz adı eklenir.
- Cihaz bazlı özet, seçilen tarih aralığındaki satış adetlerini ve tutarlarını gösterir.
- Eski satışlarda cihaz kimliği bulunmuyorsa bunlar toplam rapora dahil edilir ve ayrıca 'Eski kayıt / cihaz bilinmiyor' altında gösterilir. Geçmişe dönük cihaz tahmini yapılmaz.
- Ortak toplamın diğer cihazları kapsaması için satışların aynı Firebase projesi, firma kök yolu ve aktif dönem altında bulunması ve Firebase senkronizasyonunun tamamlanmış olması gerekir. Çevrimdışı/bekleyen kayıtlar diğer cihazlarda görünmeyebilir.
- Cihaz kimliği bu tarayıcı profiline özeldir; tarayıcı verileri temizlenirse veya farklı tarayıcı/profil kullanılırsa yeni cihaz kimliği oluşabilir.


v81: Satışlar araması birleştirilmiş yerel + Firebase satış listesini tarar; Kasa araması işlem ID'si, tutar ve müşteri bilgisini de kapsar. Satışlar ve Kasa hareketleri en yeni işlem üstte olacak şekilde sıralanır.

v89 - FIREBASE YÖNETİCİ HESABI KORUMASI
--------------------------------------
• Yeni cihazda Firebase kullanıcı düğümü bulunamadığında, firma kökünde başka
  veriler varsa yerel varsayılan Admin/1234 hesabı Firebase'e otomatik gönderilmez.
• Firebase kullanıcı listesi boşsa mevcut firma verilerinin üzerine yazılması
  engellenir; kullanıcı bilgileri okunamıyorsa giriş güvenlik nedeniyle durdurulur.
• Firebase'de mevcut kullanıcılar bulunduğunda bu liste esas alınır ve yerel
  varsayılan kullanıcılarla birleştirilerek şifre değiştirilmez.
• Kullanıcı listesiyle ilgili değişiklik dışında diğer uygulama modüllerinin
  kaynak koduna müdahale edilmemiştir.
• Bu paket için JavaScript sözdizimi kontrolü yapılmıştır. Canlı Firebase projesi
  ve farklı cihazlarla gerçek bağlantı testi bu ortamda yapılamamıştır.
