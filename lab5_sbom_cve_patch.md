# LAB 5 · SBOM / CVE / Patch
**Makine:** KR-300 Kameralı Robotlu Kutulama Hücresi (hayali) · **Çıktı:** Vulnerability Decision → EP 09 · 10 · 11

| Ad Soyad | Grup | Tarih |
|---|---|---|
| Emre Aşkın | | 25.10.2026 |

---

**Verilen kayıt:** Component X (PLC firmware kütüphanesi) · Sürüm 2.4 · CVE-XXXX-XXXX · Critical (CVSS 9.8) · Yama mevcut

**1. Bu CVE sizi gerçekten etkiliyor mu? (üç şart)**
| Şart | Kontrol | Sonuç |
|---|---|---|
| Bileşen var mı? | KR-300 SBOM'u: **standart PLC** firmware'i Component X 2.4 içeriyor. Safety PLC SBOM'unda yok (imalatçıdan yazılı teyit istenir). | Var (standart PLC) |
| Sürüm etkileniyor mu? | Duyuruda etkilenen sürümler 2.5 öncesi olarak kabul edildi → 2.4 etkileniyor. | Evet |
| Açık ulaşılabilir mi? | Açık, PLC'nin ağ servisi üzerinden. Mevcut düz ağda 4G modem → IPC → PLC yolu var. | **Evet** |
→ **Etkileniyoruz.** Hedef mimaride (Lab 2) ulaşılabilirlik Z3 içiyle sınırlanır ama sıfırlanmaz.

**2. Üretimi hemen durdurur musunuz?**
Hayır, otomatik olarak değil. Emniyet fonksiyonları bu PLC'ye bağlı değil ve açığa ulaşma yolunu birkaç saat içinde kapatabiliriz (aşağıdaki telafi edici önlemler). **Durdurma kriterleri:** açığın aktif olarak istismar edildiğine dair kanıt, PLC'de beklenmedik program/konfigürasyon değişikliği veya ulaşma yolunun kapatılamaması.

**3. Yamayı doğrudan mı, önce test mi? Nerede?**
Önce test. Aynı donanım ve firmware'e sahip **yedek PLC** üzerinde (yoksa imalatçının test düzeneğinde). Sıra: mevcut program ve konfigürasyon yedeği → test → geri dönüş planı → planlı duruşta uygulama → fonksiyon testi.

**4. Yama bir safety validation'ı etkiliyor mu? Nasıl anlarsınız?**
- İmalatçının yama notu: emniyetle ilgili cihaz / fonksiyon etkileniyor mu?
- Yamalanan cihaz Safety Function Map'te (Lab 1) safety yolunda mı? → Standart PLC değil.
- Safety PLC program CRC'si ve robot güvenlik konfigürasyonu checksum'ı, yama öncesi/sonrası aynı mı?
- **Sonuç:** Doğrudan etkilemiyor; ama standart PLC Safety PLC'ye durum sinyali gönderdiği için yama sonrası SF1–SF4 fonksiyon testleri tekrarlanır ve kaydedilir. Safety tarafına dokunsaydı tam yeniden doğrulama gerekirdi.

**5. Yama mümkün değilse telafi edici önlem ne olur?**
- PLC'nin kullanılmayan ağ servisini kapatmak
- C3/C4 conduit'lerinde PLC'ye yalnızca izinli kaynaklardan erişim
- 4G modemi ve uzak erişimi kapalı tutmak
- Ağ izleme / anomali alarmı
- Kararın risk kaydına yazılması: sorumlu, gerekçe, yeniden değerlendirme tarihi

---
*Bu föyün çıktısı Vulnerability Decision → Evidence Pack EP 09 · 10 · 11.*
