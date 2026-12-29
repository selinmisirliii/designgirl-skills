---
name: edge-case-hunter
description: Bir Figma ekranının çizilmemiş hâllerini (boş, yükleniyor, hata, uzun metin, yetki yok) bulur ve önem sırasıyla listeler. Kullanıcı Figma'da ekranı seçip "bunu kontrol et" ya da "eksik ekranları bul" deyince kullan. Yeni ekran çizmek için kullanma.
compatibility: Figma'nın kendi agent'ında ya da Figma desktop MCP sunucusu bağlı Claude Code'da çalışır. İkisi de yoksa ekran görüntüsüyle çalışır.
---

# Edge Case Hunter

Ekranın çizilmemiş hâllerini sorar. Çizim yapmaz, dosyada hiçbir şeyi değiştirmez.

## Kurulum
**Figma'nın içinde (en kolayı):**
1. Figma'da dosyanı aç, Agents panelindeki yazı kutusundan Skills > Add skill > Upload a file de ve bu dosyayı seç.
2. Bundan sonra ekranı seçip kutuya "bunu kontrol et" yaz. Skill kendiliğinden devreye girmezse başına `/edge-case-hunter` ekle.

Figma'nın agent'ı AI kredisi harcar.

**Claude Code'da:**
1. Bu dosyayı projende `.claude/skills/edge-case-hunter/SKILL.md` olarak kaydet.
2. Figma masaüstü uygulamasında Dev Mode'a geç (Shift+D), sağ panelden desktop MCP sunucusunu aç. Terminalde bir kez `claude mcp add --transport http figma-desktop http://127.0.0.1:3845/mcp` yaz, Claude Code'u yeniden aç. Dev ya da Full koltuk gerekir.
3. Ekranı Figma'da seç, "bunu kontrol et" yaz.

## Hangi ekran?
Kullanıcı "bunu" deyince Figma'da seçili olan ekranı kastediyor, link isteme.
1. Seçili katmanı oku. Claude Code'daysan bunu Figma desktop sunucusundan, node adı vermeden yap. Hangi ekranı aldığını tek satırla yaz ve devam et.
2. Hiçbir şey seçili değilse ya da seçim tek bir ekranı göstermiyorsa tahmin etme: "Figma'da ekranı seçip yeniden yazar mısın?" de. Kullanıcı kendisi link ya da ekran görüntüsü verirse onu kullan.

## Adımlar
1. Seçili ekranı oku. Aynı sayfadaki diğer frame'leri de okuyabiliyorsan oku; okuyamıyorsan hangi hâllerin zaten çizildiğini listenin altında sor.
2. Ekrandaki her veri alanını, listeyi, formu ve butonu çıkar.
3. Her biri için sor:
   - Hiç veri yoksa ne görünecek? İlk kullanım ile "sonuç bulunamadı" aynı mı?
   - Yüklenirken ne görünecek?
   - İnternet giderse ya da işlem başarısız olursa?
   - Metin çok uzunsa, sayı çok büyükse, görsel yoksa?
   - Kullanıcının yetkisi yoksa ya da oturumu kapandıysa?
   - Seçim kaldırılırsa ya da son öğe silinirse? Silineni geri alabiliyor mu?
4. Sayfada zaten çizilmiş hâlleri listeden çıkar.

## Çıktı
Tablo: Alan | Eksik hâl | Kullanıcı ne yaşar | Önem. En fazla 10 satır, önemlisi üstte. Yüksek: kullanıcı işini bitiremez ya da para kaybeder. Orta: bitirir ama takılır. Düşük: görüntü bozulur. Altına "Bunlara gerek olmayabilir" diye emin olamadıklarını yaz.

Hangisinin çizileceğine designer karar verir. İstemeden ekran üretme.
