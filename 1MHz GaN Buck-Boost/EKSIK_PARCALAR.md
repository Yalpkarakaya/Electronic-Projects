# Eksik parçalar

Mart 2026 DigiKey siparişinde olmayan, şematik/PCB düzeltmeleriyle yeni eklenen ya da değeri değişen parçalar. Güncelleme: 17 Aralık 2026.

## Sipariş edilecek (DigiKey)

| Parça no | Değer / kılıf | Adet | Nerede | Not |
|---|---|---|---|---|
| WSL2512R2500FEA (Vishay Dale) | 0.25 Ω 1 % 1 W, 2512 metal şerit, AEC-Q200 | 1 (+1 yedek) | Rfw, freewheel direnci | Eski SEWF5930F1L00P9 (1 mΩ) yerine. Footprint FP-RMCF2512-IPC_C |
| GRM32EC72A106KE05L (Murata) | 10 µF 100 V X7S, 1210 | 2 | C41, C42: LMG_buck VIN–Pgnd | Yeni yerel giriş kapasitörleri |
| ERA-2AEB513X (Panasonic) | 51 kΩ 0.1 %, 0402 | 1 | R14: Vout bölücü üst | R14/R18 değerleri yer değiştirdi, kılıflar farklı |
| ERA-3ARW103V (Panasonic) | 10 kΩ 0.05 %, 0603 | 1 | R18: Vout bölücü alt | 〃 |

## Elde olanla karşılananlar (sipariş gerekmez)

| Şematikteki parça | Yerine kullanılacak (siparişte var) | Nerede | Not |
|---|---|---|---|
| ERJ-2RKF1002X 10 kΩ 0402 | ERA-2AEB103X 10 kΩ 0.1 % 0402 (25 adet) | R13, R22–R26 | Güç ≤ 15 mW, 1/16 W yeterli |
| CL21B104KCFNNNE 100 nF 100 V 0805 | CL21B104KBCNNNC 100 nF 50 V 0805 | C43: VIN–Pgnd | 36 V girişte 50 V sınırında marj az; mümkünse 100 V'luk alınır |
| CL32B226KAJNNNE 22 µF 25 V 1210 | Aynı parça (10 adet) | C44, C45: Vout_lmg–Pgnd | – |
| RC1206FR-0747RL 47 Ω 1206 | Aynı parça (25 adet) | R20 | Değer değişmedi (47 Ω kalıyor) |
| RN73R1ETTP1303B25 130 kΩ / ERA-2AEB103X 10 kΩ 0402 | Aynı parçalar | R2 (130k), R3 (10k) | Vin bölücüde yerleri değişti |
| MFCR2512F3R30Q9R 3.3 Ω 2512 | Aynı parça | R11 | Yalnız şematik parametresi düzeltildi |

## Artık kullanılmayan

- ERA-3ARW513V 51 kΩ 0603 (R18 artık 10 kΩ)
- SEWF5930F1L00P9 Rfw konumunda (akım ölçüm şöntlerinde kullanılmaya devam edebilir)

## Freewheel için firmware şartı

Rfw 0.25 Ω ile tek freewheel olayı en fazla ~5 mJ (35 A'den). Freewheel bitince PWM hemen yeniden açılırsa kısa devrede olay ~60 µs'de bir tekrarlar ve Rfw'ye ~85 W ortalama biner. Yeniden deneme aralığı en az 20 ms (hiccup) olmalı ya da çıkış kilitli kapanmalı.
