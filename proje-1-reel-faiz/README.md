# Faiz enflasyonu yeniyor mu? Türkiye'de reel faiz, 2018–2026

**Soru:** 2018'in başında paranızı faize ya da dolara yatırsaydınız bugün durumunuz nasıl olurdu? Faiz enflasyonun gerisinde kaldıysa ne zaman, ne kadar süreyle ve o dönemlerde dolara ne oldu?

**Yazı:** [Dünyanın En Orijinal Ekonomisi: Türk Ekonomisinin Çalkantılı Son 8 Yılı](https://www.benayaz.com/deneme.html?id=MDRQrfUADWi2CSBgUBOH) (benayaz.com, 6 Aralık 2026)

**Durum:** Excel versiyonu tamam ve yayımlandı. Aynı hesapların Python (pandas) ile bağımsız sağlaması sürüyor; bitince notebook bu klasöre eklenecek ve iki sonuç karşılaştırılacak.

Yazar: Ayaz Armutlu · [benayaz.com](https://www.benayaz.com)

---

## Kısaca bulgular

- Ocak 2018'de faize konan **100 TL**, Ekim 2026'da **892 TL** oldu. Aynı sepet (TÜFE) **1.355 TL**'ye, dolar **1.307 TL**'ye çıktı. Faizdeki paranın satın alma gücü yaklaşık **%34** eridi.
- İncelenen **106 ayın 48'inde** reel faiz negatifti. En düşük değer Kasım 2022'de **−%40,7**.
- Reel faizin negatif olduğu aylarda doların yıllık artışı ortalama **%51,1**, pozitif olduğu aylarda **%22,2**. Bu bir ilişki; nedensellik iddiası değil.
- Reel faiz Ağustos 2024'ten bu yana pozitif.

## Klasör

```
proje-1-reel-faiz/
├── data/raw/EVDS_24-11-2026.xlsx   # EVDS'den indirilen ham veri; elle düzenlenmez
├── excel/Proje1.xlsx               # bütün hesaplar, özet tablo ve grafikler
├── grafikler/                      # yazıdaki üç grafik (Excel'den)
└── README.md
```

### Excel dosyasının sayfaları

| Sayfa | İçerik |
|---|---|
| **Veri** | Ham seriler (A–E) ve hesap sütunları: yıllık enflasyon, reel faiz (politika faiziyle ve AOFM ile, geriye bakan ve gerçekleşen), doların yıllık değişimi, dönem numarası, 100 TL simülasyonu (faizde, sepette, dolarda). Formüller 14. satırdan (Ocak 2018) başlar. Negatif reel faiz ayları kırmızıyla işaretli. |
| **Özet** | Dönemlere göre tablo (ay sayısı, ortalama reel faiz, negatif ay, doların ortalama yıllık artışı, en düşük reel faiz), toplam negatif ay, negatif/pozitif aylarda doların değişimi, reel faizin en düşük olduğu ay. |
| **Grafikler** | Grafik 1 (AOFM ve yıllık enflasyon), Grafik 2 (geriye bakan ve gerçekleşen reel faiz), Grafik 3 (100 TL). |
| **Seri Açıklamaları** | EVDS'nin seri tanımları ve notları. |

## Veri

Kaynak: TCMB Elektronik Veri Dağıtım Sistemi (EVDS), https://evds3.tcmb.gov.tr · İndirme tarihi: **24 Kasım 2026**

| Değişken | EVDS seri adı | Seri kodu | Asıl kaynak | Aylığa çevirme |
|---|---|---|---|---|
| TÜFE | Genel Endeks (2003=100) | `TP.GENENDEKS.T1` | TÜİK | Zaten aylık |
| Politika faizi (%) | Türkiye (TUR) Merkez Bankası Politika Faiz Oranı | `TP.BISPOLFAIZ.TUR` | BIS | Ay sonu değeri |
| USD/TRY | (USD) ABD Doları (Döviz Alış) | `TP.DK.USD.A.YTL` | TCMB | Aylık aritmetik ortalama |
| AOFM (%) | TCMB Ağırlıklı Ortalama Fonlama Maliyeti | `TP.APIFON4` | TCMB | Ay sonu ("Bitiş") |

- **Dönem:** Ocak 2017 – Ekim 2026, aylık, 118 ay. Analiz Ocak 2018'de başlar (106 ay); 2017 yalnız ilk yıllık değişimler için.
- **Neden 2003=100?** TÜİK Ocak 2026'dan itibaren 2025=100 bazlı endekse geçti; 2003=100 bazlı genel endeksin yayımı sürüyor. Dönemin tamamı tek ve kesintisiz bir seriyle kapsanıyor.
- **AOFM notu (EVDS):** "Toplam fonlamanın gerçekleşmediği günlerde AOFM verisi olarak bir hafta repo faiz oranı kullanılmaktadır."

## Yöntem

- **Yıllık enflasyon:** TÜFE(t) / TÜFE(t−12) − 1
- **Reel faiz (Fisher):** (1 + AOFM) / (1 + yıllık enflasyon) − 1. Basit çıkarma (faiz − enflasyon) yüksek oranlarda yanıltıcı olduğu için kullanılmadı.
- **Neden politika faizi değil AOFM?** Bazı dönemlerde Merkez Bankası bankaları politika faizinden değil daha pahalı kanallardan fonladı; AOFM fiilî fonlama maliyetini gösteriyor. Politika faiziyle hesaplanan reel faiz de karşılaştırma için Veri sayfasında duruyor.
- **Geriye bakan ve gerçekleşen reel faiz:** Geriye bakan, o ayın faizini geçmiş 12 ayın enflasyonuyla karşılaştırır (o gün bilinen). Gerçekleşen, sonraki 12 ayın enflasyonuyla karşılaştırır (o ay faize yatıranın yaşadığı); bu yüzden Ekim 2025'te biter.
- **Doların yıllık değişimi:** Kur(t) / Kur(t−12) − 1
- **100 TL simülasyonu:** Faizde her ay (1 + AOFM/12) ile bileşik; sepet = 100 × TÜFE(t) / TÜFE(Ocak 2018); dolar = 100 × Kur(t) / Kur(Ocak 2018).
- **Dönemler:** 7 dönem, sınırları politika faizindeki değişikliklere göre (Eylül 2018, Temmuz 2019, Kasım 2020, Eylül 2021, Haziran 2023, Aralık 2024).

## Veri kontrolleri

1. **Eksiksiz:** 118 ay, ardışık, boş hücre yok.
2. **Enflasyon sağlaması:** Ekim 2022 yıllık enflasyonu %85,51; TÜİK'in açıkladığı rakamla aynı.
3. **Faiz sağlaması:** Seri bilinen kararlarla uyumlu: Eylül 2018 %24, Haziran 2023 %15, Mart 2024 %50, Aralık 2024 %47,5, Nisan 2025 %46, Ekim 2026 %36.
4. **AOFM ile politika faizinin ayrıştığı dönemler TCMB duyurularıyla doğrulandı:** 2018'in ilk yarısı (23 Mayıs 2018 olağanüstü toplantı, Haziran 2018 sadeleştirme, PPK 2018-23); Mart–Haziran 2025 (PPK ara toplantısı 2025-20, karar 2025-24); Mart–Ağustos 2026 (basın duyuruları 2026-11 ve 2026-35).

## Sınırlar

- **AOFM bir tasarrufçunun mevduat faizi değildir;** mevduat faizi dönemine göre bunun altında ya da üstünde olabilir.
- **Vergi (stopaj) hesaba katılmadı.**
- **100 TL simülasyonunda yıllık faizin her ay 1/12'si eklendi;** bu bir basitleştirme.
- **Aylık veri ay içindeki ani hareketleri göstermez** (dolar aylık ortalama, AOFM ay sonu).
- **Reel faiz ile dolar arasındaki bağ ilişkidir, nedensellik değildir.**

---

Bu çalışma yatırım tavsiyesi değildir.
