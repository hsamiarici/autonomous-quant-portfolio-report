# 📊 OTONOM ALGORİTMİK PORTFÖY VE RİSK YÖNETİM SİSTEMİ
## Kapsamlı Teknik Değerlendirme, Backtest, Stres Testleri ve Ölçekleme Raporu

**Geliştirici:** Hüseyin Sami Arıcı (`23120205016`)  
**Rapor Tarihi:** 24 Kasım 2026  
**Sistem Sürümü:** `v5.0 Final Production (5 Şampiyon Varlık — Canlı Sunucu Aktif)`  
**Gizlilik Sınıfı:** *Black-Box Sunum Sürümü (Strateji formülleri ve parametre katsayıları ticari sır kapsamında hariç tutulmuştur)*

---

## 1. Yönetici Özeti ve Temel Performans Göstergeleri (KPI)

Bu proje, 3 yıllık finansal piyasa ve kantitatif sistem araştırmalarının ardından son 4 ayda sıfırdan tasarlanarak 7/24 bulut sunucu (VPS) üzerinde gerçek borsa hesabına bağlanmış **tam otonom, çok varlıklı bir algoritmik portföy ve risk yönetim yazılımıdır.** Verimsiz varlıklar ve aşırı korelasyonlu işlemler portföy budama (*pruning*) analiziyle elenerek **5 Şampiyon Varlık** çekirdeğine indirgenmiştir.

| Gösterge (Metrik) | Doğrulanmış Değer | Açıklama / Kurumsal Standart |
| :--- | :---: | :--- |
| **Test Dönemi** | `01.01.2021 – 24.11.2026` (**5.88 Yıl**) | Boğa, 2022 Ayı, Yatay ve 2026 Düşüş döngüleri dahil |
| **Toplam İşlem Sayısı** | **`618 İşlem`** | Gereksiz gürültü elenmiş yüksek kaliteli örneklem |
| **Toplam Net Getiri (`R`)** | **`+232.54R`** | Borsa komisyonu ve kayma (`0.06R/işlem`) düşülmüş net |
| **Profit Factor (`PF`)** | **`1.69`** | Her `1$` riske karşılık brüt `1.69$` kazanç |
| **İşlem Başı Beklenti (Expectancy)** | **`+0.376R`** | Her işlemde ortalama riskin +%37.6'i kadar net kâr |
| **Maksimum Çekon (`MaxDD`) & Getiri/DD** | **`-20.43R`** / **`11.4x`** | Çekonun `11.4` katı net kâr üretimi |
| **2026 Güncel Yıl (`Out-of-Sample`)** | **`+35.34R` / `PF: 1.81`** | Güncel piyasada en yüksek verimlilik (`80 işlem`) |
| **İstatistiksel Güven (`T-Test`)** | **`T = 5.08` / `p = 0.00000050`** | Şans olma ihtimali 10 milyonda 5'ten az! |
| **Kayıpsız İşlem Oranı (`WR + BE`)** | **`%48.2`** (`%32.0` Kâr + `%16.2` BE) | Asimetrik ödül/risk (kazanırken 2.5x–4.0x alım) |
| **6 Ay / 12 Ay Pozitif Kapanış Oranı** | **`%93.8` (61/65) / `%100.0` (59/59)** | 6 yılda hiçbir 12 aylık dönem zararla kapanmadı! |
| **Canlı Altyapı Gecikmesi** | **`41 – 54 ms`** | Linux VPS (`systemd`) ➔ BingX Perpetual Futures API |

---

## 2. Sistem Mimarisi ve Risk Yönetimi Tasarımı

```mermaid
flowchart TD
    A["Piyasa Verisi: 5 Şampiyon Varlık (BTC, ETH, BNB, SOL, GOLD)"] --> B["Nedensel Sinyal Motoru (Zero-Lookahead / Trend + Volatilite)"]
    B --> C{"Korelasyon Kalkanı: Max 2 Riskli Kripto + BE Slot Geri Dönüşümü"}
    C -->|Onaylandı| D["Dinamik Pozisyon Boyutlandırma (Sabit Yüzdesel Risk)"]
    D --> E["BingX Futures Canlı İcra (İzole Marjin + Borsa SL/TP)"]
    E --> F["3 Kademeli Otonom Zırh: Break-Even, Kıl Payı TP ve Süre Kilidi"]
```

### Temel Mühendislik ve Risk İlkeleri
1. **Budanmış 5 Şampiyon Varlık Sepeti (Sıfır Zayıf Halka):**
   * **Çift Yönlü Kripto Çekirdeği (`BTC, ETH, BNB`):** Hem boğa rallilerini hem de 2022/2026 ayı çöküşlerini yakalar.
   * **Uzun Yönlü Momentum & Makro Sigorta (`SOL` & `ALTIN / XAUUSD`):** Yapısal olarak yalnızca yükseliş yönünde yüksek verimlilik üreten varlıklar `LONG ONLY` olarak filtrelenmiştir.
2. **Korelasyon Kalkanı & Risksiz Slot Geri Dönüşümü:**
   * Aynı anda en fazla **2 riskli kripto pozisyonu** açılarak ani piyasa tersine dönüşlerinde toplu stop riski sınırlandırılır. Bir pozisyon Break-Even'a geçip riskini sıfırladığında yeni sinyaller için slot otomatik açılır.
3. **3 Kademeli Otonom Pozisyon Zırhı:**
   * **1. Kademe (Otomatik Break-Even):** İşlem belirli bir kâr eşiğine ulaştığında Stop-Loss otomatik olarak girişin önüne çekilerek risk sıfırlanır.
   * **2. Kademe (Kıl Payı Hedef Koruması / Near-TP Lock):** Fiyat ana kâr hedefine çok yaklaşıp dönerse, kârın büyük bölümü otomatik kilitlenir.
   * **3. Kademe (Süre Bazlı Kâr Kilidi & Zaman Çıkışı):** Uzun süre açık kalan kârlı işlemlerin kârı kilitlenir; maksimum tutma süresinde pozisyon otomatik kapatılır.
4. **Borsa Kaynaklı Mutabakat (*Reconciliation*) & Güvenlik:**
   * Tüm Stop-Loss ve Take-Profit emirleri doğrudan **borsa sunucusuna** iletilir; sunucu kapansa bile açık pozisyonlar borsada güvendedir. Tüm işlemler **İzole Marjin** açılır ve günlük zarar devre kesicisi aktiftir.

---

## 3. 5.8 Yıllık (`2021–2026`) Büyüme Eğrisi ve Yıl Bazında Karne

![5.8 Yıllık Portföy Büyüme ve Çekon Eğrisi](equity_curve_and_dd.png)

### Tablo 1: Takvim Yılı Bazında Detaylı Performans (`2021 – 2026` — Tam Toplam: `618 İşlem / +232.54R`)
*(Tüm rakamlar borsa komisyonu ve kayma düşülmüş NET değerlerdir)*

| Takvim Yılı | İşlem Sayısı | Kârlı (`WR`) | Kayıpsız (`WR + BE`) | Profit Factor (`PF`) | **Yıllık Net Getiri (`R`)** | Maksimum Çekon (`MaxDD`) | **1.000$ Kasa (`%2.2` Bileşik) Yıl Sonu** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **2021** | 110 | %32.7 | %48.2 | `1.59` | **`+35.71R`** | `-8.49R` | `2,016$` (**+%102**) |
| **2022 (Ayı Piyasası)** | 87 | %26.4 | %46.0 | `1.31` | **`+15.22R`** | `-16.88R` | `1,315$` (**+%31**) |
| **2023** | 113 | %33.6 | %51.3 | `1.92` | **`+53.08R`** | `-5.72R` | `2,920$` (**+%192**) |
| **2024** | 104 | %32.7 | %48.1 | `1.72` | **`+40.85R`** | `-7.66R` | `2,255$` (**+%125**) |
| **2025** | 124 | %30.6 | %46.8 | `1.75` | **`+52.34R`** | `-14.06R` | `2,824$` (**+%182**) |
| **2026 (Kasım'a Kadar)** | 80 | %36.2 | %48.8 | `1.81` | **`+35.34R`** | `-13.04R` | `2,034$` (**+%103**) |
| **TOPLAM (5.88 YIL)** | **`618`** | **`%32.0`** | **`%48.2`** | **`1.69`** | **`+232.54R`** | **`-20.43R`** | **6 Yılın 6'sı da Kârlı!** |

### Tablo 2: Portföy İçinde Varlık Bazında Net Katkı (`2021–2026` — 5 Varlığın Tamamı Güçlü Pozitif)

| Varlık | Yön Modu | İşlem Sayısı | Profit Factor (`PF`) | **Toplam Net (`R`)** | LONG Katkısı | SHORT Katkısı |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ETH** | `LONG + SHORT` | 154 | **`1.87`** | **`+76.54R`** | `+50.90R` | `+25.64R` |
| **BNB** | `LONG + SHORT` | 129 | **`1.99`** | **`+70.06R`** | `+49.72R` | `+20.34R` |
| **BTC** | `LONG + SHORT` | 158 | **`1.56`** | **`+41.35R`** | `+34.33R` | `+7.02R` |
| **SOL** | `LONG ONLY` | 83 | **`1.54`** | **`+24.87R`** | `+24.87R` | *(Kapalı)* |
| **GOLD** | `LONG ONLY` | 94 | **`1.33`** | **`+19.72R`** | `+19.72R` | *(Kapalı)* |
| **PORTFÖY TOPLAMI** | **5 Şampiyon** | **`618`** | **`1.69`** | **`+232.54R`** | **`+179.54R`** | **`+53.00R`** |

---

## 4. Kurumsal Stres Testleri ve Overfitting (Ezberleme) Denetimi

Stratejinin geçmiş veriyi ezberlemediğini kanıtlamak için nihai 5 varlıklı sistem **5 bağımsız kurumsal stres testinden** geçirilmiştir:

![Yıllık Net Getiriler ve Stres Testleri](yearly_and_stress_tests.png)

### Tablo 3: 5 Acımasız Stres Testi Çıktıları (Tek Kaynaklı Ham Veriler)

| Test Kategorisi | Uygulanan Stres Koşulu | Net Getiri (`R`) | Profit Factor | Sonuç / Yorum |
| :--- | :--- | :---: | :---: | :--- |
| **1. İstatistiksel Anlamlılık** | 1-Örneklem T-Testi (`618 işlem`) | **`+232.54R`** | **`1.69`** | **`T = 5.08`**, **`p = 0.00000050`** *(Sıfır şans)* |
| **2. Komisyon / Slipaj Stresi** | 2 Kat Ağır Maliyet (`0.12R/işlem`) | **`+195.46R`** | **`1.54`** | Yüksek komisyonda bile güçlü kâr |
| **2. Komisyon / Slipaj Stresi** | 3 Kat Ekstrem Maliyet (`0.18R/işlem`) | **`+158.38R`** | **`1.41`** | En kötü likidite şartlarında bile pozitif |
| **3. Şans / Outlier Silme** | En İyi **10 İşlem** Silindiğinde | **`+193.14R`** | **`1.57`** | Kâr tekil vurgunlara bağlı değil |
| **3. Şans / Outlier Silme** | En İyi **20 İşlem** Silindiğinde | **`+153.74R`** | **`1.46`** | Homojen kâr dağılımı kanıtlandı |
| **3. Şans / Outlier Silme** | En İyi **30 İşlem** Silindiğinde | **`+114.34R`** | **`1.34`** | En iyi 30 işlem atılsa bile güçlü kâr |
| **4. Parametre Bozma (Overfit)** | Kırılım Penceresi `-%20` / `+%20` | **`+234.6R`** / **`+197.5R`** | `1.68` / `1.59` | Parametre hassasiyeti çok düşük |
| **4. Parametre Bozma (Overfit)** | Stop Çarpanı `-%15` / `+%15` | **`+193.1R`** / **`+182.2R`** | `1.50` / `1.59` | Geniş platoda stabil kârlılık |
| **4. Parametre Bozma (Overfit)** | TP Hedefi `-%15` / `+%15` | **`+162.9R`** / **`+229.1R`** | `1.47` / `1.70` | Sıfır overfitting (ezberleme yok) |
| **5. Monte Carlo (1.000 Tur)** | Rastgele Sıralama & Kayan Pencereler | Medyan DD: `-15.8R` | %95 DD: `-23.4R` | **6 Ay: `%93.8` Kâr** \| **12 Ay: `%100.0` (`59/59`) Kâr!** |

---

## 5. Yakın Dönem Doğrulama (Son 1 Ay Simülasyonu & Canlı İcra)

### Tablo 4: Son 1 Ay (`22 Ekim – 24 Kasım 2026`) — `100$` Başlangıç Simülasyonu

| Dönem | İşlem Sayısı | Kazanan / BE / Stop | Kayıpsız Oran | Net `R` | `100$` Kasa Sonucu | Max Çekon |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **22 Eki – 24 Kas 2026** | 11 | `5` / `1` / `5` | **`%54.5`** | **`+8.15R`** | **`100.00$ ➔ 118.37$`** (**+18.4%**) | **`-%9.0`** |

### Canlı Sunucu ve Gerçek Borsa İcra Durumu (`BingX Perpetual Futures`)
* **Sunucu Altyapısı:** 7/24 Linux VPS (`t7-bootstrap.service` & `dashboard.service` aktif, `41 ms` gecikme).
* **Canlı Mikro-Test Kanıtı:** Sistem canlı borsada `ETH-USDT SHORT` (`1,882.06$ ➔ 1,632.03$`) işleminde tam `+4.0R` (`+$7.50` net kâr) hedefini vurmuş ve `BTC-USDT SHORT` işleminde otomatik Break-Even (`+$0.17`) kilidini çalıştırarak cüzdan bakiyesini **`16.40$`'dan `20.15$`'a (+%22.9 net realize kâr)** taşımıştır.

---

## 6. Sermaye Ölçekleme ve Projeksiyon Tabloları

### Tablo 5: Kişisel Kasa Büyüme Projeksiyonları (`200$` ve `1.000$` Başlangıç — Gerçek 5.88 Yıl Verisi)

| Başlangıç Kasası | Risk Modeli | En Kötü Yıl (`2022`) | Yıllık Ortalama (`+39.5R`) | 5.88 Yıl Kesintisiz Sonuç | Max Kasa Çekonu |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`200$`** *(Tohum Kasa)* | `%2.2` Bileşik | `263$` (+%31) | **`445$`** (**+%123**) | **`20,053$`** | `%36.9` |
| **`1.000$`** *(Standart)* | Sabit `22$` Risk | `1,335$` (+%33) | **`1,870$`** (**+%87**) | **`6,116$`** | **`%17.7`** |
| **`1.000$`** *(Standart)* | `%1.5` Bileşik | `1,221$` | **`1,747$`** (**+%75**) | **`25,769$`** | **`%26.7`** |
| **`1.000$`** *(Standart)* | `%2.2` Bileşik | `1,315$` (+%31) | **`2,227$`** (**+%123**) | **`100,266$`** | **`%36.7`** |

### Tablo 6: Kurumsal Fon (Prop Firm) Ölçekleme Planı (`110.000$` Hedef Kapasite)
*Monte Carlo `%95` en kötü çekon (`-23.4R`) verisine göre fon hesaplarında `%10` elenme sınırına asla yaklaşmamak için işlem başı risk **`%0.38` (`1R = 418$`)** olarak belirlenmiştir:*

| Ölçekleme Aşaması | Yönetilen Sermaye | İşlem Başı Risk (`1R`) | Yıllık Ort. (`+39.5R`) Brüt | **Net Gelir (`%80` Pay)** | Aylık Ortalama |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Aşama 1: Tohum Kasa** | `200$ ➔ 300$` | `%2.2` (`4.4$`) | `+100$` (3–5 Ay) | İlk 10K Fon Ücreti | — |
| **Aşama 2: İlk Fon** | `10.000$` | `%0.40` (`40$`) | `+1,582$` / Yıl | **`+1,266$ / Yıl`** | `~105$ / Ay` |
| **Aşama 3: Tam Kapasite** | **`110.000$`** (`10K + 4x25K`) | **`%0.38` (`418$`)** | **`+16,531$ / Yıl`** | **🔥 `+13,225$ / Yıl`** | **🔥 `~1,102$ / Ay`** |

---

## 7. Sonuç ve Görüşme Gündemi

1. **Teknik Olgunluk:** Sistemin yazılım mimarisi, 5 Şampiyon Varlık çekirdeği, sıfır ileri görüşlü backtest motoru, 5 kurumsal stres testi (`T = 5.08`) ve 7/24 canlı VPS/borsa entegrasyonu **%100 tamamlanmıştır.**
2. **Mevcut Darboğaz:** Mevcut `20.15$` test bakiyesi borsanın minimum kontrat sınırları nedeniyle 5 varlıkta tam oransal risk yönetimini ve bileşik büyümeyi kısıtlamaktadır.
3. **Danışılan Yol Haritası:** Mevcut bütçe kısıtının aşılması ve sistemin tohum sermaye / fon ölçekleme (*Prop Firm*) stratejisiyle sürdürülebilir şekilde büyütülmesi hedeflenmektedir.
