# Electronic Projects

Güç elektroniği tasarımları: şematik, PCB, simülasyon ve denetleyici kodu.

## 1 MHz GaN Buck-Boost

LMG5200 GaN yarım köprü güç katı etrafında kurulan, 1 MHz anahtarlamalı DC-DC dönüştürücü. Tasarımda hedeflenen giriş aralığı 10-36 V, çıkış 12 V, sürekli çıkış akımı sınırı 6 A'dır. Bunlar koddaki tasarım değerleridir, ölçüm sonucu değildir.

> **Kartı üretmeden önce [hata incelemesini](1MHz%20GaN%20Buck-Boost/HATA_INCELEMESI.md) okuyun.** `Altium/` klasöründeki sürümde ADC gerilim bölücüleri ters bağlı ve güç girişinde yakın seramik kondansatör yok. Bu haliyle STM32 zarar görür.

### Denetleyici

PLECS C-Script bloğu için yazılmış C kodu, sürüm V8.24. `.txt` dosyaları ile modelin içindeki kod aynıdır; dosya adlarındaki V8.2 ve V8.3 eskiden kalmadır.

- 1 MHz kontrol döngüsü (yalnız simülasyonda; kod STM32G474'te 1 µs'ye sığmaz), PID çıkış gerilimi denetimi
- Giriş gerilimine göre histerezisli buck, buck-boost ve boost modu geçişi
- Yumuşak başlatma
- Aşırı gerilim, aşırı akım ve giriş gerilimi korumaları
- Yük ayırma ve çıkış deşarj anahtarlarının denetimi (deşarj devresi yalnız modelde vardır)

Kod, MISRA-C:2012 kuralları gözetilerek düzenlenmiştir; depoda bağımsız bir uygunluk raporu yoktur.

### Dosyalar

| Yol | İçerik |
| --- | --- |
| [`Altium/`](1MHz%20GaN%20Buck-Boost/Altium) | Altium Designer projesi: şematik, PCB, malzeme listesi |
| [`PLECS/LMG5200-V8_2.plecs`](1MHz%20GaN%20Buck-Boost/PLECS/LMG5200-V8_2.plecs) | Dönüştürücü simülasyon modeli |
| [`PLECS/BOM.plecs`](1MHz%20GaN%20Buck-Boost/PLECS/BOM.plecs), [`PLECS/from file.plecs`](1MHz%20GaN%20Buck-Boost/PLECS/from%20file.plecs) | Ek PLECS modelleri |
| [`PLECS/LMG5200 Tam Kodlar/`](1MHz%20GaN%20Buck-Boost/PLECS/LMG5200%20Tam%20Kodlar) | Denetleyicinin bildirim, başlatma ve çıkış işlevi kodları |
| [`PLECS/Output_Signals_Aciklama.txt`](1MHz%20GaN%20Buck-Boost/PLECS/Output_Signals_Aciklama.txt) | Simülasyon çıkış sinyallerinin açıklaması |
| [`HATA_INCELEMESI.md`](1MHz%20GaN%20Buck-Boost/HATA_INCELEMESI.md) | Bilinen hatalar, düzeltilenler ve elle yapılacaklar |

### Açma

- Şematik ve PCB: Altium Designer ile `LMG5200.PrjPcb`
- Simülasyon: PLECS ile `LMG5200-V8_2.plecs`
