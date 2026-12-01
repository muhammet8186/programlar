HIZLI SATIŞ v94
==============================


YENİ SÜRÜM v93 – FIREBASE STOK İŞLEM GÜVENLİĞİ
------------------------------------------------
• Satış başına benzersiz operationId stok hareketine de bağlanır.
• Aynı ürün sepette birden fazla satırda yer alırsa stok düşümü ürün bazında
  toplanır ve tek hareket olarak kaydedilir.
• stockAppliedOperations işaretleri, ekranda gösterilen son 30 stockHistory
  kaydından bağımsız tutulur. Böylece gecikmiş Firebase transaction tekrarlarında
  aynı satışın stoktan ikinci kez düşülmesi önlenir.
• Mevcut ürün kayıtları ve Firebase düğüm yolları değiştirilmemiştir; yeni alan
  satış gerçekleştikçe ürün kayıtlarına eklenir.
• Service Worker önbellek adı v93 olarak güncellenmiştir.

ÖNEMLİ SINIRLAMA
----------------
Bu iyileştirme ürün stok güncellemelerinin birleştirilmesini ve tekrar güvenliğini
güçlendirir. Satış, stok, kasa ve müşteri/cari kayıtlarının tamamı tek atomik
Firebase işlemi değildir. Gerçek çoklu cihaz testleri ve sunucu tarafı işlem
mimarisi ayrıca gereklidir. Canlı Firebase verisi üzerinde toplu dönüşüm yapmayın.


YENİ SÜRÜM v94 – SATIŞ KAYDI DOĞRULAMA KAPSAMI
------------------------------------------------
• Bulut kaydı başarılı mesajı için artık satış geçmişi, ürün/stok ve kasa
  hareketlerinin tamamının Firebase yazma/geri-okuma doğrulamasından geçmesi gerekir.
• Alışveriş kartı bakiyesi veya parçalı satış cari bakiyesi değiştiğinde müşteri
  kaydının doğrulanması da başarı koşuluna eklendi.
• Eksik kalan bir aktarımda satış cihazda korunur ve mevcut bekleyen aktarım
  kuyruğu kullanılır; kullanıcıya bulut aktarımının beklediği bildirilir.
• Service Worker önbellek adı v94 olarak güncellendi.

ÖNEMLİ SINIRLAMA
----------------
Bu sürüm, bulut başarı bildiriminin eksik stok/kasa/müşteri yazmasını gizlemesini
önler. Firebase'deki ayrı düğümlere yapılan yazmaları tek atomik işleme dönüştürmez;
çoklu cihazda eşzamanlı satış için sunucu tarafı işlem mimarisi ayrıca gerekir.
Canlı Firebase verisi değiştirilmemiştir.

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
2) Arşiv içindeki hizlisatis klasöründe bulunan uygulama dosyalarını barındırma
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


TEKNİK DÜZELTME PAKETİ (v90)
------------------------------
• IndexedDB yazma kuyruğunda, farklı bir anahtarın başarılı yazılması artık önceki
  anahtardaki kayıt hatasını temizlemez. Hata, yalnızca aynı anahtar yeniden başarıyla
  yazıldığında temizlenir. Hata anahtarı tanılama durumunda ayrıca gösterilir.
• Service Worker önbellek adı v90 olarak yükseltildi. Yeni sürüm etkinleştiğinde
  eski hizli-pos-offline-* önbellekleri temizlenir.
• Firebase ve diğer canlı API istekleri önbelleğe alınmaz; mevcut çevrimdışı uygulama
  kabuğu davranışı korunur.
• Bu paket kaynak kodu üzerinde sınırlı iki düzeltme içerir. Canlı Firebase, satış,
  stok ve çoklu cihaz senaryoları gerçek işletme ortamında ayrıca test edilmelidir.


9. v91 GÜVENLİ ÖDEME KONTROLLERİ
--------------------------------
• Aynı cihazda ödeme tamamlanmadan ikinci ödeme çağrısı engellenir.
• Sepet miktarı ve ürün fiyatları ödeme öncesi doğrulanır.
• Beklenmeyen ödeme hatasında kullanıcıya satış geçmişini kontrol etmesi gerektiği bildirilir.
• Service Worker önbellek sürümü v91 olarak güncellenmiştir.

Not: Bu sürüm, birden fazla cihazda aynı ürün stoğuna eşzamanlı satışların
uzak sunucu tarafında atomik olarak rezerve edilmesini henüz sağlamaz. Bu konu,
mevcut Firebase veri şeması ve stok politikası doğrulanarak ayrı bir aşamada
tasarlanmalı ve gerçek iki cihazla test edilmelidir.
\n\nV92 DEGISIKLIK NOTU\n- Ürün listesi Firebase eşitlemesinde alan bazlı üç yönlü birleştirme eklendi.\n- Aynı ürünün iki cihazda eşzamanlı stok çıkışlarında outStock değişimi ortak tabana göre delta olarak birleştirilir.\n- stockHistory kayıtları hareket kimliğine göre tekilleştirilir ve son 30 kayıt korunur.\n- Firebase transaction yeniden denendiğinde aynı hareket kimliği mevcutsa stok deltası ikinci kez uygulanmaz.\n- Mevcut Firebase veri yolu ve kayıt formatı değiştirilmedi; canlı veritabanına otomatik taşıma yapılmaz.\n

YENİ SÜRÜM v97 – ÇOKLU CİHAZ ÇEVRİMDIŞI STOK BİRLEŞTİRME İYİLEŞTİRMESİ
--------------------------------------------------------------------------
• Her yeni satışa bağlı stok işlem işareti; miktar, işlem türü, zaman ve cihaz
  kimliği/adı bilgilerini taşır. Eski sayısal zaman damgalı kayıtlar okunmaya devam eder.
• Aynı ortak tabandan gelen birden fazla çevrimdışı satışın bir kısmı Firebase'e
  daha önce ulaşmışsa, yalnızca henüz uygulanmamış satış miktarları stoğa eklenir.
• Farklı cihazların aynı ürüne eşzamanlı stok çıkışları, ürün kaydı transaction
  birleştirmesinde ayrı işlem kimlikleriyle korunur.
• Stok miktarı eksiye düştüğünde stok panelinde açık miktarı ve bilinen cihaz adları
  gösterilir. Satış kayıtları otomatik silinmez veya engellenmez.
• Service Worker önbelleği v97 olarak yenilendi.

ÖNEMLİ SINIRLAMA
----------------
Bu sürüm, ürün stok sayacındaki kısmi tekrar uygulama ve eşzamanlı stok birleştirme
problemini iyileştirir. Satış, stok, kasa ve müşteri kayıtları hâlâ ayrı Firebase
düğümleridir; hepsi tek atomik işlem değildir. İnternet kesintisi sırasında iki
cihazda satış yapılması ve sonradan senkronizasyon gerçek cihazlarda ayrıca
test edilmelidir. Çevrimdışı cihazlarda stok yetersizliği oluşabilir; satışlar
korunur ve açık miktarı gösterilir. Canlı Firebase verisi değiştirilmemiştir.


V99 NOTU
- Satış işlem günlüğü, yalnızca günlüğün buluta yazılması nedeniyle artık silinmez.
- Zorunlu satış/stok/kasa/müşteri senkronizasyonu doğrulanmamış kayıtlar cihazda korunur.
- Bu değişiklik veri kaybı riskini azaltır; eksik kayıtların otomatik onarımı için sonraki aşamada bulut doğrulaması gerekir.
