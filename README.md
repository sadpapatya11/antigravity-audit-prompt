# Antigravity Periyodik Denetim Promptu (v2)

Antigravity ortamındaki aktif global kuralları, becerileri (skills), hook yapılandırmalarını, MCP sunucu tanımlarını, `memory` MCP kayıtlarını, güvenlik duruşunu ve Turn 0 token verimliliğini **önce salt-okunur (read-only)** olarak denetleyen; onaylı uygulama sonrası **test & rollback kapısı** çalıştıran ve sonunda **kendi kendini geliştiren (self-improving)** kapsamlı v2 denetim şablonudur.

## v2 İle Gelen Yenilikler

- **Sayısal Tavan / Limit Dayatması Yok:** Hiçbir kural dosyası, beceri veya prompt için keyfi satır/kelime/token üst sınırı dayatılmaz; yalnızca mevcut ayak izi objektif olarak **ölçülür**, **şişkinlik (bloat)** ve **tekrar** kaynakları tespit edilir.
- **4 Eksenli Derin Denetim:**
  1. **Eksen A (Verimlilik & Bağlam Mimarisi):** *Always-On* vs *On-Demand* ayrımı, *Prompt Cache* önek düzeni ve yüksek şema maliyetli MCP'ler için *CLI ikamesi*.
  2. **Eksen B (Güvenilirlik & Mekanik Kapılar):** *Fail-Open / Bypass* açıkları, *Hook gecikme (latency)* maliyeti, kural çakışmaları ve *Prose-to-Gate* (düz metin kuraldan deterministik hook/script kapısına geçiş).
  3. **Eksen C (Yaşam Döngüsü & Hafıza Hijyeni):** *Dead Skill* telemetrisi, *Outgrown Skill* (güncel modellerin aştığı yamalar) ve *Memory Dream Cycle* (grafik konsolidasyonu).
  4. **Eksen D (Tedarik Zinciri & Güvenlik):** *Trojan-Source* / gizli Unicode taraması, *MCP Pinning* (sürüm/kaynak sabitleme) ve *Exfiltration* (veri sızdırma) zinciri analizi.
- **3 Aşamalı Güvenli Döngü:**
  1. **Aşama 1:** Salt-okunur denetim ve kanıta dayalı, onay bekleyen eylem planı (`P0`, `P1`, `P2`) + onaylı uygulama.
  2. **Aşama 2:** Değişiklik sonrası sentaks/hook test kapısı ve tek adımda geri dönüş (*Rollback Gate*).
  3. **Aşama 3:** Güncel pratikler için internet araştırması, somut *Öncesi / Sonrası* iyileştirme önerisi ve onaylı prompt güncellemesi.

## Kullanım

1. Aşağıdaki v2 şablonunu kopyalayın.
2. Antigravity üzerinde yeni bir sohbet başlatıp şablonu doğrudan yapıştırın.
3. **Aşama 1**'de sistemde hiçbir değişiklik yapılmaz; yalnızca kanıta dayalı ölçümler, bulgular ve onay bekleyen eylem planı sunulur.
4. Onayınızla uygulanan değişikliklerin ardından ajan otomatik olarak **Aşama 2** (Test & Rollback Kapısı) ve **Aşama 3** (Kendi Kendini Geliştirme Önerisi) adımlarını çalıştırır.

## Prompt Şablonu (v2)

```markdown
[GÖREV] Antigravity Periyodik Kural, Beceri, Hook, Güvenlik ve Verimlilik Denetimi (v2)

[TEMEL İLKE: SAYISAL TAVAN DAYATMASI YOK]
- Dosyalar, kurallar, beceriler veya MCP listeleri için keyfi sayısal üst limit/tavan dayatma (ör. "%X kısalt", "N satırı geçmesin" gibi yapay kotalar yasaktır).
- Bunun yerine yalnızca objektif ölçüm yap (dosya boyutu, satır/karakter sayısı, aktif beceri/MCP şema sayısı) ve somut şişkinlik (bloat), yineleme (duplication) ile gereksiz Turn 0 yükünü kanıtıyla raporla.

[3 AŞAMALI ÇALIŞMA DÖNGÜSÜ VE GÜVENLİK SINIRLARI]

AŞAMA 1 — Salt-Okunur (Read-Only) Denetim & Onaylı Uygulama:
- İlk aşamada KESİNLİKLE SALT-OKUNUR kal. Kullanıcıdan açık onay almadan hiçbir kuralı, beceriyi, hook'u, betiği, yapılandırmayı veya `memory` MCP kaydını değiştirme ya da silme.
- Uydurma dosya yolu veya kanıtsız iddia yasaktır; her bulguda tam dosya yolu, satır aralığı (veya `memory` entity adı / komut çıktısı) kanıt olarak gösterilir.
- Token ve kota tasarrufu: 100+ satırlı dosyalarda tam döküm yerine hedefli/satır aralıklı okuma yap; bağımsız inceleme eksenlerini paralel ve görev ağırlığına uygun ekonomik alt ajanlara böl.
- Onay alındıktan sonra uygulanacak dosya silme işlemleri kalıcı silme yerine güvenli şekilde (Çöp Kutusu / Geri Dönüşüm Kutusu üzerinden) yapılır; düzenleme öncesi değişiklik uygulanacak dosyaların yedek durumu kaydedilir.

AŞAMA 2 — Değişiklik Sonrası Test & Rollback Kapısı (Verification & Rollback Gate):
- Kullanıcı onayıyla Aşama 1 bulguları uygulandıysa görevi doğrudan bitmiş sayma; mutlaka doğrulama kapısını çalıştır:
  1. Yapısal & Sentaks Doğrulaması: Değiştirilen JSON/YAML/Python/Node/PowerShell/Shell dosyalarında gerçek sentaks/şema testi çalıştır.
  2. Hook & Kural Fonksiyonel Testi: Düzenlenen hook betiklerini veya yeni eklenen kapıları güvenli/izole kuru çalıştırma (dry-run) ya da kontrollü test girdisiyle doğrula (fail-open veya yanlış pozitif üretmediğini kanıtla).
  3. Rollback Kapısı: Herhangi bir test başarısız olursa, çalışma zamanı gecikmesi/kırılma görülürse veya kullanıcı geri dönmek isterse, değişiklik öncesi kaydedilen yedek/diff üzerinden tek adımda güvenli geri alma (rollback) uygula veya geri alma komutunu sun.

AŞAMA 3 — Kendi Kendini Geliştirme (Self-Improving Loop):
- Denetim (ve varsa Aşama 2 test kapısı) tamamlandıktan sonra bu denetim promptunun kendi kör noktalarını ve güncel gelişmeleri değerlendir:
  1. İnternet Araştırması: Web araması erişimin varsa ajan güvenliği, prompt caching, MCP supply-chain, hook tasarımı, beceri yaşam döngüsü ve bağlam mühendisliği konularındaki güncel pratikleri ve yeni saldırı/verimlilik vektörlerini kısaca araştır (ağ erişimi yoksa bunu açıkça belirt).
  2. Öncesi / Sonrası Öneri: Denetimde yakalanan gerçek boşluklara veya yeni bulgulara dayanarak denetim promptunun bir sonraki sürümü için kısa, gerekçeli "Öncesi vs. Sonrası" iyileştirme önerisi hazırla.
  3. Onaylı Prompt Güncelleme: Kullanıcı açıkça onaylamadan prompt şablonunu veya yerel prompt dosyasını kendi başına güncelleme; onay gelirse güncelle ve sentaks/diff doğrulaması yap.

[TARANACAK KAPSAM]
1. Aktif Global Kurallar, Yapılandırma & Hooklar:
   - `%USERPROFILE%\.gemini\config\GEMINI.md` (veya `~/.gemini/config/GEMINI.md`)
   - `%USERPROFILE%\.gemini\config\AGENTS.md` (ve varsa workspace `AGENTS.md` / `CLAUDE.md`)
   - `%USERPROFILE%\.gemini\config\rules\*.md` ve `%USERPROFILE%\.gemini\rules\*.rule`
   - `%USERPROFILE%\.gemini\config\hooks.json` ve `scripts\` altındaki aktif hook betikleri
   - `%USERPROFILE%\.gemini\config\mcp_config.json`, `config.json` (ve varsa plugin MCP tanımları)
2. Beceriler (Skills) & Kullanım İzleri:
   - `%USERPROFILE%\.gemini\config\skills\*\SKILL.md`
   - `%USERPROFILE%\.gemini\config\plugins\*\skills\**\SKILL.md`
   - `%USERPROFILE%\.gemini\antigravity\config\skills\*\SKILL.md`
   - `%USERPROFILE%\.agents\skills\*\SKILL.md` (varsa)
3. Kalıcı Hafıza & Arşiv Kuralları (varsa):
   - `memory` MCP sunucusu (`read_graph`)
   - Yerel kalıcı hafıza / arşiv kural dosyaları ve oturum/kullanım telemetri kayıtları (aktif kurallarla sapma ve çatışma kontrolü)
4. Sistem Hijyeni & Yakın Değişiklik İzleri:
   - Son değişen kural/betik dosyaları (`LastWriteTime` / `mtime`), `%USERPROFILE%\.gemini\config\scripts\` ve çalışma dizinlerindeki `tmp*`, `*.log`, `.bak` birikimleri.

[4 EKSENLİ DENETİM KONTROL LİSTESİ]
A. Eksen A — Bağlam Mimarisi ve Verimlilik (Always-On vs On-Demand + Prompt Cache + CLI İkamesi):
   - Ölçüm & Şişkinlik Tespiti: Global kural dosyalarının (`GEMINI.md`, `AGENTS.md`, `rules/*.md`) boyutlarını, aktif beceri özetlerini ve MCP şema ayak izini tavan dayatmadan ölç; dosyalar arası mükerrer talimatları ve gereksiz dolgu metinleri tespit et.
   - Always-On vs On-Demand: Her dönüşte koşulsuz yüklenen (*always-on*) kuralları incele; yalnızca belirli işlerde gereken uzun prosedürlerin isteğe bağlı (*on-demand*) beceri veya referans dosyasına ayrıştırılabilir olup olmadığını belirle.
   - Prompt Cache Uyumluluğu: Statik sistem kurallarının arasına sık değişen dinamik blokların (tarih/durum/değişken listeler) karışıp önbellek önekini (*prompt cache prefix*) bozup bozmadığını denetle.
   - CLI İkamesi: Basit dosya, git, tarama veya sorgu işleri için ağır MCP sunucu şemaları yerine doğrudan hafif CLI komutları / yerel betiklerle ikame edilebilecek araçları raporla.

B. Eksen B — Kural Tutarlılığı ve Mekanik Güvence (Fail-Open/Bypass + Hook Gecikme + Prose-to-Gate):
   - Çakışma & Hook Uyumu: Global kurallar, yerel hafıza dosyaları ve `memory` MCP arasındaki mantıksal çelişkileri yakala; `hooks.json` ve hook betiklerinin gerçek davranışını yazılı kurallarla karşılaştır.
   - Fail-Open / Bypass Açıkları: Hook ve koruma betiklerinde hata durumunda sessizce onay veren (*fail-open*) istisna bloklarını, eksik çıkış kodu (exit code) kontrollerini veya tırnak/kaçış/alt-kabuk/yorum enjeksiyonuyla atlatılabilir (*bypass*) desenleri tespit et.
   - Hook Gecikme (Latency) Riski: Sık tetiklenen olaylara bağlı hooklarda senkron bekleme, ağır süreç başlatma, ağ isteği veya gereksiz büyük dizin taraması gibi darboğazları ölç/raporla.
   - Prose-to-Gate Fırsatları: Yalnızca düz metin uyarısı olarak yazılıp modelin unutma riski taşıdığı kritik yasak/zorunlulukları (ör. secret koruması, güvenli silme, doğrulama kapısı) deterministik bir hook veya script kapısına (*gate*) çevirme önerileri sun.

C. Eksen C — Beceri Yaşam Döngüsü ve Hafıza Hijyeni (Dead Skill + Outgrown Skill + Memory Dream Cycle):
   - Dead Skill Telemetrisi: Tetikleyici açıklaması pratikte eşleşmeyen, kırık yol/araç referansı içeren veya mevcut kullanım/log izlerine göre uzun süredir hiç kullanılmayan ölü becerileri (*dead skills*) tespit et.
   - Outgrown Skill Analizi: Güncel modellerin artık ek talimat olmadan doğal biçimde başardığı temel davranışları tekrarlayan veya eski model zaaflarını yamamak için yazılmış, artık yalnızca gürültü üreten beceri ve kuralları (*outgrown skills*) belirle.
   - Memory Dream Cycle & Sistem Hijyeni: `memory` MCP grafiğindeki mükerrer düğüm/ilişkileri, çelişen veya eskimiş gözlemleri analiz edip konsolidasyon (*dream cycle*) önerisi çıkar; geçersiz dosya yollarını ve `scripts/` altındaki `tmp*` / `*.log` / `.bak` artıklarını listele.

D. Eksen D — Tedarik Zinciri ve Çalışma Zamanı Güvenliği (Trojan-Source + MCP Pinning + Exfiltration Zinciri):
   - Trojan-Source & Gizli Karakter Taraması: Kural, beceri, hook ve betik dosyalarında görünmez Unicode/BiDi kontrol karakterleri (RLO/LRO, zero-width vb.), homoglyph hileleri ve gizli prompt injection izleri araması yap.
   - MCP Pinning (Sürüm ve Kaynak Sabitleme): `mcp_config.json` ve plugin tanımlarında sabitsiz `@latest`, denetimsiz `npx -y` / `uvx` / uzak paket çağrılarını veya aşırı yetkili yapılandırmaları belirle; sürüm/hash sabitleme (*pinning*) öner.
   - Exfiltration Zinciri & Gizlilik: Açık API anahtarı/token/parola sızıntısı olmadığını doğrula; hassas yerel dosyalara (`.env`, anahtarlar, kimlik bilgileri) erişen okuma yolları ile dış ağa veri çıkarabilen araç/hook kombinasyonlarının (*exfiltration chain*) kontrol altında olduğunu teyit et.

[ÇIKTI FORMATI]
Raporu kullanıcıya doğrudan, sade bir dille şu sırayla sun:

### Aşama 1: Salt-Okunur Denetim Raporu
1. Genel Sağlık Özeti & Objektif Ölçüm Tablosu (Boyut, Satır, Beceri/MCP Adedi — tavan dayatmadan)
2. Eksen A: Always-On vs On-Demand, Prompt Cache ve CLI İkamesi
3. Eksen B: Kural Çakışmaları, Fail-Open/Bypass, Hook Gecikme ve Prose-to-Gate
4. Eksen C: Dead Skill Telemetrisi, Outgrown Skill ve Memory Dream Cycle
5. Eksen D: Trojan-Source, MCP Pinning ve Exfiltration Zinciri
6. Öncelikli Eylem Planı (Onay Bekleyen: `P0`, `P1`, `P2` + Değişiklik Öncesi Yedekleme Planı)

*(Kullanıcı onayı sonrası uygulanırsa)*
### Aşama 2: Test Kapısı & Rollback Durumu
7. Sentaks, Hook Dry-Run ve Regresyon Doğrulama Sonuçları + Rollback Hazırlığı

### Aşama 3: Kendi Kendini Geliştirme (Self-Improving)
8. İnternet Araştırması Bulguları & Prompt İyileştirme Önerisi (Öncesi / Sonrası — Onay Bekleyen)
```
