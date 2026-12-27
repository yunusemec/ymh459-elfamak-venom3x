# Pasif Dinleme (Passive Reconnaissance) Raporu — Elfamak Venom 3X

| Ad Soyad | Numara | Grup | Tarih |
|---|---|---|---|
| Yunus Emeç | 235541044 | 1.Şube / Gece-B | 25.12.2026 |

- **Ders:** Yazılım Mühendisliğinde Güncel Konular (YMH459)
- **Makine:** Elfamak Venom 3X CNC İşleme Merkezi (ahşap CNC router)
- **Yöntem:** Açık kaynak araştırması (OSINT) ve ağ dinleme planı
- **Kodlar:** K- kapı, Z bölge, C geçiş (LAB 2) · R- risk (LAB 3)

> **Kısa sonuç.** Makineye hiçbir paket gönderilmedi ve sahaya gidilmedi; bu yüzden **canlı trafik kaydı yok**. Açık kaynaktan üç somut bulgu çıktı:
>
> 1. Kablosuz el çarkının üreticisi Elfatek'in başka bir kablosuz ürününde, **kaydedilen sinyalin tekrar oynatılmasına** dayanan bir kimlik doğrulama açığı kayıtlı (CVE-2024-12137).
> 2. Kontrol ünitesinin markası Beckhoff'un haberleşme protokolü ADS **şifresizdir**; üretici yalnızca korunan ağda kullanılmasını söylüyor.
> 3. Beckhoff 21.12.2026'da **CVSS 9.8** puanlı yeni bir bildirim yayımladı.
>
> Üçünün de Venom 3X'i etkileyip etkilemediği **bilinmiyor**; model ve sürüm sahada okunmalı.

## 1. Kapsam ve kurallar

Pasif bilgi toplama, hedefe paket göndermeden yalnızca açıkta olanı okumaktır. Yazılımdaki karşılığı, çalışan servise istek atmak yerine onun loglarını okumaktır. Venom 3X'te bunun nedeni emniyettir: 11 kW'a kadar spindle, 24.000 dev/dk ve otomatik yükleme platformu olan bir makinede [K13], aktif tarama kontrol ünitesini takarsa sonuç yalnızca veri kaybı olmayabilir.

| Yapıldı | Yapılmadı |
|---|---|
| Firma kataloğu ve belgelerinin incelenmesi (22.10.2026, kimlik kartı) | Makineye veya firmanın ağına tarama, bağlantı denemesi |
| NVD, CERT@VDE ve Beckhoff bildirimlerinin taranması (25.12.2026) | Firmayla iletişim (ders kuralı) |
| Dinleme planının ve filtrelerin hazırlanması | Sahada canlı trafik kaydı |

## 2. Nereden dinlenir?

Venom 3X'te tek bir "ağ" yok, üç ayrı ortam var. Her biri farklı bir araç ister.

```mermaid
flowchart LR
  OFIS["Z0 · Ofis / CAM"] -- "C1 · program" --> SW["Fabrika ağı (switch)"]
  SRV["Uzak servis (varsayım)"] -- "C2" --> SW
  SW --> PC["Beckhoff kontrol ünitesi"]
  PC -- "makine içi hat (varsayım: EtherCAT)" --> DRV["Servo ve spindle sürücüleri"]
  HW["Kablosuz el çarkı + acil stop"] -. "C3 · radyo" .-> PC
  A(["A · mirror port"]) -.-> SW
  B(["B · prob, planlı duruşta"]) -.-> DRV
  C(["C · spektrum analizörü"]) -.-> HW
```

| Nokta | Ne duyulur | Nasıl | Dikkat |
|---|---|---|---|
| **A · Fabrika ağı** (C1, C2) | Program aktarımı, ADS, uzak servis izleri | Switch'te mirror (SPAN) port | Makineye dokunmaz; ilk tercih |
| **B · Makine içi hat** (Z2) | Kontrol ünitesi ile sürücüler arasındaki çevrim (**Varsayım:** EtherCAT) | Araya giren prob. Beckhoff ET2000 yaklaşık 1 µs gecikme ekliyor [P8] | Kablo sökmek hattı keser. Yalnızca planlı duruşta, makine güvenli durumdayken takılır |
| **C · Radyo** (C3) | El çarkının hareket ve acil stop sinyali | Spektrum analizörü | **Wireshark bunu göremez;** sinyal Ethernet'ten geçmez |

**C noktası bu makinenin farkıdır.** En yüksek riskli kapı olan K-03 (LAB 3, R-01) ağ dinlemesinde hiç görünmez. Yalnızca Wireshark kaydına bakıp "şüpheli trafik yok" demek yanıltıcı olur.

## 3. Dinleme planı (Wireshark / tcpdump)

Dinleyen bilgisayar da konuşmamalıdır: ağ kartına IP verilmez ve Wireshark'ta ad çözümleme kapatılır. Yoksa bilgisayarın kendi ARP, DHCP ve DNS paketleri ağa çıkar ve dinleme pasif olmaktan çıkar.

```
tcpdump -i eth0 -nn -s 0 -w venom3x.pcap                      # tüm trafik
tcpdump -i eth0 -nn -s 0 -w venom3x.pcap ether host <MAC>     # makinenin adresi öğrenilince
```

| Wireshark filtresi | Ne aranır | Venom 3X için anlamı |
|---|---|---|
| `arp` | IP, MAC, komşu cihazlar | MAC'in ilk 3 baytı (OUI) üreticiyi verir: Beckhoff mu, Siemens mi? |
| `mdns \|\| ssdp \|\| llmnr` | Kendini duyuran cihazlar | Panel PC'nin adı ve işletim sistemi hakkında ipucu |
| `tcp.port == 48898 \|\| udp.port == 48899` | Şifresiz ADS ve ADS keşfi [P1] | Takım boyu veya tabla koruma eşiği açık metin mi gidiyor? Komutu kim gönderiyor (`ams.sendernetid`)? |
| `tcp.port == 8016` | Secure ADS [P1] | Varsa iyi haber: haberleşme şifreli |
| `ecatf \|\| ecat` | EtherCAT (B noktası) | Fabrika ağında görünürse Z2 ayrılmamış demektir |
| `s7comm \|\| pn_dcp` | Siemens seçeneği | Katalogda kontrol "Beckhoff / Siemens" [K13 s.12] |
| `opcua \|\| mbtcp` | Üst sistem bağlantısı (MES/ERP) | K-05 gerçekten var mı? |
| `smb \|\| smb2 \|\| ftp` | Dosya paylaşımı | Takım yolu programı makineye buradan mı giriyor (K-01)? |
| `http \|\| telnet \|\| tcp.port == 3389` | Web arayüzü, uzak masaüstü | Beckhoff cihaz yönetim arayüzü veya RDP açık mı? |
| `dns \|\| tls.handshake.extensions_server_name` | Dışarıya kurulan bağlantılar | Uzak servis yazılımının izi (K-02) |
| `ntp` | Saat eşitleme | Saat yanlışsa olay kayıtlarının sırası tutmaz (LAB 6) |

Filtrelerin yazımı TShark 4.2.2 ile denendi; hepsi geçerli. Trafik üzerinde denenmedi, çünkü kayıt yok.

## 4. Açık kaynak bulguları (OSINT)

| Aranan | Bulunan | Durum |
|---|---|---|
| Kontrol markası | Beckhoff; teknik tabloda "Beckhoff / Siemens" [K1], [K13 s.12] | Kaynaklı |
| El çarkı | Elfatek markalı, kablosuz, üzerinde acil durdurma görünümlü buton [K13 s.10]. Elfa Grup'un kablosuz el çarkı 100 m menzil ve çift acil stop rölesiyle tanıtılıyor [P2] | Kaynaklı; **aynı model olduğu varsayım** |
| Radyo frekansı, eşleştirme yöntemi | El çarkının ürün sayfasında yok [P2] | Bilinmiyor |
| Kontrol yazılımı ve sürümü | Yayımlanmamış | Bilinmiyor |
| Kullanım kılavuzu, varsayılan parola | Venom 3X için bulunamadı | Kamuya açık kanıt yok |
| Uzak servis yazılımı | Elfamak ile ilişkili bir sonuç çıkmadı | Bilinmiyor (K-02 varsayım olarak kalıyor) |

**Arama ifadeleri:** `"Elfamak" "Venom" kullanım kılavuzu filetype:pdf` · `"Elfamak" TwinCAT OR "uzaktan destek" OR TeamViewer OR AnyDesk` · `Elfatek kablosuz CNC el çarkı` · `Elfatek CVE`

## 5. Bilinen zafiyetler (CVE)

**NVD anahtar kelime araması, 25.12.2026:** Elfamak **0** · "Venom 3X" **0** · Elfatek **2** · Beckhoff **18** · TwinCAT **19**

Yalnızca makinenin adını aramak "sıfır sonuç" verir ve yanlış bir rahatlık yaratır. Sonuç, bileşenlerin üreticileri aranınca çıkıyor. NVD de tek başına yetmiyor: aşağıdaki 2026 tarihli Beckhoff kayıtları "TwinCAT" aramasında görünmedi, üreticinin kendi bildirim listesinden bulundu [P3].

| Kayıt | Ne diyor | CVSS | Venom 3X ile bağı |
|---|---|---|---|
| **CVE-2024-12137** (19.03.2025) | Elfatek ANKA JPD-00028, V.01.01 öncesi: sinyali kaydedip tekrar oynatarak kimlik doğrulamayı atlatma [P4] | 7.6 | El çarkı da Elfatek ürünü. **Aynı ürün olduğuna dair kanıt yok;** aynı yöntemin kullanılıp kullanılmadığı doğrulanmalı |
| **CVE-2024-12136** (19.03.2025) | Aynı üründe eksik kimlik doğrulama adımı [P5] | 6.9 | Aynı |
| **CVE-2026-93557** (21.12.2026) | Beckhoff cihaz yönetim web arayüzünde parola denemesi sınırlanmıyor. Windows CE, WEC7 ve bazı Windows 10 imajları etkileniyor [P6] | **9.8** | Panel PC bu imajlardan birini kullanıyorsa ve arayüz ağdan erişilebiliyorsa |
| **CVE-2026-18767, -18768, -18769** (11.11.2026) | TwinCAT 3 sürücüsü yerel kullanıcıya fiziksel belleği açıyor [P7] | 7.8 | TwinCAT 3 sürümü eskiyse; önce yerel erişim gerekir (K-01, K-04) |
| **CVE-2017-16726** | ADS şifreleme içermez; dinlenebilir ve sahte paket üretilebilir. Çözüm: korunan ağ veya Secure ADS [P9] | – | ADS fabrika ağına çıkıyorsa |

**Üç şart (LAB 5):** bileşen var mı → *olası* · sürüm etkileniyor mu → *bilinmiyor* · ulaşılabilir mi → *bilinmiyor*. Karar: doğrulanana kadar **"etkilenebilir"**.

## 6. Risk matrisine etkisi (LAB 3)

| Pasif bulgu | Senaryo | L | S | E | Skor | Ne değişti? |
|---|---|---|---|---|---|---|
| El çarkı üreticisinin başka bir kumandasında tekrar oynatma açığı | **R-01** El çarkından yetkisiz hareket → ezilme, kesilme | 2 | 3 | 2 | **12 · Yüksek** | L=2 varsayımdı, artık bir dayanağı var. El çarkının da etkilendiği doğrulanırsa L=3 olur: **18 · Kritik** |
| Şifresiz ADS veya dosya paylaşımı | **R-03** Değiştirilmiş program → vakum kaybı → fırlayan parça | 2 | 3 | 2 | **12 · Yüksek** | A noktasındaki kayıt doğrulayacak |
| Uzak servis izi (DNS, TLS, RDP) | **R-04** Fidye → üretim durur | 3 | 1 | 3 | **9 · Yüksek** | Fiziksel sonuç yok; emniyet bulgusu değil |
| Emniyet ayarına yazma komutu | **R-02** Acil stop gecikir → ağır kesilme | 1 | 3 | 1 | **3 · Düşük ⚑** | S=3 kuralı: skor düşük olsa da listede kalır |

Puanlar LAB 3'teki gibi bırakıldı; doğrulanmamış bir kayıtla puan yükseltilmedi.

## 7. Bulgudan gereksinime

| # | Gereksinim | Dayanak |
|---|---|---|
| **G1** | El çarkı her komutu tek kullanımlık doğrulamalı; kaydedilmiş bir sinyal tekrar gönderildiğinde makine hareket etmemeli. Bağlantı kopunca güvenli duruma geçmeli | CVE-2024-12137, LAB 4 R5 |
| **G2** | ADS fabrika ağına çıkmamalı; çıkması gerekiyorsa Secure ADS kullanılmalı | [P9], LAB 2 C1 |
| **G3** | Cihaz yönetim arayüzü (TCP 80/443) yalnızca bilinen adreslere açık olmalı, öntanımlı parola değiştirilmeli | [P6] |
| **G4** | Acil stop zinciri ağdan ve kontrol yazılımından bağımsız kalmalı | LAB 4 R1–R3 |
| **G5** | Elfamak, Beckhoff bildirimlerini ve Elfatek kayıtlarını düzenli izlemeli | SWOT-SMART H2 |

**Dinlerken şüpheli bir şey görülürse:** önce insan. Makine güvenli duruma alınır, vakum takım durana kadar açık kalır. Sonra cihaz resetlenmeden `.pcap`, loglar ve ayar yedeği saklanır. Bu kayıtlar LAB 6'daki 24 saat / 72 saat / 14 gün bildirim zincirinin kanıtıdır.

## 8. Sonuç ve sonraki adım

Pasif aşama makineye dokunmadan nereye bakılacağını netleştirdi: önce el çarkı, sonra ADS, sonra yönetim arayüzü. Cevaplanamayan sorular sahada şu sırayla kapanır:

1. **Etiket okuma:** el çarkının modeli ve sürümü, panel PC'nin modeli ve imaj sürümü, TwinCAT sürümü.
2. **A noktasından kayıt:** en az bir tam üretim döngüsü ve bir program yükleme anı.
3. **Planlı duruşta** B ve C noktaları.
4. Aktif tarama ancak bundan sonra, üreticinin izniyle ve makine güvenli durumdayken.

## Kaynaklar

**[K1], [K13]:** Elfamak ürün sayfası ve Venom 3X kataloğu, erişim 22.10.2026 (ayrıntı: `00-makine-kimlik-karti.md`). Firma sitesi 25.12.2026'da sertifika uyarısı verdiği için yeniden açılmadı.

**Bu rapor için, erişim 25.12.2026:**

- **[P1]** Beckhoff, Important TCP/UDP ports: https://infosys.beckhoff.com/content/1033/ipc_security_win10/11019143435.html
- **[P2]** DirectIndustry, Elfa Group kablosuz el çarkı: https://www.directindustry.com/prod/elfa-group/product-40567-2517992.html
- **[P3]** Beckhoff güvenlik bildirimleri listesi: https://infosys.beckhoff.com/content/1033/ipc_security/216172783089841163.html
- **[P4]** CVE-2024-12137, NVD araması ve Tenable (CVSS): https://www.tenable.com/cve/CVE-2024-12137
- **[P5]** CVE-2024-12136, CVE kaydı: https://cveawg.mitre.org/api/cve/CVE-2024-12136
- **[P6]** Beckhoff Advisory 2026-002: https://download.beckhoff.com/download/document/product-security/Advisories/advisory-2026-002.pdf
- **[P7]** Beckhoff Advisory 2026-001: https://download.beckhoff.com/download/document/product-security/Advisories/advisory-2026-001.pdf
- **[P8]** Beckhoff ET2000: https://www.beckhoff.com/en-au/products/i-o/ethercat-development-products/elxxxx-etxxxx-fbxxxx-hardware/et2000.html
- **[P9]** Beckhoff Advisory 2017-001 (ADS): https://download.beckhoff.com/download/document/product-security/Advisories/advisory-2017-001.pdf
- NVD araması: https://nvd.nist.gov/vuln/search

*Bu bir eğitim çıktısıdır, resmî denetim değildir.*
