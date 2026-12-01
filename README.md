# Antigravity Periyodik Denetim Promptu

Antigravity ortamındaki aktif global kuralları, becerileri (skills), hook yapılandırmalarını, `memory` MCP kayıtlarını ve Turn 0 token verimliliğini **salt-okunur (read-only)** olarak analiz etmek için hazırlanmış kapsamlı denetim prompt şablonudur.

## Kullanım

1. Aşağıdaki şablonu kopyalayın.
2. Antigravity üzerinde yeni bir sohbet başlatıp şablonu doğrudan yapıştırın.
3. İlk aşamada sistemde hiçbir değişiklik yapılmaz; yalnızca kanıta dayalı bulgular ve onay bekleyen öncelikli eylem planı (`P0`, `P1`, `P2`) raporlanır.

## Prompt Şablonu

```markdown
[GÖREV] Antigravity Periyodik Kural, Beceri, Hook ve Token Verimliliği Denetimi

[MOD VE GÜVENLİK SINIRLARI]
- Bu denetim İLK AŞAMADA SALT-OKUNUR (Read-Only) analizdir. Kullanıcıdan açık onay almadan hiçbir kuralı, beceriyi, hook'u veya `memory` MCP kaydını değiştirme/silme.
- Onay sonrası yapılacak tüm dosya silme işlemleri güvenli şekilde (mümkünse Çöp Kutusu / Geri Dönüşüm Kutusu üzerinden) gerçekleştirilir; doğrudan kalıcı silme yapılmaz.
- Uydurma dosya yolu veya kanıtsız iddia yasaktır; her bulguda tam dosya yolu, satır numarası (veya entity adı) kanıt olarak gösterilir.
- Token tasarrufu: 100+ satırlı dosyalarda tam döküm yerine hedefli/satır aralıklı okuma yap; bağımsız inceleme başlıklarını paralel alt ajanlara böl veya rutin taramalarda hafif/ekonomik alt ajanları kullan (üst seviye model kotasını gereksiz yakma).

[TARANACAK KAPSAM]
1. Aktif Global Kurallar & Hooklar:
   - `%USERPROFILE%\.gemini\config\GEMINI.md` (veya `~/.gemini/config/GEMINI.md`)
   - `%USERPROFILE%\.gemini\config\AGENTS.md`
   - `%USERPROFILE%\.gemini\config\rules\*.md`
   - `%USERPROFILE%\.gemini\rules\*.rule`
   - `%USERPROFILE%\.gemini\config\hooks.json` ve `scripts\` altındaki aktif hook betikleri
   - `%USERPROFILE%\.gemini\config\mcp_config.json` ve `config.json`
2. Beceriler (Skills):
   - `%USERPROFILE%\.gemini\config\skills\*\SKILL.md`
   - `%USERPROFILE%\.gemini\config\plugins\*\skills\**\SKILL.md`
   - `%USERPROFILE%\.gemini\antigravity\config\skills\*\SKILL.md`
3. Kalıcı Hafıza & Arşiv Kuralları (varsa):
   - `memory` MCP sunucusu (`read_graph`)
   - Yerel kalıcı hafıza / arşiv kural dosyaları (aktif kurallarla sapma ve çatışma kontrolü)
4. Sistem Hijyeni & Yakın Değişiklik İzleri:
   - Son değişen kural/betik dosyaları (`LastWriteTime`), `%USERPROFILE%\.gemini\config\scripts\` ve çalışma dizinlerindeki geçici/log birikimleri.

[4 EKSENLİ DENETİM KONTROL LİSTESİ]
A. Token Tasarrufu ve Turn 0 Verimliliği: `GEMINI.md` + `AGENTS.md` + `rules/*.md` toplam boyutunu ve tekrarları ölç; aktif beceri/MCP Turn 0 şema yükünü değerlendir; alt ajan yönlendirme, bağlam aktarımı ve zamanlayıcı/izleme kurallarındaki açıkları denetle.
B. Kural Çakışmaları ve Hook Uyumu: Global kurallar, yerel hafıza dosyaları ve `memory` MCP arasındaki mantıksal çelişkileri yakala; `hooks.json` ve hook betiklerinin mantığını yazılı kurallarla karşılaştır.
C. Güncel Olmayan / Köhne Kurallar ve Sistem Artıkları: Eski betik adlarını, geçersiz dosya yollarını, `memory` MCP mükerrer kayıtlarını ve `scripts/` altındaki `tmp*` / `*.log` / `.bak` artıklarını raporla.
D. Güvenlik ve Gizlilik Hızlı Doğrulaması: Açık API anahtarı/token/parola sızıntısı olmadığını; gizli (private) depo koruma, güvenli dosya silme ve hassas görevlerde veri gizliliği kurallarının yürürlükte olduğunu teyit et.

[ÇIKTI FORMATI]
Raporu kullanıcıya doğrudan, sade bir dille şu başlıklar altında sun:
1. Genel Sağlık Özeti
2. Token Tasarrufu & Sadeleştirme Önerileri (Tablo)
3. Kural Çakışmaları & Hook Uyumsuzlukları
4. Köhne Kurallar, Mükerrer `memory` Kayıtları ve Artık Dosyalar
5. Öncelikli Eylem Planı (Onay Bekleyen: P0, P1, P2)
```
