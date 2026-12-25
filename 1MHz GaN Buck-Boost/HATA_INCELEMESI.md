# 1 MHz GaN Buck-Boost: kart incelemesi (25 Aralık 2026)

`Altium/` klasöründeki şema ve kart, 7 Temmuz 2026 tarihli sürüm üzerine düzeltildi. Yerleşim, yollar ve padler o sürümle aynı. Klasörün önceki hâli git geçmişinde (371bc95).

PLECS modeli ve denetleyici kodu bu incelemede değiştirilmedi.

## Düzeltilenler (şema ve kartta birlikte)

| Parça | Hata | Hesap | Şimdi |
| --- | --- | --- | --- |
| R12, R14 (Vout ADC; önceki sürümde R14, R18) | Bölücü tersti, üstte 10k, altta 51k | 12.1 V × 51/61 = 10.1 V STM32 pinine giderdi | Üstte 51k (ERA8ARW513V), altta 10k (ERA2AEB103X): 1.98 V. Temmuz sürümünden geldi |
| R2, R3 (Vin ADC) | Önceki sürümde bölücü tersti. Temmuz sürümünde parçalar yer değiştirmiş, Comment alanları eski kalmıştı | 36 V × 130/140 = 33.4 V STM32 pinine giderdi | R2 = 130k (RN73R1ETTP1303B25), R3 = 10k (ERA2AEB103X): 2.57 V |
| C9, C28 (ADC girişleri) | 100 nF ölçümü yaklaşık 1 ms geciktiriyordu | 9.29k × 100 nF = 0.93 ms ve 8.36k × 100 nF = 0.84 ms | 470 pF 50 V C0G 0805 (CL21C471JBANNNC), yaklaşık 4 µs |
| R13 (Qsd kapı pull-up) | 1k 0402, 100 mW sınırını aşıyordu | 13² / 1000 = 169 mW | 10k (ERJ-2RKF1002X), 17 mW. Qsd daha yavaş açılır |
| R11 (Qfw kapı direnci) | Comment 3.3 Ω, kütüphane bağlantısı 13 kΩ parçaya gidiyordu. Malzeme listesi 13 kΩ öneriyordu | | 3.3 Ω (MFCR2512F3R30Q9R), yanlış bağlantı kaldırıldı |
| Rinsense, R_Lsense, Routsense | Comment 1 mΩ, parça numarası 0.3 mΩ (PSR500HTQFD0L30) | 0.3 mΩ takılırsa akım 3.3 kat az okunur | SEWF5930F1L00P9, 1 mΩ |
| LM74700-1, LM74700-2 | Üretici parça numarası SMAJ40A-TR (TVS diyot) yazıyordu | | LM74700QDBVTQ1, TVS verileri silindi |

Temmuz sürümünden gelen diğer farklar: LMR36520 PG pini Pgnd'ye bağlı, `CON?` başlığının adı CON1.

## Doğrulama

- Şema ve karttan ayrı ayrı net listesi çıkarıldı: 57 netin 57'si aynı.
- 89 parçanın tamamında Comment, kütüphane parçası, kılıf, benzersiz kimlik ve parametreler şema ile kartta aynı.
- Kart dosyası KiCad 7'nin Altium okuyucusuyla açıldı. Temmuz sürümüne göre yalnız R2, R3, R13, C9 ve C28'in Comment alanı farklı, 911 iz parçası aynı.
- Altium Designer'da açılmadı, DRC çalıştırılmadı.

`LMG5200.BomDoc` değiştirilmedi. Altium'da açılıp kaydedilince listeyi şemadan yeniler.

## Altium'da yerleşim gerektirenler (yapılmadı)

Kart bunlar yapılmadan üretilmemeli.

1. **LMG_buck VIN kondansatörleri:** şöntten sonra VIN hattında hiç kondansatör yok, en yakın seramik C7 yaklaşık 50 mm uzakta. VIN ile Pgnd arasına, modülün dibine 2 × 10 µF 100 V X7S 1210 (GRM32EC72A106KE05L) ve 100 nF 100 V eklenmeli. C3-C6 elektrolitikleri 2.9 A rms dalgalanma akımını tek başına taşıyamaz (tanesi 95 mA).
2. **CON1:** başlıkta GND pini yok. GND pini, dört PWM hattına ve Q3 bazına 10k pull-down eklenmeli.
3. **Rfw:** takılı parça 1 mΩ ya da altı. Değer seçildikten sonra kılıfı da değişecek.

## Tasarım kararı bekleyenler

- **Rfw değeri:** modelde 1 Ω, kod açıklamasında 0.25 Ω.
- **L1:** 22.9 A'de doyuyor, koruma eşikleri 25 A ve 35 A.
- **Donanım aşırı akım yolu:** modeldeki "Cut" devresi kartta yok, Freewheel pinini süren yazılım çıkışı da yok.
- **TVS:** SMAJ40CA 64.5 V'ta kırpıyor, arkasındaki kondansatörler 50 V.
- **Akım ölçüm referansı:** kartta netin adı STM_1V, kod 1.1 V bekliyor. Fark 2 A sabit hata demek.
- **Deşarj devresi:** modelde var, kartta yok.

Eleman sınırları Altium'daki parça bilgisinden alındı, üretici veri sayfalarıyla tek tek doğrulanmadı.
