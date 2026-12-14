# Kablosuz Rüzgâr Ölçüm Sistemi — LabVIEW Arayüzü

ESP32 tabanlı kablosuz bir rüzgâr hızı/yönü ölçüm sisteminin host tarafı. Seri
porttan gelen ölçüm paketlerini ayrıştırır, canlı gösterir, doğrular ve CSV'ye
kaydeder.

LabVIEW 2014 SP1 ile geliştirildi.

![Çalışan arayüz](ruzgar/çalışanproje.jpg)

## Sistem mimarisi

```
rüzgâr sensörü → ESP32 düğüm ──ESP-NOW mesh──→ master ESP32 ──UART──→ LabVIEW
                                                          115200 8N1, COM11
```

Sahadaki düğümler ölçümü ESP-NOW ile kablosuz aktarıyor, master ESP32 bunları
seri porttan host bilgisayara veriyor. Bu depo **LabVIEW tarafını** içeriyor.

## Veri akışı

Master ESP32'den satır satır şu biçimde veri geliyor:

```
DATA | ID=... | Speed=... | Direction=...
```

LabVIEW tarafında sırasıyla:

1. **VISA seri okuma** — 115200 baud, 8N1, COM11, satır sonu karakterine göre
2. **Scan From String** ile alanlara ayrıştırma
3. **Paket doğrulama** — geçersizse atla, döngüyü durdurma
4. **Gösterge güncelleme** — kadranlar, grafik, durum LED'leri
5. **Format Into String** ile CSV'ye yazma (ilk iterasyonda başlık satırı)

## Arayüz

| Gösterge | Ne |
|---|---|
| **Rüzgâr Yönü** | 0–360° pusula kadranı |
| **Rüzgâr Hızı** | 0–20 m/s kadran + zaman grafiği |
| **Hız / Yön Sensör Durumu** | Sensör sağlık LED'leri |
| **Paket No** | Sıra numarası — paket kaybı buradan görülür |
| **Kaydedilen Dosya** | CSV çıktı yolu |

## Çözülen sorunlar

Geliştirme sırasında karşılaşılan ve giderilen başlıca sorunlar:

**Arayüz donması.** Döngü bekleme süresi fazlaydı ve seri tampon doluyordu;
bekleme **20 ms**'ye düşürülünce düzeldi.

**Türkçe karakter bozulması.** CSV'deki Türkçe karakterler yanlış görünüyordu;
**Windows-1254** kodlamasıyla giderildi.

**Yerel ayar uyumsuzluğu.** Türkçe Windows'ta ondalık ayıracı virgül olduğu için
sütun ayracı olarak **noktalı virgül** seçildi. CSV'nin farklı bölgesel ayarlarda
doğru açıldığı ayrıca kontrol edildi.

**Sürücü uyumsuzluğu.** NI **sbRIO-9636**, LabVIEW 2014 SP1 ile uyumlu
çalışmıyordu; **NI-RIO Legacy 14.0.1** ve NI Developer Suite 2015 kurulumlarıyla
çözüldü.

## Hatalı paket testleri

Gerçek sensör gelmeden önce doğrulama mantığı **kasıtlı bozuk paketlerle** sınandı:

- Senkron baytının kaybolması
- Beklenenden kısa paket
- Beklenenden uzun paket

Sonuç: geçersiz paketler ana döngüyü durdurmadan güvenle atlanıyor, yalnızca
geçerli olanlar göstergelere ve kayda gidiyor.

`Test_Veri_Uret.v.vi` bu amaçla yazıldı — donanıma bağlanmadan uçtan uca
(üretim → ayrıştırma → gösterge → loglama) test yapabilmek için. Üretilen
değerler min/max sınırlarıyla gerçekçi aralıkta tutuluyor.

## Dosyalar

| Yol | Ne |
|---|---|
| `ruzgar/Main_UI.vi` | Ana arayüz, ayrıştırma ve kayıt döngüsü |
| `ruzgar/Main_UI_EskiTestVersiyon.vi` | Önceki test sürümü |
| `ruzgar/Wind_Measurement.ctl` | Ölçüm paketi tip tanımı (cluster) |
| `ruzgar/Wind_Status.ctl` | Sensör durum tip tanımı |
| `ruzgar/Test_Veri_Uret.v.vi` | Simüle veri üreteci (hatalı paket senaryoları dahil) |
| `ruzgar/Ruzgar_UI.lvproj` | Proje dosyası |
| `eval/` | NI RIO Eval Kit çalışmaları — encoder sayma, E-Stop, LCD kontrolü (FPGA) |
| `ornek_veri/` | Örnek CSV kayıtları |

## Örnek veri

`ornek_veri/` içinde 8 CSV var. **Simüle test verisidir**, gerçek saha ölçümü
değil — sistem gerçek sensör entegrasyonuna geçmeden önce kaydedildi.

İki farklı sütun düzeni görülüyor, biçim geliştirme sırasında değişmiş:

```
raw_speed;raw_direction;wind_speed_ms;wind_direction_deg;speed_status;direction_status;sequence_number;measurement_time_ms
```

```
sequence_number;measurement_time_ms;wind_speed_ms;wind_direction_deg;status
```

Ham ve hesaplanmış değerlerin **ikisi birden** saklanıyor: dönüşümde bir sorun
çıkarsa ham veriden geri gidilebilsin diye. Sadece hesaplanmışı saklasaydın
ölçeklemedeki bir hatayı sonradan düzeltemezdin.

Ayraç `;`, ondalık ayıracı `,` (Türkçe yerel ayar).

## Çalıştırma

1. LabVIEW 2014 SP1 veya üstüyle `ruzgar/Ruzgar_UI.lvproj` dosyasını aç
2. `Main_UI.vi` içinde COM portunu ve **Kaydedilen Dosya** yolunu ayarla
3. Çalıştır

Donanım yoksa `Test_Veri_Uret.v.vi` ile simüle veri üzerinden arayüzü
deneyebilirsin.

---

*Unirobotics Ar-Ge Ofisi'nde yürütülen staj çalışması kapsamında geliştirildi.*
