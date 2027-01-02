# VESPER kullanım rehberi

## Windows’a kurulum

1. [Windows x64 sürümünü aç](https://github.com/bashscrpth1/VESPER/releases/tag/v1.2.7). **Assets** bölümünden `VESPER-v1.2.7-Windows-x64.exe` dosyasını indir.
2. VESPER açıksa kapat. Yükleyiciyi çalıştır ve Türkçe kurulum adımlarını izle. Bu ön sürüm dijital olarak imzalanmadı.
3. Başlat menüsünden veya masaüstünden **VESPER**’i aç. Arayüz için [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) gerekir.

## İlk karakterin

İlk açılışta karakter listesi boştur. Kendi karakterini oluşturabilir veya **Karakter aktar** ile başlayabilirsin. VESPER oyun hesabına bağlanmaz. Yaptığın değişiklikler yalnızca uygulamadaki profile kaydedilir.

Elinde bir `.build` dosyası, Path of Building 2 XML dosyası veya ham paylaşım kodu varsa içeriği önizle. Mevcut bir profili güncelliyorsan önce karakter adını kontrol et. Yalnızca aktarmak istediğin değişiklikleri seçip onayla.

## İlk beceriden Atlas’a

**Oyun → Sıradaki 3 adım → Başlangıçtan Atlas’a yol haritası** bölümünü aç. Seviyeni kaydet, sık kullandığın beceriyi ekle ve ekipmanını aktar. **Ödül bölgesini aç** ile sıradaki kampanya hedefine git. Ödülleri oyunda aldıkça işaretle. Atlas’a ulaştığında **Atlas planını aç** ile haritalarını planla.

## Oyun ekranlarından bilgi aktarma

**Karakterim → Karakter aktar** bölümünde hangi bilgilerin eksik olduğunu görebilirsin.

| Ekran | Nasıl kullanılır? |
| --- | --- |
| **G · Beceriler** | Görseli incele. Beceri seviyesini, destek simgelerini ve yuva sırasını kontrol et. Benzer simgeler arasında doğru desteği elle seç. |
| **C · Karakter** | Aynı karakterin aynı koşullardaki sekmelerinden en fazla altı PNG veya JPEG seç. Görseldeki yazılar bilgisayarında okunur. Çelişen değerleri oyundan doğrula. Yalnızca doğruladığın alanları kabul et. |
| **P · Pasif ağacı** | Ağacı build dosyasından aktar. Kaynak ve sürüm eşleştiğinde eklenen ve çıkarılan seçimleri silah setine göre incele. |
| **I · Ekipman** | **Eşya aktar → Ctrl+C ile aktarımı başlat** seçeneğini aç. Oyunda her eşyanın üzerine gelip `Ctrl+C` tuşlarına bas. **Durdur ve önizle** ile yuvaları kontrol et, ardından **Önizlenen grubu kaydet** seçeneğini kullan. |

Elle girdiğin toplamlar ekipman bonuslarını zaten içeriyorsa bonusları yeniden ekleme. Bilmediğin değeri boş bırak. Sıfır, ölçülmüş bir değer olarak kaydedilir.

## Oyun üstü panel

1. Oyunu pencereli veya kenarlıksız pencere moduna al. VESPER ile oyunu aynı ekranda tut ve VESPER’i simge durumuna küçültme.
2. **Oyun yardımcısı → Katmanı başlat** ile paneli aç. Varsayılan `Alt+V` kısayolu paneli gizler ve gösterir. **Mini** ve **Genişlet** ile görünümü değiştir.
3. **Harita → Büyüt** ile eski keşfi ortada aç. **Kapat** ile panele dön. **Rehber** bölümünde bölge bilgisine, **Piyasa** bölümünde yüklenmiş güncel kurlara bak.

Panelin konumunu ve yazı boyutunu **Oyun paneli görünümü** bölümünden ayarlayıp **Kaydet ve uygula** ile etkinleştirebilirsin.

## Ekipman ve Waystone kontrolü

1. **Karşılaştır → Ekipman durumu** bölümünde **Eşyaları süz** listesinden bir özellik seç. Örneğin ateş direnci seçildiğinde yalnızca bu özelliğin okunduğu parçalar görünür. **Kontrol gerekenler** seçeneği ile eksik gereksinimleri ve tam okunamayan eşyaları incele.
2. Oyun paneli açıkken aday eşyanın üzerinde `Ctrl+C` kullan. Direnç açığın 14 puandan 6 puana iniyorsa kartta açığın yaklaşık %57’sinin kapandığını görebilirsin. Bu oran tek bir direnç hedefi içindir. Eski veya eksik verilerle oran hesaplanmaz.
3. Haritayı açmadan önce Waystone’u kopyala. VESPER tanıdığı element hasarı ve direnç cezalarını kayıtlı savunma değerlerinle karşılaştırır. İlgili dirençlerden en büyük açığı önce gösterir. Uyarı çıkmasa bile taşın tüm özelliklerini oyunda kontrol et.

Piyasa eşleşmesi bulunamadığında eşya fiyatı bilinmiyor olarak kalır. Nadir eşyalara otomatik satış fiyatı verilmez.

## Oyun yardımcısı ve fiyat kartları

- **Harita** sekmesi kayıtlı keşif yoksa bölge takibi açıkken oturum süresini, ziyaret sayısını ve varsa önceki bölgeyi gösterir.
- **Rehber** sekmesi kampanya kaydında işaretlenmeyen ödülleri listeler. Bunlar oyunda kontrol etmen gereken hedeflerdir.
- **Piyasa** sekmesi katmanı açınca seçili lig için kurları yükler. Piyasayı kapattıysan bu ayar korunur. Bağlantı sorunu veya eksik lig bilgisi panelde belirtilir.
- **Ctrl+C** ile ekipman kopyaladığında kartın üstünde ayrı bir fiyat kutusu görürsün. Tutar altın renkte, kaynak ve varsa ilan sayısı altta görünür. Uygun nadir eşya ilanlarında en düşük, medyan ve en yüksek tutar gösterilir. Eksikse emsal sayısı veya nedeni belirtilir. Yeni ilan eklediğinde açık kart güncellenir.

Nadir eşya tahmini için **Piyasa → Nadir ekipman** bölümüne aynı ligden en az beş uygun, aynı birimde fiyatlı ilan ekle. Tarayıcıdaki arama sonuçları otomatik aktarılmaz. Desteklenen diğer eşyalarda fiyat sorgusu kategori ve ligle yapılır. Kopyaladığın eşya metni fiyat sağlayıcısına gönderilmez.

## Piyasada ara

1. Envanterde bir ekipman seç, karakterinin ekipman ayrıntılarını aç veya oyunda Ctrl+C ile ekipman kartını getir. **Piyasada ara** düğmesine bas. Katmandan başlatırsan filtreler VESPER ana penceresinde açılır.
2. Ligi ve işaretli özellikleri kontrol et. Özellik filtresi varsa başlangıç eşiği %80. %70, %90 veya birebir değer seçebilirsin. Örneğin %38 soğuk direnci %80 eşikle en az %31 olarak aranır. İstemediğin özelliklerin işaretini kaldır.
3. **PoE 2’de aç** ile varsayılan tarayıcına geç. Başka bir tarayıcıda oturum açtıysan **Bağlantıyı kopyala** ile oraya yapıştır. Giriş gerekirse yalnız resmî sitede yap.

Arama 28 ekipman kategorisini ve 12 özellik türünü destekler. Yalnız desteklenen açık özellikler aranır. Birebir seçimi yalnız işaretli değerleri sabitler. Eşsiz eşyalarda ad ve taban katalogla eşleşiyorsa ikisi de İngilizce olarak aramaya eklenir. Örneğin Ruh Mantosu için ekranda **Soul Mantle · Sacrificial Mantle** görünür. Eşleşme yoksa uyarı çıkar ve arama o kategorideki eşsiz eşyalarla sınırlanır. Diğer eşyalarda uygun özellik yoksa kategori araması yapılır.

VESPER oturum çerezi veya şifre almaz. İlan sonuçları tarayıcıda kalır. Otomatik fiyat tahmini için fiyat notlu emsalleri Piyasa ekranına aktarabilirsin.

## Fiyat ve destek önerileri

### Eşsiz eşyalar için fiyat kaynağı

Piyasa açıkken Ctrl+C kartında ve envanterde poe.ninja verisi kullanılır. Örneğin Soul Mantle için Sacrificial Mantle ile Runemastered Sacrificial Mantle ayrı değerlendirilir. Gösterilen tutar bir piyasa tahminidir. Özellik değerlerine, yuvalara ve rünlere özel fiyat verilmez.

Aynı ligden fiyat notlu ilanlar eklediğinde aynı ad, taban ve bozulma durumuna sahip en az beş güncel emsal tek bir para biriminde kalırsa ilan medyanı öncelik kazanır. Yetersizse mevcut poe.ninja fiyatına dönülür.

### Satıcının istediği tutar

Kopyalanan metnin sonundaki desteklenen `~b/o` veya `~price` notu **İlan fiyatı** olarak gösterilir. Bu tutar satıcının isteğidir. Nadir ekipmanda beş uygun emsal yoksa satıcının tutarı piyasa tahmini yerine kullanılmaz. Kopyalama tek başına ilan havuzuna kayıt eklemez. Otomatik toplama için aşağıdaki seçeneği açabilirsin.

### Nadir ve eşsiz ekipman için ilan tahmini

1. **Piyasa → Nadir ekipman ve eşsizler · benzer ilanlar** bölümünde karakterinin ligine ait PC ilanlarını fiyat notlarıyla yapıştır. Örneğin eşya metninin son satırı `Note: ~price 10 exalted` olabilir. **Fiyatlı ilanları ekle** düğmesini kullan.
2. İstersen 10 dakikalık toplama seçeneğini aç. Oyun katmanına Ctrl+C ile gelen fiyat notlu ilanlar havuza eklenir. Lig ve platformu oyuncu doğrular.
3. Ekipman listesinden hedef seç veya oyun katmanında eşyayı tekrar kopyala. Yeterli emsal varsa envanter, ekipman ve yeni katman kartında tahmin görünür.

VESPER canlı ticaret sitesini taramaz. Havuz oturuma özeldir. Nadir ekipman için aynı sınıf, taban, eşya seviyesi, gereksinimler ve ek özellikler aranır. En az iki özellik gerekir. Sayısal özellikler ±%20 içinde olmalıdır. Bazı ek özellikler yalnız birebir aynı metinle eşleşir. Desteklenmeyen satırlar veya yetersiz emsal nedeniyle fiyat hesaplanamayabilir. Tekrarlar, hedefin kendisi, bir saatten eski kayıtlar ve uç fiyatlar elenir. Aynı birimde en az beş uygun ilanın medyanı gösterilir. Bu değer gerçekleşmiş satış tutarı değildir.

### G ekranında destek simgeleri

Beceri adlarıyla yuvaları birlikte, mümkünse özgün çözünürlükte yapıştır. Rapid Casting, Unleash, Controlled Destruction, Chaos Mastery ve Brutality aileleri için çevrimdışı öneriler var. Daha fazla aday için Piyasa ekranında PoE2DB simgelerini etkinleştirip G incelemesinde **Destek simgelerini yükle** düğmesini kullan. Görüntü cihazında işlenir. Küçük veya benzer simgeler karışabilir. Kademeyi doğrulayıp seçtiklerini kaydet.

## Envanter ve oturum

- **Piyasa** bölümünde ligini seç. Türkçe veya İngilizce adla ara. Desteklenen türlerin fiyatları depo kartlarına yansır.
- **Ctrl+Z** ve **Ctrl+Shift+Z** ile envanter değişikliklerini geri alabilir veya yineleyebilirsin. Depo geçmişindeki son tamamlanmış oturumu Farm ekranında inceleyip aktarabilirsin. Fiyatlı artışlar satılmamış olarak eklenir.

- **Envanter** bölümünde yığınları say, olası tekrarları kontrol et ve gerekirse sonuçları TXT veya CSV olarak dışa aktar. Piyasa toplamı yalnızca fiyatı bilinen kalemleri kapsar.
- Bölge takibi için **Oyun yardımcısı** bölümünden oyunun `Client.txt` günlüğünü seç. **Süreleri yenile** ile son beş ziyareti ve oturum süresini gör. Süreye beklemeler dahildir. Aynı bölgeyi yeniden ziyaret etmek bir haritayı tamamladığın anlamına gelmez.
- Grup oyununda seviye kaydı başka bir oyuncuya ait olabilir. Bir kayıtla eşleştirmeden önce adı doğrula. Takibi durdurduğunda oturumdaki ziyaret geçmişi temizlenir.

## Yedekleme ve arkadaşlarla paylaşım

**Dosyalar ve kurtarma** bölümünden kişisel yedeğini al. Özellikle bilgisayar değiştirmeden veya eski yedeğe dönmeden önce güncel bir kopya sakla. Tarayıcı ve Windows sürümlerinin kayıtları ayrıdır.

**Kişisel yedeğin tüm profillerini ve notlarını içerir, şifrelenmez.** Arkadaşına yalnız paylaşmak istediğin dizilimi, ekipmanı veya filtreyi gönder. Bir yedeği geri yüklemek mevcut kayıtların tamamını değiştirebilir. Onaylamadan önce önizlemeyi kontrol et.

[Sürüm notları](CHANGELOG.md) · [Ana sayfa](README.md)

## Harita hafızası ve PoB2

- Oyun → Harita hafızası bölümünde keşfettiğin haritayı Win+Shift+S ile kes, Ctrl+V ile yapıştır ve kaydet. Otomatik gösterim, günlük takibi ve katman açıkken aynı bölgeye dönünce Harita bölümünde eski görüntü açılır. Yeni harita düzeni farklı olabilir.
- Karakter aktarımında güvendiğin PoB2 kodunu veya XML dosyasını seçerek dizilimin hasarını yerel motorla hesaplayabilirsin.
- Eşya karşılaştırması, Waystone uyarıları ve koşu kronometresi güncellendi.

## Envanteri temizleme

Envanterde tek kayıt, seçili kayıtlar, filtre sonuçları veya bir sekmenin tamamı silinebilir. VESPER silmeden önce kayıt ve adet özetini gösterir. Esc işlemi iptal eder. Oyundaki eşyalar etkilenmez. Tek kayıt için kartın ayrıntısından **Kaydı sil** seçeneğini kullan. **Tüm eşleşmeleri sil** filtreye uyan bütün sayfaları kapsar. **Sekmeyi temizle** için aramayı ve kategori filtresini kaldırıp tek sekme seç.

## Uygulamayı güncelleme

**Preview 6 ve daha eski sürümlerden geçiş** için VESPER’ı kapatıp bu sayfadaki EXE’yi bir kez elle kur. Önceki sürümlerdeki Güncelle düğmesi GitHub’a bağlanmaz.

Preview 7’den itibaren **Güncelle** düğmesi GitHub’daki Windows sürümlerini ön sürümler dahil kontrol eder. GitHub hesabı veya GitHub CLI gerekmez. Açık taslaklarını kaydet ya da iptal et. Yeni sürüm varsa kurulu ve yeni sürümü inceleyip **İndir ve kurulumu başlat** seçeneğini onayla. Uygulama dosya boyutunu ve SHA-256 değerini doğrular, kurulum sihirbazını açıp kapanır. Son adımda VESPER’ı yeniden açabilirsin.

Windows x64 kurucusu dijital olarak imzalanmadı.

## Envanter ve ekonomi

- Envanterde filtrele ve **Eşleşenleri seç** ile tüm sayfaları seç. Ctrl+A, Shift ile aralık ve fareyle çerçeve de kullanılabilir. Seçtiklerini taşı, kilitle, sabitle veya favoriye ekle.
- İstiflerde + ve − ile birer, Shift ile onar değiştir. Sayıya çift tıklayarak toplamı düzenle. Birden fazla sekmedeki toplamı değiştirmek için önce sekme seç.
- **Ctrl+C ile say** ekranında ekleme, çıkarma veya bir sekmeyi yeniden sayma işlemini önizle. Yeniden sayımda eksik bırakılan kayıtlar kaldırılabilir. Onaydan önce farkları kontrol et. Son envanter işlemi oturum içinde geri alınabilir.
- **Bugün, karşılaştırma ve farm** bölümünde iki kaydı karşılaştır. Farmı başlat, depo hareketlerini kaydet ve bitir. Giriş, çıkış ve saatlik net tahmin yalnızca VESPER’a kaydettiğin hareketlere dayanır. Fiyatı bilinmeyenler değer hesabına katılmaz.
- Son 60 geçmiş kaydı, son farm oturumu, kilitler ve sabitlemeler bu cihazda tutulur. VESPER oyundaki depoyu otomatik taramaz.
