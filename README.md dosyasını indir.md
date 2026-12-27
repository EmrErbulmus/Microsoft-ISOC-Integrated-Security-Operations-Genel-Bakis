# Microsoft ISOC: Güvenlik Operasyonlarında Yeni Bir Yaklaşım

**Defender XDR, Microsoft Sentinel ve yapay zekâ destekli SOC operasyonlarına teknik ama anlaşılır bir bakış**

> Bu yazı Microsoft'un ISOC yaklaşımını teknik mimari, kullanım senaryosu, müşteri değerlendirmesi ve pazar alternatifleri üzerinden ele alan bağımsız bir incelemedir. Ürün özelliklerinin kullanılabilirliği lisans, bölge ve önizleme durumuna göre değişebilir.

## Neden ISOC?

Bir phishing olayını araştırırken e-posta, kimlik, endpoint ve firewall verilerinin farklı konsollarda bulunması analistin zamanını tüketebiliyor. Sorun çoğu zaman veri eksikliği değil, **verilerin aynı saldırı bağlamında hızlıca birleştirilememesi**.

Microsoft'un Eylül 2026'da public preview olarak duyurduğu **Integrated Security Operations Center (ISOC)**, SIEM, XDR, tehdit istihbaratı, otomasyon ve AI yeteneklerini Microsoft Defender portalında bir araya getirmeyi hedefliyor. Benim açımdan önemli olan yeni bir ekran değil; tespitten araştırmaya, müdahaleden kalıcı iyileştirmeye uzanan iş akışının sadeleşmesi. [1][2]

## ISOC nedir, ne değildir?

ISOC, Sentinel'in yeni adı veya Defender XDR'ın yerini alan bağımsız bir EDR değildir. Microsoft güvenlik operasyonları için **birleşik deneyim ve işletim modeli** sunar.

| Bileşen | Operasyondaki rolü |
|---|---|
| Defender XDR | Endpoint, kimlik, e-posta ve uygulama sinyallerini ilişkilendirme; olay araştırma ve müdahale |
| Microsoft Sentinel | SIEM analitiği, ek veri kaynakları ve SOAR |
| Threat Intelligence | IOC ve saldırgan davranışlarını bağlama yerleştirme |
| Security Copilot | Desteklenen senaryolarda AI destekli özetleme ve araştırma |
| Security Exposure Management | Maruziyet ve saldırı yüzeyini değerlendirme |
| Microsoft Perception | Uzman ajanlarla araştırma ve savunma süreçlerini desteklemeye yönelik yaklaşım |

Bu ürünlerin hepsi ISOC lisansıyla otomatik etkinleşmez. Her yeteneğin lisansı, yetkisi ve destek kapsamı ayrı kontrol edilmelidir. [1][2]

## Teknik çalışma modeli

### 1. Sinyaller

Defender for Endpoint cihaz aktivitelerini; Defender for Office 365 e-posta tehditlerini; Entra ID oturum açma ve kimlik risklerini; Sentinel ise desteklenen Azure ve üçüncü taraf kaynakların verilerini sağlayabilir. **Daha çok log tek başına daha iyi detection demek değildir**: veri kalitesi ve kapsama önemlidir.

### 2. Bağlam

Tek bir şüpheli IP alarmından çok, şu sorulara cevap ararım: Hangi kullanıcı? Hangi cihaz? Hangi yetki? Aynı anda başka şüpheli hareket var mı? XDR korelasyonu ve SIEM analitiği bu araştırmayı aynı olay çevresinde toplamaya yardımcı olur.

### 3. Analiz ve otomasyon

Analist Advanced Hunting/KQL ile kanıt arayabilir, desteklenen Security Copilot deneyimleriyle özet veya sorgu önerisi alabilir. Otomasyon kuralları ve playbook'lar tekrarlayan adımları yönetebilir. **AI önerisi, otomatik olarak uygulanmış güvenlik değişikliği değildir.**

### 4. Müdahale ve geri besleme

Yetkili ve yapılandırılmış ürünlerde oturum iptali, endpoint izolasyonu veya IOC engelleme gibi aksiyonlar uygulanabilir. Olay sonrasında Conditional Access, e-posta koruması ve detection kuralları gözden geçirilir. Microsoft'un hedeflediği döngü, olaydan öğrenilen bilgiyi saldırı öncesi korumaya geri taşımaktır. [2]

## Sentinel'den farkı ve workspace kararı

ISOC ile uygun müşteriler bazı SIEM işlevlerini geleneksel bir Sentinel dağıtımını başlangıç şartı yapmadan Defender portalında kullanabilir.

| ISOC yeteneği | ISOC workspace gerekir mi? |
|---|---|
| Case management | Hayır |
| Natural-language playbook generation | Hayır |
| Enhanced automation rules | Hayır |
| SOC optimization | Hayır |
| UEBA | Evet |
| Ek Azure ve üçüncü taraf veri alımı | Evet |
| Threat intelligence (ISOC kapsamındaki ilgili yetenek) | Evet |
| Content hub ve CI/CD | Dağıtım hedefine bağlı |

Bu ayrım Microsoft'un ISOC dokümantasyonundaki özellik kapsamına dayanır; başka ürün deneyimlerinin lisans koşullarını tarif etmez. [1]

## Örnek senaryo: Phishing'den hesap ele geçirmeye

1. **İlk sinyal:** Defender for Office 365 şüpheli e-posta veya URL etkinliği tespit edebilir.
2. **Kimlik:** Entra ID Protection, desteklenen sinyallerle riskli oturum açmayı işaretleyebilir.
3. **Korelasyon:** Defender XDR ilişkili uyarıları bir olay bağlamında birleştirebilir.
4. **Araştırma:** Analist IP, kullanıcı, cihaz, e-posta ve varsa Sentinel'deki üçüncü taraf logları karşılaştırır.
5. **Müdahale:** Yetki ve yapılandırmaya bağlı olarak oturum iptali, erişim sınırlandırma veya cihaz izolasyonu uygulanabilir.
6. **İyileştirme:** Phishing-resistant MFA, Conditional Access ve detection kapsamı yeniden değerlendirilir.

Bu bir **örnek iş akışıdır**; bütün adımların her tenant'ta otomatik çalışacağı iddiası değildir.

## ISOC nasıl kullanılmaya başlanır?

**Portal:** [Microsoft Defender](https://security.microsoft.com)

Microsoft'un belirttiği uygun lisanslar **Microsoft 365 E5, Microsoft 365 E7 veya Microsoft Defender Suite**. Workspace gerektiren özellikler için gerekli izinlere sahip Azure aboneliği gerekir. Mevcut Sentinel müşterileri otomatik olarak ISOC'a taşınmaz. [1]

Ben müşteride şu sırayı izlerdim:

1. **Readiness:** Lisans, Defender onboarding, kimlik/e-posta sinyalleri, Sentinel workspace ve SOC süreçlerini envanterle.
2. **Kapsam:** Önce Defender-native kullanım mı, yoksa üçüncü taraf firewall/VPN/cloud logları da mı gerekli, karar ver.
3. **Pilot:** Phishing, identity compromise ve suspicious PowerShell senaryolarını çalıştır.
4. **Ölçüm:** MTTD, MTTR, false positive, detection coverage ve analistin manuel adım sayısını karşılaştır.
5. **Kontrollü genişleme:** Otomasyonlarda RBAC, insan onayı, hata yönetimi ve geri alma senaryolarını tanımla.

### Maliyet konusunda dikkat

Dahil edilen Defender verileri ile ücretlendirilen ek veri alımı aynı şey değildir. Retention, üçüncü taraf ingestion, Azure hizmetleri ve Security Copilot koşulları ayrı değerlendirilmelidir. Preview döneminde duyurulan avantajları müşteri tenant'ında doğrulamadan fiyat veya saklama taahhüdü vermem. [1][3]

## ISOC ile Microsoft Perception ilişkisi

[Microsoft Perception incelememde](https://github.com/EmrErbulmus/Microsoft-Perception-Agentic-Security) ajanların Red, Blue ve Green Team görevlerinde nasıl uzmanlaşabildiğini ele almıştım. ISOC bu vizyonun ihtiyaç duyduğu ortak **sinyal, bağlam ve müdahale kontrolleri** temelini oluşturmaya çalışıyor. Perception ise uzman ajanların bu temelde görevleri desteklemesini hedefliyor. Ajanın analiz üretmesi, kendiliğinden üretim değişikliği yaptığı anlamına gelmez. [2]

## Microsoft'un hedefi ve benim değerlendirmem

Microsoft'un yönü, ayrı konsollarda ilerleyen reaktif SOC iş akışlarından **ortak bağlamla çalışan, AI destekli ve sürekli iyileşen savunma** modeline geçmek. Ancak otonomi, güvenilir telemetri, yetki sınırları ve insan denetimi olmadan başarı anlamına gelmez.

Benim için doğru başarı kriteri kaç AI özelliği bulunduğu değil: **Saldırı daha erken fark edildi mi, araştırma doğru kanıta dayandı mı, müdahale güvenli yapıldı mı ve tekrar riski azaldı mı?**

## ISOC'un piyasadaki rakipleri kimler?

Microsoft bu dönüşümde tek değil. Diğer üreticiler de SIEM, XDR, SOAR ve AI araştırmasını farklı merkezlerden birleştiriyor. Aşağıdaki tablo bir performans sıralaması değil, **platformların genel konumlandırma farklarının özeti**.

| Üretici | Platform | Öne çıkan yaklaşım |
|---|---|---|
| **Microsoft** | **ISOC** | Defender XDR, Sentinel ve AI entegrasyonu |
| Palo Alto Networks | Cortex XSIAM | AI destekli SOC otomasyonu; Cortex ve network güvenliği ekosistemi |
| CrowdStrike | Falcon Next-Gen SIEM | Falcon/endpoint merkezli, AI destekli SOC |
| SentinelOne | Singularity ASOC | Otonom araştırma ve müdahale yaklaşımı |
| Cisco | Splunk Enterprise Security | SIEM, SOAR ve geniş veri analitiği |
| Google Cloud | Google Security Operations | Bulut ölçekli SIEM/SOAR ve tehdit analizi |
| Elastic | Elastic Security | Esnek arama, detection ve özelleştirilebilir SIEM mimarisi |

**Aralarındaki fark nerede?** Palo Alto, Cortex ekosistemi ve otomasyonunu; CrowdStrike, Falcon telemetrisini; SentinelOne, AI araştırma ve müdahaleyi; Splunk, heterojen veri analitiğini; Google, bulut ölçekli analitiği; Elastic ise esnek arama ve entegrasyonu öne çıkarıyor. Microsoft'un belirgin avantaj adayı ise zaten Entra, Microsoft 365 ve Defender kullanan müşterilerin mevcut güvenlik sinyallerini ortak operasyonda değerlendirebilmesi.

Buna rağmen Microsoft ağırlıklı olmak tek başına seçim kriteri değil. Aynı phishing ve lateral movement senaryolarıyla **tespit kapsamı, analist eforu, müdahale süresi, entegrasyon yükü ve üç yıllık toplam maliyet** karşılaştırılmalı. En iyi platform, müşterinin gerçek ortamında ölçülebilir sonuç üreten platformdur.

## Sonuç

ISOC'u yalnızca yeni bir SIEM paketi olarak görmüyorum. Daha önemli tarafı, güvenlik operasyonlarının alarm merkezli bir modelden **ortak bağlam, kontrollü otomasyon ve sürekli iyileştirme** modeline geçişini desteklemesi. Bu geçişin başarısı ürün adından çok doğru telemetri, iyi tasarlanmış süreçler ve kanıtlanabilir sonuçlara bağlı.

---

## Kaynaklar

1. [Microsoft Learn - ISOC Overview](https://learn.microsoft.com/en-us/defender-xdr/isoc-overview)
2. [Microsoft Security Blog - Reimagining the SOC for the Agentic Era](https://www.microsoft.com/en-us/security/blog/2026/09/23/reimagining-the-soc-for-the-agentic-era-in-microsoft-defender/)
3. [Microsoft Tech Community - Integrated Security Operations Center](https://techcommunity.microsoft.com/blog/MicrosoftThreatProtectionBlog/integrated-security-operations-center-in-microsoft-defender/4559097)
4. [Microsoft ISOC ürün sayfası](https://www.microsoft.com/tr-tr/security/business/solutions/integrated-security-operations-center)
5. [Palo Alto Cortex XSIAM](https://www.paloaltonetworks.com/cortex/cortex-xsiam)
6. [CrowdStrike Next-Gen SIEM](https://www.crowdstrike.com/en-us/platform/next-gen-siem/)
7. [SentinelOne AI SIEM](https://www.sentinelone.com/platform/ai-siem/)
8. [Splunk Enterprise Security](https://www.splunk.com/en_us/products/enterprise-security.html)
9. [Elastic Security](https://www.elastic.co/security)

*Bağımsız teknik değerlendirme | Emre Erbulmuş | Aralık 2026*
