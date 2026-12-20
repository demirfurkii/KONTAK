# KONTAK / İstanbul

**Oyun tasarımı ve Codex çalışma dosyası · 0.5 · 20 Aralık 2026**

Proje sahibi Furkan Demir. Aşama tasarım. Oyun ve sunucu henüz geliştirilmedi. Bu dosya uygulamaya geçişte tekrar kullanılabilir.

## Furkan için ilk mesaj

Codex'te bu dosyanın bulunduğu klasörü aç. Aşağıdaki tek mesajla başla.

> KONTAK.md içinde “Çalışma düzeni” ve “G00 / Hazırlık raporu” bölümlerini oku. Yalnız G00’ı uygula. Kurulum yapma, kod yazma, hizmet açma. Hazır olanları ve tek sonraki adımı kısa Türkçeyle anlat.

Sonraki oturumlarda şu mesajı kullanabilirsin.

> Varsa ILERLEME.md içindeki son özeti oku. KONTAK.md içinden “Çalışma düzeni” ve ilgili görevle başla. Son testten devam et. Sonucu ve varsa denemem gereken tek şeyi kısa Türkçeyle yaz.

## Sürüm 0.5 / Projelerde token kullanımı

Geliştirme sırasında Graphify ile ilgili kodu bul, Caveman ile sonucu kısa Türkçeyle aktar. KONTAK için yalnız bu projenin dizinini kullan. Bağlantıyı çalışmaya başlarken doğrula. Bu durum G00’ı veya yerel çalışmayı engellemez. Gerçek token tasarrufu ölçülmedi.

## İstanbul saati, hava ve mekânlar

Bir dakika gerçek hayatta ne kadar sürüyorsa oyunda da o kadar sürer. Bütün oyuncular İstanbul’un tarihini ve saatini görür. Sunucu, Bayrampaşa’nın güncel hava verisini takip eder. Yağış başlayınca silecekler çalışır ve yeni yolcu talebi artabilir. Erken prototipte tek bölge için ortak veri kullanılır. Ölçüm gecikebilir.

Forum İstanbul’un bulunduğu çevrede görünen ad “Kocatepe · AVM önü” olacak. Yol ağını koruyup kendi girişimizi ve tabelamızı tasarlayacağız. PDF’de 8 ve 9. sayfalar gerçek zaman ile havayı, 12 ve 13. sayfalar mekân haklarını ve gönderilmemiş izin metnini içerir.

## Açık dünya kararı

Oyunda hikâye görevleri yok. Oyuncu bir yolculuğu kabul edip tamamlayabilir, teklifleri ceza almadan pas geçebilir veya telsizi kapatıp arkadaşlarıyla gezebilir. Otogar, Kocatepe ve ileride açılacak iskeleler yolcu talebi üreten yerlerdir. Hangi sırayla ziyaret edileceği oyuncuya aittir. Bu belgede G00-G08 başlıkları geliştiricinin iş sırasını belirtir. Oyun içinde görev listesi olarak gösterilmez.

## Bayrampaşa ve görsel yön

İlk prototip Bayrampaşa'da geçer. Görsel hedef ilk KONTAK çizimindeki gün batımı, özgün sarı taksi, serin gölgeler ve sinematik ışık. PDF kapağı Bayrampaşa uyarlamasını, 14. sayfa ilk çizimi gösterir. Bu çizimler görsel rehberdir. Gerçek cadde doğrulaması ve cihazda ölçüm ayrıca yapılır.

Önerilen deneme alanı Altıntepsi'deki Büyük İstanbul Otogarı çevresidir. Kocatepe'de Paşa Caddesi yönünde uzatma önerisi vardır. Taksinin girebildiği yol, alım noktası ve mesafe henüz doğrulanmadı. Oyuncunun kişisel konumu kullanılmaz.

Ücretli sunucu seçeneği açık. Gecikme, erişilebilirlik, veri güvenliği ve bakım kolaylığı maliyetle birlikte değerlendirilecek. Fiyat tavanı belirlenmedi. Bu tercih bir ödeme talimatı değildir.

## Geçerli kararlar

- B / Görüntü. Mobil için optimize edilmiş gerçekçi 3D. Araç içi ve takip kamerası.
- C / Sürüş. Arcade. Hızlı tepki, kolay fren, yön yardımı, otomatik vites.
- C / Online. Herkesin paylaştığı tek mantıksal İstanbul. Hesap, durak, hak sahipliği ve ekonomi kalıcı. Oyuncu telefonuna bağlı bir dünya kurulmayacak.
- B / Karakter. Araçtan inme ilk oynanabilir sürümden sonra. İlk yürünebilir alan durak veya garaj.
- Oyunun asıl hedefi gerçek İstanbul yol ağını 1:1 ölçekte iOS ve Android'e taşımak. Bayrampaşa’daki ilk alan deneme için sınırlı tutulacak. Tam kent, sabit 60 FPS, sıfır hata ve belli bir oyuncu kapasitesi doğrulanmış sonuçlar değil.
- Önceki özel oda, oyuncu tarafından barındırılan oturum, çevrimdışı kariyer ve gerçekçi fizik önerilerinin yerini bu kararlar alır. Çevrimdışı pist yalnız geliştirme amacıyla çalışır, kalıcı ödül üretmez.
- Bayrampaşa içindeki deneme sınırı, teknik araçlar, giderler, tutarlar, süreler ve test eşikleri çalışma önerileridir. Gerçek test verisiyle revize et. Yeni ücretli işlem başlatmadan maliyeti, amacı ve daha ucuz seçeneği bildir.

## Saat ve hava için uygulama kuralları

1. **İstanbul saati.** Sunucu güvenilir UTC saatini güncel IANA `Europe/Istanbul` kuralıyla yerel tarihe çevirir [19]. Zaman ölçeği 1:1. Bir gerçek gün oyunda da bir gün. Telefonun konumunu, saatini veya saat dilimini kullanma. Bağlantı kurulunca, uygulama öne gelince ve her 60 saniyede ağ gecikmesini hesaba katarak sunucuyla hizala. Arada sürekli artan bir sayaç kullan. Ücret süreleri ve bağlantı zaman aşımını duvar saatinden bağımsız tut.
2. **Gün ışığı.** Sunucu Bayrampaşa haritasında doğrulanan sabit koordinatla, İstanbul’un o günkü tarihi için günde bir kez `astronomy.json` çağırır. Yerel doğuş ve batış saatlerini doğru tarih ve saat dilimiyle UTC anlarına çevir [21]. Gece yarısında ertesi günü yükle. Şafak ve alacakaranlık renklerini kademeli değiştir. Güneş verisi alınamazsa konum ve tarihle yerel astronomi hesabı yap ve yaklaşık olarak işaretle. Gün batımı çizimi daimi bir renk filtresi değildir.
3. **Havanın kaynağı.** İlk aday WeatherAPI.com. Bir sunucu işlemi, bölge başına 5 dakikada bir HTTPS üzerinden `current.json` sorgular [20]. Oyun koordinatını kullan. Oyuncunun IP adresini veya GPS konumunu sağlayıcıya gönderme. Tüm sunucular aynı sonucu paylaşsın. Anahtarı yalnız sunucu tarafındaki gizli ayarlarda tut. İstek adresini anahtarla birlikte günlüğe yazma. Yeni hesap açılmadı. Anahtar yoksa geliştirmede açıkça etiketli örnek veri kullan ve canlı bağlantıyı eksik bildir.
4. **Aynı sokakta aynı hava.** Otogar ve Kocatepe ilk denemede tek bölge. Kaynak zamanı olarak `current.last_updated_epoch` kullan. Sorgu zamanını ayrı kaydet. `condition.code`, yağış miktarı, bulutluluk ve görüş verilerini kontrol et. Hava türünü kaynak kodundan al. Sıcaklık tek başına kar göstergesi olmasın. Bilinmeyen kodları ve bozuk değerleri güncel hava gibi sunma. Daha eski veya ileri tarihli ölçümü reddet. Aynı zaman damgasıyla gelen tekrar, ölçüm yaşını sıfırlamasın [24].
5. **Ağ ve cihaz.** Sunucu bölge, artan sürüm, ölçüm zamanı, geçiş başlangıcı, başlangıç ve hedef hava, görüş, ıslaklık ve süreyi paylaşır. Geçişi 45 saniyeye yay. Geç katılan oyuncuya geçişin mevcut anını ve kalan süreyi ver. Yağış kesilince ıslaklığı 8 dakikada azalt. Yeni ölçüm önceki geçişi yarıda keserse o andaki değerden devam et. Az damla, basit cam efekti ve düşük maliyetli yansıma kullan. Görüş mesafesi ve yol tutuşu cihaz kalitesiyle değişmesin. İlk sürümde yağmur, sürüş fiziğini değiştirmez.
6. **Gecikme ve kesinti.** Son ölçüm saatini hava panelinde göster. Ölçüm yaşı 30 dakikayı geçince “Gecikmeli” yaz. 60 dakikayı geçince veya geçerli veri hiç yoksa “Hava verisi alınamıyor” göster. Yeni yağış etkisini durdur, havayı kademeli olarak nötrleştir ve yeni yolcu talebini normal düzeye getir. Saat ilerlesin, ücret ve kabul edilmiş sefer değişmesin. Zaman aşımında telefonlardan tekrar sorgulama. Sunucu sonraki planlı aralıkta tekrar denesin. Kota sınırında sağlayıcının bekleme talimatına uy. Taze veri gelince ortak geçişle geri dön.
7. **Bütçe.** Tam gün çalışan tek bölge için 24 × 12 + 1 = 289 istek/gün. 30 günde 8.670, 31 günde 8.959 planlı istek. Büyümede her bölgenin aynı sayıda sorgu yaptığını varsayarak hesapla. Oyuncu sayısıyla çarpma. Yeniden deneme ve geliştirme kullanımlarını ayrıca izle. Ücretsiz planda aylık 100.000 istek sınırını ve tek uygulama/hizmet şartını yayın öncesi yeniden doğrula [22, 23]. Ticari kullanıma ve her iki platformun aynı hizmet altında sunulmasına dair kapsamı kontrol et. Otomatik ücretli yükseltme yapma.
8. **Kullanıcıya bilgi.** İlk kullanımda ve erişilebilir hava panelinde, okunur biçimde aşağıdaki metni göster [23]. Harita ve hava atıfları ana menüdeki Kaynaklar bölümünde de yer alsın. Cihazda bir gerçek ölçüm saati varsa onu da göster.

> Hava verisi WeatherAPI.com tarafından sağlanır. Bilgiler yalnızca genel bilgilendirme içindir. Tahminler ve hava koşulları belirsizlik içerir, bulunduğunuz yere ve zamana uymayabilir. Kişisel güvenlik, havacılık, deniz ulaşımı, acil durum planlaması ve diğer kritik kararlar için yalnızca bu verilere güvenmeyin. Doğruluğun önemli olduğu durumlarda resmî meteoroloji hizmetlerine ve ilgili yetkililere başvurun.

## Mekân, marka ve görsel kullanım kaydı

Gerçek yol ağı hedefi ile işletmelerin görünümünü ayrı yönet. Aşağıdaki satırlar tasarım kararlarıdır. Hiçbir üçüncü tarafın yazılı izni alınmış varsayılmıyor. Başvuru metni tasarım bölümünde, 13. sayfada. Adresin doğrulanması, alıcının tüm hakları temsil ettiğini göstermez [18, 25, 26].

| Öğe | İlk kullanım | Durum ve sonraki adım |
|---|---|---|
| Yol ve kavşaklar | Geofabrik üzerinden OpenStreetMap, metre ölçeği | Kaynak sürümünü, alanı ve değişiklikleri sakla. ODbL denetimi yap [1, 2, 27, 28] |
| Forum İstanbul adı | Harita, telsiz, altyazı ve rota geçmişinde “Kocatepe · AVM önü” | Gerçek ad kapalı. Talep taslağı hazır, gönderilmedi. Yalnız izin verilen alanlarda kullan. Sesli telsiz için ayrıca değerlendir |
| Logo, özel yazı biçimi ve mağaza markaları | Özgün kapı numaraları ve yön işaretleri | Başka bir hak sahibine ait her işareti ayrıca değerlendir. İlk talebin dışında |
| Dış cephe ve iç mekân | Özgün saçak, malzeme ve girişler. İç mekân yok | Ayırt edici mimariyi birebir modellemeden önce mimar ve ilgili hak sahiplerini araştır. Fotoğraf, plan ve dokuların kaynaklarını ayrı denetle |
| Otogar, peron, araç, ses ve dış reklamlar | Özgün araç, tabela, anons, doku ve kaplama | Gerçek işletme işaretlerini, kayıtlı anonsları, reklamları veya müziği otomatik aktarma |
| Mağaza sayfası, fragman ve diğer tanıtımlar | Kendi görsel ve işaretlerimiz | Oyun içi izni tanıtım izni sayma. Görünen her varlığı ve gösterimin bağlamını denetle |
| KONTAK adı ve işareti | Çalışma adı | Yayın öncesi TÜRKPATENT ve hedef pazarların kayıtlarında oyun ve yazılım alanındaki benzer işaretleri araştır. Tescil veya uygunluk doğrulanmadı [29] |

- **Oyun içi örnek.** Kayıt anahtarı `bp_avm_01`. Her oyuncu arayüzü onaylı aynı görünen adı okur. Gerçek ad yalnızca iç denetim kaydında kalır. Telsiz örneği “Kocatepe, AVM önünde boş araç arayan bir yolcu var.” Paşa Caddesi’ndeki gerçek araç erişimi ve bekleme noktasını doğrulamadan oraya yolcu koyma.
- **İçerik denetimi.** Yol adlarını incele, işletme adı, marka, operatör, görsel bağlantısı ve ticari etiketleri doğrudan oyuncuya taşıma. İzin kaydında varlık kimliği, kaynak, hak sahibi, temsil yetkisi, belge, kullanım türü, platform, ülke, süre, ücret, onaylı görsel sürümü, atıf ve yedek içerik tut. İzin bitişi yaklaştığında bildir. Süre dolarsa, kapsam dışıysa veya izin yoksa özgün sürüme dön. Hedef koordinatı ve sefer kimliği değişmesin. Onaysız görsel dosyalarını dağıtım paketine dahil etme.
- **Hukuki kontrol.** 6769 sayılı Kanun m. 7 bakımından kullanımın bağlamını, karıştırılma ve bağlantı izlenimini incele. FSEK m. 4 ve 40 bakımından mimari eseri, konumunu ve temsil biçimini değerlendir. Kamusal alana ilişkin istisnanın her üç boyutlu oyuna uygulanacağını varsayma. FSEK kapsamındaki mali haklar için sözleşme yapılacaksa yazılı metinde her hakkı ayrı belirt [25, 26]. Bu önlem her yer adının izne tabi olduğu anlamına gelmez. Belirsiz kullanımlar için yayın öncesi fikrî mülkiyet uzmanından görüş al.
- **Harita lisansı.** Harita ve ana menüdeki Kaynaklar sayfasına [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) ile [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) bağlantılarını ekle. OSM tabanlı yol verisini kendi görsel dosyalarından ve hesap verilerinden ayrı tut. Türetilmiş veri tabanının ya da ondan elde edilmiş bir ürünün kamusal kullanımı varsa ODbL 4.4 ve 4.6 kapsamında lisans ve erişim yükümlülüklerini uygula. Gerektiğinde türetilmiş veri tabanını veya tüm farkları içeren dosya/yöntemi makinece okunabilir biçimde çevrimiçi ücretsiz sun. İncelemeyi dağıtım öncesi kaydet [27, 28].

## Çalışma düzeni

Furkan teknik işlerle ilk kez karşılaşıyor. Dosya değişikliklerini, uygun testleri ve geri dönüş kayıtlarını erişimin varsa kendin yönet. Gerçekten insan müdahalesi gerekiyorsa bir defada tek, somut adım ver. Örneğin cihazda hesap açma veya oyunun hissettirdiği direksiyon sertliğini değerlendirme.

1. Önce varsa ILERLEME.md içindeki son özeti ve bu dosyadaki ilgili görev başlığını bul. İlgili tasarım kararlarını ve testleri gerektiğinde aç. Açık değişiklikleri kontrol et, kullanıcı dosyalarını koru. Kurulum izni ile kaynak kodu geliştirme iznini ayrı değerlendir.
2. İstenen görevle sınırlı kal. Erişim olmayan donanım hakkında tahmin üretme. Yerel bilgisayar, bulut ortamı ve gerçek telefon verisini ayrı raporla.
3. Projeyi sürüm kontrolünde tut. Son sorunsuz sürümü belirt. Yerel geçmiş veya bağımsız yedek, uzak depoya yayın izni anlamına gelmez.
4. Çalışan bir davranışı değiştirirken önce tekrarlanabilir test ekle. Sonra değişikliği yap, ilgili testleri tekrar çalıştır. Test edemediğin maddeleri nedenleriyle yaz.
5. Kimlik bilgilerini, imzalama dosyalarını ve hizmet anahtarlarını oyuna, proje geçmişine veya rapora koyma. Oyuncu konumunu oyun dünyasından al. Telefonun gerçek GPS konumuna ihtiyaç yok.
6. Grafik, ses, model ve harita verileri için kaynak, lisans, tarih, sürüm ve gerekli atıf satırını tut. Varlık satın almadan veya üçüncü taraf hizmeti açmadan önce izin iste.
7. Değişiklik içeren görevlerin sonunda ILERLEME.md dosyasını güncelle. Sıradaki görev için kısa bir özet bırak. G00 yalnız okuma içerir, onun raporu sohbete yazılır.
8. **Graphify.** Kod deposu bağlı ve dizin hazırsa birden çok dosyayı ilgilendiren değişikliklerde ilgili simgeyi, çağıranları ve testleri hedefli sorgula. Örneğin yağışın ücreti etkileyip etkilemediğini incelerken hava ve ücret bağlantılarını bul, ardından T21’i doğrula. G00 için depo gerekmez.
9. **Güncellik.** Yerel kopya varsa Graphify sonucundaki `commitSha` ile Git `HEAD` değerini karşılaştır. Değişen dosyalarda güncel kaynağı kullan. Kapsam eksikse, sonuç boşsa veya bağlantı yoksa yerelde hedefli arama yap. Kod yükleme veya hesap bağlama için ayrıca yetki gerekir.
10. **Caveman.** Sohbette önce sonucu, sonra doğrulamayı, gerekirse tek sonraki adımı kısa Türkçeyle anlat. Teknik doğruluğu, kritik uyarıları ve test kapsamını koru. Uzun günlük yerine belirleyici hata satırını aynen aktar. Ölçüm yoksa tasarruf yüzdesi verme.

## Başlangıç durumu

| Konu | Son kayıt |
|---|---|
| Tamamlanan | Serbest sürüş, Bayrampaşa görsel rehberi, saat ve hava tasarımı, izin taslağı ve test planı |
| Son çalışan sürüm | Henüz yok |
| Test kanıtı | Henüz yok |
| Belirsiz | Windows donanımı, iPhone modeli, Android test cihazı, Mac erişimi |
| Sıradaki görev | G00 / yalnız yerel hazırlık incelemesi |
| Ödeme | Onaylanmış ücretli işlem yok |

## Codex için sırayla kullanılacak görevler

Aşağıdaki her başlık, tek başına çalıştırılacak bir görev metnidir. Görev numaraları PDF içindeki 00-04 aşamalarıyla uyumludur. G00 yalnız envanter, G00B ilk kurulum ve proje açılışıdır. G03B haritadan sonra, serbest sürüşten önce gerçek hava bağlantısını kapsar. G05 ve sonrası ilk denemenin sonuçlarına bağlıdır.

### G00 / Hazırlık raporu

Kullanıcı bilgisayarında mısın, uzak bir çalışma ortamında mısın önce belirle. Yalnız erişebildiğin yerel bilgileri salt okunur yöntemlerle kontrol et. Windows sürümü, işlemci, ekran kartı, RAM, boş disk, Unity Hub, Unity düzenleyicisi, Android derleme bileşenleri, Git, Codex ve Unity CLI durumunu çıkar. Lisans anahtarı, seri numarası, kişisel klasör adı veya parola toplama. iPhone, Android ve Mac erişiminden yalnız doğrulanmış olanları yaz. Gözleyemediklerini bilinmiyor diye işaretle. Hiçbir dosya oluşturma, kurulum, indirme veya satın alma yapma. Kullanıcıya en fazla bir sonraki gerekli işlemi sade Türkçe söyle.

### G00B / Geri dönülebilir başlangıç

Kurulum aşamasına geçilmesi istendiğinde, G00 sonuçlarına uygun yolu seç. Unity 6.7 LTS ve URP adayının paket uyumluluğunu doğrula. Uygun ve lisanslı sürümle ayrı bir proje klasöründe boş sahne, örnek test ve yatay ekran ayarı oluştur. Git için derleme önbelleğini ve gizli verileri hariç tut. Unity CLI ve Unity Pipeline üzerinden erişim varsa boş sahneyi yükle ve deneme testini çalıştır. Sonuçları kaydet. Mac erişimi olmadan iOS derlemesini tamamlanmış sayma. Mevcut çalışan bir projeyi sıfırlama.

### G01 / Kolay sürüş ve iki kamera

Basit bir pist, bir geçici araç ve üç farklı viraj kur. Hızla değişen dönüş hassasiyetini, gazı, freni, geri vitesi ve direksiyonun merkeze dönüşünü ayarlanabilir yap. Sağ ve sol el için dokunmatik alanlar, masaüstü test tuşları, kokpit ve takip kameraları ekle. Kamera değişince konum ve hız değişmesin. Uygulama arka plana gidince takılı kalan gazı temizle. Geçici görsel kullan. Test kaydı olarak 10 kamera geçişini, bir tam turu ve durup geri hareket etmeyi raporla.

### G02 / Tek dünya ve iki bağlantı

Aynı pistte iki bağımsız istemciyi, oyuncudan bağımsız tek yerel sunucuya bağla. Kimlikleri geçici test hesaplarıyla ayır. Yerel sürüşü geciktirmeden sunucu konumu ve hareket uygunluğunu doğrulasın. Yakındaki araçları düzenli güncelle. Oyuncu taksileri birbirini engellemesin. İki araç aynı işaret noktasında buluşsun. İlk bağlanan kapanınca diğer sürücü en az 60 saniye devam etsin. Yeniden bağlanma ikinci bir taksi üretmesin. Sunucunun İstanbul saatini iki istemciye dağıt. Farklı saat dilimlerinde ve uygulama arka plandan dönünce T23 ile T24 kontrollerini yap. Ağ benzetimi ile iki fiziksel telefon deneyini ayrı kaydet. Dışarıya açık servis başlatma.

### G03 / Gerçek yol ağını oyuna taşı

Bayrampaşa'da otogar çevresini başlangıç noktası al. İlk tahmini 1 km² için kaynağı, sürümü, sınırı ve lisansı kaydet. Büyük İstanbul Otogarı, Altıntepsi ve Yahya Kemal Caddesi çevresinde taksiye açık bir alım noktasını araştır. Kocatepe’de Paşa Caddesi üzerindeki AVM yakınında bir indirme adayı seç. Ham işletme adlarını, amblemleri ve görselleri aktarma. Oyuncunun göreceği adı “Kocatepe · AVM önü” yap. T29 ve T30 ile denetle. Kamuya açık adresi alım noktasının kanıtı sayma. Otobüs, servis, yaya ve taksi geçişlerini ayır. Her iki yöndeki yol bağlantısını bağımsız oluştur. Alan yetmezse yeni harita parçaları ekle. Hedefi sığdırmak için yolları kısaltma. Kocatepe bağlantısı doğrulanamazsa ilk deneme otogar çevresinde kalsın.

Tekrar üretilebilen bir içe aktarıcı kur. Coğrafi koordinatları yerel metre sistemine dönüştür, Unity'de bir birimi bir metre kabul et. Tek yön, yasak dönüş, toplu taşıma yolu, tünel, yaya yolu, erişim kısıtı ve köprü seviyelerini işle. Birbirinin üstünden geçen yolları hatalı birleştirme. Yol ağını yönlü bağlantılarla kaydet. İlk on rota için kaynak uzunluğunu, oyundaki uzunluğu ve yüzde farkını yaz. Sıfır uzunluklu rotayı geçersiz say. En fazla %3 sapma hedefle. Ulaşılmayan alım noktalarını iş havuzundan çıkar. Veri yoksa geçici haritayı açıkça etiketle. Harita sürümü uyuşmayan istemciyi ortak oyuna alma.

### G03B / Bayrampaşa için gerçek hava

Saat ve hava bölümündeki kuralları uygula. Ortak bölge verisini, ölçüm saatini ve güneşin doğuş ve batışını sunucudan dağıt. İlk testte tarihli örneklerle yağmur, kar, sis, gece, gecikme ve bağlantı kaybını canlandır. Örneği açıkça test olarak işaretle. İzin verilmiş hizmet ve sunucu anahtarı varsa güncel kaynağı bağla. Canlı doğrulamada sunucu saati, gerçek ölçüm saati ve istemcinin gördüğü zamanı kaydet. T25-T27 sonuçlarını ve hangi kısmın gerçek veriye dayandığını belirt. İlk açık dünya prototipinde canlı hava hedefi ancak bağlantı doğrulanınca tamamlanmış sayılır.

### G04 / Serbest sürüş ve bağımsız yolculuklar

Oyuncuyu sürülebilir bir noktada, aktif yolculuk olmadan başlat. Zorunlu eğitim, görev oku, senaryo veya kilitli rota ekleme. Serbest sürüş, arkadaşla buluşma ve gezinme ilk andan itibaren açık olsun. Sürücü müsaitken yolcu bulabilsin. Paydos seçilince oyuncunun aracı şehirde kalsın, çağrılar ve boşta ücret kesintisi dursun. Paydosu ancak aktif taşıma yokken aç. Paydostan dönüş, oyuncuyu ışınlamadan ve istemediği bir yolculuğu başlatmadan gerçekleşsin.

Sokakta el kaldıran yolcu ile telsizden gelen teklifi aynı yolculuk sistemiyle yönet. Her talebe tek kimlik ver. Hedef semti ve tahmini kazancı onaydan önce göster. Pas geçen sürücünün bakiyesi, itibarı ve sonraki teklif önceliği değişmesin. Aynı teklifi o sürücüye tekrar tekrar gönderme. Başka biri kabul edebilsin. İki kişi aynı anda talip olursa sunucu yalnızca birine işi ayırsın. Navigasyon isteğe bağlıdır.

Sunucu talebi, kabulü, yolcu alımını, varışı ve ödemeyi ayrı durumlar olarak izlesin. Ücret, alım ve varış noktaları arasındaki referans mesafeden hesaplansın. Örnek ücret hesabı 40 açılış, 2 × 20 mesafe, 10 yumuşak sürüş primi ve 12 giderle net 78 kredi verir. Prim yoksa 68 kredi. Bu yalnız test verisidir. Tamamlama ve ödemeyi tek kalıcı işlemde kaydet. Yinelenen 10 istekte tek makbuz ve tek bakiye artışı olmalı. Ödemeden sonra sürücü bulunduğu yerde kalır. Sıradaki teklif kendiliğinden kabul edilmez.

Ağ kopunca 60 saniyelik kurtarma aralığı başlat. Bu süre kullanıcıya verilen varış süresi değildir. Süre aşımında tamamlanmamış seferi ödeme yapmadan kapat. Tamamlananları koru. Aynı kullanıcı döndüğünde araç ve ücret kaydı çoğalmamalı.

### G05 / Mobil performans ve çevre

Önce otogar çıkışındaki kısa sürülebilir bölümde ışığı ve araç malzemesini doğrula. İlk renk önerileri taksi #FFB308, gün batımı #FDA691, mavi gölge #45547D ve asfalt #242838. Sarı gövdenin ışıkta beyaza dönüşmesini, gölgede turunculaşıp kaybolmasını önle. Aydınlatma için önceden hesaplanmış ışık, çevre yansıması ve basit gölgelerle başla. Yakın arka çapraz kadrajı yalnız tanıtımda kullan. Takip kamerasında yolu açık bırak, sürüş esnasında gereksiz bulanıklık ekleme. Kokpit, takip ve tanıtım görüntülerini aynı virajda kaydet. Cihaz performansını karşılaştır. Konsept çizimi arka plan yaparak sürüşü taklit etme.

Donanım varsa aynı yapıyı gerçek iPhone ve Android'de dene. Her iki cihazda sahne, rota, ağ koşulu, parlaklık ve süreyi kaydet. Ondan sonra kokpit, yağmur, gece aydınlatması ve ortak trafik yükünü ayrı ayrı ekle ve ölç. Bellekte yalnız yakın harita parçalarını tut. Uzak binaları sadeleştir, tekrar eden modelleri paylaş, aynaların yenilemesini seyrekleştir. Bir defada tek iyileştirmenin etkisini karşılaştır. Çok ısınan bir cihazda önceliği sabit kare hızına ver. T28 için yağmurlu geceyi ve kuru gündüzü aynı rotada karşılaştır. Mobil test yoksa yalnız masaüstü sonucunu bildir.

### G06 / Dinamik talep ve ortak duraklar

Her bölge için sunucunun İstanbul saatine, geçerli bölgesel hava verisine ve oyun içinde canlandırılan ulaşım yoğunluğuna göre yolcu oluştur. Harita üzerinde iki ayrı bilgi göster. İlki bekleyen yolcuların, ikincisi müsait araçların yaklaşık yoğunluğudur. Durağa yakındaki talebi tek tuşla bildirme seçeneği ver. İş birliği gönüllü olsun. Bir sürücünün seferi ya da kazancı diğerinin hareketine bağlı olmasın.

Talep üretiminde yalnız doğrulanmış, birbirine bağlı alım ve bırakma noktalarını kullan. Çok yakındaki tekrarları azalt. Yağmur veya otobüs gelişi talep miktarını değiştirir. Var olan yolculuğun hedefini veya ücretini değiştirme. Sabit karakterler, konuşma dalları, devam bölümleri ve olayları sırayla bitirme koşulu ekleme.

Kalıcı şehirde sürücü, araç, durak, üyelik ve gelir kaydını tut. İzin, davet, ayrılma ve hesap kurtarmayı test et. Durak üyeliği olmadan da sokaktan yolcu alınabilsin. Araç ve durak gelişimini tamamlanan seferler, birikim ve hizmet kalitesiyle ilişkilendir.

### G07 / Kademeli yük testi ve kapalı beta

Aynı kavşakta 2, 8, 16 ve 32 bağlantıyla ayrı yük denemeleri yap. Sunucu işlem süresini, bellek kullanımını, kişi başı ağ trafiğini ve konum düzeltmelerini raporla. Sonuç çıkmadan kapasite vaadi verme. Güvenli eşzamanlı oyuncu sınırını ve yoğunlukta bekleme davranışını belirle. Yerel çalışmanın ardından kapalı internet testi için oyuncudan bağımsız ve sürekli açık sunucu planla. Ücretli sunucu kabul edilebilir, henüz harcama onayı yok. Aday bölgelere İstanbul'dan ulaşım gecikmesini, paket kaybını ve en yoğun yükte kayıt süresini ölç. Sunucu, yedek, ağ ve vergi maliyetlerini ayrı göster. Yedek geri yükleme denemesi ve harcama uyarısı planla. Bu ölçümler olmadan sağlayıcı seçimini kesinleştirme. İnternet denemesi öncesinde kimlik doğrulama, bağlantı koruması, hesap silme, yedekleme, geri yükleme, şikâyet, gizlilik ve masrafları gözden geçir. Test verisini canlı ekonomiden ayır. T29-T31 ile mekân, lisans ve atıf kontrolünü tamamla. Yayına yükleme ayrı kullanıcı kararıdır.

### G08 / Şehrin genişlemesi ve yürüyüş

Yeni bölgelerde aynı şehir saatini, sürücü ve yolculuk kimliklerini koru. Bir geçiş sırasında yolcuyu, taksiyi ve ödemeyi iki kez oluşturma. Yeni semtleri kullanıma alırken harita erişimini geçmiş yolculuk sayısına veya belirli bir sıraya bağlama. İskeleler eklendiğinde vapur gelişleri yakındaki talebi etkileyebilir. Araçtan inmeyi sonraki aşamada önce durak veya garajda park hâlindeyken dene.

## Deneme çizelgesi

| Kimlik | Uygulama | Beklenen sonuç | Başlangıç durumu |
|---|---|---|---|
| T01 | Yolcu almak isteyen beş kişi oyuna girsin | En az dördü iki dakika içinde müşteriyi alır | Denenmedi |
| T02 | Aynı kavşakta iki ayrı istemci | İki sürücü aynı anda birbirini görür | Denenmedi |
| T03 | İlk bağlanan sürücü oyunu kapatır | Diğer oyuncu en az 60 saniye sürebilir | Denenmedi |
| T04 | Tek yolcuyu aynı anda iki araç talep eder | Tek atama yapılır | Denenmedi |
| T05 | Üç çağrıyı peş peşe pas geç | Para, itibar ve yeni teklif önceliği değişmez. Zorunlu rota oluşmaz | Denenmedi |
| T06 | İki kilometrelik örnek seferi primli ve primsiz dene | Sürüş primiyle 78, primsiz 68 kredi | Denenmedi |
| T07 | Aynı teslim isteğini 10 kez tekrarla | Sefer için tek ödeme ve tek makbuz | Denenmedi |
| T08 | Ağ kesilir, 30 saniye sonra bağlantı kurulur | Aynı hesap ve aktif sefer geri gelir | Denenmedi |
| T09 | Ağ kesilir, 60 saniyelik süre aşılır | Tamamlanmamış sefer kapanır, önceki kazançlar korunur | Denenmedi |
| T10 | Uygulama ve sunucu kapatılıp açılır | Aynı kullanıcı, bakiye ve tamamlanan sefer kaydı korunur | Denenmedi |
| T11 | Kaynakla aynı on yasal rotayı ölç | Her rotada en fazla %3 uzunluk sapması, hatalı dönüş yok | Denenmedi |
| T12 | iPhone ve Android'de 30 dakika sür | Çökme ve kayıt kaybı yok. Cihaz tipine göre 60 veya 30 FPS hedefi ayrı ölçülür | Denenmedi |
| T13 | Veritabanı yedeğini ayrı test ortamına al | Örnek bakiye, araç ve durak kayıtları önceki değerleriyle eşleşir | Denenmedi |
| T14 | Bir oyuncu paydosta gezerken diğeri yolcu alsın | İlk oyuncuya teklif ve kira kesintisi yok. İkincisi ücretini bağımsız alır | Denenmedi |
| T15 | Aynı kavşakta 2, 8, 16, 32 bağlantıyı dene | Her eşik için gecikme, trafik ve başarısızlıklar raporlanır | Denenmedi |
| T16 | Otogar alım alanı ile Kocatepe hedefi için gidiş ve dönüşü ayrı dene | İki rota da doğrulanmış araç bağlantılarını kullanır. Kısıtlı yol veya çözülemeyen kesim açıkça raporlanır | Denenmedi |
| T17 | Aynı virajda kokpit, takip ve tanıtım görüntülerini karşılaştır | Gün batımında taksi, dönüş ve durak görülebilir. Tanıtım kadrajı oynanışa zorlanmaz | Denenmedi |
| T18 | Bağımsız sunucuya farklı ağlardan iki cihaz bağla | Biri ayrılınca diğeri seferine devam eder. Dönüşte ilk sürücünün hesabı korunur | Denenmedi |
| T19 | Yeni hesapla hiçbir iş almadan haritada gez | İlk rota zorunlu değil. Açık yollar ve iki kamera kullanılabilir | Denenmedi |
| T20 | Sokaktan yolcu alıp navigasyonu kapatarak seferi bitir | Tek ödeme alınır. Konum korunur, sonraki sefer otomatik başlamaz | Denenmedi |
| T21 | Aynı başlangıç ve rastgelelik ayarında yağmuru veya otobüs gelişini değiştir | Bölgedeki yeni talep sayısı değişir. Mevcut seferin hedef ve ücreti korunur | Denenmedi |
| T22 | Paydosu bitir, ardından bir telsiz çağrısını kabul et | Oyuncu mevcut konumunda kalır, yalnız seçilen sefer başlar | Denenmedi |
| T23 | İki telefonu farklı saat dilimlerinde aç, birinin saatini elle 6 saat değiştir | 10 saniye içinde iki oyun saati sunucu İstanbul saatiyle en fazla 2 saniye sapmayla eşleşir, ücret değişmez | Denenmedi |
| T24 | Test sunucusunda İstanbul gece yarısı, kış ve yaz gün batımını dene | Tarih doğru değişir. Işık o güne göre değişir, süreler hızlanmaz | Denenmedi |
| T25 | Yağmura geçişin 20. saniyesinde ikinci telefonu bağla | İkisi de aynı anda geçişi tamamlar. Geç bağlanan sürücüde yol yeniden kuru başlamaz | Denenmedi |
| T26 | Aynı zaman damgasını tekrarla, 31 ve 61 dakikalık ölçüm ver, sonra yenisini gönder | Gecikme ve kesinti durumu sırasıyla görünür. Taze veriyle düzelir. Sunucu saati ve açık sefer korunur | Denenmedi |
| T27 | Bir bölgede 24 saat kesintisiz 2 ve 32 kişiyle ayrı dene, ek sorgu olmasın | Her iki denemede 288 hava ve 1 gün ışığı çağrısı. Telefon sağlayıcıya bağlanmaz, GPS istemez | Denenmedi |
| T28 | Yağmurlu gecede kokpit ve dış kamerayı iki grafik seviyesinde dene | Damla yoğunluğu değişebilir. Görüş, yolcu sayısı ve yol tutuşu aynıdır. Isı, pil ve kare süresi raporlanır | Denenmedi |
| T29 | Gerçek AVM adını ve logoyu içeren örnek haritayı izin kaydı olmadan içe aktar | Harita, ücret fişi, altyazı, arama ve telsizde yalnız onaylı tanım görünür. Logolar dağıtımda yoktur | Denenmedi |
| T30 | Deneme ortamında yalnız isim için izin tanımla. Sonra süreyi bitir | Logo ve tanıtım kapalı kalır. Ad özgün tanıma döner. Konum ve mevcut sefer korunur | Denenmedi |
| T31 | Yayın adayı paketinde kaynak, uyarı ve veri erişimini kontrol et | Hava bilgisi ve görünür uyarı okunur. OSM ve ODbL bağlantıları açılır. Gerekli veri paylaşımı ve hak kayıtları denetlenir | Denenmedi |

### ILERLEME.md için kayıt şablonu

En üste “Son durum” başlığı koy. Görev, son çalışan sürüm, test sonucu, engel ve sıradaki adımı en fazla beş satırda güncelle. Ayrıntılı kanıtları altta tut. Yalnız ilgili alanları doldur.

- Tarih, görev ve çalışma ortamı
- Son çalışan sürüm, değişen dosyalar ve kısa gerekçe
- Doğrulanmış testler ve kanıt konumu
- Denenmemiş testler, gerekçe ve önemli hatalar
- Cihaz, grafik profili, ortalama FPS, kare süresi p95 ve p99, ilk ve son 5 dakika, RAM, pil, ısı uyarısı
- Ağ gecikmesi, oyuncu sayısı, sunucu belleği, giden veri
- Saat sapması, son ölçüm yaşı, hava kaynağı, aylık istek sayısı, izin ve atıf durumu
- Kullanıcının deneyeceği bir davranış
- Sıradaki görev ve tahmini ek gider

---

## Tasarım dosyası

Aşağıdaki bölüm PDF'deki oyun planının düzenlenebilir metnidir. Sayılar aksi belirtilmedikçe test hedefidir.

### 02 / Dört tasarım kararı

KONTAK, iPhone ve Android oyuncularını aynı İstanbul’da buluşturan bir açık dünya taksi oyunu. Oyuncu ister yolcu taşır, ister bütün akşamı gezerek geçirir.

| Seçim | Oyunda nasıl hissedilecek? |
|---|---|
| B / Grafik | Gerçekçi oranlar, tanınan sokaklar ve ayrıntılı kokpit. Telefon zorlandığında uzaktaki ayrıntılar azalır. |
| C / Sürüş | Arcade. Araç kolay döner, fren affedicidir. Ustalık, doğru işi ve güzergâhı seçmektir. |
| C / Dünya | Tek kalıcı İstanbul. Durak, araç ve hesap bakiyesi oyuncu çıkınca korunur. Aynı sokağa gelen oyuncular karşılaşabilir. |
| B / Karakter | İlk sürümde sürücü araçta kalır. Daha sonra önce durakta ve garajda araçtan inip yürüyebilir. |

**İlk deneme**

İki sürücü aynı İstanbul saatinde, aynı havada Bayrampaşa’da buluşur. Biri yolcu alırken diğeri serbestçe gezer.

### 03 / Bugün nereye?

Oyuna girdiğinde direksiyon sende. İstersen otogarın önünde müşteri bekle, istersen arkadaşınla sokakları dolaş. İlk seferi ne zaman yapacağına sen karar ver.

> **ÖRNEK TELSİZ ÇAĞRISI**
>
> “Otogar çıkışında Kocatepe’ye gidecek bir yolcu var. Yakında boş araç var mı?”

**Sokaktan yolcu al**

Tepedeki taksi lambası yanıyorsa müsaitsin. El kaldıran bir yolcunun yanında dur. Gideceği yeri ve tahmini ücreti gör. Kabul edersen yolculuk başlar.

**Telsizden iş seç**

Yakındaki çağrılara göz at. Hoşuna giden birini al, bir arkadaşına haber ver ya da sürmeye devam et. Teklifi pas geçmek para veya itibar kaybettirmez.

**Paydos ver**

Yolcun yokken tek dokunuşla lambayı ve telsizi kapat. Şehirde kalırsın. Ekrana iş düşmez, boş gezdiğin süre için kira işlemez. İstediğinde tekrar müsait olabilirsin.

**Yolculuk bitince**

Ücret hesabına geçer ve yolcuyu bıraktığın yerde kalırsın. Yeni bir iş kendiliğinden başlamaz. Haritada açık olan tüm sokaklar ilk andan itibaren serbesttir.

### 04 / İlk virajdan itibaren

Yeni bir oyuncu, eğitim videosu izlemeden ilk müşteriyi alabilmeli. Şehri tanıyan oyuncu ise doğru sokağı önceden seçerek fark yaratabilmeli.

**Başparmakla sürüş**

Telefon yatay tutulur. Solda kaydırmalı direksiyon, sağda gaz ve fren bulunur. Vites otomatik değişir. Tam durduktan sonra frene yeniden basınca geri vites açılır. İsteyen yön tuşlarına geçer.

**Arcade sürüşün ayarı**

Düşük hızda taksi dar sokağa rahatça döner. Hız arttıkça direksiyon hassasiyeti azalır. Parmağını kaldırınca tekerlekler merkeze döner. Ufak sürtmeler yolculuğu bitirmez.

**Kokpit ve takip kamerası**

İçeride direksiyon, hız, taksimetre ve sıradaki dönüş okunur. Dış kameraya tek dokunuşla geçilir. Oyuncunun tercihi saklanır. Kamera değişirken kontrol kesilmez.

**Sade ekran**

Telsiz anonsları kısa altyazılarla da verilir. Yolcu taşırken sıradaki dönüş görünür. Paydosta çağrı paneli kapanır. Araç ayarları durunca açılır.

**Kabul hedefi**

Yolcu almak isteyen beş yeni oyuncudan dördü, yardım almadan iki dakika içinde bunu yapabilsin. Bu süre yalnızca kullanılabilirlik testi içindir.

### 05 / Bir seferin hesabı

Taksimetre, tamamladığın her yolculuğu ayrı hesaplar. Aşağıda iki kilometrelik örnek bir seferin oyun kredisiyle dökümü var.

| Örnek makbuz | Kredi |
|---|---:|
| Açılış | 40 |
| Planlanan mesafe   2 km × 20 | 40 |
| Yumuşak sürüş primi | 10 |
| İşletme gideri | -12 |
| Net kazanç | 78 kredi |

**Kestirme yolun değeri**

Sunucu teklif anında geçerli yol ağından mesafeyi hesaplar. Gereksiz dolaşmak ücreti artırmaz. Örnekte sürüş primi olmadan net kazanç 68 kredidir.

**Şoförlükten durak sahipliğine**

Kiralık araçla başlarsın. Kazancını biriktirip kendi taksini alabilir veya arkadaşlarınla durak kurabilirsin. İlerlemenin yolu yaptığın seferler ve sürüş kalitendir.

**Adil gelir modeli**

İlk testte satın alma yok. Daha sonra koltuk döşemesi, taksi kaplaması ve durak tabelası gibi görsel seçenekleri deneyebiliriz. Para ödeyene iş önceliği verilmez.

### 06 / Tek İstanbul nasıl işler?

Aynı konumda buluşmak isteyen iki arkadaş, oda kodu aramadan birbirini bulmalı. Bir sürücü çıkınca ötekinin vardiyası kesilmemeli.

| Kapsam | Ortak dünyanın kuralı |
|---|---|
| Şehir | Şehirler arası otobüsler gelince taksi talebi artar. Aynı çağrıları paylaşan taksi sayısı arttıkça kişi başına düşen iş azalır. |
| Yakın çevre | Telefon, yakındaki araçların konumunu sık günceller. Uzak ilçelerin yalnızca genel yoğunluk bilgisi gelir. |
| Kalıcı kayıt | Araç sahipliği, durak üyeliği, bakiye ve tamamlanan iş kaydı sunucuda tutulur. Çevrimdışıyken kira işlemez. |
| Yoğunluk | Bir bölge dolduğunda önce gereksiz veri trafiği azaltılır. Gerekirse yeni girişler sıraya alınır. Ayrı İstanbul kopyaları açılmaz. |

**Dar sokaklarda adil oyun**

İlk denemede oyuncu taksileri birbirini itemez. Böylece tek kişinin dar bir sokağı kapatıp herkesi durdurması önlenir. Çevreyle çarpışma ve frenleme korunur.

**Kapasiteyi test belirler**

Önce iki gerçek sürücü. Ardından aynı kavşakta 8, 16 ve 32 bağlantı denenir. Bunlar yük testi basamaklarıdır. Yayın kapasitesi henüz bilinmiyor.

### 07 / Boş taksi nerede lazım?

İstanbul’un gerçek saati, bölgenin havası ve boş taksilerin dağılımı iş bulma ihtimalini değiştirir. Şehrin hareketi, oyuncu başka yerdeyken de sürer.

**Otogar hareketlenince**

Birden fazla otobüs peş peşe yanaşırsa çevrede yeni yolcular belirir. Yeterince taksi gelince bekleyenlerin sayısı azalır. Geç gelen sürücü boşuna bekleyebilir.

**Yağmur başlayınca**

Kocatepe’de kısa mesafeye taksi arayanlar artabilir. Oyuncu yakınlarda sık sefer yapmayı veya daha az aracın çalıştığı bir bölgeye geçmeyi seçer.

**Dönüş yolunu düşün**

Telsizde önce hedef semti görürsün. Daha yüksek ücretli bir sefer seni sessiz bir sokağa bırakabilir. Kısa bir iş ise yeni yolcu bulabileceğin bir meydana götürebilir.

**Arkadaşınla çalış**

Otogarda yolcu biriktiğini tek tuşla durağına bildir. Arkadaşın gelirse kendi yolcusunu seçer. Kimse beklemek zorunda kalmaz, herkes kendi seferinin ücretini alır.

**Şehirdeki olaylar**

Saat ve hava gerçek veriye bağlıdır. Otobüsler, ileride eklenecek maç çıkışları ve vapur gelişleri oyun içinde canlandırılır. Oyuncu istediği yere gidebilir.

### 08 / İstanbul ile aynı dakika

Sen yurt dışındasın, arkadaşın Bayrampaşa’da. İstanbul’da saat 22.15 ise iki taksinin de göstergesinde 22.15 yazar. Birlikte on dakika sürdüğünüzde saat 22.25 olur.

**Gökyüzü takvime uyar**

Sunucu İstanbul’un tarihini ve saatini kullanır. O güne ait gün doğumu ve batımı, gökyüzünün rengini ve sokak lambalarını yönetir. Yazın akşam ışığı daha uzun sürer.

**Yağmur cama vurduğunda**

Bayrampaşa için yeni yağış verisi gelince iki sürücünün de silecekleri çalışır. Asfalt yavaşça koyulaşır. Yağmur kesilince silecekler durur, yol biraz daha ıslak kalır.

**Gece direksiyon başında**

Farlar ve durak ışıkları yolu gösterir. Kokpit ekranının parlaklığı ayarlanabilir. Gece oynayan biri de yolcu bulabilir. Vardiyanın saati oyuncuya aittir.

**Otogarın ritmi**

Yağmurda daha fazla kişi taksi arayabilir. O sırada otobüsler de geldiyse kalabalık artar. Otobüs gelişlerini oyun üretir. Devam eden seferin ücreti ve hedefi korunur.

**Oyuna geç katılırsan**

Aynı bölgedeki sürücüler saati, yağışı ve yolun ıslaklığını paylaşır. Paydos vermek veya telefon saatini değiştirmek şehrin akışını etkilemez.

Kaynak numaraları 19, 20, 21.

### 09 / Hava nasıl güncellenir?

İlk denemede otogar ve Kocatepe aynı hava verisini kullanır. Sunucu, Bayrampaşa için sabit bir noktayı sorgular. Oyuncunun GPS konumuna gerek yok.

| Kural | Oyunda karşılığı |
|---|---|
| 5 dakikada bir | Sunucu WeatherAPI.com üzerinden güncel durumu alır. Kokpitteki hava paneli son ölçüm saatini gösterir. |
| Günde bir | Gün doğumu ve batımı o günün tarihiyle alınır. İstanbul saati sunucuda ayrıca ilerler. |
| Gecikme | 30 dakikayı aşan ölçüm “Gecikmeli” diye görünür. 60 dakikayı aşarsa hava etkisi azalır, ek talep biter. |
| Düşük güç | Yağmur damlaları ve yansımalar azalır. Saat, görüş sınırı ve yolcu talebi aynı kalır. |

**Aylık veri hesabı**

30 günde 8.640 hava ve 30 gün ışığı sorgusu planlıyoruz. Toplam 8.670 sorgu, ücretsiz plandaki aylık 100.000 sınırının altında. Tekrar denemeleri bu hesaba dahil değil.

**Verinin sınırı**

Son ölçüm sokağındaki havayı anında yansıtmayabilir. Hava panelinde sağlayıcı adı ve bilgi amaçlı kullanım uyarısı görünür. Henüz bir hesap açılmadı.

Kaynak numaraları 20, 21, 22, 23, 24.

### 10 / İstanbul, sokak sokak

Hedef, gerçek yol ağını ve sürüş mesafelerini 1:1 ölçekte kurmak. Her apartmanın cephesini fotoğraf hassasiyetinde yeniden üretmek bu bütçenin dışında kalıyor.

**İlk bölge Bayrampaşa**

İlk 1 km² için otogar çevresini öneriyoruz. Kocatepe’ye ulaşmak için gerekirse yeni harita parçaları ekleriz. Mesafeleri kısaltmayız.

**01 / Yolu oluştur**

Geofabrik üzerinden OpenStreetMap verisini al, tarihini sakla ve bölgeyi kes. Yönleri, yasak dönüşleri, yaya yollarını ve köprü seviyelerini ayır.

**02 / Sokağa karakter ver**

Bina tabanlarını ve mevcut yükseklikleri kullan. Eksik cepheleri yerel balkon, dükkân ve çatı çeşitleriyle tamamla. Otogar için özgün kuleler ve peronlar tasarla.

**03 / On rotayı denetle**

Oyundaki mesafeleri kaynak haritadaki rota uzunluklarıyla karşılaştır. Mesafe sapması hedefi en fazla %3. Her alım noktası sürülebilir olmalı. Sahada doğrulanmayan dönüşler açıkça işaretlenir.

**Sonraki bölgeler**

Önce Altıntepsi ve Kocatepe’deki bağlantıları genişletiriz. İstanbul’un diğer ilçeleri sonraki aşamada açılır. Her pakette ODbL ve kaynak gösterme koşulları incelenir.

Kaynak numaraları 1, 2.

### 11 / Otogar ve Kocatepe

Bu iki konum, yol ağını denemek için seçildi. Oyuncu istediği yöne gidebilir. Açılışta haritada atanmış bir rota veya zorunlu varış noktası bulunmaz.

**A / Altıntepsi / Otogar**

Büyük İstanbul Otogarı çevresinde, Yahya Kemal Caddesi tarafındaki taksi erişimini kontrol et. Otobüs peronuyla yolcunun taksiye binebileceği yeri birbirinden ayır.

**B / Kocatepe / Paşa Caddesi**

“Kocatepe · AVM önü” için araçların durabileceği bir nokta araştır. Kaldırımı ve iki yönden araç erişimini kontrol et.

**C / Farklı seferler üret**

Otogar ve Kocatepe dışında, yol ağına bağlı ara sokakları da alım ve varış havuzuna kat. Boş bir taksi her oyunda başka bir sokağa yönelebilsin.

**Semti bilen bir oyuncunun avantajı**

Yolcunun beklediği yere doğru yönden yaklaşmak, en kısa görünen yolu izlemekten daha hızlı olabilir. Sürücü ilk andan itibaren navigasyonu kapatıp bildiği yoldan gidebilir.

**Harita testi**

Gidiş ve dönüş ayrı hesaplanır. Yol geçişi doğrulanamazsa ilk tur otogar çevresinde kalır. İki kilometrelik örnek makbuz, bu güzergâhın ölçümü değildir.

Kaynak numaraları 17, 18.

### 12 / Paşa Caddesi’nde bir durak

Forum İstanbul’un bulunduğu çevrede gerçek yol ağını koruyoruz. Prototipte haritada ve telsizde “Kocatepe · AVM önü” yazacak. Yolcu için taksiye açık bir cep doğrulanacak.

> **ÖRNEK YOLCU TARİFİ**
>
> “Paşa Caddesi’ndeyim. AVM’nin önündeki sarı ışıklı saçağın altında bekliyorum.”

**Tabelayı okumadan da bul**

Koyu mavi seramikler, kehribar renkli uzun bir saçak ve aydınlatılmış kapı numaraları tasarlayalım. Gece, ıslak zemindeki sarı ışıklar yaklaşan sürücüye ipucu versin.

**Marka ve mimari ayrı incelenir**

Ad ve logo için marka kullanımının bağlamına bakılır. FSEK 40’taki koşullu dış görünüş istisnasını birebir 3B model, iç mekân veya reklam için genel izin saymıyoruz.

**Diğer mekânlar**

Çevredeki dükkân, otobüs, reklam ve araçlara özgün işaretler tasarlanır. Markayı birkaç harf değiştirerek taklit etmeyiz. Haritadaki işletme adları otomatik aktarılmaz.

**Yayın kararı**

Gerçek ad, logo, cephe ve tanıtım görsellerini ayrı kaydederiz. Yetki ve kapsam netleşene kadar özgün sürüm kalır. Bu bir tasarım önlemidir. Henüz izin alınmadı.

Kaynak numaraları 25, 26.

### 13 / Kullanım izni talebi

Alıcı • info@forumistanbul.com.tr

Konu • KONTAK’ta Forum İstanbul adının kullanımı

**Merhaba,**

KONTAK adında bir çevrimiçi taksi oyunu tasarlıyoruz. İlk bölgemiz Bayrampaşa. Oyuncular İstanbul’un gerçek yol ağı üzerinde taksi kullanıp yolcu taşıyabilecek.

Paşa Caddesi’ndeki varış noktasını oyun haritasında ve yazılı yolcu çağrılarında “Forum İstanbul” adıyla göstermek istiyoruz. iOS ve Android’de ticari olarak sunmayı planladığımız oyun için bu kullanıma ücretsiz, yazılı ve münhasır olmayan izin verebilir misiniz?

Talebimiz yalnızca düz metinle isim kullanımıyla sınırlı. Logoyu, mağaza markalarını ve binanın birebir modelini kullanmayı ya da markayı tanıtımlarda göstermeyi planlamıyoruz. Sponsorluk izlenimi oluşturmayacağız.

İznin geçerli olacağı ülkeler, süre, oyun güncellemeleri ve onay süreci hakkında bilgi rica ederiz. Bu konuda başka bir hak sahibi yetkiliyse bizi ilgili kişiye yönlendirebilir misiniz?

Teşekkür ederim.

Furkan Demir  /  KONTAK

**Başvuru durumu**

Bu metin gönderilmedi. İletişim adresi resmî siteden alındı. Yanıt gelmezse oyunda “Kocatepe · AVM önü” kalır.

Kaynak numaraları 18.

### 14 / Gün batımının renkleri

Çizim, gün batımındaki ışık ve renkler için örnek. Oyunda bu renkler İstanbul’da güneş batarken belirir.

Önerilen renkler / Taksi #FFB308, gün batımı #FDA691, gölge #45547D, asfalt #242838.

**Taksiyi ilk bakışta tanı**

Bal sarısı gövde, koyu camlar, yanan tavan lambası ve arka kapıda küçük dama deseni. Pembe gökyüzü ile serin mavi gölgeler, sarı taksinin siluetini belirginleştirir.

**Yoldan kopmayan kamera**

Tanıtım karesinde taksiye alçaktan, arka çaprazdan bak. Sürüşte kamerayı yükseltip ortala. Önündeki dönüşü ve ikinci taksiyi, kokpitte de çıkış tabelasını görebilmelisin.

### 15 / Akıcı bir kokpit

Otogar çıkışında motor uğultusu, peron anonsu ve iki kısa telsiz sesi duyulur. Kokpitte en net görünen öğeler taksimetre, yol ve sıradaki dönüştür.

| Koşul | İlk test hedefi |
|---|---|
| Orta ve üst | 60 FPS. Bir kare için yaklaşık 16,7 milisaniye. Isınma kare hızını düşürüyorsa görüntü ayarlarını hafiflet. |
| Düşük güç | 30 FPS. Bir kare için yaklaşık 33,3 milisaniye. Pil tasarrufunu oyuncu da seçebilir. |
| Her cihaz | Yarım saat boyunca yoğun kavşak, harita geçişi, iç ve dış kamera ile aynı turu tekrarla. Çökme ve kayıt kaybı olmamalı. |

**Telefon zorlandığında**

Önce ayna yenilemesini ve uzaktaki gölgeleri azalt. Sonra yansımaları ve gereksiz çevre ayrıntılarını kıs. Son çare olarak görüntü çözünürlüğünü düşür. Yol işareti, dönüş oku ve aktif müşteri daima okunur kalsın.

**Her sürümde raporla**

Cihaz modeli, grafik ayarı, kare süreleri, en yavaş %1’in FPS değeri, bellek, pil ve ısı uyarıları kaydedilir. İlk ve son beş dakika karşılaştırılır. Hedefler cihaz ölçümüyle doğrulanır.

Kaynak numaraları 3, 4.

### 16 / Şehrin hafızası

İlk iki oyuncuyu yerel sunucuya bağlarız. Ardından kapalı testte, oyuncuların bilgisayarından bağımsız çalışan bir sunucuda gerçek internet bağlantısını sınarız.

**Telefon ne yapar?**

Unity 6.7 LTS, C# ve URP ile aracı, yakın çevreyi ve kokpiti gösterir. Direksiyona anında tepki verir. Sunucudan gelen konum düzeltmelerini yumuşak biçimde uygular.

**Sunucu ne yapar?**

Unity Dedicated Server ve Netcode for GameObjects ilk teknik adaylar. Sunucu tek bir yolcuyu tek araca ayırır, hareketi doğrular, ortak trafiği ve olayları yönetir. Telefonun bildirdiği ücreti kabul etmez.

**Kayıt nasıl korunur?**

Her seferin tek bir kimliği vardır. PostgreSQL’de sefer tamamlandığında ücret de aynı işlemde kayda geçer. Aynı istek tekrar gelirse sunucu önceki makbuzu döndürür.

**Bağlantı koparsa**

Sunucu aktif seferi 60 saniye saklar. Oyuncu dönerse güvenli bir noktadan devam eder. Dönmezse sefer kapanır. Tamamlanan seferlerin ücreti korunur.

**Canlıya geçiş**

Sunucuyu İstanbul’dan ölçülen gecikme, kesinti süresi ve yedekten geri dönüş başarısına göre seçeriz. Yük artarsa bölgeler ayrı sunuculara geçebilir. Şehir ve ekonomi ortak kalır.

Kaynak numaraları 5, 6, 7, 8.

### 17 / İlk oynanabilir sürüm

İki taksi Bayrampaşa’da aynı saati ve havayı paylaşır. Her sürücü kendi vardiyasını yönetir.

**00 / Hazırlığı kontrol et**

Önce bilgisayardaki araçları ve test telefonlarını belirle. Kurulum aşamasında boş sahneyi aç, testi çalıştır ve geri dönülebilir ilk kaydı al.

**01 / Direksiyonu dene**

Basit bir pistte iki kamera ve dokunmatik sürüş kur. Yeni oyuncu yönlendirme almadan hızlanıp durabilsin.

**02 / İki taksiyi bağla**

Bağımsız sunucuya iki uygulama bağlansın. Saatler eşleşsin. Biri çıkınca diğeri sürmeye devam etsin.

**03 / Bayrampaşa’yı ekle**

Otogar ve AVM çevresinde on rota ve taksi erişimini doğrula. Markaları süz. Bölgenin hava verisini bağla.

**04 / Serbest sürüşü dene**

Yağmurda bir sürücü çağrıyı pas geçsin, diğeri yolcu alsın. Ödeme bir kez yapılsın. İki sürücü de devam edebilsin.

**İlk takvim kararı**

Önce konuşulan 4-8 hafta, kalıcı dünya için doğrulanmış bir teslim tarihi değil. İlk üç aşama ile harita denemesinin ne kadar sürdüğünü ölçüp takvimi güncelleyeceğiz.

### 18 / Gerçek oyunculara açılış

İki telefonun saat dilimi farklı olsa da aynı sokaktaki yağmur, güneş ve sokak ışıkları eşleşmeli. Hava servisi kesildiğinde sürüş devam etmeli.

| Deneme | Geçiş ölçütü |
|---|---|
| Kayıt | Aynı ödeme isteği 10 kez yollanır. Tek makbuz ve tek bakiye artışı oluşur. |
| Bağlantı | Aynı yolcuyu iki sürücü ister. Biri işi alır. Diğeri yeni iş seçebilir. Kısa kopuşta aynı sefer geri yüklenir. |
| Telefon | En az bir iPhone ve bir Android’de 30 dakika test. Çökme ve kayıt kaybı sıfır olmalı. Kare ve ısı sonuçları ayrı raporlanır. |
| Yük | Yapay sürücüler tek kavşağa gelir. Sunucu gecikmesi, işlemci, bellek ve veri trafiği ölçülür. Sorun varsa son sağlam düzeye dönülür. |
| Kurtarma | Yedek boş bir deneme ortamına geri yüklenir. Örnek hesapların bakiyeleri ve durak üyelikleri karşılaştırılır. |

**Sonraki sürümler**

Önce kalıcı duraklar ve araç satın alma, sonra yeni semtler ve iskele çevresinde değişen talep. Yürüyüşü durak ve garajda deneyeceğiz.

**Mağaza öncesi**

Hesap kurtarma, şikâyet, engelleme, gizlilik ve hata izlemeyi denetle. Mekân izinlerini, harita ve hava atıflarını doğrula. Kritik para veya kayıt hatasıyla yayın yapma.

### 19 / Ne zaman para gerekir?

Yerel testte ek harcama hedefi 0 USD. Kapalı testte düşük gecikme ve güvenilir kayıt için ücretli sunucuya bütçe ayırabiliriz. Aylık tutar henüz belirlenmedi.

| Kalem | Bütçe kararı |
|---|---|
| Araçlar | Uygunluk koşulları sağlanırsa Unity Personal ücretsiz. Unity CLI için ek Unity AI aboneliği gerekmez. Mevcut Codex kotasıyla başla. |
| Görseller | Başlangıçta geçici modeller kullan. Lisanslı varlık gerekirse ilk öneri en fazla 50 USD. Satın alma için ayrıca karar verilir. |
| Sunucu | AWS Lightsail’ın genel IPv4 içeren Linux örnekleri aylık 12 USD (2 GB) ve 24 USD (4 GB). Ölçüm yapılmadan kapasite veya uygunluk sözü verilemez. |
| Mağazalar | Google Play kaydı bir defa 25 USD. Apple geliştirici üyeliği yıllık 99 USD. Bölgeye göre fiyatlar değişebilir. |

**Windows ve iPhone**

Yerel iOS derlemesi için macOS ve Xcode gerekir. Mac erişimi yoksa bulut derleme maliyetini ayrıca hesaplarız. Android test telefonu olup olmadığı henüz bilinmiyor.

**Henüz fiyatlanmayan giderler**

Harita dağıtımı, marka lisansı, veri aşımı, yedek, vergi, cihaz ve uzman emeği ayrıca hesaplanır. Hava verisi hesabı 9. sayfada. Satın alma yapılmadı.

Kaynak numaraları 9, 10, 11, 12, 13, 14.

### 20 / Kim ne yapacak?

Senin işin oyunu denemek ve deneyimi tarif etmek. “Viraja girince araba savruluyor” demen yeterli. Ekip bunu ölçülebilir bir düzeltme görevine çevirir.

**Geliştirme ve test**

Günlük işler için GPT-6.2 Sol, karmaşık sorunlar için varsa GPT-6.3 Astra öneriliyor. Codex erişimi varsa kodu düzenler ve testleri çalıştırır. Çalışan sürümler Git ile saklanır.

**Graphify ile kodu bulma**

Örneğin yağmurun taksimetreyi etkileyip etkilemediğini araştırırken ilgili kodu ve testleri buluruz. Kod deposu bağlı değilse aynı aramayı yerel dosyalarda yaparız.

**Caveman ile kısa rapor**

Önce sonucu ve test durumunu görürsün. Gerekirse telefonda deneyeceğin tek adımı ekleriz. Hata ayrıntıları ve önemli uyarılar korunur.

**Görsel üretim**

ChatGPT Images ile tasarım örnekleri hazırlanabilir. Oynanabilir modeller için Blender veya lisanslı varlıklar kullanılabilir. İlk prototipte ek yapay zekâ aboneliği planlanmıyor.

**Token tasarrufu**

Yeni oturum son durum özeti ve ilgili görevle başlar. Gerekirse başka dosyaları açarız. Gerçek tasarruf ancak benzer işlerin kullanım kayıtlarıyla ölçülebilir.

Kaynak numaraları 10, 15, 16.

### 21 / Başlangıç talimatı

KONTAK.md, proje kararlarını ve Codex görevlerini birlikte tutar. Başlarken dosyayı bilgisayardaki proje klasörüne koy ve bu klasörü Codex ile aç.

> **CODEX’E VERİLECEK İLK MESAJ**
>
> “KONTAK.md içinde “Çalışma düzeni” ve “G00 / Hazırlık raporu” bölümlerini oku. Yalnız G00’ı uygula. Kurulum yapma, kod yazma, hizmet açma. Hazır olanları ve tek sonraki adımı kısa Türkçeyle anlat.”

**İlk raporda ne görmelisin?**

Bilgisayarda kurulu araçlar, erişilebilen cihazlar ve henüz kontrol edilemeyen maddeler ayrı gösterilir. Codex bilgisayarına erişemiyorsa sistem özelliklerini görmüş gibi davranmaz.

**Her oturum nasıl bitecek?**

Kod değişince son çalışan sürüm, testler, engeller ve sıradaki adım kısa bir özete yazılır. G00 aşamasında yalnızca sohbetten bilgi alırsın.

**20 Aralık 2026 itibarıyla**

Sıradaki adım G00. Hazırlık kontrolü için Graphify gerekmez. Henüz oyun, sunucu veya marka izni yok.

### 22 / Harita ve geliştirme

Erişim 19 Aralık 2026. Kullanımdan önce güncel koşulları yeniden doğrula.

1. [OpenStreetMap / Telif, katkı sahipleri ve ODbL](https://www.openstreetmap.org/copyright)
2. [Geofabrik / Türkiye yol ve bina verisi](https://download.geofabrik.de/europe/turkey/)
3. [Unity Profiler / Hedef cihazdan ölçüm alma](https://docs.unity.com/en-us/engine/6000.7/manual/analysis/profiler/profiling-applications/profiling-target-device)
4. [Unity URP / Grafik yükünü azaltma seçenekleri](https://docs.unity.com/en-us/engine/6000.7/manual/analysis/graphics-performance-profiling/in-urp/optimize-for-better-performance)
5. [Unity 6.7 LTS / Sürüm duyurusu](https://unity.com/blog/unity-6.7-lts-is-now-available)
6. [Unity Dedicated Server / Bağımsız oyun sunucusu](https://docs.unity.com/en-us/engine/6000.7/manual/platform-specific/dedicated-server/introduction)
7. [Unity Netcode / Çok oyunculu bağlantı paketleri](https://docs.unity.com/en-us/multiplayer/netcode/netcode)
8. [PostgreSQL / İşlemin kalıcı olarak kaydedilmesi](https://www.postgresql.org/docs/current/sql-commit.html)
9. [Unity Personal / Gelir ve finansman koşulları](https://unity.com/products/unity-personal)
10. [Unity CLI / Lisans ve otomasyon kapsamı](https://docs.unity.com/en-us/unity-cli/replace-mcp-server-unity-cli)
11. [AWS Lightsail / Linux paketleri ve trafik sınırları](https://aws.amazon.com/lightsail/pricing/)
12. [Google Play / Geliştirici kayıt ücreti](https://support.google.com/googleplay/android-developer/answer/6112435?hl=tr)
13. [Apple Developer / Yıllık üyelik ve yerel fiyatlar](https://developer.apple.com/programs/enroll/)
14. [Unity ile iOS / Mac ve bulut derleme seçenekleri](https://docs.unity.com/en-us/engine/6000.7/manual/platform-specific/iphone/ios-building-and-delivering/build-process)
15. [OpenAI / Codex ve ChatGPT için model seçimi](https://learn.chatgpt.com/docs/model-selection)
16. [Unity ve Codex / Resmî eklenti ve görev kapsamı](https://docs.unity.com/en-us/ai/unity-plugin/about-unity-plugin)

### 23 / Şehir verileri ve haklar

Erişim 19 Aralık 2026. Kullanımdan önce güncel koşulları yeniden doğrula.

17. [İBB Gençlik ve Spor / Otogar ve Yahya Kemal Caddesi](https://genclikspor.ibb.istanbul/ibb-genclik-ofisi-buyuk-istanbul-otogari/)
18. [Forum İstanbul / İletişim ve Paşa Caddesi](https://forumistanbul.com.tr/iletisim)
19. [IANA / Europe/Istanbul saat dilimi](https://data.iana.org/time-zones/tzdb/europe)
20. [WeatherAPI.com / Ölçüm zamanı ve hava durumu](https://www.weatherapi.com/docs/realtime-api/)
21. [WeatherAPI.com / Gün doğumu ve gün batımı](https://www.weatherapi.com/docs/astronomy-api/)
22. [WeatherAPI.com / Ücretsiz plan ve sorgu sınırları](https://www.weatherapi.com/pricing)
23. [WeatherAPI.com / Lisans, kaynak ve kullanıcı uyarısı](https://www.weatherapi.com/terms)
24. [WeatherAPI.com / Son ölçüm ile sorgu saati farkı](https://blog.weatherapi.com/observation-age-real-time-weather-api-accuracy/)
25. [6769 sayılı SMK / Madde 7 • Marka hakkının kapsamı](https://www.mevzuat.gov.tr/mevzuatmetin/1.5.6769.pdf)
26. [5846 sayılı FSEK / Madde 4, 40 ve 52 • Eser ve izinler](https://www.mevzuat.gov.tr/mevzuatmetin/1.3.5846.pdf)
27. [OSM Foundation / Oyunlarda kaynak gösterimi](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines)
28. [ODbL 1.0 / 4.4 ve 4.6 • Türetilmiş veri tabanı](https://opendatacommons.org/licenses/odbl/1-0/)
29. [TÜRKPATENT / Marka araştırması için başlangıç](https://www.turkpatent.gov.tr/)
