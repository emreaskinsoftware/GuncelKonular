# LAB 1 · Safety Architecture
**Makine:** KR-300 Kameralı Robotlu Kutulama Hücresi (hayali) · **Çıktı:** Safety Function Map → EP 03 Safety Functions

| Ad Soyad | Grup | Tarih |
|---|---|---|
| Emre Aşkın | | 25.10.2026 |

---

**1. Bu makinede tehlike nedir? İnsan neyden zarar görür?**
- Robot kolunun çarpması / ezmesi — en çok operatör sıkışan kutuyu almak için hücreye girdiğinde.
- Konveyör ve kutu çıkış ağzında el/kol sıkışması (içe çekme noktası).
- İkincil: hareketli kutuların düşmesi, servis sırasında beklenmedik yol alma.

**2. Safety function (emniyet fonksiyonu) hangisidir?**
| No | Emniyet fonksiyonu | Tetikleyici → Tepki | PLr |
|---|---|---|---|
| SF1 | Acil durdurma | E-stop → robot + konveyör durur (Kategori 1 durdurma, sonra STO) | d |
| SF2 | Kapı kilitleme | Kapı açılırsa / açma isteği → kontrollü durdurma, durunca STO; hareket varken kapı açılmaz | d |
| SF3 | Çıkış ağzı koruması | Işık perdesi kesilirse (muting dışı) → konveyör + robot durur | d |
| SF4 | Beklenmedik yol almanın önlenmesi | Kapı kapanınca makine kendiliğinden başlamaz; reset dışarıdan bilinçli yapılır | c |

**3. Safety-related control system nerede?**
E-stop / kapı anahtarı / ışık perdesi → **Safety PLC** → sürücülerdeki **STO** + ana **kontaktör** → güvenli durum. Robot kontrolörünün **güvenlik konfigürasyonu** (hız ve alan limitleri) da bu yolun parçasıdır. Standart PLC, HMI ve IPC bu yolun **dışındadır**.

**4. Normal PLC ile Safety PLC farkı nedir?**
Normal PLC üretimi yönetir; arızası "yanlış çalışma" demektir. Safety PLC çift kanallı, kendini sürekli test eden, sertifikalı bir cihazdır; arıza algılarsa güvenli duruma geçer. Programı ayrı şifre ve imza/CRC ile korunur, değişince fark edilir.

**5. PLr / SIL neden var? Bu fonksiyon için neden önemli?**
Riskin büyüklüğü kadar güvenilirlik ister. SF2 için ISO 13849-1 risk grafiği: **S2** (ciddi, kalıcı yaralanma) · **F2** (vardiyada birkaç kez sıkışma giderme) · **P1** (kapı açılmadan önce hareket görülebilir) → **PLr d**. Fonksiyon bu seviyenin altında kalırsa, insanın bulunduğu anda arızalanma olasılığı kabul edilemez kadar yükselir.

**6. Safe state (güvenli durum) nedir?**
Robot ve konveyör motorlarında tork yok (STO aktif), ana kontaktör açık, kapı kilitli değil ama makine yeniden başlatılamaz; tekrar başlatma yalnızca hücre dışından reset ile.

**7. Safety function hangi dijital bağımlılıklara sahip?**
- Safety PLC programı ve parametreleri (gecikme süreleri, SS1 rampa süresi)
- Robot kontrolörü güvenlik konfigürasyonu (azaltılmış hız, yasak alanlar)
- Sürücülerin güvenlik parametreleri ve firmware sürümleri
- Güvenli haberleşme (ör. PROFIsafe benzeri güvenli protokol)
- Işık perdesi muting mantığı — **mevcut durumda standart PLC'de** (zayıf nokta)
- Mühendislik istasyonundaki safety yazılımı ve safety şifresi

**8. Siber müdahale hangi noktadan bu fonksiyonu bozar?**
- **Uzak erişim → IPC → düz ağ → robot kontrolörü:** hız/alan limitleri değiştirilirse SF2 sonrası içerideki insan korunmaz.
- **Standart PLC / HMI:** muting süresi uzatılırsa SF3 fiilen devre dışı kalır.
- **Mühendislik istasyonu:** safety şifresi ele geçerse Safety PLC'ye değiştirilmiş program yüklenebilir.
- Dijital kesişim noktası: IPC/uzak erişim ile safety yolunun aynı ağda olması.

---
*Bu föyün çıktısı Safety Function Map → Evidence Pack EP 03 Safety Functions.*
