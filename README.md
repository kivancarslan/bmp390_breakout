# BMP390 Breakout

Bosch BMP390 barometrik basınç sensörü için I²C breakout kartı. Altium Designer ile tasarlandı.

- **Boyut:** 20 × 18 mm, 2 katman
- **Arayüz:** I²C (adres 0x76 / 0x77, JP1 ile seçilir)
- **Besleme:** 1.8–3.3V. VDD ve VDDIO ayrı beslenebilir; JP2 ile birleştirilir.
- **Durum:** Tasarım tamamlandı, DRC temiz. Henüz üretilmedi.

## Pin dizilimi

**J1 (1×6, 2.54 mm)**

| Pin | Sinyal |
|---|---|
| 1 | VDD |
| 2 | GND |
| 3 | VDDIO |
| 4 | SDA |
| 5 | SCL |
| 6 | INT |

**JP1: I²C adresi**

| Jumper | Adres |
|---|---|
| 1–2 | 0x76 |
| 2–3 | 0x77 |

**JP2: VDD–VDDIO birleştirme.** Takılıyken tek besleme yeterli. Çıkarıldığında VDD ve VDDIO ayrı beslenir.

## Kullanım uyarıları

- **5V vermeyin.** Kartta regülatör yok; sensörün besleme sınırı yaklaşık 3.6V.
- **JP2 takılıyken VDD ve VDDIO'ya farklı gerilim vermeyin.** İki kaynak jumper üzerinden kısa devre olur.
- **JP1'i takılı bırakın.** Jumper yokken SDO boşta kalır ve I²C adresi belirsiz olur.

## Malzeme listesi

| Ref | Parça | MPN |
|---|---|---|
| U1 | Basınç sensörü | Bosch Sensortec BMP390 |
| C1, C2 | 100 nF, 16V, X7R, 0402 | Yageo CC0402KRX7R7BB104 |
| R1, R2 | 4.7 kΩ, %1, 0402 | Panasonic ERJ-2RKF4701X |
| J1 | 1×6 header, 2.54 mm | Würth 61300611121 |
| JP1 | 1×3 header, 2.54 mm | Würth 61300311121 |
| JP2 | 1×2 header, 2.54 mm | Würth 61300211121 |

## Dosyalar

| Dosya | İçerik |
|---|---|
| `bmp390_breakout.PrjPcb` | Altium projesi |
| `bmp390_breakout.SchDoc` | Şematik |
| `bmp390_breakout.PcbDoc` | PCB |
| `bmp390_breakout.SchLib` / `.PcbLib` | Proje kütüphaneleri |

Datasheet: [BMP390 (Bosch Sensortec)](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmp390-ds002.pdf)
