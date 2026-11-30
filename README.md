# COLREG / 24 — 3D Köprüüstü Simülatörü

[![Canlı Demo](https://img.shields.io/badge/Canlı_Demo-GitHub_Pages-1565b5?style=for-the-badge)](https://hyper066.github.io/colreg24/)
[![Tek Dosya HTML](https://img.shields.io/badge/Tek_Dosya-HTML_%2B_WebGL-0c7b72?style=for-the-badge)](#kurulum-ve-çevrimdışı-kullanım)
[![Dil](https://img.shields.io/badge/Dil-TR_%7C_EN-2d5f94?style=for-the-badge)](#)
[![Çevrimdışı](https://img.shields.io/badge/Çevrimdışı-100%25_Bağımsız-486073?style=for-the-badge)](#)

**COLREG 1972 (Uluslararası Denizde Çatışmayı Önleme Tüzüğü) Kural 24** başta olmak üzere yedekleme, itme, bordadan çekme, seyir fenerleri (Kural 20–23), gündüz şekilleri (Ek I) ve kısıtlı manevra durumlarını etkileşimli **3D WebGL** ortamında incelemek ve pratik yapmak için geliştirilmiş, **harici bağımlılığı olmayan tek dosyalık (~337 KB)** köprüüstü eğitim simülatörü.

👉 **Canlı Simülatör:** [https://hyper066.github.io/colreg24/](https://hyper066.github.io/colreg24/)

---

## Öne Çıkan Özellikler

### 1. Operasyon Senaryoları (9 Senaryo)
Tüm senaryolar, gemi boyu (`≥ 50 m`), yedek boyu (`> 200 m`), yarı batık genişlik (`≥ 25 m`) ve uzunluk (`> 100 m`) eşiklerine göre fenerleri ve gündüz şekillerini anlık olarak günceller.

| # | Senaryo | İlgili COLREG Kuralları |
| :-: | :--- | :--- |
| 1 | **Çekerek Yedekleme** *(Towing Astern)* | `24(a) · (d) · (e)` |
| 2 | **Birleşik Tekne** *(Composite Unit)* | `24(b) · 23` |
| 3 | **İleri İterek** *(Pushing Ahead)* | `24(c) · (d) · (f)(i)` |
| 4 | **Bordadan Yedek** *(Towing Alongside)* | `24(c) · (d) · (f)(ii)` |
| 5 | **Yarı Batık Cisim** *(Partly Submerged)* | `24(a) · (d) · (g)` |
| 6 | **Elverişsiz / Işıksız Cisim** *(Impracticable Tow)* | `24(a) · (d) · (h)` |
| 7 | **Tehlike Yardımı** *(Distress Assistance)* | `24(i) · 36` |
| 8 | **Kısıtlı Manevralı Yedek** *(RAM Tow)* | `24(a) · (d) · (e) + 27(b)(d)` |
| 9 | **Serbest Seyir · Normal Gemi** *(Open Sea)* | `23` |

### 2. Filo, Barç Dizilimleri ve Halat Fiziği
* **16 Farklı Gemi & Cisim Modeli:** 6 çeken/iten tekne *(Liman Römorkörü, Okyanus Römorkörü, İtici Römorkör, AHTS, Konteyner/Kuru Yük, Kurtarma Korveti)* ve 10 yedeklenen/itilen gemi *(Konteyner, LNG/LPG, VLCC, Kruvaziyer, Ro-Ro, Dökme Yük, Düz Barç, Çoklu Barç Grubu, Yarı Batık Platform, Dracone Yakıt Barcı)*.
* **7 Çoklu Barç Dizilimi (`24(f)`):** `2×2`, `2×3`, `3×2`, `3×3`, `1×3`, `1×4` ve kademeli `2×3` dizilimlerinde en dış/en ön borda ve en kıç pupa fener yerleşimi.
* **Canlı Boyutlandırma & Halat Fiziği:** Özelleştirilebilir boy/en/yükseklik, kıçtan kıça toplam yedek boyu hesabı, zincir eğrisi *(catenary)* halat sehimi/gerilimi ve dümen dönüşünde yedek savrulması *(tow sheer)*.

### 3. Kamera, Enstrümanlar ve Taktik Göstergeler
* **Çoklu Kamera Modları:** 3×3 dış gözlem istasyonları, gemi içi köprüüstü & güverte bakış noktaları, **Yatay 360° Orbit**, ivmeli **Free-Cam** (mobil dokunmatik uçuş pedi dahil) ve **Kural 22 Menzil Testi** (`0,25–7 NM` + `×6` dürbün).
* **Canlı Gözlem Kartı (`V1 / V2`):** Bakış açınızdan gerçek fiziksel görünürlük (sektör + gövde engel/raycast) filtresiyle görünen fenerler, gündüz şekilleri, kerteriz/mesafe ve halat verileri.
* **Taktik Katmanlar:** Kural 21 **Fener Sektör Yayları** (`225°`, `112,5°`, `135°`) ve CPA/TCPA risk uyarılı, sürüklenebilir, ölçeklenebilir **Mini Radar** (`H↑` / `N↑`).

### 4. Atmosfer, Deniz ve Ortam Motoru
* **WMO & Denizcilik Standartları:** Douglas (`0–9`) deniz durumu, solugan (`0–4`), Beaufort (`0–12`) rüzgâr ve yönü, WMO 4377 yüzey görüş mesafesi (`< 50 m` – `≥ 50 km`), 12 farklı yağmur/kar/fırtına (`ww`) kodu ve **Kural 20** kısıtlı görüş fener otomasyonu.
* **24 Saatlik Gün Döngüsü:** Gece, alacakaranlık ve gündüz geçişleri ile canlı saat ve oynat/duraklat kontrolü.
* **Prosedürel Kıyı ve Trafik:** Boğaz, ada, iskele/sancak kıyısı, tekrarlanabilir kara tohumu *(seed)* ve hareketli çevre trafiği.

### 5. Öğrenme, Sınav ve Serbest Pratik Merkezi
* **7 Rehberli Ders (27 Adım):** Tıklanabilir adım çubuğu, *"Neye Bakmalı?"* işaret çipleri, 360° Orbit inceleme ve her ders sonunda mini test *(50 m & Kural 22 menzilleri dersi dahil)*.
* **Sınav & Quiz Modu:** 43 kural sorusu + 3D gece feneri, **gündüz şekli** ve **50 m kıç silyon** soruları; gözlem açı şeridi (`Pruva · İskele · Sancak · Pupa · Orbit`), canlı kronometreli **20 soruluk sınav**, konu bazlı başarı karnesi ve yerel yanlış tekrarı (`localStorage`).
* **Serbest Pratik ("Ne Görüyorum?"):** Tek tıkla **Rastgele Gece** veya **Rastgele Gündüz Şekli** sahnesi oluşturma ve sahne anlık görüntüsüyle *(snapshot/restore)* önceki ayarlarınıza otomatik geri dönme.

### 6. Çevrimdışı Paylaşım ve Dışa Aktarım
* **Bağlantı & QR Kod:** Senaryo, gemiler, hava, saat, kara tohumu ve göstergeleri sıkıştırılmış URL hash'ine ve tam ekran/PNG **QR koda** kodlar.
* **A4 PDF Ders Notu / Sınav Sayfası:** Gömülü **Liberation Sans** TrueType Türkçe fontlarıyla tamamen çevrimdışı A4 PDF üretimi (3D görüntü, fener/şekil listesi, boyutlar, koşullar, kural metni, not satırları ve QR kod).
* **PNG & Çevrimdışı HTML İndir:** Anlık sahne/radar ekran görüntüsü (`.png`) ve tek tıkla temiz bağımsız `.html` kopyası indirme.

---

## Klavye ve Fare Kısayolları

| Kısayol | İşlev |
| :--- | :--- |
| **Sürükle** | Kamerayı çevir / Orbit modunda 360° dön |
| **Fare Tekerleği / İki Parmak** | Yakınlaştır / uzaklaştır (zoom) |
| **Çift Tık** | Kamera bakış açısını ve yakınlaştırmayı sıfırla |
| `A` / `D` veya `←` / `→` | Orbit & Menzil Testinde yatay dönüş; Free-Cam'de sola/sağa hareket |
| `W` / `S` veya `↑` / `↓` | Free-Cam modunda ileri/geri uçuş |
| `Space` / `Shift` | Free-Cam modunda yüksel / alçal |
| `Ctrl` / `Alt` | Free-Cam hassas (yavaş) / hızlı uçuş |
| `F` | Tam ekran aç / kapat |
| `1` – `4` | Quiz modunda şık seçimi |
| `Enter` | Quiz modunda sonraki soruya geçiş |

---

## Kurulum ve Çevrimdışı Kullanım

Simülatör herhangi bir sunucu, derleme aracı veya internet bağlantısı gerektirmez:

1. Tarayıcıda doğrudan açmak için: **[hyper066.github.io/colreg24](https://hyper066.github.io/colreg24/)**
2. Çevrimdışı kullanmak için depodaki **`index.html`** dosyasını (veya uygulama alt çubuğundaki **HTML indir** bağlantısını) indirip herhangi bir modern WebGL destekli tarayıcıda açmanız yeterlidir.

---

## English Overview

**COLREG / 24 Bridge Simulator** is a self-contained, zero-dependency, offline **3D WebGL** training simulator (~337 KB single HTML file) focused on **COLREG 1972 Rule 24** (towing, pushing, composite units, partly submerged and impracticable tows, distress assistance) alongside Rules 20–36.

* **9 towing/pushing & underway scenarios** with automatic 50 m, 100 m, 25 m, and 200 m COLREG light/shape thresholds.
* **16 vessel types**, 7 multi-barge formations, dynamic catenary towline physics, and bow/propeller wake shaders.
* **Bridge instruments:** 3×3 external views, onboard bridge/deck viewpoints, Rule 22 Range Test (`0.25–7 NM`), Rule 21 Light Sector arcs, draggable CPA/TCPA Mini Radar, and raycast-verified Live Observation HUD.
* **Learning & Exam center:** 7 guided 3D tutorials (27 steps), timed 20-question exam with topic breakdown, 3D night-light & day-shape recognition quizzes, and local mistake tracking.
* **Offline export & sharing:** Compact URL & QR code sharing, PNG capture, and offline A4 PDF lesson/quiz sheets with embedded TrueType fonts.

---

## Uyarı / Disclaimer

Bu uygulama yalnızca **denizcilik eğitimi ve görsel çalışma** amaçlıdır; resmî COLREG metni yerine geçmez ve gerçek seyir/manevra kararlarında kullanılamaz.

*For maritime training and study purposes only; not an official COLREG text and not for operational navigation.*
