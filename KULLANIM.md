# VESPER kullanım rehberi

## Windows’a kurulum

1. [Windows x64 sürümünü aç](https://github.com/bashscrpth1/VESPER/releases/tag/v0.2.0-preview.1). **Assets** bölümünden `VESPER-Setup-0.2.0-preview.1-x64.exe` dosyasını indir.
2. VESPER açıksa kapat. Yükleyiciyi çalıştır ve Türkçe kurulum adımlarını izle. Bu ön sürüm dijital olarak imzalanmadı.
3. Başlat menüsünden veya masaüstünden **VESPER**’i aç. Arayüz için [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) gerekir.

## İlk karakterin

İlk açılışta karakter listesi boştur. Kendi karakterini oluşturabilir veya **Karakter aktar** ile başlayabilirsin. VESPER oyun hesabına bağlanmaz. Yaptığın değişiklikler yalnızca uygulamadaki profile kaydedilir.

Elinde bir `.build` dosyası, Path of Building 2 XML dosyası veya ham paylaşım kodu varsa içeriği önizle. Mevcut bir profili güncelliyorsan önce karakter adını kontrol et. Yalnızca aktarmak istediğin değişiklikleri seçip onayla.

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
3. **Hasar → Referansı sabitle** ile mevcut tahmini sakla. Ekipman değişikliğinden sonra aynı beceri ve koşullar seçiliyken sayısal ve yüzdesel farkı kontrol et. Yeni bir karşılaştırmaya başlamadan önce referansı kaldır.

Panelin konumunu ve yazı boyutunu **Oyun paneli görünümü** bölümünden ayarlayıp **Kaydet ve uygula** ile etkinleştirebilirsin.

## Envanter ve oturum

- **Envanter** bölümünde yığınları say, olası tekrarları kontrol et ve gerekirse sonuçları TXT veya CSV olarak dışa aktar. Piyasa toplamı yalnızca fiyatı bilinen kalemleri kapsar.
- Bölge takibi için **Oyun yardımcısı** bölümünden oyunun `Client.txt` günlüğünü seç. **Süreleri yenile** ile son beş ziyareti ve oturum süresini gör. Süreye beklemeler dahildir. Aynı bölgeyi yeniden ziyaret etmek bir haritayı tamamladığın anlamına gelmez.
- Grup oyununda seviye kaydı başka bir oyuncuya ait olabilir. Bir kayıtla eşleştirmeden önce adı doğrula. Takibi durdurduğunda oturumdaki ziyaret geçmişi temizlenir.

## Yedekleme ve arkadaşlarla paylaşım

**Dosyalar ve kurtarma** bölümünden kişisel yedeğini al. Özellikle bilgisayar değiştirmeden veya eski yedeğe dönmeden önce güncel bir kopya sakla. Tarayıcı ve Windows sürümlerinin kayıtları ayrıdır.

**Kişisel yedeğin tüm profillerini ve notlarını içerir, şifrelenmez.** Arkadaşına yalnız paylaşmak istediğin dizilimi, ekipmanı veya filtreyi gönder. Bir yedeği geri yüklemek mevcut kayıtların tamamını değiştirebilir. Onaylamadan önce önizlemeyi kontrol et.

[Sürüm notları](CHANGELOG.md) · [Ana sayfa](README.md)
