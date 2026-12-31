# VESPER · Path of Exile 2 yardımcısı

Karakterini içe aktar, ekipman değişikliklerini karşılaştır ve oyun üstü panelden hasar tahminlerini takip et. VESPER Türkçe ve İngilizce çalışır. Karakterlerin ve notların kendi bilgisayarında kalır.

**[Windows x64 yükleyicisini indir](https://github.com/bashscrpth1/VESPER/releases/download/v0.2.0-preview.7/VESPER-Setup-0.2.0-preview.7-x64.exe)** · [Kullanım rehberi](KULLANIM.md) · [Sürüm notları](CHANGELOG.md)

## İlk kurulum

1. Windows x64 için **0.2.0-preview.7** sürümünü indir. Bu ön sürüm dijital olarak imzalanmadı. Dosyanın SHA-256 değerini [sürüm sayfasında](https://github.com/bashscrpth1/VESPER/releases/tag/v0.2.0-preview.7) bulabilirsin.
2. VESPER açıksa kapat. Kurulum dosyasını çalıştır ve Türkçe adımları izle. Arayüz için [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) gerekir.
3. Başlat menüsünden **VESPER**’i aç. İlk karakterini oluştur veya **Karakter aktar** ile bir build dosyası seç.

## Güncelleme

**Preview 6 ve daha eski sürümlerden geçiş** için VESPER’ı kapatıp bu sayfadaki EXE’yi bir kez elle kur. Önceki sürümlerdeki Güncelle düğmesi GitHub’a bağlanmaz.

Preview 7’den itibaren **Güncelle** düğmesi GitHub’daki Windows sürümlerini ön sürümler dahil kontrol eder. GitHub hesabı veya GitHub CLI gerekmez. Açık taslaklarını kaydet ya da iptal et. Yeni sürüm varsa kurulu ve yeni sürümü inceleyip **İndir ve kurulumu başlat** seçeneğini onayla. Uygulama dosya boyutunu ve SHA-256 değerini doğrular, kurulum sihirbazını açıp kapanır. Son adımda VESPER’ı yeniden açabilirsin.

## Nereden başlamalı?

- **Yeni karakterle** Oyun → Sıradaki 3 adım bölümündeki **Başlangıçtan Atlas’a yol haritası** üzerinden ilk becerini, ekipmanını ve sıradaki kampanya ödülünü takip et.
- **Atlas’a ulaştıysan** Karşılaştır → **Ekipman durumu** bölümünden hangi parçanın hangi direnci sağladığını gör. Yeni bir eşyayı kopyalayarak direnç açığını ne kadar kapatacağını, bir Waystone kopyalayarak karakterine göre öncelikli riskleri incele.

## Karakterini güncelle

**Karakterim → Karakter aktar** ekranında kayıtlı bilgilerini ve eksik alanları görebilirsin. Bir `.build` dosyası, Path of Building 2 XML dosyası veya ham paylaşım kodu kullanabilirsin. Değişiklikleri kaydetmeden önce hedef karakteri kontrol et.

![Karakter Aktarım Merkezi’nde beceri, karakter değerleri, pasif ağacı ve ekipman kartları](docs/images/transfer-center.png)

| Oyun ekranı | VESPER’de yapabileceklerin |
| --- | --- |
| **G · Beceriler** | Destek yuvalarını incele ve benzer simgeler arasından doğru desteği seç. |
| **C · Karakter** | Aynı karakterin en fazla altı ekran görüntüsünü tek taslakta birleştir. |
| **P · Pasif ağacı** | Uyumlu build kayıtlarında eklenen ve çıkarılan seçimleri silah setine göre karşılaştır. |
| **I · Ekipman** | Eşyaları Ctrl+C ile topla, önerilen yuvaları kontrol et ve mevcut ekipmanla karşılaştır. |

### İki görüntüde farklı değerler varsa

Örnekte can değeri bir görselde **661**, diğerinde **725** olarak okundu. VESPER alanı boş bıraktı. Enerji kalkanı ve mana değerlerini ayrı ayrı kabul edebilirsin.

![İki örnek ekran görüntüsünden okunan değerlerin onay tablosu](docs/images/stat-batch.png)

## Oyun sırasında

- **Oyun yardımcısı** bölümünden katmanı başlat. **Alt+V** ile göster veya gizle. **Mini** ile küçült, **Genişlet** ile sekmelere dön.
- **Hasar** sekmesinde bir tahmini sabitle. Farkı yorumlarken beceri ve koşulların aynı olduğundan emin ol.
- **Envanter** ekranında yığınları say, tekrarları kontrol et ve listeyi TXT veya CSV olarak dışa aktar.

Kişisel yedeğinde tüm profiller ve notlar bulunur. Arkadaşlarınla yalnızca paylaşmak istediğin dizilimi, ekipmanı veya filtreyi dışa aktar.

[Üçüncü taraf lisansları](Lisanslar/) · VESPER bağımsız bir oyuncu aracıdır.

## Harita hafızası ve PoB2

- Oyun → Harita hafızası bölümünde keşfettiğin haritayı Win+Shift+S ile kes, Ctrl+V ile yapıştır ve kaydet. Otomatik gösterim, günlük takibi ve katman açıkken aynı bölgeye dönünce Özet bölümünde eski görüntü açılır. Yeni harita düzeni farklı olabilir.
- Karakter aktarımında güvendiğin PoB2 kodunu veya XML dosyasını seçerek dizilimin hasarını yerel motorla hesaplayabilirsin.
- Eşya karşılaştırması, Waystone uyarıları ve koşu kronometresi güncellendi.
