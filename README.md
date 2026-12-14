# Rüzgar Sensörü Okuma ve Kayıt Arayüzü — LabVIEW

Rüzgar hızı ve yönü sensöründen gelen veriyi okuyan, canlı gösteren ve CSV'ye
kaydeden LabVIEW uygulaması. FPGA tarafında sinyal okuma, host tarafında arayüz
ve veri kaydı.

LabVIEW 2014 ile geliştirildi.

![Çalışan arayüz](ruzgar/çalışanproje.jpg)

## Arayüz ne gösteriyor

| Gösterge | Ne |
|---|---|
| **Rüzgar Yönü** | 0–360° pusula kadranı |
| **Rüzgar Hızı** | 0–20 m/s kadran + zaman grafiği |
| **Hız / Yön Sensör Durumu** | Her iki sensörün sağlık LED'i |
| **Paket No** | Gelen ölçümün sıra numarası — paket kaybı buradan görülür |
| **Kaydedilen Dosya** | CSV çıktısının yolu |

`DURDUR` düğmesi döngüyü sonlandırır ve dosyayı kapatır.

## Ölçüm paketi

Sensörden gelen her ölçüm şu alanları taşır:

| Alan | Açıklama |
|---|---|
| `raw_speed` | Ham hız değeri (sensör birimi) |
| `raw_direction` | Ham yön değeri |
| `wind_speed_ms` | Hesaplanmış hız, m/s |
| `wind_direction_deg` | Hesaplanmış yön, derece |
| `speed_status` | Hız sensörü durumu |
| `direction_status` | Yön sensörü durumu |
| `sequence_number` | Paket sıra numarası |
| `measurement_time_ms` | Ölçüm zaman damgası, ms |

Ham ve hesaplanmış değerlerin **ikisi birden** kaydediliyor. Sebebi: dönüşümde bir
sorun çıkarsa ham veriden geri gidilebilsin. Sadece hesaplanmış değeri saklasaydın
ölçeklemedeki bir hatayı sonradan düzeltemezdin.

`sequence_number` da benzer bir amaç taşıyor — veri akışında boşluk olup olmadığı
ancak paket numarası takip edilerek anlaşılır.

## Dosyalar

| Yol | Ne |
|---|---|
| `ruzgar/Main_UI.vi` | Ana arayüz ve kayıt döngüsü |
| `ruzgar/Main_UI_EskiTestVersiyon.vi` | Önceki test sürümü |
| `ruzgar/Wind_Measurement.ctl` | Ölçüm paketi tip tanımı (cluster) |
| `ruzgar/Wind_Status.ctl` | Sensör durum tip tanımı |
| `ruzgar/Test_Veri_Uret.v.vi` | Sensör olmadan test için sahte veri üretir |
| `ruzgar/Ruzgar_UI.lvproj` | Proje dosyası |
| `eval/FPGA-main.vi` | FPGA tarafı — sinyal okuma |
| `FPGA Bitfiles/*.lvbitx` | Derlenmiş FPGA bitfile'ları |

`Test_Veri_Uret.v.vi` ayrıca duruyor çünkü FPGA derlemesi uzun sürüyor; arayüz
üzerinde çalışırken donanıma bağlanmadan test edebilmek gerekiyordu.

## FPGA bitfile'ları neden depoda

Normalde derlenmiş çıktılar depoya konmaz. Burada konuldu çünkü LabVIEW FPGA
derlemesi saatler sürebiliyor — bitfile olmadan projeyi açan biri donanımı
çalıştırmak için baştan derlemek zorunda kalır.

## Kayıt biçimi

Ölçümler noktalı virgülle ayrılmış metin olarak yazılıyor:

```
%d;%d;%.2f;%.1f;%s;%s;%d
```

Döngü 1000 ms aralıkla çalışıyor, yani saniyede bir satır.

## Çalıştırma

1. LabVIEW 2014 veya üstüyle `ruzgar/Ruzgar_UI.lvproj` dosyasını aç
2. `Main_UI.vi` içinde **Kaydedilen Dosya** alanına çıktı yolunu ver
3. Çalıştır

Donanım bağlı değilse `Test_Veri_Uret.v.vi` ile sahte veri üzerinden arayüzü
deneyebilirsin.

---

*Staj çalışması kapsamında geliştirildi.*
