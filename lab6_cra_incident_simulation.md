# LAB 6 · CRA Incident Simulation
**Makine:** KR-300 Kameralı Robotlu Kutulama Hücresi (hayali) · **Çıktı:** Incident Workflow → EP 13 Incident Response

| Ad Soyad | Grup | Tarih |
|---|---|---|
| Emre Aşkın | | 25.10.2026 |

---

**Senaryo:** 10:15 — Servis hesabında yetkisiz erişim tespit edildi. PLC konfigürasyonu değişmiş olabilir. Makine çalışıyor. Vardiya sorumlusu benim.

**1. 10:15 — ilk 15 dk: Kimi ararsınız? İlk üç eylem?**
Aranacaklar: otomasyon/bakım sorumlusu · OT/BT güvenlik sorumlusu · İSG uzmanı · üretim müdürü · imalatçının servis birimi (hesap onlara ait).
1. **Makineyi kontrollü durdur**, hücreye kimseyi sokma. Konfigürasyon bilinmediği için emniyet fonksiyonlarına güvenmeden önce doğrulamak gerekir. Enerjiyi kesme, cihazları yeniden başlatma.
2. **Uzak erişimi kes** — 4G modemin bağlantısını ayır / VPN kuralını kapat. Cihazları silme, sıfırlama.
3. **Olay günlüğünü başlat** — saat, kim neyi gördü, ne yapıldı.

**2. İlk 2 saat: Emniyet güvende mi? Neyi korursunuz? Hangi hesap kapatılır?**
- *Emniyet:* Safety PLC program CRC'si ve robot güvenlik konfigürasyonu checksum'ı referans kayıtla karşılaştırılır. Uyuşmazlık yoksa SF1–SF4 fonksiyon testleri yapılır; ancak sonra hücreye girilir ve üretime dönülür.
- *Kanıt:* PLC, robot ve IPC'nin **çalışan hâlinin** yedeği (üzerine yazmadan okuma), HMI/IPC olay günlükleri, modem/VPN/güvenlik duvarı kayıtları, IPC disk imajı, zaman damgaları.
- *Hesaplar:* İhlal edilen servis hesabı devre dışı; aynı parolayı paylaşan tüm hesapların parolası değişir; imalatçıdan kendi tarafındaki erişim kayıtları istenir.

**3. 24 saat — CRA erken uyarı: Hangi bilgi hazır olmalı?**
Ne zaman fark edildi · hangi ürün/makine ve firmware sürümleri · kötü niyetli eylem şüphesi var mı · başka müşterileri/ülkeleri etkileme ihtimali · alınan ilk önlemler.
*Not:* CRA bildirimi **imalatçının** yükümlülüğüdür (AB'de ENISA platformu üzerinden). Makineyi işleten firma olarak bizim görevimiz imalatçıya bu bilgileri hızla iletmek ve kendi kurumsal / ulusal bildirim prosedürümüzü işletmek.

**4. 72 saat — CRA bildirim: Kök neden, etki, önlem — kim ne yapıyor?**
| Rol | Görev |
|---|---|
| OT güvenlik | Ön kök neden analizi (ör. sızan paylaşılan parola + sürekli açık modem) |
| Otomasyon | Konfigürasyon karşılaştırması: ne değişti, hangi parametre |
| İSG | Emniyet etkisinin değerlendirilmesi ve test kayıtları |
| İmalatçı | Üründe açık var mı, düzeltici önlem / yama |
| Yönetim / hukuk | Bildirim içeriğinin onayı, müşteri iletişimi |

**5. Son rapor: Hangi loglar / kayıtlar korunmuş olmalı?**
VPN/modem bağlantı kayıtları · jump server oturum kayıtları · PLC/robot program yedekleri (önce/sonra) ve değişiklik günlüğü · Safety PLC CRC değerleri · IPC olay günlükleri · hesap yönetimi kayıtları · olay günlüğü (zaman çizelgesi) · yeniden doğrulama test kayıtları.
*Not:* CRA'da son rapor süresi olay türüne göre değişir — istismar edilen açıkta düzeltme yayımlandıktan sonra 14 gün, ciddi olayda 72 saatlik bildirimden itibaren 1 ay.

> **En sık hata:** "Resetleyip devam edelim." Önce emniyet, hemen sonra kanıt.

---
*Bu föyün çıktısı Incident Workflow → Evidence Pack EP 13 Incident Response.*
