# LAB 2 · IEC 62443 Mini Workshop
**Makine:** KR-300 Kameralı Robotlu Kutulama Hücresi (hayali) · **Çıktı:** Zone / Conduit Diagram → EP 05 Zone & Conduit

| Ad Soyad | Grup | Tarih |
|---|---|---|
| Emre Aşkın | | 25.10.2026 |

---

## Görev A — Varlıkları bölgelere ayırın

**1. Hangi varlıklar aynı bölgede?**
| Bölge | Varlıklar | Hedef güvenlik seviyesi (SL-T) |
|---|---|---|
| Z0 · Kurumsal | Ofis ağı (ERP / e-posta) | — (BT politikası) |
| Z1 · DMZ / Uzak Erişim | Uzak servis erişimi (VPN sonlandırma + jump server) | SL 2 |
| Z2 · Operasyon / İzleme | SCADA istemcisi | SL 2 |
| Z3 · Hücre Kontrol | Standart PLC, HMI, robot kontrolörü, görüntü işleme IPC'si | SL 2 |
| Z4 · Emniyet | Safety PLC (+ safety I/O, sürücülerin STO tarafı) | SL 3 |
| Z5 · Mühendislik | Mühendislik istasyonu (yalnızca bakım penceresinde bağlanır) | SL 2 |

**2. Safety PLC'yi hangi bölgeye koydunuz — neden?**
Ayrı bir **Z4 · Emniyet** bölgesine. Çünkü bozulmasının sonucu insan yaralanmasıdır; kritikliği hücre kontrolden yüksektir. Ayrı bölge sayesinde Z3'teki bir ele geçirme (ör. IPC) Safety PLC'ye otomatik yol açmaz; Z4'e her geçiş tek ve denetlenen bir kapıdan olur.

**3. Bölgeler arası geçişler (conduit) nerede? Ne kontrol edilecek?**
| Conduit | Geçiş | Kontrol |
|---|---|---|
| C1 | Z0 ↔ Z2 | Güvenlik duvarı; yalnızca üretim emri / sayaç verisi, tek yönlü ve izinli portlar. Ofisten OT'ye doğrudan oturum yok. |
| C2 | İnternet ↔ Z1 | VPN + MFA; yalnızca jump server'a ulaşılır. |
| C3 | Z1 ↔ Z3 | Jump server üzerinden, kişisel hesap, oturum kaydı, onaylı zaman penceresi. |
| C4 | Z2 ↔ Z3 | SCADA yalnızca okuma (sertifikalı OPC UA benzeri); yazma komutu yok. |
| C5 | Z3 ↔ Z4 | Yalnızca tanımlı durum sinyalleri (ör. "kapı kapalı", "sistem hazır"). Z3'ten Safety PLC programına / parametrelerine yazma yok. Muting kararı Z4'e taşınır. |
| C6 | Z5 ↔ Z3/Z4 | Fiziksel bağlantı + safety şifresi; değişiklik öncesi/sonrası CRC kaydı ve iş emri. |

## Görev B — Uzak erişim kararı

| Karar | Seçenekler | Seçiminiz + nedeni |
|---|---|---|
| Aracı? | Doğrudan / Jump server | **Jump server** — servis teknisyeni makineye değil ara noktaya bağlanır; erişim tek yerde denetlenir. |
| Tünel? | Açık / VPN | **VPN** — trafik şifreli; 4G modemden düz ağa açık kapı kalmaz. |
| Kimlik? | Parola / MFA | **MFA** — sızan parola tek başına yetmez. |
| Hesap? | Paylaşılan / Kişisel | **Kişisel** — kimin ne yaptığı bilinir; kişi ayrılınca yalnızca onun hesabı kapanır. |
| Kayıt? | Yok / Tam oturum kaydı | **Tam oturum kaydı** — olay incelemesinde kanıt; CRA bildirimlerinde kök neden için gerekir. |
| Zamanlama? | Sürekli açık / Varsayılan kapalı | **Varsayılan kapalı** — vardiya sorumlusu iş emriyle belirli süre açar; süre bitince kendiliğinden kapanır. |

---
*Bu föyün çıktısı Zone / Conduit Diagram → Evidence Pack EP 05 Zone & Conduit.*
