# KONTAK

**Bayrampaşa’da iki taksi, tek şehir.** İstanbul’un gerçek yol ağında geçen çevrimiçi bir taksi oyunu. iPhone ve Android için tasarlanıyor.

## İlk deneme

İki sürücü ayrı taksilerle otogarın çıkışında buluşur. Biri yolcu alır, diğeri paydosa geçip yanında gezebilir. Yolculuk bittiğinde sürücüler bulundukları yerde kalır. Bu bir kabul denemesidir. Oyuncu dilediği yöne gidebilir.

- **Sürüş** — Yatay dokunmatik kontrol, otomatik vites, kokpit ve takip kamerası.
- **Şehir** — Altıntepsi ve otogar çevresinde 1:1 yol ağı. Kocatepe bağlantısı doğrulanınca bölge genişler.
- **Saat ve hava** — İstanbul saati herkes için aynı hızda akar. Güncel hava verisini sunucu paylaşır. Oyuncunun GPS konumuna gerek yok.
- **Seferler** — Sokaktan veya telsizden yolcu alınabilir. Pas geçmek ücretsizdir. Hikâye zinciri ve zorunlu rota yoktur.
- **Ekonomi** — Sunucu bir yolcuyu tek taksiye ayırır. Aynı teslim isteği tekrarlandığında ikinci bir ödeme oluşmaz.

## Nereden başlamalı?

Önce [son durumu](ILERLEME.md) kontrol et. Ardından [ana geliştirme promptunda](KONTAK_PROMPT.md) yalnız etkin işin bölümünü aç. [Çalışma kuralları](AGENTS.md) tüm aşamalarda geçerli. [Oyun tasarımı ve 31 kabul senaryosu](KONTAK.md) ayrıntılı başvuru kaynağıdır.

| Aşama | Beklenen sonuç |
| --- | --- |
| G00 | Geliştirme bilgisayarının mevcut araçları ve eksiklerinin salt okunur kontrolü |
| G00B | Uyumlu Unity, C# ve URP ile yeniden açılabilen boş proje |
| G01 | Bir tur, duruş, geri vites ve on kamera geçişi |
| G02 | Bağımsız sunucu, iki sürücü ve ortak İstanbul saati |
| G03 ve G03B | Bayrampaşa yol ağı, erişim denetimi, gün ışığı ve hava verisi |
| G04 | Serbest vardiya, tekil ödeme ve bağlantı kopunca aynı sefere dönüş |
| G05 | iPhone ve Android’de 30 dakika sürüş, kare süresi ve ısı ölçümü |
| G06–G08 | Duraklar, dinamik talep, yük testi ve semtler arası geçiş |

İlk teslim, tasarım ve geliştirme belgelerini içerir. Henüz çalıştırılabilir Unity sahnesi yok. Hedefler orta ve üst sınıf cihazlarda 60 FPS, düşük güçte 30 FPS. Sonuçlar cihazda ölçülecek.

## Kaynaklar ve erişim

Graphify’da yalnız bu depoyu sorgula. Ana dalın son kaydıyla dizin uyuşmuyorsa değişen dosyaları yerel kopyada denetle. Harita için OpenStreetMap, hava için WeatherAPI.com ilk adaylar. Gerçek veriyi ve örnek veriyi ayır. Harita, marka, ses ve diğer içerikler için lisans kaydını dağıtımdan önce doğrula.

Özel anahtarları, kullanıcıya ait cihaz raporlarını, ham konum verilerini ve imzalama dosyalarını sürüm kontrolüne ekleme.
