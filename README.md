# STM32F407 GPIO Çıkış Testleri

STM32F4DISCOVERY kartında (STM32F407VGT6) GPIO çıkışlarının HAL ve register seviyesinde, ölçüm cihazlarıyla adım adım incelenmesi.

## Donanım ve yazılım

| Öğe | Değer |
|---|---|
| Kart | STM32F4DISCOVERY (STM32F407VGT6, Cortex-M4) |
| Sistem saati | 168 MHz (HSE 8 MHz + PLL) |
| IDE | STM32CubeIDE 1.16.1 |
| Ölçüm | Saleae Logic (8 kanal) lojik analizör, Logic 2 yazılımı |

## Testler

| # | Test | Durum | Öne çıkan sonuç |
|---|---|---|---|
| 1 | [HAL ile temel GPIO çıkışı](01_hal_blink/README.md) | ✅ Tamamlandı | `HAL_Delay(250)` → ölçülen 250.988 ms (HAL'in +1 tick davranışı), saat sapması ≈ −46 ppm, Flash %0.57 / RAM %1.21 |
| 2 | Register seviyesinde GPIO | ⏳ Planlandı | |
| 3 | ODR ve BSRR karşılaştırması | ⏳ Planlandı | |
| 4 | En yüksek toggle frekansı | ⏳ Planlandı | |
| 5 | Çıkış hız ayarının (OSPEEDR) etkisi | ⏳ Planlandı | |
| 6 | Push-pull ve open-drain | ⏳ Planlandı | |
| 7 | Yük altında çıkış gerilimi | ⏳ Planlandı | |
| 8 | DWT ile çevrim ölçümü | ⏳ Planlandı | |

## Repo yapısı

```
├── README.md          ← bu dosya
├── 01_hal_blink/      ← her test ayrı bir CubeIDE projesi + kendi README'si
├── ...
└── docs/images/       ← ekran görüntüleri ve ölçümler
```

## Kaynaklar
- RM0090 — STM32F4 Reference Manual
- STM32F407VG Datasheet
- UM1472 — STM32F4DISCOVERY Kullanım Kılavuzu
