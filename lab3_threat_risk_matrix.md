# LAB 3 · Threat & Risk + Risk Matrix
**Makine:** KR-300 Kameralı Robotlu Kutulama Hücresi (hayali) · **Çıktı:** Risk Register → EP 04 Risk Assessment

| Ad Soyad | Grup | Tarih |
|---|---|---|
| Emre Aşkın | | 25.10.2026 |

---

Ölçek: L (olasılık), S (şiddet), E (maruziyet) — her biri 1–3. Skor = L × S × E.

| # | Senaryo (kim → kapı → ne yapar → zincir → fiziksel sonuç) | L | S | E | Skor | Öncelik |
|---|---|---|---|---|---|---|
| R1 | **Dış saldırgan** → sızan paylaşılan servis parolası + sürekli açık 4G modem → IPC'ye uzak masaüstüyle girer → düz ağdan robot kontrolörünün hız/alan limitlerini değiştirir → operatör sıkışma giderirken robot beklenenden hızlı / geniş alanda hareket eder → **ezilme, ağır yaralanma** | 2 | 3 | 3 | 18 | **Kritik** |
| R2 | **İçeriden (yetkili kullanıcı)** → HMI bakım ekranı → ışık perdesi muting süresini uzatır → çıkış ağzına giren el durdurma üretmez → **el sıkışması / uzuv kaybı** | 1 | 3 | 2 | 6 | Orta → **öne alındı (S=3)** |
| R3 | **Fidye yazılımı** → bakımcının USB belleği → mühendislik istasyonu ve HMI şifrelenir → hat durur; ekipler HMI olmadan sıkışan ürünleri elle temizlerken kilitleme-etiketleme adımı atlanır → **manuel müdahalede yaralanma** | 2 | 2 | 2 | 8 | Orta |

Renk eşikleri: Kritik 18–27 · Yüksek 9–17 · Orta 4–8 · Düşük 1–3

**1. En yüksek öncelikli senaryonuz hangisi? Neden?**
R1 — uzaktan, fiziksel erişim olmadan, insanın en sık bulunduğu anda (sıkışma giderme) doğrudan ağır yaralanmaya giden kısa bir zincir.

**2. S=3 olup skoru düşük kalan senaryonuz var mı? Nasıl görünür kılacaksınız?**
Evet, R2 (skor 6). Risk kaydında "S=3 — öne alındı" bayrağıyla R1'in hemen arkasına yazılır. Önlem: muting kararını standart PLC'den Safety PLC'ye taşımak ve muting parametrelerini değişiklik kaydına bağlamak. Skor düşük diye listenin sonuna düşmesine izin verilmez.

> **Altın kural kontrolü:** Üç senaryonun da zinciri "veri çalındı"da değil, hattaki insanın fiziksel zararında bitiyor.

---
*Bu föyün çıktısı Risk Register → Evidence Pack EP 04 Risk Assessment.*
