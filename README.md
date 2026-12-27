# Microsoft ISOC: Geleneksel SOC'tan Entegre ve Yapay Zekâ Destekli Güvenlik Operasyonlarına

**Microsoft Defender, Sentinel ve yapay zekâ ajanlarının ortak bir güvenlik operasyon modeli altında nasıl çalıştığına dair teknik bir inceleme**

Microsoft ISOC'u incelerken dikkatimi çeken en önemli nokta, Microsoft'un yalnızca yeni SIEM özellikleri sunması değil, güvenlik operasyonlarının çalışma biçimini değiştirmeyi hedeflemesi oldu.

Bugün birçok kurumda Microsoft Defender, Sentinel, Entra ID ve farklı güvenlik ürünleri kullanılıyor. Bu çözümler kendi alanlarında önemli yeteneklere sahip olsa da bir güvenlik olayının uçtan uca araştırılması hâlâ farklı sistemler, veri kaynakları ve operasyon ekipleri arasında ilerleyebiliyor.

Microsoft'un **Integrated Security Operations Center (ISOC)** yaklaşımı tam olarak bu problemi ele alıyor: güvenlik sinyallerini toplamakla sınırlı kalmadan anlamlandırmak, tehditleri araştırmak, müdahaleleri koordine etmek ve elde edilen bilgileri sürekli güvenlik iyileştirmesine dönüştürmek.

Microsoft, ISOC'u **23 Eylül 2026** tarihinde public preview olarak duyurdu. [1]

<img width="1536" height="1024" alt="Microsoft ISOC" src="https://github.com/user-attachments/assets/2e3349a3-654c-4ec4-a719-a44351844d79" />

## Neden yeni bir SOC yaklaşımına ihtiyaç var?

Bir kurumda şüpheli oturum açma alarmı oluştuğunu düşünelim. Güvenlik analisti önce Microsoft Entra ID üzerinden oturum kayıtlarını, ardından Defender for Endpoint üzerinden cihaz aktivitelerini inceliyor. Olay phishing ile başladıysa Defender for Office 365 kayıtlarına da bakılması gerekiyor. Farklı güvenlik ürünlerinin logları ilişkilendirilecekse Sentinel devreye giriyor.

Buradaki temel problem güvenlik verilerinin bulunmaması değil. **Problem, farklı kaynaklardaki güvenlik verilerinin aynı saldırı bağlamında ne kadar hızlı değerlendirilebildiği.**

Geleneksel SOC operasyonlarında üç önemli zorluk görüyorum:

1. **Parçalı görünürlük:** Olayın farklı aşamaları farklı sistemlerde bulunabiliyor.
2. **Operasyonel iş yükü:** Analistler alarm doğrulama, veri toplama ve araştırmaya zaman harcıyor.
3. **Müdahale gecikmesi:** Tehdit tespit edilse bile aksiyon için ek koordinasyon gerekebiliyor.

ISOC, bu süreçleri ortak bir operasyon deneyiminde birleştirmeyi hedefliyor.

## Microsoft ISOC tam olarak nedir?

ISOC, Microsoft Defender portalı içerisinde **SIEM, XDR, tehdit istihbaratı, otomasyon ve yapay zekâ** yeteneklerini bir araya getiren entegre güvenlik operasyonları yaklaşımıdır.

**ISOC, Microsoft Sentinel'in yeni adı değildir. Defender XDR'ın yerine geçen ayrı bir EDR ürünü de değildir.** Mevcut güvenlik teknolojilerini ortak veri bağlamı ve iş akışları üzerinden birleştiren bir platform deneyimidir. [2]

| Bileşen | Temel görevi |
|---|---|
| Microsoft Defender XDR | Endpoint, identity, email ve uygulama sinyallerinin ilişkilendirilmesi |
| Microsoft Sentinel | SIEM analitiği, üçüncü taraf loglar ve SOAR |
| Microsoft Threat Intelligence | Tehdit göstergeleri ve saldırgan davranışlarının değerlendirilmesi |
| Microsoft Security Copilot | AI destekli araştırma ve analiz |
| Microsoft Security Exposure Management | Saldırı yüzeyi ve güvenlik maruziyetlerinin değerlendirilmesi |
| Microsoft Perception | Uzmanlaşmış ajanlarla güvenlik operasyonlarının desteklenmesi |

Bu bileşenlerin tamamı ISOC ile otomatik lisanslanmaz veya etkinleşmez. Kullanılabilirlik ürün, lisans, bölge ve yapılandırmaya bağlıdır.

## ISOC mimarisi nasıl çalışıyor?

Microsoft'un yaklaşımını teknik açıdan dört katmanda değerlendirmek mümkün.

### 1. Security Signals: Güvenlik sinyalleri

İlk katmanda kurumun güvenlik ürünlerinden gelen veriler bulunuyor:

- **Defender for Endpoint:** Process, file ve network aktiviteleri
- **Defender for Identity:** Kimlik tehditleri
- **Defender for Office 365:** Phishing ve zararlı e-posta aktiviteleri
- **Microsoft Entra ID:** Kullanıcı ve oturum açma riskleri
- **Defender for Cloud:** Bulut iş yüklerine ilişkin güvenlik bulguları
- **Microsoft Sentinel:** Desteklenen üçüncü taraf güvenlik verileri

Bu katmanın görevi araştırma için gerekli telemetriyi sağlamak. Ancak bütün kaynakların aynı anda etkin olması gerekmez; müşterinin lisansları ve güvenlik mimarisi belirleyicidir.

### 2. Security Context: Güvenlik bağlamı

Bence ISOC'un en önemli katmanlarından biri burası. Bir IP adresinin şüpheli olması tek başına yeterli bilgi değildir.

- Bu IP hangi kullanıcıyla ilişkili?
- Kullanıcı hangi cihazdan bağlandı?
- Cihaz üzerinde başka şüpheli aktiviteler var mı?
- Kullanıcının kritik sistemlere erişimi bulunuyor mu?
- Olay daha büyük bir saldırı zincirinin parçası olabilir mi?

Defender XDR ve Sentinel gibi teknolojilerden gelen verilerin ilişkilendirilmesi, analistin tekil alarmlar yerine saldırının bütününü değerlendirmesine yardımcı olur.

### 3. AI and Automation: Analiz ve otomasyon

Bu katmanda Security Copilot, otomasyon iş akışları ve desteklenen yapay zekâ ajanları devreye giriyor. Security Copilot olayları özetleyebilir ve araştırmayı destekleyebilir. Sentinel otomasyonları yapılandırılmış koşullara göre belirli aksiyonları çalıştırabilir. Perception yaklaşımında uzmanlaşmış ajanların farklı güvenlik görevlerinde birlikte çalışması hedefleniyor.

**Bir AI ajanının analiz üretmesi, üretim ortamında otomatik değişiklik yapma yetkisine sahip olduğu anlamına gelmez.**

### 4. Security Response: Müdahale

Son katmanda bulgular aksiyona dönüştürülür:

- Şüpheli cihazın izole edilmesi
- Zararlı dosyanın karantinaya alınması
- Kullanıcı oturumlarının iptal edilmesi
- IOC engelleme
- Olayın ilgili ekibe atanması
- Yeni detection kurallarının hazırlanması

Bu aksiyonlar ilgili ürünün yetkilerine, otomasyon yapılandırmasına ve onay mekanizmalarına bağlıdır. Microsoft'un hedefi sinyalden müdahaleye uzanan süreci daha bütünleşik hâle getirmek. [1]

## Microsoft Sentinel ile ISOC arasındaki fark nedir?

Microsoft Sentinel geleneksel olarak Azure üzerinde Log Analytics workspace ile çalışan bulut tabanlı bir SIEM/SOAR çözümüdür. ISOC ise uygun müşterilerin bazı SIEM özelliklerinden doğrudan Defender portalında yararlanabilmesini sağlıyor.

| ISOC yeteneği | ISOC workspace gerekli mi? |
|---|---|
| Case management | Hayır |
| Natural-language playbook generation | Hayır |
| Enhanced automation rules | Hayır |
| SOC optimization | Hayır |
| UEBA | Evet |
| Ek Azure ve üçüncü taraf güvenlik verisi alımı | Evet |
| ISOC kapsamındaki belirli threat intelligence yetenekleri | Evet |
| Content hub ve CI/CD | Dağıtım hedefine bağlı |

Bu tablo Microsoft'un ISOC kapsamındaki workspace gereksinimlerini gösterir; tüm ürünlerin lisans koşullarını göstermez. [2]

Özellikle Microsoft 365 E5 müşterileri için bu önemli: mevcut Defender verileri üzerinden başlayıp gerektiğinde ek veri kaynaklarıyla genişlemek mümkün.

## ISOC'un çalışma mantığını örnek bir saldırı üzerinden inceleyelim

Bir kullanıcıya phishing e-postası gönderildiğini, zararlı bağlantı üzerinden kimlik bilgilerini kaptırdığını ve saldırganın bu hesapla oturum açmayı denediğini düşünelim.

**Aşama 1: Tehdidin tespit edilmesi.** Defender for Office 365 e-posta ve bağlantıyla ilişkili sinyaller üretebilir. Entra ID Protection desteklenen risk sinyallerine göre şüpheli oturum açmayı değerlendirebilir.

**Aşama 2: Olayların ilişkilendirilmesi.** Defender XDR ilişkili sinyalleri aynı olayda birleştirebilir. Analist şüpheli oturum açmanın e-posta kaynaklı başlangıcını da araştırabilir.

**Aşama 3: Araştırmanın genişletilmesi.** Analist şu sorulara cevap arar:

- Aynı IP'den başka hesaplara erişim denenmiş mi?
- Kullanıcının cihazında şüpheli işlem çalıştırılmış mı?
- Benzer e-postalar başka kullanıcılara ulaşmış mı?
- Hesap üzerinden olağan dışı erişimler gerçekleşmiş mi?

Desteklenen Security Copilot yetenekleri araştırmayı hızlandırabilir.

**Aşama 4: Müdahale.** Olay doğrulandığında uygun yetkilerle oturumlar iptal edilebilir, hesap erişimi sınırlandırılabilir, cihaz izole edilebilir veya zararlı göstergeler engellenebilir.

**Aşama 5: Güvenlik iyileştirmesi.** Bence en önemli aşama burası: **Bu saldırı neden mümkün oldu ve tekrarını önlemek için hangi kontrolü iyileştirmeliyiz?** Conditional Access, phishing-resistant MFA, endpoint politikaları ve detection kuralları yeniden değerlendirilir.

Bu, olası bir operasyon senaryosudur; bütün adımların her ortamda otomatik çalıştığı anlamına gelmez. Microsoft'un vizyonu olay sonrası bilgiyi saldırı öncesi korumaya geri taşımak. [1]

## ISOC ile Microsoft Perception arasındaki ilişki

Daha önce [Microsoft Perception üzerine yaptığım teknik incelemede](https://github.com/EmrErbulmus/Microsoft-Perception-Agentic-Security) Red, Blue ve Green Team ajanlarının ortak güvenlik bağlamında çalışmasını ele almıştım.

ISOC ve Perception birbirinden bağımsız iki güvenlik stratejisi değil. **ISOC** güvenlik sinyallerinin, verilerin ve müdahale kontrollerinin ortak operasyon temelini oluşturmayı; **Perception** ise uzman ajanlarla araştırma, risk değerlendirmesi ve iyileştirme görevlerini desteklemeyi hedefliyor.

Microsoft bu modeli üç kavramla açıklıyor:

**Signals → Context → Actuators**

- **Signals:** Güvenlik ortamında ne gerçekleşiyor?
- **Context:** Gerçekleşen aktivite ne anlama geliyor?
- **Actuators:** Bu bilgi doğrultusunda hangi güvenlik aksiyonu alınabilir?

Hedef, yalnızca alarm üreten değil, tehditleri anlamlandıran ve güvenlik durumunu sürekli iyileştiren bir operasyon modeli. [1]

## ISOC kimler tarafından kullanılabilir?

Microsoft'un dokümantasyonuna göre uygun lisanslar **Microsoft 365 E5, Microsoft 365 E7 ve Microsoft Defender Suite**. Mevcut Sentinel dağıtımı bulunmayan uygun müşteriler Defender portalından başlayabilir. Mevcut Sentinel müşterileri geçişi değerlendirebilir, ancak otomatik taşınmaz. Workspace gerektiren özellikler için gerekli izinlere sahip Azure aboneliği gerekir. [2]

### Veri saklama ve maliyet

**Dahil edilen Microsoft güvenlik verileri ile ücretlendirilebilir ek veri alımı aynı şey değildir.** Üçüncü taraf firewall, network ve cloud logları için ingestion maliyetleri oluşabilir. Retention süreleri ve ücretler veri kaynağına ve güncel koşullara bağlıdır. Bu nedenle kurulum öncesinde günlük log hacmi, saklama ihtiyacı ve ek hizmet maliyetleri hesaplanmalı. [2][3]

## Müşterilerde ISOC yaklaşımı nasıl olmalı?

Ben ISOC'u doğrudan yeni bir SIEM projesi olarak değil, **mevcut güvenlik yatırımlarını geliştiren bir SOC modernizasyonu** olarak değerlendiriyorum. Özellikle Microsoft 365 E5 ve Defender kullanan kurumlar için üç aşama öneriyorum.

### 1. Mevcut güvenlik mimarisinin değerlendirilmesi

- Defender for Endpoint cihazlarda ne ölçüde aktif?
- Defender for Identity kullanılıyor mu?
- Defender for Office 365 politikaları yapılandırılmış mı?
- Sentinel workspace ve mevcut veri kaynakları neler?
- Güvenlik olaylarını hangi ekip yönetiyor?
- Mevcut otomasyonlar ve RBAC sınırları neler?

### 2. Kontrollü pilot çalışma

Identity compromise, phishing investigation, suspicious PowerShell, endpoint malware ve lateral movement gibi sınırlı senaryolarla araştırma ve müdahale akışları test edilebilir. Amaç yalnızca alarmın oluştuğunu görmek değil, mevcut SOC'a göre gerçek kazanımı ölçmek.

### 3. SOC operasyonlarının iyileştirilmesi

| Metrik | Ne ölçülür? |
|---|---|
| Detection coverage | İlgili saldırı teknikleri için tespit kapsamı |
| False positive rate | Yanlış pozitif alarm oranı |
| MTTD | Tehdidi tespit etme süresi |
| MTTR | Olayı çözme süresi |
| Automation success | Otomasyonların başarı oranı |
| Log cost | Veri alımı ve saklama maliyeti |

AI araştırmalarında üretilen özetlerin gerçek telemetriyle doğrulanabilir olmasına özellikle dikkat edilmeli.

## ISOC geleneksel SIEM çözümlerinin yerini alacak mı?

Bence kesin bir cevap vermek için erken. Microsoft'un stratejisi SIEM ve XDR arasındaki operasyonel sınırları azaltmak. Ancak Splunk, Cortex XSIAM veya Google Security Operations kullanan kurumların mevcut yatırımlarını hemen değiştirmesi gerekmiyor.

Veri kaynakları, detection kuralları, SOAR entegrasyonları, saklama gereksinimleri, operasyonel süreçler ve toplam sahip olma maliyeti birlikte ele alınmalı. Büyük kurumlarda SIEM değişikliği yalnızca ürün geçişi değil, operasyonel dönüşümdür.

## Microsoft'un uzun vadeli hedefi ne?

Microsoft'un ISOC yaklaşımında üç hedef görüyorum:

1. **Güvenlik operasyonlarını tekilleştirmek:** Defender, Sentinel ve diğer yetenekleri ortak operasyon modelinde toplamak.
2. **AI ajanlarına ortak bağlam sağlamak:** Alarmın ötesinde kimlik, cihaz, olay ve müdahale kontrollerini uygun yetkilerle kullanabilmek.
3. **Reaktif SOC'tan sürekli savunmaya geçmek:** Olaylardan öğrenilenleri yeni tespitlere ve daha güçlü korumaya dönüştürmek.

Bu yaklaşım Agentic SOC stratejisinin temelini oluşturuyor. Ancak tamamen otonom, insan denetimine ihtiyaç duymayan bir SOC anlamına gelmiyor. [1]

## ISOC'un piyasadaki rakipleri kimler?

Microsoft bu dönüşümü hedefleyen tek üretici değil. Palo Alto Networks, CrowdStrike, SentinelOne, Cisco, Google Cloud ve Elastic de SIEM, XDR, otomasyon ve AI yeteneklerini farklı mimarilerle bir araya getiriyor. Aşağıdaki tablo performans sıralaması değil, **genel konumlandırma karşılaştırmasıdır**.

| Üretici | Platform | Öne çıkan yaklaşım |
|---|---|---|
| **Microsoft** | **ISOC** | Defender XDR, Sentinel ve AI entegrasyonu |
| Palo Alto Networks | Cortex XSIAM | AI destekli SOC otomasyonu; Cortex ekosistemi |
| CrowdStrike | Falcon Next-Gen SIEM | Endpoint/Falcon merkezli, agentic SOC |
| SentinelOne | Singularity ASOC | Otonom araştırma ve müdahale |
| Cisco | Splunk Enterprise Security | SIEM, SOAR ve gelişmiş veri analitiği |
| Google Cloud | Google Security Operations | Bulut ölçekli SIEM/SOAR ve tehdit analizi |
| Elastic | Elastic Security | Açık ve özelleştirilebilir SIEM mimarisi |

**Aralarındaki fark nedir?** Cortex XSIAM, Palo Alto güvenlik ekosistemi ve otomasyonuyla; CrowdStrike, Falcon telemetrisiyle; SentinelOne, AI araştırması ve müdahaleyle; Splunk, heterojen veri analitiğiyle; Google, bulut ölçekli analitikle; Elastic, esnek arama ve özelleştirmeyle öne çıkıyor. Microsoft ISOC'un doğal avantaj adayı ise zaten Microsoft 365, Entra ve Defender kullanan kurumlar.

**Peki hangisi daha iyi?** Tek bir cevap yok. Aynı phishing veya lateral movement senaryosunu farklı platformlarda test edip tespit doğruluğunu, analist eforunu, müdahale süresini, entegrasyon yükünü ve üç yıllık toplam maliyeti karşılaştırmak daha sağlıklı. Rakiplerin ürün sayfaları kaynaklarda yer alıyor. [4]–[9]

## Sonuç: ISOC'u nasıl değerlendiriyorum?

Microsoft ISOC'un en önemli katkısının yalnızca SIEM ve XDR yeteneklerini aynı portalda sunması olmadığını düşünüyorum. Asıl değişim, güvenlik operasyonlarının bağımsız araçlar yerine ortak veri, bağlam ve müdahale mekanizmaları üzerinden yürütülmesinde.

Ancak ISOC'un başarılı olması yalnızca platformun etkinleştirilmesine bağlı değil. Doğru yapılandırma, yeterli telemetri, uygun yetkilendirme, kontrollü otomasyon ve ölçülebilir SOC süreçleri hâlâ kritik.

**Benim açımdan ISOC, bir konsolidasyon çalışmasından daha fazlası: Agentic SOC modelinin çalışabilmesi için gerekli operasyonel temeli oluşturma girişimi.** Önümüzdeki dönemde belirleyici noktanın platformların kaç AI özelliği sunduğu değil, gerçek olaylarda ne kadar doğru, güvenilir ve ölçülebilir sonuç ürettiği olacağını düşünüyorum.

---

## Kaynaklar

1. [Microsoft Security Blog: Reimagining the SOC for the Agentic Era](https://www.microsoft.com/en-us/security/blog/2026/09/23/reimagining-the-soc-for-the-agentic-era-in-microsoft-defender/)
2. [Microsoft Learn: Integrated Security Operations Center (ISOC)](https://learn.microsoft.com/en-us/defender-xdr/isoc-overview)
3. [Microsoft Tech Community: ISOC in Microsoft Defender](https://techcommunity.microsoft.com/blog/MicrosoftThreatProtectionBlog/integrated-security-operations-center-in-microsoft-defender/4559097)
4. [Palo Alto Networks: Cortex XSIAM](https://www.paloaltonetworks.com/cortex/cortex-xsiam)
5. [CrowdStrike: Falcon Next-Gen SIEM](https://www.crowdstrike.com/en-us/platform/next-gen-siem/)
6. [SentinelOne: AI SIEM](https://www.sentinelone.com/platform/ai-siem/)
7. [Cisco Splunk: Enterprise Security](https://www.splunk.com/en_us/products/enterprise-security.html)
8. [Google Cloud: Security Operations](https://cloud.google.com/security/products/security-operations)
9. [Elastic Security](https://www.elastic.co/security)
10. [Microsoft ISOC Ürün Sayfası](https://www.microsoft.com/tr-tr/security/business/solutions/integrated-security-operations-center)
11. [Microsoft Perception: Agentic SOC Mimarisi ve Sürekli Siber Savunma](https://github.com/EmrErbulmus/Microsoft-Perception-Agentic-Security)

*Bağımsız teknik değerlendirme | Emre Erbulmuş | Aralık 2026*
