# 1 MHz GaN Buck-Boost: hata incelemesi (24 Aralık 2026)

İncelenen sürüm: `main` (371bc95). Altium için ayrıca taslak PR #2'deki 7 Temmuz 2026 sürümüne bakıldı.
Satır numaraları düzeltme öncesi dosyalara aittir: `OUT` = `Output_Function_V8.2.txt`, `DECL` = `Code_Declaration_V8.2.txt`, `START` = `Start_Function_V8.2.txt`. "Model" = `LMG5200-V8_2.plecs` içindeki C-Script (V8.23).

Durum işaretleri:

- **Düzeltildi:** V8.24 kodunda, `.txt` dosyalarında ve modelin içinde.
- **Altium'da elle / PLECS'te elle:** yapılacak değişiklik aşağıda yazılı, dosyaya dokunulmadı.
- **Karar:** seçim gerektiriyor.

Yöntem: kod gcc ile derlendi ve anahtarlamalı bir güç katı benzetiminde (modeldeki eleman değerleriyle, C dilinde ayrı yazıldı) çalıştırıldı. PLECS'te ve gerçek kartta çalıştırılmadı. Altium dosyalarından net listesi çıkarılıp devre elle izlendi.

## 1. Donanımı yakabilir

### 1.1 Kart (Altium)

| No | Yer | Hata | Hesap | Yapılacak | Durum |
| --- | --- | --- | --- | --- | --- |
| K1 | R2, R3 (Vin ADC) | Bölücü ters: üstte 10k, altta 130k | 36 V × 130/140 = 33.4 V STM32 pinine gider | R2 = 130k (V+ ile Vin ADC arası), R3 = 10k (Vin ADC ile Pgnd arası). 36 V × 10/140 = 2.57 V. Comment, MPN ve footprint birlikte değişmeli | Altium'da elle. **Temmuz sürümünde de hatalı** |
| K2 | R14, R18 (Vout ADC) | Bölücü ters: üstte 10k, altta 51k | 12.1 V × 51/61 = 10.1 V STM32 pinine gider | Üst direnç 51k, alt direnç 10k. 12.1 V × 10/61 = 1.98 V | `main`'de hatalı, Temmuz sürümünde düzeltilmiş |
| K3 | LMG_buck VIN neti | Şöntten sonra hiç kondansatör yok. En yakın seramik (C7) 50 mm uzakta ve şöntün öbür tarafında | 1 MHz'de darbe akımı şönt ve uzun hat üzerinden akar, VIN pininde aşım oluşur | VIN ile Pgnd arasına, modülün dibine 2 × 10 µF 100 V X7S 1210 (GRM32EC72A106KE05L) + 100 nF 100 V | Altium'da elle |
| K4 | C9, C28 (100 nF, ADC girişleri) | Filtre çok yavaş | Vin: 9.29k × 100n = 0.93 ms. Vout: 8.36k × 100n = 0.84 ms. Benzetimde V8.24 ile 24 V girişte başlatmada çıkış **28.5 V'a** çıkıyor (gecikmesiz 13.5 V) | İkisi de 470 pF C0G (3.9 µs, benzetimde 13.5 V) | Altium'da elle |
| K5 | C3-C6 (865080642006) | Dalgalanma akımı yetersiz | Gereken: 6 A × √(0.36 × 0.64) = 2.9 A rms. Parça verisinde tanesi 95 mA, dördü 0.38 A | K3'teki seramikler akımın çoğunu alır, elektrolitikler yalnız sönümleme için kalmalı | Altium'da elle |
| K6 | Koruma yolu | Modeldeki "Cut" donanım koruması (35 A anlık, 10 A/225 µs) kartta yok. Freewheel pinini süren yazılım çıkışı da yok | Modelin gösterdiği koruma kartta oluşmaz | STM32 COMP + HRTIM FAULT girişiyle ya da harici karşılaştırıcıyla kurulmalı | Karar |
| K7 | L1 (7443641000B) | Doyma akımı 22.9 A, yazılım eşiği 25 A, donanım eşiği 35 A | Doymada endüktans düşer, akım daha hızlı yükselir | Eşikleri 22.9 A'nın altına çekmek ya da Isat ≥ 35 A bobin | Karar |
| K8 | Rfw | Comment SEWF5930F1L00P9 = 1 mΩ. Model 1 Ω, kod açıklaması 0.25 Ω | Comment'teki 1 mΩ takılırsa freewheel yolunda akımı sınırlayan direnç kalmaz | Direnç değeri tek yerde kararlaştırılıp üçünde aynı yapılmalı | Altium'da elle |
| K9 | R13 (1k, 0402, 100 mW) | Yük ayrıkken güç aşımı | 12²/1000 = 144 mW, 13²/1000 = 169 mW | 10k | Altium'da elle |
| K10 | PWM header (1×4), Q3 | GND pini yok, PWM hatlarında ve Q3 bazında pull-down yok | MCU resetteyken girişler boşta kalır | Header'a GND, 4 PWM hattına ve Q3 bazına 10k pull-down | Altium'da elle |
| K11 | SMAJ40CA | TVS 64.5 V'ta kırpıyor, arkasındaki kondansatörler 50 V | Darbede kondansatör sınırı aşılır | 100 V kondansatör ya da daha düşük kırpma gerilimi | Karar |
| K12 | Akım ölçüm referansı | Netin adı STM_1V, kod 1.1 V bekliyor | (1.1 - 1.0) / 0.05 = 2 A sabit hata | Referans 1.1 V sürülmeli ya da `Im_offset` 1.0 V yapılmalı | Karar |
| K13 | Deşarj devresi | Yazılım çıkış 3'ten sürüyor, kartta devre yok | Yük atmada fazla enerji boşalmaz | Eklenmeli ya da `DISCHARGE` çıkışı belgede "yalnız model" kalmalı | Karar |

### 1.2 Yazılım

| No | Yer | Hata | Sonuç (benzetim) | Durum |
| --- | --- | --- | --- | --- |
| Y1 | OUT:5096-5108 | "Karşı bacak" kuralı STATE_FAULT'ta da çalışıyor. Hatadan sonra buck üst anahtarı %100 açık kalıyor | Kısa devrede (50 mΩ, Vin 36 V) bobin akımı **241 A**, çıkış 51 V | Düzeltildi: 25.7 A, 14.7 V |
| Y2 | Model FAULT "KOŞUL 2" | Vout < 8 V ise beklemeden yeniden başlıyor | Hata, başlat, hata döngüsü 3 µs'de bir | Düzeltildi: en az 20 ms bekler |
| Y3 | OUT:1398-1491, 5322 | Freewheel isteği (-2.0) aynı çevrimde eziliyor, 25 A ve 10 A/225 µs korumaları hiç devreye girmiyor | 12 V girişte kısa devrede 76 A | Düzeltildi: 25.6 A |
| Y4 | OUT:5344 | ShutDown ters: karttaki Q3 ve modeldeki NOT kapısı sinyali tersliyor | Yük 12, 24 ve 36 V girişte hiç bağlanmıyor, korumada ise bağlı kalıyor | Düzeltildi: 1 = yük ayrık |
| Y5 | OUT:5518-5522 | 40 V üst sınırı PWM yazıldıktan sonra uygulanıyor | Vin 50 V'ta dönüştürücü çalışmaya devam ediyor | Düzeltildi: 10 µs içinde FAULT |
| Y6 | OUT:45, 1572 | Giriş akımı 30 A'de kırpılıyor, koruma eşiği 40 A (DECL:142) | Giriş aşırı akım koruması hiç çalışmaz | Düzeltildi: kırpma 44 A (ölçüm aralığı) |
| Y7 | DECL:414 | Yumuşak başlatma 6 kat hızlandırılmış | Başlangıçta 24 V'ta 25.5 A, 36 V'ta 25.9 A | Düzeltildi: 24 V'ta 8.8 A, 36 V'ta 17.5 A. 12 V'a ulaşma 0.85 ms yerine 1.8 ms, mod sınırındaki 12 V girişte 3.9 ms |
| Y8 | OUT:4000, 4091, 4238, 4348, 4720, 4755, 4972; 4053-4064, 4154-4168 | Buck modunda boost alt anahtarına %100 yazılıyor. Yalnız `OPPOSITE_LEG_INSTANT_MODE` açık olduğu için gizli kalıyor | Ayar kapatılırsa bobin toprağa kısa devre | Düzeltildi |
| Y9 | DECL:694-695 | Aşırı akımdan sonra yükün geri bağlanması Vin 10-36 V şartına bağlı | 36 V üstünde ve hat düşümüyle 10 V altında yük kalıcı olarak ayrık kalıyor | Düzeltildi: 8.5-40 V |
| Y10 | Model, Iin / I_L / Iout ADC blokları | `Offset [-Im_O]` ölçekten sonra uygulanıyorsa 1.1 A çıkarır, 22 A çıkarması gerekir. Modeldeki INA240 alt sistemi 1.1 V referansı hiç eklemediği için simülasyonda belli olmaz | Gerçek kartta akım yaklaşık 21 A fazla okunur | PLECS'te elle (aşağıda) |

## 2. Yanlış, doğrudan zarar vermez

- **`.txt` kod derlenmiyor:** OUT:5038-5039 `ovp_debounce` ve `ocp_debounce` tanımlı değil. Düzeltildi, dosyalar artık modelin koduyla aynı.
- **`HRTIM_PERIOD` (DECL:40):** 27200, 200 kHz verir. 170 MHz × 32 / 1 MHz = 5440. Düzeltildi.
- **Yumuşak başlatma süreleri (OUT:3676-3677):** zamanlayıcı çevrimde iki kez artıyor, fazlar yarı sürüyor. Düzeltildi, `SS_MAX_TIME` 3.6 ms yerine 6 ms.
- **Çıkış kapasitesi (DECL:355, 491):** 220 µF yazıyor, kart ve model 470 + 4 × 22 = 558 µF. Düzeltildi.
- **`tau_LC` (START:540, OUT:2570):** 1.48 µs yazıyor, √(10 µH × 558 µF) = 74.7 µs. Düzeltildi.
- **Kapasite tahmini (OUT:2537-2540):** düzeltme yönü ters. Düzeltildi.
- **Uyarlanır kazançlar (OUT:2293-2301, DECL:771-778):** mutlak kazanç ikinci kez taban kazançla çarpılıyor, Ki 1 MHz ölçeğine geçirilmemiş. Düzeltildi.
- **`I_PEAK_SAFETY` (DECL:167):** 35 A, üst sınırla aynı olduğundan uyarı bölgesi oluşmuyor. Düzeltildi: 30 A.
- **`Output_Signals_Aciklama.txt`:** durum ve faz kodları, hazır aralığı, deşarj eşikleri ve ShutDown yönü koda uymuyordu. Düzeltildi (iki kopya).
- **Başlatma betiği:** Cout, Cin, L1 doyma akımı ve direnci, çıkış hedefi karttan farklıydı. Düzeltildi (iki modelde ve `.txt`'te).
- **Tahminci eşikleri (OUT:2181-2205):** sıra 0.9 / 0.5 / 0.2 olduğundan iki dala hiç girilmiyor. Çıkışa etkisi yok, değiştirilmedi.
- **Çift filtre:** girişler çevrimde iki kez filtreleniyor. Kazançlar buna göre ayarlandığı için değiştirilmedi.
- **`hw_fault` girişi:** kodda sabit 0. Modelde 6. giriş bağlanmadan donanım hatası koda ulaşmaz.
- **Malzeme listesi:** LM74700-1 ve LM74700-2, SMAJ40A-TR parça numarası taşıyor. R11 "13kR" yazıyor. Rfw ve şöntlerde PSR500HTQFD0L30 (0.3 mΩ) ile SEWF5930 (1 mΩ) çakışıyor. Altium'da elle.
- **PLECS etiketleri:** "82k adc in" ve "82k adc out" dirençlerinin değeri 130k ve 51k. PLECS'te elle.

## 3. Eski kalmış

- `.txt` dosyaları V8.2, model V8.23 içeriyordu. İkisi de V8.24 oldu. Dosya ve klasör adları (`V8.3_MISRA`, `_V8.2`, `LMG5200-V8_2`) bağlantılar bozulmasın diye aynı bırakıldı.
- `main`'deki Altium seti eski. Temmuz 2026 sürümü daha doğru (K2 düzeltilmiş), ama K1 ve K3-K13 onda da var.
- Kod başlıklarındaki "MIL-SPEC", "Military-Grade" ve "DO-178C" ifadelerini destekleyen test ya da rapor yok.
- 1 MHz döngü yalnız simülasyonda geçerli: STM32G474 170 MHz'de çevrim başına 170 saat verir, bu kod o süreye sığmaz. Kartta denetim döngüsü daha düşük hızda çalışmalı, kazançlar yeniden hesaplanmalı.

## PLECS'te elle yapılacaklar

1. Iin, I_L ve Iout ADC bloklarında `Offset`: `[-Im_O]` yerine `[-Im_O*Im_scale]`.
2. Aynı üç ölçümün INA240 alt sisteminin çıkışına `+Im_O` (1.1 V) sabiti ekleyin; "Real Value" ve Cut yollarında aynı değeri çıkarın.
3. İkisi birlikte yapılmalı. Önce ADC bloğunun yardım sayfasından formülü doğrulayın (çıkış = ölçek × giriş + ofset varsayıldı).

## Açık kalan

- 36 V girişte tam yükte, ani giriş sıçramasından sonra (benzetimde 12 V'tan 36 V'a) çıkışta 0.9 Vpp, yaklaşık 2 kHz salınım kalabiliyor. V8.23'te de vardı. Normal başlatmada görülmüyor.
- LMG5200, LM74700 ve INA240 sınırları üreticinin veri sayfasından bu incelemede doğrulanamadı. Özellikle LMG5200 için kodda geçen 40 A / 250 µs darbe değeri doğrulanmalı. Eleman verileri Altium dosyalarındaki parça bilgisinden alındı.

## Benzetim sonuçları

| Durum | V8.23 | V8.24 |
| --- | --- | --- |
| Başlatma tepe akımı, Vin 24 V | 25.5 A | 8.8 A |
| Başlatma tepe akımı, Vin 36 V | 25.9 A | 17.5 A |
| Çıkış kısa devre (50 mΩ), Vin 12 V | 76.5 A | 25.6 A |
| Çıkış kısa devre (50 mΩ), Vin 24 V | 156 A | 25.8 A |
| Çıkış kısa devre (50 mΩ), Vin 36 V | 241 A | 25.7 A |
| Vin 24 V'tan 50 V'a | çalışmaya devam ediyor | duruyor |
| Kararlı hal, 12.1 V / 6 A, Vin 10-39 V | çalışıyor (yük anahtarı düzeltilmiş varsayımla) | çalışıyor, 3 mVpp |

V8.23 sütunu, kodun beklediği yük anahtarı yönüyle alındı. Modeldeki ve karttaki gerçek yönle V8.23'te 12 V ve üstü girişte yük hiç bağlanmıyor. Tablodaki akımlarda bobin doyması yok. 22.9 A doyma eklenince 36 V kısa devrede tepe V8.24'te 30.6 A, V8.23'te 266 A oluyor (K7'nin nedeni).
