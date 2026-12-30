# DC Motorun Doğrusal Olmayan Statik ve Dinamik Analizi

> **Elektrik-Elektronik Mühendisliği | Proje Portfolyosu**

## Proje Hakkında

Deneysel PWM, motor hızı ve akım ölçümlerinden yararlanarak DC motorun statik giriş-çıkış karakteristiğini ve geçici rejim davranışını MATLAB ortamında inceleyen çalışma.

## Amaç ve Kapsam

- Gerçek deneysel ölçümlerin işlenmesi ve deney tekrarlarının ayrıştırılması
- 14 PWM seviyesi için kararlı durum hızının hesaplanması
- Birinci dereceden doğrusal ve üçüncü dereceden kübik modellerin karşılaştırılması
- PWM 51, 127 ve 204 için normalize edilmiş basamak tepkileri ve zaman sabiti tahmini

## Kullanılan Teknolojiler ve Konular

- MATLAB
- Sistem tanılama
- Regresyon
- PWM

## Çalışmanın Özeti

Kübik model için RMSE 5,8347 RPM ve R² 0,9991; doğrusal model için RMSE 73,8480 RPM ve R² 0,8544. Bu değerler kullanılan deneysel noktalardaki model uyumunu gösterir, bağımsız test başarısını değil.

## Proje Dosyaları

Bu depoda bulunan kaynak kodlar, simülasyon dosyaları ve diğer materyaller projenin ilgili bileşenlerini içerir. Kullanılabilir dosyalar için depo içeriğini inceleyin. Gerekli yazılım sürümleri ve çalıştırma adımları dosyalar doğrulandıktan sonra ayrıca belgelenecektir.

## Final Çalışması: Ters Model ile Telafi

Yüksek lisans final projesi (EEM827, Aralık 2026), analizi iki motora, on giriş işaretine ve dört yük düzeyine genişletir. 1.058 deney tekrarından birinci dereceden doğrusal olmayan tek bir model kurulmuş ve modelin tersiyle telafi yapılmıştır.

| Ölçüt | Öncesi / karşılaştırma | Sonuç |
|---|---:|---:|
| Statik karakteristiğin doğrusallıktan sapması | %39,7 | **%2,8** |
| Referans modelden sapma (benzetim, PI'ya karşı) | 7,79 RPM | **2,14 RPM** |
| Eğitimde kullanılmayan PRBS7 tekrarlarında hata | — | **5,04 RPM** |

Kapalı çevrim sonuçları benzetimdir. Bilinmeyen yük eklendiğinde PI denetleyici daha az hız düşüşü göstermiştir (51,7 / 62,0 RPM).

![Ters model ile statik telafi](final/figures/06_statik_telafi.png)

Dosyalar: [final raporu](final/docs/EEM827_Final_Raporu.pdf) · [şekiller](final/figures)

`src/` klasöründeki kod vize aşamasına aittir; final aşamasının kaynak kodu bu depoya henüz eklenmemiştir.

## Geliştirici

**Muhammed Kılıç** — Elektrik-Elektronik Mühendisi  
GitHub: [@Hydrach](https://github.com/Hydrach)  
Portfolyo: [muhammed-kilic.com](https://muhammed-kilic.com)

---

*Bu depo akademik ve mühendislik çalışmalarının portfolyo amaçlı paylaşımı için hazırlanmıştır.*
