HIZLI SATIS - MUTFAK BOLUM AYARLARI GUNCELLEMESI

Bu paket, mevcut Firebase senkronizasyon duzeltmesini ve mutfak ekranini korur.
Bildirim sesi secimi, ses onizleme ve ses dosyasi yukleme kontrolleri ana mutfak ekranindan kaldirilarak "Bolum ayarlari" penceresine tasinmistir.

YAPILANLAR:
- Bildirim sesi secimi artik Bolum ayarlari penceresindedir.
- Ses onizleme dugmesi Bolum ayarlari penceresindedir.
- Ses dosyasi yukleme alani Bolum ayarlari penceresindedir.
- Mutfak ana ekranindaki ayri ses ayarlari paneli kaldirilmistir.
- Bolum bazli ses ac/kapat ve otomatik fis tercihleri mevcut davranisiyla korunmustur.
- Bolum ayarlari acildiginda kayitli ses tercihi ve yuklenen dosya adi alana yuklenir.
- Yuklenen ses dosyasi mevcut uygulama davranisiyla bu tarayicinin yerel depolamasinda saklanir; otomatik olarak diger cihazlara aktarilmaz. Dosya boyutu siniri 650 KB'dir.
- Firebase veri yukleme akisinda daha once acik kalan dis try blogu icin hata yakalama eklendi; beklenmeyen yukleme hatasi konsola acik sekilde yazilir.
- Service Worker onbellegi v17 olarak yukseltildi.

KURULUM:
1. Mevcut GitHub projesinin yedegini alin.
2. ZIP icindeki dosyalari dogrudan /programlar/hizlisat/ klasorune yukleyin.
3. index.html, sw.js, manifest.webmanifest ve app-icon-192.png dosyalarini guncelleyin.
4. GitHub Pages dagitiminin tamamlanmasini bekleyin.
5. Chrome'da Ctrl+Shift+R yapin. Gerekirse DevTools > Application > Service Workers bolumunden eski Service Worker'i kaldirip sayfayi yenileyin.

TEST:
- Mutfak ekraninda artik ses secimi/yukleme paneli gorunmemeli.
- Bolum ayarlari dugmesine basildiginda bildirim sesi secimi, Dinle ve Ses dosyasi yukle kontrolleri gorunmeli.
- Ses secimi degistirilip pencere kapatildiktan sonra tekrar acildiginda secim korunmali.
- Ses dosyasi yuklendikten sonra yuklenen dosyanin adi gorunmeli ve Dinle ile onizlenebilmelidir.
- Yeni ayarlar gercek cihaz ve tarayicida denenmelidir. ZIP kontrolu ve JavaScript sozdizimi testi, Firebase canli baglantisini veya sesin tum cihazlarda calismasini tek basina garanti etmez.


SATIS BILDIRIMI GUNCELLEMESI (v18):
- Yerel kayit basariliysa satis bildirimi artik normal yesil bilgilendirme olarak gosterilir.
- Firebase satis gecmisi ve kasa hareketi dogrulanmadiysa bildirimde 'Bulut aktarimi bekliyor' yazilir.
- Firebase dogrulamasi basariliysa 'Bulut kaydi dogrulandi' yazilir.
- Firebase yedekleme kapali/yapilandirilmamis ise 'Cihaza kaydedildi' yazilir.
- Yerel kayit dogrulanamazsa kritik kirmizi uyari korunur.
- Bekleyen Firebase aktarim kuyrugu ve ayarlardaki senkronizasyon ayrintilari kaldirilmamistir.


OFFLINE PERIOD CACHE UPDATE (v19)
- Period list and selected period are cached in both legacy and fallback localStorage keys.
- Existing period list is preserved when Firebase is unavailable.
- A device must connect online at least once to download the full period list; unseen cloud periods cannot be discovered offline.


PERFORMANS CALISMASI - ASAMA 1 (v20)
- HizliSatisDB IndexedDB semasi v1'den v2'ye yukseltildi.
- Mevcut appState deposu korunur; hicbir eski kayit silinmez.
- products, sales, customers, cashMovements, periods, users, categories, cashAccounts, openAdisyon ve syncQueue depolari olusturulur.
- Ilk veritabani yukseltmesinde mevcut appState JSON dizileri ilgili yeni depolara kopyalanir.
- Urun barkodu/adi/kategori; satis tarihi/donem/satis kimligi; musteri adi/telefon gibi alanlar icin indeksler eklenir.
- ONEMLI: Bu asama guvenli sema ve veri kopyalama temelidir. Mevcut uygulamanin okuma/yazma kaynagi halen appState uyumluluk katmanidir. Yeni depolar henuz canli sorgularin kaynagi degildir; bu nedenle bu asama tek basina performans artis garantisi vermez. Sonraki asamada sayfali sorgular ve kontrollu cift-yazma/uzlastirma eklenecektir.
- Service Worker onbellegi v20 yapildi.
- Gecis eski appState ve localStorage kayitlarini silmez.

PERFORMANS CALISMASI - ASAMA 2 (v21)
- Satis gecmisi tablosu artik ekranda ayni anda en fazla 50 satir olusturur.
- Onceki/Sonraki sayfalama kontrolleri eklendi; gorunen kayit araligi ve filtrelenmis toplam gosterilir.
- Fis no/tur/kasiyer aramasi ve kasiyer filtresi korunur; filtre degisince ilk sayfaya donulur.
- Excel disa aktarma ve satis detay/iptal/yazdirma akislarinin mevcut tum kayitlari kullanmasi korunur.
- ONEMLI: Bu asama DOM/render optimizasyonudur. Mevcut satis verisi halen appState dizisinden okunur ve filtrelenir; IndexedDB'den gercek sayfali sorguya gecis henuz yapilmamistir. Bu nedenle bellek kullanimi ve filtreleme maliyeti tamamen ortadan kalkmaz.
- Service Worker onbellegi v21 yapildi.


ASAMA 3 - URUN YONETIMI VE ARAMA OPTIMIZASYONU
- Urun yonetim tablosu artik ayni anda en fazla 100 satir cizer.
- Onceki/Sonraki sayfalama eklendi; arama ve stok filtresi degistiginde sayfa 1'e doner.
- Etiket secimi sayfalar arasinda korunur; toplu etiket yazdirma secimleri mevcut secim listesi uzerinden calismaya devam eder.
- Urun kar hesaplamasinda satis satirlarinin ana urun kaydini bulmak icin her satirda tum urun listesini taramak yerine Map kullanilir.
- Service Worker onbellek surumu v22 yapildi; yeni dosyalarin istemcilere ulasmasi icin.
SINIRLAMA:
- Arama ve stok filtresi halen urun listesini bellekte tarar; bu asama veritabani tarafinda indeksli arama degildir.
- Satis ekranindaki urun kartlari bu asamada sanallastirilmadi; urun sayisi cok yuksekse asil sonraki optimizasyon bu ekrandadir.
- Satis gecmisi/karlilik hesaplamasi halen bellekteki satis verisini tarar; IndexedDB tabanli sorgu ve cache sonraki asamada ele alinmalidir.


PERFORMANS CALISMASI - ASAMA 4 (v23)
- Firebase senkronizasyonunda son dogrulanmis baseline ile yerel veri ayniysa gereksiz transaction atlanir.
- Degisiklik olmayan veri gruplari icin gereksiz Firebase geri-okuma/dogrulama istegi de yapilmaz.
- Karsilastirmada nesne alanlari sirali imzaya donusturulur; JSON nesne anahtarlarinin sirasi yalanci degisiklik olusturmaz.
- Gercek degisiklik varsa mevcut transaction tabanli birlestirme, silme/degistirme kurallari ve Firebase geri-okuma dogrulamasi korunur.
- Firebase veri yolu ve mevcut dizi veri formati degistirilmedi. Yeni kayit-duzeyi Firebase semasina gecis yapilmadi; boylece eski surumlerle uyumluluk korunur.
- Service Worker onbellegi v23 yapildi.
SINIRLAMA:
- Degisen bir kayit yazilirken ilgili veri grubunun Firebase yolu halen transaction ile islenir; bu asama tam kayit-bazli senkronizasyon degildir.
- Canli Firebase projesi/gercek cihaz baglantisi bu ortamda test edilemez. Dagitimdan sonra iki cihazda urun, satis ve kasa hareketi ekleme/guncelleme/silme senaryolari denenmelidir.


PERFORMANS CALISMASI - ASAMA 5 (IndexedDB v3 / SW v24)
- IndexedDB products deposuna barcodeNormalized indeksi eklendi.
- Uygulama acilisinda pos_products_v4 verisinden urun arama indeksi yeniden kurulur.
- pos_products_v4 her guncellendiginde ayni yazma kuyrugunda products indeksi de yenilenir.
- Barkod okutma/Enter aramasinda once IndexedDB index.get() kullanilir; hata veya sonuc yoksa mevcut urunler dizisine geri donulur.
- Ana veri kaynagi halen appState/pos_products_v4'tur. Bu degisiklik urun listesini RAM'den kaldirmaz; barkodla tekil urun bulmayi indeksli hale getirir.
- Firebase veri yolu, satis kaydi ve sepet davranisi degistirilmedi.
SINIRLAMALAR VE TEST:
- Bu asama barkod aramasini indeksler; genel metin aramasi ve kategoriye gore satis ekrani sanal listelemesi henuz yapilmadi.
- IndexedDB v2'den v3'e yukseltilirken var olan urun deposuna indeks eklenir; eski appState kaydi korunur.
- Canli Firebase ve fiziksel barkod okuyucu bu ortamda test edilmedi. Dagitimdan sonra barkodla urun ekleme, yeni urun ekleme, urun duzenleme ve sayfa yenileme test edilmeli.


PERFORMANS CALISMASI - ASAMA 6 (IndexedDB v4)
- sales deposu artik yalnizca ilk kurulum kopyasi degildir: pos_sales_v4 ana kaydi her yazildiginda indeks deposu ayni yazma kuyrugunda fark bazli guncellenir; degismeyen satislar yeniden yazilmaz.
- Uygulama acilisinda satis indeksi appState icindeki pos_sales_v4 kaynagindan tekrar kurulur.
- Yeni satislar eklenir, degisen satislar guncellenir ve silinen satislar indeksten kaldirilir. periodId indeksi uzerinden getSalesPageByPeriod(periodId, offset, limit) API'si eklendi. Cursor kullanir; yalnizca istenen sayfanin satirlarini dondurur ve toplam kayit sayisini count ile alir.
- Eski satis dizisi ve mevcut ekran akisina dokunulmadi; bu asamada yeni sorgu API'si ekranda devreye alinmadi. Boylece donem kimligi/alan semasi uygulama verileriyle dogrulanmadan mevcut satis gecmisi riske atilmadi.
- Eski kayitlar silinmez; IDB v4 yukseltmesinde mevcut sales deposu ve indeksleri korunur, eksik indeksler eklenir.
- Service Worker onbellegi v25 yapildi.
TEST SINIRI:
- Canli tarayici, IndexedDB veri tabani ve Firebase ortami bu ortamda calistirilamadi. Kurulum sonrasi uygulama acilisinda satis indeksi otomatik yeniden olusturulur.
- getSalesPageByPeriod kullanimi icin satis nesnelerinde periodId/donemId/period alanlarindan biri bulunmalidir. Alan yoksa bos anahtar atanir ve donem sorgusu o kayitlari eslestirmez.


PERFORMANS CALISMASI - ASAMA 7 (IndexedDB v5)
- Sales deposuna periodId+timestamp, periodId+kasiyer, periodId+type ve periodId+saleId bilesik indeksleri eklendi.
- Satis kayitlari indekse aktarilirken kasiyer, tur ve zaman alanlari normalize ediliyor.
- getSalesPageByPeriod(periodId, offset, limit, filters) API'si donem bazli ters kronolojik cursor ile sayfali veri dondurebiliyor.
- Kasiyer ve metin filtreleri API tarafinda uygulanabiliyor; filtreli toplam sayisi tam hesaplanir.
- Ana veri kaynagi appState/pos_sales_v4 olarak korundu.
- Mevcut satis gecmisi ekrani bu asamada henuz yeni API'ye baglanmadi. Bu, siradaki guvenli gecis adimidir.
- Service Worker onbellegi v26 yapildi.
SINIRLAMA / TEST:
- Tarih alaninin parse edilemedigi eski kayitlar timestamp=0 ile indekslenir; bu kayitlar indeksin en sonunda gorunur. Gercek veride tarih formatlari test edilmeden ekrana baglanmamali.
- Canli Firebase ve gercek cihaz testleri yapilmadi.


PERFORMANS CALISMASI - ASAMA 8 (IndexedDB v6)
- products deposuna nameNormalized ve categoryNormalized alanlari eklendi ve indekslendi.
- Urun indeksi kaynaktaki pos_products_v4 JSON verisinden yeniden kurulurken ad/kategori normalizasyonu da uretilir.
- hizliSatisDB.searchProducts(query, options) API'si eklendi: barkod tam eslesmesi, urun adi onek aramasi veya options.category=true ile kategori onek aramasi.
- Mevcut arayuzdeki "icerir" arama davranisi degistirilmedi; API guvenli gecis icin hazirlandi, henuz urun yonetim tablosuna baglanmadi.
- Ana appState, Firebase veri formati ve mevcut urun listeleme akisi korunmustur.
- Service Worker onbellegi v27 yapildi.
SINIRLAMA / TEST: Canli tarayici ve Firebase testi yapilmadi. IndexedDB arama API'si uygulama arayuzune baglanmadigi icin kullanici arama davranisinda bu asamada dogrudan hizlanma beklenmemelidir. Sonraki asamada arayuz baglantisi ve eski "icerir" arama semantigi guvenli sekilde ele alinmalidir.


PERFORMANS CALISMASI - ASAMA 9 (v28)
- Satis ekrani urun kartlari ilk acilista 120 kayitla sinirli cizilir.
- Kullanici urun listesini kaydirdikca veya "Daha fazla urun yukle" dugmesine bastikca sonraki 120 urun DOM'a eklenir.
- Kart HTML'i tek bir yardimci fonksiyonda toplandi; sepete ekleme, stok uyarisi, fiyat ve surukle-birak yetki kontrolleri korunur.
- Kategori degistiginde liste bastan olusturulur; ayni kategoride yeniden cizimde mevcut kaydirma konumu korunur.
- Bu yontem tam sanal listeleme degil, kademeli DOM olusturmadir. Uzun kaydirma oturumunda tum urunler yine DOM'a eklenebilir; fakat ilk yukleme ve ilk render maliyeti azalir.
- Service Worker onbellegi v28 yapildi.
TEST SINIRI:
- JavaScript sozdizimi ve paket butunlugu kontrol edilmelidir. Gercek cihazda dokunmatik surukle-birak, kategori degisimi ve 5.000 urun performansi ayrica denenmelidir.

PERFORMANS CALISMASI - ASAMA 10 / SON KONTROL (v29)

Bu paket, onceki 9 asamanin kodunu korur. Yeni bir veri semasi veya Firebase yazma protokolu degisikligi yapmaz.
Service Worker onbellegi v29 olarak guncellendi.

OTOMATIK STATIK KONTROLLER:
- HTML icindeki JavaScript bloklari Node.js --check ile denetlendi.
- IndexedDB acilis surumu, urun arama API'si, satis sayfalama API'si, kademeli urun cizimi ve Firebase yazma fonksiyonlarinin pakette bulundugu dogrulandi.
- ZIP arsiv butunlugu denetlendi.
- Bu kontroller canli tarayici, Firebase, yazici veya fiziksel barkod okuyucu testi degildir.

DAGITIM ONCESI:
1. Mevcut calisan surumun ve Firebase verilerinin yedegini alin.
2. ZIP icerigini GitHub'daki programlar/hizlisat/ klasorune yukleyin.
3. GitHub Pages dagitimini bekleyin; uygulamayi tamamen kapatip yeniden acin.
4. Tarayici gelistirici konsolunda IndexedDB baslangic hatasi olmadigini kontrol edin.

MANUEL KABUL TESTLERI:
A. URUN / STOK
- 5.000 urunlu test kopyasinda urun ekle, duzenle, sil.
- Barkod okut; ayni barkoddan iki urun olmadigini dogrula.
- Urun adi ve kategori filtrelerini dene.
- 120'lik ilk yuklemeyi, kaydirarak ve "Daha fazla urun yukle" ile devam etmeyi dene.
- Stok kritik/tukendi uyarilarini ve sepete eklemeyi kontrol et.

B. SATIS / KASA
- Nakit, kart ve bolunmus odeme ile test satisi yap.
- Satis gecmisinde tarih, donem, kasiyer ve fis aramasini kontrol et.
- Iade/iptal, kasa giris-cikis ve donem kapatma islemlerini kontrol et.
- 30.000 kayitli test verisinde ilk sayfa, sonraki sayfa ve filtre toplamlarini karsilastir.

C. FIREBASE / CEVRIMDISI
- Iki cihazda ayni hesaba girip urun ve satis senkronizasyonunu kontrol et.
- Interneti kes; satis yap; interneti geri getir; kaydin tek kez aktarildigini dogrula.
- Bir cihazda urun duzenlerken digerinde degisiklik yap; cakisma davranisini incele.
- Firebase Console'da kayitlarin beklenen yol ve degerlerde oldugunu dogrula.

D. YEREL KALICILIK / GERİ DONUS
- Uygulamayi kapatip ac; urun, satis, kasa ve donem verilerinin korundugunu dogrula.
- IndexedDB kapali/engelli veya depolama alani dolu senaryosunda hata bildiriminin gorundugunu kontrol et.
- Eski tarayici verisi ve yeni surum arasinda acilis/migration testi yap.

ONEMLI SINIRLAR:
- 5.000/30.000 kayitli canli performans testi bu ortamda yapilmadi.
- Firebase gercek proje, iki cihaz, yazici ve barkod okuyucu baglantisi test edilmedi.
- Bu nedenle bu paket "statik kontrol + manuel kabul testi plani" olarak degerlendirilmeli; tum senaryolarin basarili oldugu iddia edilmemelidir.


FIREBASE TEMIZLEME DUZELTMESI
- Sorun: Firebase kok dugumu silinince mutfak ayarlari onValue dinleyicisi bos snapshot aliyor ve ilk snapshot bos oldugunda yerel mutfak tercihlerini yeniden Firebase'e yazabiliyordu.
- Duzeltme: Bulut kokunu silmeden once mutfak ayarlari dinleyicisi durdurulur ve silme boyunca geri-yazma korumasi etkinlestirilir.
- Silme tamamlandiktan sonra Firebase kokunun artik bulunmadigi dbGet ile kontrol edilir (API mevcutsa).
- Silme basarisiz olursa koruma kaldirilir ve mutfak ayar dinleyicisi tekrar baslatilir.
- Yerel form temizleme davranisi korunur; cihazdaki urun/satis/kasa verileri bu islemde silinmez.
- Service Worker onbellegi v30 yapildi.
TEST SINIRI:
- Statik kod kontrolu yapilmistir. Canli Firebase projesinde gercek silme testi bu ortamda yapilmamistir.

INDEXEDDB TAM YEDEKLEME / BASKA BILGISAYARA AKTARIM (v31)
- Ayarlar > Yerel Yedekleme & Geri Yukleme bolumune ayri "IndexedDB Yedegi Indir" ve "IndexedDB Yedegini Geri Yukle" kontrolleri eklendi.
- Yeni yedek; HizliSatisDB veritabanindaki appState, products, sales, customers, cashMovements, periods, users, categories, cashAccounts, openAdisyon ve syncQueue depolarini JSON dosyasina aktarir.
- appState ana veri kaynagi ve indeks depolari birlikte yedeklenir. Boylece urun/satis/musteri/kasa/donem/acik adisyon ve pos_* yerel ayarlari bilgisayarlar arasinda tasinabilir.
- Kullanici hesaplari/parolalari guvenlik nedeniyle yedek dosyasina eklenmez. Geri yuklemede hedef bilgisayardaki mevcut kullanici hesaplari korunur.
- Geri yukleme veritabaninin sema surumu ve depo adlarini dogrular; uyumsuz dosyayi uygulamaz. Geri yukleme mevcut hedef cihaz verilerinin uzerine yazar ve islem oncesi acik onay ister.
- syncQueue de yedeklenir. Yedek eski cihazda bekleyen Firebase islemleri iceriyorsa hedef cihaz internete baglandiginda bu kuyruk tekrar islenebilir; ayni Firebase projesine aktarimdan once esitleme durumunu kontrol edin.
- Firebase bulut verileri bu dosyanin icine dahil edilmez; Firebase ayarlari ve bulut senkronizasyonu uygulamanin mevcut kurallarina tabidir.

BASKA BILGISAYARA AKTARIM ADIMLARI
1. Kaynak bilgisayarda uygulamayi acin, Ayarlar > Yerel Yedekleme bolumune girin.
2. "IndexedDB Yedegi Indir" dugmesine basin ve JSON dosyasini kaydedin.
3. JSON dosyasini hedef bilgisayara kopyalayin. Hedefte ayni uygulama surumunu acin.
4. Hedefte once bos/kurulum durumunu kontrol edin ve gerekirse hedef bilgisayarin mevcut verilerini de yedekleyin.
5. "IndexedDB Yedegini Geri Yukle" ile dosyayi secin ve onaylayin. Islem bitince sayfa yenilenir.
6. Urun, satis, cari, kasa, donem ve mutfak ayarlarini kontrol edin. Firebase aciksa senkronizasyon durumunu da kontrol edin.

TEST SINIRI
- Bu paket icin JavaScript sozdizimi, HTML ID benzersizligi ve ZIP butunlugu kontrolleri yapildi.
- Gercek iki bilgisayar arasinda tarayici IndexedDB aktarimi, canli Firebase senkronizasyonu, yazici/barkod okuyucu ve tum is akislari burada canli olarak test edilmedi. Ilk aktarimi once test/ikincil cihazda deneyin ve kaynak cihazdaki orijinal yedegi silmeyin.
