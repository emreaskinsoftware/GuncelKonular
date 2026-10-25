# LAB 4 · Secure Remote Access
**Makine:** KR-300 Kameralı Robotlu Kutulama Hücresi (hayali) · **Çıktı:** Secure Architecture → EP 02 + EP 06

| Ad Soyad | Grup | Tarih |
|---|---|---|
| Emre Aşkın | | 25.10.2026 |

---

## Görev A — Mevcut → Hedef

| MEVCUT | HEDEF (ilkelerle yeniden tasarım) |
|---|---|
| İmalatçı → 4G modem → **doğrudan IPC** (uzak masaüstü) | İmalatçı → **VPN** → **jump server (Z1)** → yalnızca izinli hedef cihaz (Z3) |
| Tek paylaşılan "servis" hesabı, parola yıllardır aynı | Teknisyen başına **kişisel hesap**, **MFA** |
| Modem 7/24 açık | **Varsayılan kapalı**; vardiya sorumlusu iş emriyle 2 saatlik pencere açar |
| Kayıt yok | **Tam oturum kaydı** (ekran + komut), jump server'da saklanır |
| IPC'den tüm cihazlara (Safety PLC dahil) düz ağ yolu | Zone/conduit ayrımı (Lab 2); Z4 Emniyet bölgesine uzaktan yazma yolu yok |

## Görev B — Functional safety köprüsü

**1. Saldırgan tüm önlemlere rağmen içeri girerse emniyet fonksiyonu etkilenir mi? Neden?**
- **Mevcut tasarımda: evet.** Robot güvenlik konfigürasyonu ağdan değiştirilebiliyor ve muting standart PLC'de; içeri giren SF2 ve SF3'ü zayıflatabilir.
- **Hedef tasarımda: hayır (amaçlanan).** Emniyet fonksiyonları Safety PLC ve donanım (STO, kontaktör) üzerinden çalışıyor; emniyet parametrelerine uzaktan yazma yolu yok. Saldırgan üretimi durdurabilir ya da bozabilir, ama E-stop, kapı ve ışık perdesi yine durdurur.

**2. Emniyet fonksiyonunun kontrol sisteminden bağımsız çalışması için GEREKSİNİM (çözüm değil):**
- G1: Emniyet fonksiyonları, standart kontrol sistemi ve ağ hangi durumda olursa olsun (kapalı, hatalı, ele geçirilmiş) güvenli duruma geçebilmelidir.
- G2: Ağdan gelen hiçbir komut veya sinyal bir emniyet fonksiyonunu devre dışı bırakamamalı ya da köprüleyememelidir (muting dahil).
- G3: Emniyet parametrelerinde değişiklik yalnızca makine başında, kimliği doğrulanmış yetkili kişi tarafından yapılabilmelidir.
- G4: Her emniyet değişikliği iz bırakmalı (kim, ne zaman, ne değişti) ve yeniden doğrulama yapılmadan makine üretime alınamamalıdır.

Bu gereksinimler Makine Emniyeti Yönetmeliği (2023/1230/AB) Ek III 1.1.9 (bozulmaya karşı koruma) ve 1.2.1 (kontrol sistemlerinin emniyeti) ile ilişkilendirilir.

> *Tarafsızlık notu: Föy çözüm değil gereksinim tanımlatır; tasarım kararı firmanındır.*

---
*Bu föyün çıktısı Secure Architecture → Evidence Pack EP 02 + EP 06.*
