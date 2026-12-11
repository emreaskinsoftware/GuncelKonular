# KR-300 · SWOT Analizi

Kameralı Robotlu Kutulama Hücresi (hayali eğitim makinesi). Analiz, lab föylerinde aldığımız önlemleri de kapsıyor.

| | Olumlu | Olumsuz |
|---|---|---|
| **İç etkenler** | **S · Güçlü yönler (önlemlerimiz)**<br>• Emniyet ayrı bir yolda çalışıyor: Safety PLC ve STO<br>• Ağ bölgelere ayrıldı, emniyet bölgesine uzaktan yazma yok<br>• Uzak erişim: VPN, MFA, kişisel hesap, oturum kaydı<br>• YZ yalnızca kalite kararı veriyor; şüphede RED | **W · Zayıf yönler**<br>• Geçiş öncesindeki düz ağ ve paylaşılan parola<br>• Muting'in Safety PLC'ye taşınması yeniden doğrulama gerektiriyor<br>• Yama hızı imalatçının firmware'ine bağlı<br>• Jump server ve izleme ek bakım yükü getiriyor |
| **Dış etkenler** | **O · Fırsatlar**<br>• Makine Emniyeti Yönetmeliği'ne (2023/1230/AB) erken uyum<br>• CRA'nın 24/72 saat bildirimlerine hazır olay müdahale akışı<br>• Kanıt paketiyle denetimde ve müşteri gözünde güven<br>• Aynı mimarinin diğer hücrelerde şablon olarak kullanılabilmesi | **T · Tehditler**<br>• USB ya da e-postayla gelen fidye yazılımı<br>• Tedarik zinciri kaynaklı açıklar (CVE)<br>• Yetkili kullanıcının hatası ya da kötüye kullanımı<br>• Kamera girdisinin manipülasyonu, model kayması |

> Makine Emniyeti Yönetmeliği (2023/1230/AB), 16 Ekim 2026 tarihli ve 33402 sayılı Resmî Gazete'de yayımlandı.
