# Electronic Projects

Güç elektroniği tasarımları: şematik, PCB, simülasyon ve denetleyici kodu.

## 1 MHz GaN Buck-Boost

LMG5200 GaN yarım köprü güç katı etrafında kurulan, 1 MHz anahtarlamalı DC-DC dönüştürücü. Tasarımda hedeflenen giriş aralığı 10-36 V, çıkış 12 V, sürekli çıkış akımı sınırı 6 A'dır. Bunlar koddaki tasarım değerleridir, ölçüm sonucu değildir.

> **Kartı üretmeden önce [kart incelemesini](1MHz%20GaN%20Buck-Boost/HATA_INCELEMESI.md) okuyun.** ADC bölücüleri ve parça bilgileri düzeltildi, ancak güç girişine yakın seramik kondansatörler ve PWM başlığına GND eklenmedi.

### Denetleyici

PLECS C-Script bloğu için yazılmış C kodu:

- 1 MHz kontrol döngüsü, PID çıkış gerilimi denetimi
- Giriş gerilimine göre histerezisli buck ve boost modu geçişi
- Yumuşak başlatma
- Aşırı gerilim, aşırı akım ve giriş gerilimi korumaları
- Yük ayırma ve çıkış deşarj anahtarlarının denetimi

Kod, MISRA-C:2012 kuralları gözetilerek düzenlenmiştir; depoda bağımsız bir uygunluk raporu yoktur.

### Dosyalar

| Yol | İçerik |
| --- | --- |
| [`Altium/`](1MHz%20GaN%20Buck-Boost/Altium) | Altium Designer projesi: şematik, PCB, malzeme listesi |
| [`PLECS/LMG5200-V8_2.plecs`](1MHz%20GaN%20Buck-Boost/PLECS/LMG5200-V8_2.plecs) | Dönüştürücü simülasyon modeli |
| [`PLECS/BOM.plecs`](1MHz%20GaN%20Buck-Boost/PLECS/BOM.plecs), [`PLECS/from file.plecs`](1MHz%20GaN%20Buck-Boost/PLECS/from%20file.plecs) | Ek PLECS modelleri |
| [`PLECS/LMG5200 Tam Kodlar/`](1MHz%20GaN%20Buck-Boost/PLECS/LMG5200%20Tam%20Kodlar) | Denetleyicinin bildirim, başlatma ve çıkış işlevi kodları |
| [`PLECS/Output_Signals_Aciklama.txt`](1MHz%20GaN%20Buck-Boost/PLECS/Output_Signals_Aciklama.txt) | Simülasyon çıkış sinyallerinin açıklaması |
| [`HATA_INCELEMESI.md`](1MHz%20GaN%20Buck-Boost/HATA_INCELEMESI.md) | Karttaki hatalar, düzeltilenler ve kalanlar |

### Açma

- Şematik ve PCB: Altium Designer ile `LMG5200.PrjPcb`
- Simülasyon: PLECS ile `LMG5200-V8_2.plecs`
