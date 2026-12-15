# Test 1 — HAL ile Temel GPIO Çıkışı (Yürüyen Işık)

## Amaç
- Geliştirme zincirinin uçtan uca çalıştığını doğrulamak: proje oluşturma → derleme → ST-LINK ile yükleme → çalıştırma.
- Sistem saatinin HSE + PLL ile **168 MHz**'e ayarlandığını doğrulamak.
- HAL GPIO fonksiyonlarıyla dört çıkış pinini sürmek ve `HAL_Delay()` zamanlamasını lojik analizörle ölçmek.
- Reset sonrası pinlerin açılış davranışını gözlemlemek.

## Kurulum

| Öğe | Değer |
|---|---|
| Kart | STM32F4DISCOVERY (STM32F407VGT6, LQFP100) |
| IDE | STM32CubeIDE 1.16.1 |
| Programlayıcı | Kart üzerindeki ST-LINK/V2 (FW V2J46S7), SWD 4000 kHz |
| Saat kaynağı | HSE 8 MHz kristal |
| Derleme | Debug konfigürasyonu, `-O0` |
| Lojik analizör | Saleae Logic (8 kanal), Logic 2.4.51 yazılımı |
| Örnekleme | **1 MS/s** (zaman çözünürlüğü 1 µs), Looping kayıt modu |

![Lojik analizör ayarları](../docs/images/test1_logic_settings.png)

### Saat ağacı

![Saat konfigürasyonu](../docs/images/test1_clock_config.png)

| Parametre | Değer | Sonuç |
|---|---|---|
| PLL kaynağı | HSE | 8 MHz |
| PLLM | /8 | 1 MHz (VCO girişi) |
| PLLN | ×336 | 336 MHz (VCO çıkışı) |
| PLLP | /2 | **SYSCLK = 168 MHz** |
| PLLQ | /4 | 84 MHz — kullanılmıyor (aşağıdaki nota bakın) |
| AHB | /1 | HCLK = 168 MHz |
| APB1 | /4 | PCLK1 = 42 MHz (timer: 84 MHz) |
| APB2 | /2 | PCLK2 = 84 MHz (timer: 168 MHz) |
| Cortex SysTick | /1 | 168 MHz |

> **PLLQ notu:** PLLQ çıkışı USB OTG FS, SDIO ve RNG içindir ve USB için tam 48 MHz olmalıdır. Bu projede bu birimlerin hiçbiri açık olmadığından CubeMX bu bölücüyü gri gösterir ve değiştirilmesine izin vermez. 84 MHz'lik çıkış hiçbir yere bağlı değil ve testi etkilemez. USB kullanılacak projelerde PLLQ = /7 (336 / 7 = 48 MHz) yapılmalıdır.

### Pin ve GPIO ayarları

![Pin görünümü](../docs/images/test1_pinout.png)

| Pin | Etiket | Görev |
|---|---|---|
| PD12 | `LED_GREEN` | GPIO çıkışı |
| PD13 | `LED_ORANGE` | GPIO çıkışı |
| PD14 | `LED_RED` | GPIO çıkışı |
| PD15 | `LED_BLUE` | GPIO çıkışı |
| PA13 / PA14 | SWDIO / SWCLK | Serial Wire debug |
| PH0 / PH1 | RCC_OSC_IN / OUT | HSE kristali |

![GPIO ayarları](../docs/images/test1_gpio_config.png)

Dört LED pininin ayarı aynı: **Output Push-Pull**, pull-up/pull-down yok, maksimum çıkış hızı **Low**, başlangıç seviyesi **Low**.

## Kod

`Core/Src/main.c` dosyasındaki `USER CODE BEGIN 3` bloğu:

```c
static const uint16_t leds[] = { LED_GREEN_Pin, LED_ORANGE_Pin,
                                 LED_RED_Pin,   LED_BLUE_Pin };
for (int i = 0; i < 4; i++) {
  HAL_GPIO_WritePin(GPIOD, leds[i], GPIO_PIN_SET);
  HAL_Delay(250);
  HAL_GPIO_WritePin(GPIOD, leds[i], GPIO_PIN_RESET);
}
```

LED'ler PD12 → PD13 → PD14 → PD15 sırasıyla 250 ms boyunca yanar. Bir tur dört adımdır.

## Sonuçlar

### 1. Derleme

![Derleme çıktısı](../docs/images/test1_build.png)

Proje **0 hata, 0 uyarı** ile derlendi (214 ms). `arm-none-eabi-size` çıktısı:

| Bölüm | Boyut (bayt) | Açıklama |
|---|---|---|
| `text` | 6016 | Kod + sabit veriler (Flash) |
| `data` | 12 | İlk değerli global değişkenler (Flash'ta saklanır, açılışta RAM'e kopyalanır) |
| `bss` | 1572 | Sıfırla başlatılan değişkenler + linker'ın ayırdığı heap/stack |
| **Flash toplam** | **6028** (≈5.89 KB) | `text + data` |
| **RAM toplam (statik)** | **1584** (≈1.55 KB) | `data + bss` |

#### Build Analyzer

![Bellek bölgeleri](../docs/images/test1_build_analyzer_regions.png)

| Bölge | Boyut | Kullanılan | Kullanım |
|---|---|---|---|
| FLASH | 1024 KB | 5.89 KB | %0.57 |
| RAM | 128 KB | 1.55 KB | %1.21 |
| CCMRAM | 64 KB | 0 B | %0 |

![Bölüm ayrıntıları](../docs/images/test1_build_analyzer_details.png)

| Bölüm | Bölge | Boyut | İçerik |
|---|---|---|---|
| `.isr_vector` | FLASH | 392 B | Kesme vektör tablosu (98 giriş × 4 B) |
| `.text` | FLASH | 5.45 KB (5584 B) | Program kodu (HAL dahil) |
| `.rodata` | FLASH | 24 B | Sabitler (`leds[]` dizisi burada) |
| `.ARM`, `.init_array`, `.fini_array` | FLASH | 16 B | Çalışma zamanı tabloları |
| `.data` | RAM (Flash'tan kopyalanır) | 12 B | `SystemCoreClock`, `uwTickFreq` vb. |
| `.bss` | RAM | 32 B | `uwTick` vb. sıfırlanmış değişkenler |
| `._user_heap_stack` | RAM | 1.5 KB | Linker script'in ayırdığı heap (0x200) + stack (0x400) |

İki araç birbiriyle tutarlı. `size` çıktısındaki 1572 baytlık `bss`, programın kendi 32 baytlık `.bss` bölümü, 1536 baytlık heap/stack ayrımı ve 4 baytlık hizalama boşluğundan oluşuyor. Yani programın kendi değişkenleri RAM'de yalnızca **44 bayt** (12 B `.data` + 32 B `.bss`) kaplıyor.

### 2. Yükleme

![ST-LINK bağlantısı](../docs/images/test1_stlink_connect.png)
![Flash yazma ve doğrulama](../docs/images/test1_flash_verify.png)

| Parametre | Değer |
|---|---|
| ST-LINK GDB server | 7.8.0 |
| STM32CubeProgrammer | 2.17.0 |
| Bağlantı modu | Under Reset, hardware reset |
| Device ID | 0x413 (STM32F405/407/415/417) |
| Revision | Rev 2.0 |
| Flash boyutu | 1 MB |
| Hedef gerilimi (ST-LINK ölçümü) | 2.82 V |
| Yazılan boyut | 5.89 KB, adres 0x08000000 (sektör 0) |
| Yazma süresi | 0.383 s |
| Doğrulama | Başarılı |

Yüklenen boyut (5.89 KB), derleyicinin ve Build Analyzer'ın raporladığı Flash kullanımıyla birebir tutarlı.

### 3. Saat frekansı

![SystemCoreClock](../docs/images/test1_systemcoreclock.png)

Debug sırasında `SystemCoreClock` = **168 000 000** okundu. Bu, yazılımın saat ayarını doğru hesapladığını gösterir. Saatin fiziksel doğruluğunu aşağıdaki zamanlama ölçümü kontrol eder.

### 4. Kararlı durumda zamanlama

**Yüksek seviye süresi ve periyot:**
![Yüksek süre ölçümü](../docs/images/test1_logic_high_width.png)

**Alçak seviye süresi:**
![Alçak süre ölçümü](../docs/images/test1_logic_low_width.png)

Kanal eşleşmesi: D0 → PD12, D1 → PD13, D2 → PD14, D3 → PD15.

| Büyüklük | Beklenen | Ölçülen | Fark | Bağıl fark |
|---|---|---|---|---|
| Yüksek süre | 251 ms | 250.988 ms | −12 µs | −47.8 ppm |
| Alçak süre | 753 ms | 752.966 ms | −34 µs | −45.2 ppm |
| Periyot | 1004 ms | 1003.954 ms | −46 µs | −45.8 ppm |
| Frekans | 0.996016 Hz | 0.996062 Hz | — | — |
| Görev oranı (duty) | %25 | %25 | — | — |

Ölçüm çözünürlüğü 1 µs (1 MS/s). Ölçülen farklar (12–46 µs) bu çözünürlüğün çok üzerinde, yani gerçek farklar.

Dalga formu yürüyen ışık davranışını doğruluyor. Aynı anda yalnızca bir pin yüksekte ve pinler PD12 → PD13 → PD14 → PD15 sırasıyla birbirini takip ediyor.

#### Yorum

**a) Neden 250 değil 251 ms?** STM32F4 HAL'inde `HAL_Delay()` (`stm32f4xx_hal.c`), istenen süreye bir tick (1 ms) ekler:

```c
if (wait < HAL_MAX_DELAY)
{
  wait += (uint32_t)(uwTickFreq);
}
```

Bu ek tick, çağrı bir SysTick periyodunun ortasında yapılsa bile beklemenin **en az** istenen süre kadar olmasını garanti eder. Döngüde her `HAL_Delay` bir öncekinin bittiği tick'in hemen ardından başladığı için bekleme her seferinde neredeyse tam 251 tick olur. Ölçülen 250.988 ms bunu doğruluyor.

**b) Kalan küçük fark nereden geliyor?** Ölçülen süreler beklenenden 12–46 µs kısa. Önemli olan, üç ölçümdeki bağıl farkın aynı olması: yaklaşık **−46 ppm**. Fark bir yazılım gecikmesinden gelseydi her ölçüme sabit bir süre eklenirdi ve süreler beklenenden **uzun** çıkardı. Oysa burada bütün süreler aynı oranla kısalıyor. Bu, iki saat kaynağı arasındaki ölçek farkını gösterir:
- MCU'nun 8 MHz HSE kristalinin tolerans içindeki sapması (bütün zamanlama bu kristalden türüyor), ve/veya
- lojik analizörün kendi referans saatinin sapması.

İkisini ayırmak için daha doğru bir referans (örneğin kalibre edilmiş bir frekans sayıcı) gerekir. Sapma yaklaşık %0.005 düzeyinde, yani tipik kristal toleransları içinde.

`HAL_GPIO_WritePin` çağrılarının ek süresi 168 MHz'te mikrosaniyenin çok altında kalır ve bu ölçümde ayırt edilemez.

### 5. Reset sonrası açılış davranışı

Kart CubeIDE'den (**Run**) yeniden programlanıp çalıştırılırken kayıt alındı.

![Açılış — genel görünüm](../docs/images/test1_logic_startup_overview.png)
![Açılış — ilk darbe ölçümü](../docs/images/test1_logic_startup_measure.png)

Gözlenenler:

1. **Programlama süresince dört kanal da yüksek okunuyor (~632 ms).** Reset ve programlama sırasında GPIO pinleri varsayılan durumdaki **giriş (floating)** modundadır ve pini kimse sürmez. Bu analizör boşta kalan girişleri yüksek okuyor: kartın hiçbir yerine bağlı olmayan D4–D7 kanalları da sürekli yüksek görünüyor. Yani bu bölüm gerçek bir "1" değil, sürülmeyen bir hattır.
2. **`MX_GPIO_Init()` anı:** Dört pin aynı anda çıkışa geçip Low'a çekiliyor (CubeMX'teki "GPIO output level: Low" ayarı). PD12'de görülen çok kısa düşüş, init'in pini Low yapması ve hemen ardından döngünün ilk `HAL_GPIO_WritePin(..., SET)` komutuyla tekrar yükseltmesidir.
3. **İlk PD12 darbesi uzun:** Ölçülen süre **533.417 ms**, beklenen 251 ms. Sonraki bütün darbeler normal (≈251 ms).

**İlk darbe neden uzun?** En olası açıklama, programlamanın ardından debugger'ın çekirdeği kısa süreliğine durdurması (halt). Cortex-M4'te çekirdek debug için durdurulduğunda **SysTick sayacı da durur**. Bu yüzden o sırada çalışan `HAL_Delay()` duraklama süresi kadar (~282 ms) uzar. Pin bu sürede yüksek kaldığı için ilk darbe uzun görünür.

> **Doğrulama önerisi:** Debugger bağlı değilken kartın siyah **RESET** butonuna basılıp aynı kayıt tekrarlanırsa ilk darbenin de ≈251 ms çıkması beklenir. Bu, uzamanın programın değil programlama oturumunun etkisi olduğunu kesinleştirir.

## Sonuç
- Derleme, yükleme ve debug zinciri sorunsuz çalışıyor. Program Flash'ın %0.57'sini, RAM'in %1.21'ini kullanıyor.
- Sistem saati yazılımda 168 MHz olarak doğrulandı. Ölçülen zamanlamalar donanım saatinin de doğru çalıştığını gösteriyor (≈ −46 ppm sapma).
- Dört GPIO çıkışı HAL ile beklenen sırayla ve %25 görev oranıyla sürüldü.
- `HAL_Delay(n)` pratikte `n + 1` ms bekliyor. Bu tasarım gereği bir davranış ve ölçümle açıkça görülüyor.
- Reset sırasında pinler sürülmüyor (floating). Debugger ile başlatmada ilk gecikme uzayabiliyor. Zamanlama ölçümleri bu yüzden kararlı durumda yapılmalı.

## Kaynaklar
- RM0090 — STM32F405/415, STM32F407/417, STM32F427/437 ve STM32F429/439 Reference Manual (GPIO, RCC bölümleri)
- STM32F407VG Datasheet
- UM1472 — STM32F4DISCOVERY Kullanım Kılavuzu
- PM0214 — STM32 Cortex-M4 Programming Manual (SysTick)
- STM32CubeF4 HAL kaynak kodu — `stm32f4xx_hal.c` (`HAL_Delay`)
