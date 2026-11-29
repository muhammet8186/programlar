HIZLI SATIS - SATIS YONETIMI / IPTAL ISARETLEME

Bu paket, onceki "Ayar Sifirlama ve 5 Yedek" surumunun uzerine satis yonetimi ekler.

YENI OZELLIKLER
- Ayarlar ekranindaki "Satislari Sil" butonu "Satis Yonetimi" olarak degistirildi.
- Satislar artik toplu temizleme ile kalici olarak silinmaz; iptal edilmis olarak isaretlenir.
- Kapsam secenekleri: listeden secilen satislar, belirli bir gun, tarih araligi, aktif donemdeki tum satislar.
- Islem secenekleri: iptal et ve iptali geri al.
- Toplu islemden once etkilenecek satis adedi ve toplam tutar on izlemesi gosterilir.
- Yonetici sifresi istenir; islem nedeni kaydedilir.
- Her satis kaydinda iptal/geri alma zamani, kullanicisi, nedeni ve durum gecmisi tutulur.
- Satis gecmisi ekraninda aktif/iptal filtreleri ve durum rozeti bulunur.
- Iptal edilen satislar satis raporlarina ve mutfak siparis kuyruguna dahil edilmez.
- Iptal edilen kayitlar satis gecmisinde saklanir; iptal geri alinabilir.

ONEMLI MUHASEBE / STOK NOTU
Bu ozellik satis kaydini silmez ve yalnizca durumunu degistirir. Stok, kasa hareketleri, cari borc/alacak ve alisveris karti bakiyesi otomatik degistirilmez. Gercek urun iadesi veya para iadesi varsa ilgili stok/kasa/cari duzeltmesi ayri islem olarak yapilmalidir. Bu nedenle iptal isaretleme, finansal iade islemi yerine gecmez.

KAPSAM
- Islem aktif donemin satisGecmisi kayitlarina uygulanir.
- "Listeden secilen satislar" secenegi satislar ekraninda o anda gorunen sayfadaki isaretli fisleri kullanir.
- Tum satislar secenegi yalnizca aktif donemi kapsar; diger donemlere dokunmaz.
- Satis verileri Firebase/yerel kayit mekanizmasi olan durumuKaydet() uzerinden kaydedilir. Canli Firebase baglantisi ve coklu cihaz testi bu paket olusturulurken yapilmamistir.

ONERILEN TEST
1. Once yerel ve Firebase yedegi alin.
2. Test doneminde bir satis olusturun.
3. Satis Yonetimi > Listeden secilen satislar > Iptal et ile iptal edin.
4. Satis gecmisinde "Iptal Edilenler" filtresinde gorundugunu kontrol edin.
5. Raporlarda ve mutfak kuyrugunda yer almadigini kontrol edin.
6. Iptali geri alip rapora geri dondugunu dogrulayin.
7. Gercek kasa/stok verisi olan uretim doneminde denemeden once test verisi kullanin.


KASA HAREKETLERI SAYFALAMA DUZELTMESI
- Kasa hareketleri tablosunun altina gorunur sayfalama cubugu eklendi.
- Varsayilan olarak sayfa basina 50 hareket gosterilir; 100 ve 250 secenekleri vardir.
- Onceki/Sonraki dugmeleri ve sayfa bilgisi eklenmistir.
- Arama, hareket turu ve tarih filtreleri tum kayitlara uygulanir; filtre degisince ilk sayfaya donulur.
- Sayfalama yalnizca ekranda cizilen satirlari sinirlar; kasa kayitlarini, toplamlari veya Firebase verisini silmez/degistirmez.
- Service worker onbellek surumu v36 olarak guncellendi.


FIS TASARIM MERKEZI - GELISTIRME
- Fis Tasarim Merkezi'nde kurumsal baslik hizasi, firma basligi boyutu, genel toplam boyutu, logo gosterimi ve fis alt mesaji ayarlari eklendi.
- Bu ayarlar normal satis fisine ve toplu fis ciktilarina uygulanir.
- Canli onizleme firma adini ve kayitli logoyu kullanir.
- Yeni kurulum ve varsayilan kagit genisligi 80 mm olarak ayarlandi. Daha once acikca 58/80 mm secen kullanicinin kayitli tercihi korunur.
- Mutfak fisinin tasarimi bu ilk asamada degistirilmemistir.
- Yazdirma ciktisi gercek yazicida test edilmelidir; tarayici/yazici surucusu kagit boyutu davranisini etkileyebilir.


FIS TASARIM MERKEZI - 2. ASAMA
- Fis alanlari tasarim ekraninda surukle-birak ile siralanabilir.
- Mobil cihazlar icin yukari/asagi tasima dugmeleri de eklendi.
- Alan sirasi normal satis fisinin yazdirma yerlesimine uygulanir; toplu fis ciktilarindaki mevcut alan siralama destegi korunur.
- Canli onizleme alan siralamasini da takip eder.
- Tasarimlar isim verilerek cihaza kaydedilebilir; secilen tasarim uygulanabilir, kopyalanabilir ve silinebilir.
- En fazla 30 kayitli tasarim saklanir.
- Kayitli tasarimlar tarayici/cihaz yerel depolamasinda tutulur; Firebase'e otomatik aktarilmaz.
- Tasarim sablonunu uygulamak onizlemeye alir; kalici program ayari olmasi icin "Tasarimi Kaydet" dugmesine basmak gerekir.
- Service worker onbellek surumu v38 olarak guncellendi.

ONERILEN FIS TASARIM TESTI
1. Once mevcut program dosyalarini ve yerel/Firebase yedeklerini alin.
2. Fis Tasarim Merkezi'ni acin; alan sirasini degistirip canli onizlemeyi kontrol edin.
3. Tasarimi kaydedin ve pencereyi kapatip tekrar acin; siralamanin korundugunu kontrol edin.
4. Yeni tasarim kaydedin, kopyalayin, kopyayi uygulayin ve silin.
5. Test satisi olusturup normal fis ve toplu fis onizlemesini/yazdirma ciktisini kontrol edin.
6. Termal yazicida 58 mm ve 80 mm kagit icin ayri test yapin.


FIS TASARIM MERKEZI - 3. ASAMA: URUN SATIRLARI
- Urun adi hizasi (sol/orta/sag) ayarlanabilir.
- Miktar ve fiyat blogunun hizasi (sol/orta/sag) ayarlanabilir.
- Uzun urun adlari icin normal satir kirma, gerekirse kelimeyi bolme veya tek satirda uc nokta ile gosterme secenekleri eklendi.
- Bu ayarlar normal satis fisinde ve coklu fis ciktilarinda uygulanir.
- Tasarim onizlemesi urun satiri ayarlarini aninda gosterir.
- Urun satiri ayarlari her fis profili (normal, coklu, toplu) icin ayri saklanir.
- Service worker onbellek surumu v39 olarak guncellendi.

TEST
1. Fis Tasarim Merkezi > Tasarim sekmesini acin.
2. Normal satis fisi, coklu fis ve toplu fis profillerini ayri ayri secin.
3. Urun adi hizasini ve miktar/fiyat hizasini degistirip canli onizlemeyi kontrol edin.
4. Uzun urun adi icin uc metin sarma secenegini de deneyin.
5. Test satisi ile normal ve coklu fis ciktilarini kontrol edin.
6. 58 mm ve 80 mm yazdirma onizlemesinde satir tasmasi olup olmadigini kontrol edin.


DÖRDÜNCÜ AŞAMA – QR VE BARKOD TASARIMI
- Fiş Tasarım Merkezi > Tasarım bölümüne QR boyutu (24/28/32/35 mm) ve hizalama (sol/orta/sağ) eklendi.
- QR başlığı ve açıklaması düzenlenebilir hale getirildi.
- Satış numarası için isteğe bağlı CODE128 barkod gösterimi ve hizalama seçeneği eklendi. Barkod ürün barkodu değil, ilgili satış/fiş numarasıdır.
- Ayarlar normal, çoklu ve toplu fiş profillerinde ayrı saklanır; kayıtlı şablonlara da dahil edilir.
- QR kodunun fişte çıkması için genel ayarlardaki “Satış takip QR kodunu fişte göster” seçeneği açık olmalıdır. Barkod tek başına da gösterilebilir mi diye ayrıca kontrol edilmelidir; Barkod, QR kapalı olsa da bağımsız olarak yazdırılabilir.
- Service worker önbelleği v40 olarak güncellendi.
- Manuel test: Her fiş profilinde QR boyutu/hizası/açıklaması, barkod açık-kapalı, şablon kaydet-uygula ve yazdırma çıktısı kontrol edilmelidir. Gerçek yazıcı/Firebase testi yapılmamıştır.

FİŞ TASARIM MERKEZİ – 5. AŞAMA
- Firma logosunun fişteki genişliği 20–40 mm aralığında ayarlanabilir.
- Firma logosu sola, ortaya veya sağa hizalanabilir.
- Fiş alt mesajının hizası ve yazı boyutu (8–12 px) ayarlanabilir.
- Teşekkür mesajının altına ikinci bir bilgi satırı eklenebilir (ör. web sitesi, sosyal medya veya kısa kampanya metni).
- Bu ayarlar normal, çoklu ve toplu fiş profillerinde ayrı saklanır ve kayıtlı tasarım şablonlarına dahil edilir.
- Canlı önizleme logo ve alt bilgi ayarlarını gösterir.
- Service worker önbellek sürümü v41 olarak güncellendi.

Kontrol notu: JavaScript sözdizimi, yinelenen statik HTML kimlikleri ve ZIP bütünlüğü kontrol edilmelidir. Gerçek termal yazıcı çıktısı ve tarayıcı/Firebase çalışma testi ayrıca yapılmalıdır.


6. AŞAMA - İNDİRİM SATIRI TASARIMI
- Fişteki indirim satırının başlığı özelleştirilebilir.
- İndirim satırı sola, ortaya veya sağa hizalanabilir.
- İndirim yazı boyutu 9-14 px aralığında ayarlanabilir.
- İndirim tutarı sıfır olduğunda satır isteğe bağlı gizlenebilir.
- Ayarlar normal, çoklu ve toplu fiş profillerine ayrı ayrı kaydedilir ve kayıtlı tasarım şablonlarına dahildir.
- Bu özellik yalnızca fiş görünümünü değiştirir; satış tutarlarına ve indirim hesaplamasına müdahale etmez.
- Kaynak kodda KDV oranı/tutarı için bir satış veri alanı bulunmadığından bu aşamada KDV hesaplanmaz veya tahmini KDV yazdırılmaz. KDV desteği, önce ürün ve satış veri modeline doğru KDV alanları eklendikten sonra ayrı bir aşamada yapılmalıdır.
- Önbellek sürümü v42 olarak güncellendi.

7. AŞAMA – KDV DÂHİL FİYAT VE SATIŞ FİŞİ KDV ÖZETİ
- Ürün kartına KDV oranı alanı eklendi: %0, %1, %10, %20.
- Satış fiyatı KDV dâhil son müşteri fiyatı olarak kalır; sepet toplamı ve tahsilat tutarı değişmez.
- Satış sırasında ürünün KDV oranı satış satırına kopyalanır. Sonradan ürün kartında oran değiştirilse de eski satışın KDV özeti korunur.
- Sepet indirimi ürün satırlarının brüt tutarına oransal dağıtılarak KDV matrahı ve KDV tutarı hesaplanır.
- Normal satış fişinde KDV hariç matrah ve oran bazında KDV tutarı gösterilir. Eski satış kayıtlarında KDV bilgisi yoksa geriye dönük varsayımsal KDV satırı gösterilmez.
- Ürün kâr önizlemesi, KDV dâhil satış fiyatından KDV ayrıştırılarak hesaplanır.
- Satış düzenleme işleminde KDV özeti yeniden hesaplanır; mevcut ürün satırlarının kayıtlı KDV oranı korunur.
- Önbellek sürümü v43 olarak güncellendi.
- Not: Bu geliştirme satış fiyatını veya tahsilat tutarını değiştirmez. Vergi uygulamasında kullanılacak oranı ürün bazında işletme/muhasebe sorumlusu doğru seçmelidir. KDV oranları mevzuat ve ürün sınıfına göre doğrulanmalıdır.

8. AŞAMA – TERMAL YAZICI İNCE AYARLARI
- 58 mm ve 80 mm kâğıt genişliği seçimi mevcut ayarı korunarak devam eder.
- Fiş baskısı için 1–4 mm iç kenar boşluğu seçenekleri eklendi.
- Baskı yazı ölçeği %90, %100, %110 ve %120 olarak ayarlanabilir.
- Satır aralığı 1.2, 1.4, 1.6 ve 1.8 seçenekleriyle ayarlanabilir.
- Yazdırma görünümü ayarları sistem ayarlarına kaydedilir ve sonraki kullanımda yüklenir.
- Ayarlar yalnızca fiş baskı görünümünü etkiler; satış, stok, fiyat ve KDV hesaplarını değiştirmez.
- Ayarlara, açık satış fişi üzerinden tarayıcı yazdırma önizlemesini açan bir kısayol eklendi.
- Service worker önbellek sürümü v44 olarak güncellendi.

Manuel kontrol: 58 mm ve 80 mm yazıcı profillerinde ayrı ayrı deneme fişi açın; iç kenar boşluğu, yazı ölçeği ve satır aralığını değiştirip yazdırma önizlemesinde kontrol edin. Gerçek termal yazıcı çıktısı bu paket hazırlanırken test edilmemiştir.


9. AŞAMA - FİŞ TASARIMI JSON YEDEKLEME / AKTARMA
- Kayıtlı tasarımlar bölümüne JSON dışa aktarma ve içe aktarma eklendi.
- Dışa aktarma kayıtlı şablonları ve açık fiş profilinin mevcut ayarlarını dosyaya alır.
- İçe aktarma mevcut tasarımları silmez; yeni kimliklerle ekler. En fazla 30 tasarım saklanır.
- JSON biçimi ve tasarım alanları doğrulanır; 2 MB üzerindeki dosyalar reddedilir.
- Bu dosya yalnızca fiş tasarım ayarlarını içerir; satış, stok, müşteri veya Firebase verilerini içermez.
- Önbellek sürümü v45.
- Gerçek cihazda JSON dışa/içe aktarma testi yapılmalıdır.


10. AŞAMA - FİŞ TASARIMLARI FIREBASE SENKRONİZASYONU
- Fiş Tasarım Merkezi'ne manuel Firebase'e gönder / Firebase'den al kontrolleri eklendi.
- Veriler mevcut Firebase kökünün altındaki ayarlar/fisTasarimlari/{kullaniciAdi} yolunda saklanır.
- İndirme mevcut yerel şablonları silmez; yinelenen tasarımları ayıklar ve 30 kayıt sınırına uyar.
- Yükleme/indirme için mevcut Firebase bağlantısı ve Realtime Database Rules izinleri gerekir.
- Uygulamada Firebase Authentication olmadığı için kullanıcı adı yolu güvenlik sınırı değildir; aynı veritabanına erişebilen istemciler veriyi okuyabilir/değiştirebilir. Rules ile erişim sınırlandırılmadan hassas veride kullanmayın.
- Senkronizasyon otomatik değil, kullanıcı tarafından elle başlatılır.
- Önbellek sürümü v46 olarak güncellendi.
- Gerçek Firebase Rules ve çoklu cihaz testi yapılmalıdır.


EK GÜNCELLEME - ÜRÜN KARTINDA MANUEL KDV ORANI
- Ürün ekleme/düzenleme formundaki KDV seçimi serbest sayısal giriş alanına dönüştürüldü.
- KDV oranı %0-%100 aralığında ve en fazla 2 ondalık basamakla girilebilir (ör. 20, 10.5, 8.5).
- KDV dahil satış fiyatı ve KDV matrahı hesaplama yöntemi korunmuştur.
- Eski ürünlerin KDV oranları korunur; kayıtlı oranlar açılışta forma yüklenir.
- Önbellek sürümü v47 olarak güncellendi.
- Gerçek cihaz ve Firebase veri testi yapılmalıdır.


ÇEVRİMDIŞI / FIREBASE DURUM GÖSTERGESİ (v48)
- Üst menüde Firebase ve bağlantı durumu gösterilir.
- Firebase bilgileri yoksa “Firebase ayarlı değil”, Firebase yedeklemesi kapalıysa “Yerel mod” görünür.
- İnternet yoksa “Çevrimdışı”; Firebase sunucusuna erişilemiyorsa bağlantı hatası gösterilir.
- Yerel bekleyen aktarım kuyruğundaki veri grubu sayısı durum göstergesinde gösterilir.
- Bağlantı kurulduğunda ve ilk bulut okuması başarılı olup bekleyen kuyruk boşaldığında “Senkronize edildi” görünür.
- Gösterge gerçek Firebase bağlantı bilgisini Realtime Database .info/connected üzerinden izler.

TEMA VE ARAYÜZ KİŞİSELLEŞTİRME GÜNCELLEMESİ (v49)
- Mevcut 20 hazır tema korunmuştur.
- Görsel Tema Tercihi alanına özel vurgu rengi, genel yazı boyutu, köşe tasarımı ve kart gölgesi seçenekleri eklenmiştir.
- Canlı önizleme, seçimler değiştikçe güncellenir.
- Tercihler cihazın yerel sistem ayarlarında saklanır; tema kişiselleştirmesi Firebase ortak ayar senkronizasyonunu tetiklemez.
- Fiş tasarımı ve fiş yazdırma görünümü bu arayüz tercihlerinden bağımsız bırakılmıştır.
- Service Worker önbellek sürümü v49 olarak güncellenmiştir.
- Sözdizimi kontrolü: 18 inline script bloğu kontrol edildi; JavaScript hatası ve yinelenen HTML kimliği bulunmadı.
- Gerçek cihaz ve tüm ekranlarda görsel regresyon testi yapılmamıştır.


Sürüm 62 notu: Çevrimdışı girişte dönem seçimi yerel depolamaya yazılır; Firebase dönem yazımı ve canlı dinleyiciler çevrimdışı oturumda başlatılmaz. Kimlik doğrulaması başarılı olduktan sonra sekme hazırlığında hata oluşsa bile giriş paneli kapatılır ve satış arayüzü yeniden çizilir.
