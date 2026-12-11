# LAB 7 · AI Safety Challenge
**Makine:** KR-300 Kameralı Robotlu Kutulama Hücresi (hayali) · **Çıktı:** AI Fail-Safe Decision → EP 03 + EP 15

| Ad Soyad | Grup | Tarih |
|---|---|---|
| Emre Aşkın | | 25.10.2026 |

---

**Zincir:** Kamera → YZ modeli (IPC) → OK / RED → Parametre (ürün tipine göre robot kavrama programı) → Robot

**Temel tasarım kararı:** YZ yalnızca kalite kararı ve program seçimi yapar; **hiçbir emniyet fonksiyonu YZ'ye bağlı değildir.** Robot hız ve alan limitleri robot güvenlik konfigürasyonunda sabittir; YZ ne derse desin aşılamaz. Böylece YZ, Makine Emniyeti Yönetmeliği'ndeki "emniyet fonksiyonu gören, kendi kendine gelişen sistem" sınıfına girmez.

**1. Model yanlış sınıflandırdı (kusurlu parçaya OK verdi). Sistem ne yapmalı?**
- Sonuç bir **kalite** sorunudur; insan emniyeti, robot limitleri sabit olduğu için etkilenmez.
- *İkinci kontrol:* Kutulama sonrası ağırlık kontrolü + her 50 kutuda bir insan örneklemesi.
- *Parametre koruması:* YZ'nin seçebileceği robot programları önceden onaylı bir listeden gelir; liste dışı değer gelirse robot hareket etmez.
- *İzleme:* Ret oranı ve geri dönen ürünler takip edilir; sapmada model gözden geçirilir.

**2. Girdi manipüle edildi (kamera verisi bozuk/sahte). Nasıl fark edilir? Ne yapılır?**
- *Fark etme:* Kare sayacı / zaman damgası kontrolü (donmuş veya tekrarlanan kare), parlaklık-odak istatistikleri, konveyör üzerindeki sabit kalibrasyon işaretinin her N karede görülmesi, kamera–IPC bağlantısının ayrı bölgede olması.
- *Şüpheli girdide:* Tüm ürünler **RED** (güvenli yön), alarm, hat yavaşlar; devam için operatör onayı gerekir.

**3. Confidence düştü. Eşik ne olmalı? Altında ne yapılır?**
| Güven skoru | Davranış |
|---|---|
| ≥ 0,90 | Otomatik karar |
| 0,70 – 0,90 | Ürün ayrı "kontrol" kasasına → insan kararı |
| < 0,70 | RED |
| Arka arkaya 20 ürün < 0,90 | Hat durur, model kayması şüphesi → bakım / yeniden eğitim |
Eşikler örnektir; doğrulama verisinde kabul edilen "yanlış OK" oranına göre belirlenir ve kaydedilir.

## Karar tablosu — AI Fail-Safe Decision
| Başarısızlık | Tanımladığımız güvenli davranış (kavram) |
|---|---|
| Model yanlış sınıflandırdı | Ağırlık kontrolü + insan örneklemesi; robot programı onaylı listeden; robot limitleri YZ dışında sabit (**fail-safe + monitoring**) |
| Girdi manipüle edildi | Görüntü bütünlüğü kontrolleri; şüphede hepsi RED + operatör onayı (**monitoring + fail-safe + human override**) |
| Confidence düştü | Kademeli eşik; belirsiz ürün insana; ardışık düşük güvende hat durur (**confidence threshold + fallback + human override**) |

---
*Bu föyün çıktısı AI Fail-Safe Decision → Evidence Pack EP 03 + EP 15.*
