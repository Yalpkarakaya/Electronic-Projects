# Eksik parçalar

Mart 2026 DigiKey siparişinde olmayan, şematik/PCB düzeltmeleriyle yeni eklenen ya da değeri değişen parçalar. Güncelleme: 17 Aralık 2026.

## Sipariş edilecek (DigiKey)

| Parça no | Ne | Adet | Nerede / görevi |
|---|---|---|---|
| WSL2512R2500FEA (Vishay Dale) | Direnç, 0.25 Ω ±%1, 1 W, metal şerit (katı metal alaşım), TCR ±75 ppm/°C, 2512 kılıf, AEC-Q200 | 1 (+1 yedek) | Rfw: aşırı akımda Qfw açılınca bobin akımını söndüren freewheel direnci. Eski SEWF5930F1L00P9 (1 mΩ) yerine. Footprint FP-RMCF2512-IPC_C |
| GRM32EC72A106KE05L (Murata) | Seramik kondansatör (MLCC), 10 µF ±%10, 100 V, X7S dielektrik, 1210 kılıf | 2 | C41, C42: LMG_buck VIN–Pgnd. Köprünün hemen yanındaki yüksek frekans giriş dekuplajı; anahtarlama döngüsünü kısaltır |
| ERA-2AEB513X (Panasonic) | İnce film direnç, 51 kΩ ±%0.1, TCR ±25 ppm/°C, 1/16 W, 0402 kılıf | 1 | R14: Vout ölçüm bölücüsünün üst direnci (MCU ADC'ye 12 V → ~1.97 V) |
| ERA-3ARW103V (Panasonic) | İnce film direnç, 10 kΩ ±%0.05, TCR ±10 ppm/°C, 1/10 W, 0603 kılıf | 1 | R18: Vout ölçüm bölücüsünün alt direnci |

## Alternatif alırken asgari şartlar

### Rfw (0.25 Ω)
- Değer 0.22–0.33 Ω arası kabul. Değer düştükçe söndürme uzar (0.25 Ω'da 35 A → 8 A ≈ 50 µs), yükseldikçe enerjinin bir kısmı Cout'a gider.
- Tek darbe dayanımı: 35–40 A tepe, ~50 µs, 5–7 mJ, anlık güç 300–400 W. Bunu ancak metal şerit / metal eleman dirençler kaldırır. **Kalın film (thick film) 2512 kullanma**, bu darbeyi kaldırmaz.
- Sürekli güç ≥ 1 W (normalde akım geçmez; hiccup ≥ 20 ms ile ortalama ~0.3 W).
- 2512 kılıf, ped ölçüsü FP-RMCF2512-IPC_C ile uyumlu (terminal genişliği ~0.5–0.8 mm). AEC-Q200 tercih.
- Tolerans ±%1 yeterli, TCR önemsiz.

### C41, C42 (10 µF 100 V)
- Gerilim sınıfı en az 63 V, tercihen 100 V. Giriş 36 V'a çıkıyor; anahtarlama çınlaması da üstüne biniyor.
- Dielektrik X7R veya X7S. Y5V/Z5U kullanma (DC bias ve sıcaklıkla kapasite çöker).
- 36 V DC bias altında kalan kapasiteye bak (Murata SimSurfing, TDK SEAT, Samsung eğrileri). Alternatifin 36 V'taki etkin kapasitesi GRM32EC72A106KE05L'ninkine eşit ya da büyük olmalı. Aynı değer ama 50 V sınıfı parçada 36 V'ta kapasite çok daha düşük kalır.
- 1210 kılıf (pedler buna göre). Daha büyük kılıf (1812) ped değişikliği ister.

### R14, R18 (Vout bölücü)
- İnce film (thin film). Kalın film olmasın.
- Tolerans en fazla ±%0.1, TCR en fazla ±25 ppm/°C. İkisi aynı seriden olursa sıcaklıkla birlikte kayarlar, oran daha kararlı kalır.
- Kılıflar şematikteki gibi: R14 0402, R18 0603. Güç önemsiz (< 3 mW).
- Oran 51k / 10k korunmalı. Başka değer seçilirse firmware'deki Vout ölçek katsayısı da değişmeli.

## Elde olanla karşılananlar (sipariş gerekmez)

| Şematikteki parça | Ne | Yerine kullanılacak (siparişte var) | Nerede | Not |
|---|---|---|---|---|
| ERJ-2RKF1002X | Kalın film direnç 10 kΩ ±%1, 0402 | ERA-2AEB103X: ince film 10 kΩ ±%0.1, 0402 (25 adet) | R13, R22–R26: pull-up/pull-down ve seri dirençler | Güç ≤ 15 mW, 1/16 W yeterli |
| CL21B104KCFNNNE | MLCC 100 nF 100 V X7R, 0805 | CL21B104KBCNNNC: 100 nF 50 V X7R, 0805 | C43: VIN–Pgnd, en yakın yüksek frekans dekuplajı | 36 V girişte 50 V sınırında marj az; mümkünse 100 V'luk alınır |
| CL32B226KAJNNNE | MLCC 22 µF 25 V X7R, 1210 | Aynı parça (10 adet) | C44, C45: Vout_lmg–Pgnd çıkış dekuplajı | 12 V çıkışta yeterli |
| RC1206FR-0747RL | Kalın film direnç 47 Ω ±%1, 1206 | Aynı parça (25 adet) | R20 | Değer değişmedi (47 Ω kalıyor) |
| RN73R1ETTP1303B25 / ERA-2AEB103X | İnce film 130 kΩ ±%0.1 / 10 kΩ ±%0.1 | Aynı parçalar | R2 (130k), R3 (10k): Vin ölçüm bölücüsü | Yerleri değişti |
| MFCR2512F3R30Q9R | Direnç 3.3 Ω ±%1, 2512 | Aynı parça | R11 | Yalnız şematik parametresi düzeltildi |

## Artık kullanılmayan

- ERA-3ARW513V 51 kΩ 0603 (R18 artık 10 kΩ)
- SEWF5930F1L00P9 Rfw konumunda (akım ölçüm şöntlerinde kullanılmaya devam edebilir)

## Freewheel için firmware şartı

Rfw 0.25 Ω ile tek freewheel olayı en fazla ~5 mJ (35 A'den). Freewheel bitince PWM hemen yeniden açılırsa kısa devrede olay ~60 µs'de bir tekrarlar ve Rfw'ye ~85 W ortalama biner. Yeniden deneme aralığı en az 20 ms (hiccup) olmalı ya da çıkış kilitli kapanmalı.
