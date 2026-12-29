---
name: layer-whisperer
description: Bir Figma ekranındaki "Frame 427" gibi layer isimlerini kurallı isimlere çevirir. Önce eski ve yeni isimleri tablo olarak gösterir, onaydan sonra değiştirir. Kullanıcı Figma'da ekranı seçip "bunun layer isimlerini düzelt" deyince kullan. Component ya da değişken adı değiştirmek için kullanma.
compatibility: Figma'nın kendi agent'ında çalışır. Claude Code'da seçimi okumak için Figma desktop, isimleri değiştirmek için uzak Figma MCP sunucusu gerekir. Düzenleme yetkisi yoksa yalnızca tabloyu verir.
---

# Layer Whisperer

Dağınık layer isimleri için öneri çıkarır. Kullanıcı baştan "sormadan değiştir" demedikçe, onay almadan dosyada hiçbir şeyi değiştirmez.

## Kurulum
**Figma'nın içinde (en kolayı):**
1. Figma'da dosyanı aç, Agents panelindeki yazı kutusundan Skills > Add skill > Upload a file de ve bu dosyayı seç.
2. Bundan sonra ekranı seçip kutuya "bunun layer isimlerini düzelt" yaz. Skill kendiliğinden devreye girmezse başına `/layer-whisperer` ekle.

Figma'nın agent'ı AI kredisi harcar. Dosyada değişiklik yapabilmesi için Full koltuk ve düzenleme yetkisi gerekir.

**Claude Code'da:**
1. Bu dosyayı projende `.claude/skills/layer-whisperer/SKILL.md` olarak kaydet.
2. Figma masaüstü uygulamasında Dev Mode'a geç (Shift+D), sağ panelden desktop MCP sunucusunu aç. Terminalde bir kez `claude mcp add --transport http figma-desktop http://127.0.0.1:3845/mcp` yaz, Claude Code'u yeniden aç. Dev ya da Full koltuk gerekir.
3. Ekranı Figma'da seç, "bunun layer isimlerini düzelt" yaz.
4. Desktop sunucusu yalnızca okur. Claude Code'un dosyada değişiklik yapması için uzak Figma MCP sunucusunu da bağla ve dosyanın linkini projedeki `CLAUDE.md` dosyasına bir kez `Figma dosyası: …` diye yaz.

## Hangi ekran?
Kullanıcı "bunu" deyince Figma'da seçili olan ekranı kastediyor, link isteme.
1. Seçili katmanı oku. Claude Code'daysan bunu Figma desktop sunucusundan, node adı vermeden yap. Hangi ekranı aldığını tek satırla yaz ve devam et.
2. Hiçbir şey seçili değilse ya da seçim tek bir ekranı göstermiyorsa tahmin etme: "Figma'da ekranı seçip yeniden yazar mısın?" de. Kullanıcı kendisi link ya da ekran görüntüsü verirse onu kullan.
3. Claude Code'daysan değişikliği `Figma dosyası:` satırındaki dosyada uzak sunucuyla yap. Yazmadan önce ekranın adının iki tarafta aynı olduğunu kontrol et; değilse dur ve sor. Satır yoksa dosyanın linkini bir kez iste.

## İsim kuralları
Ekibinin kuralı varsa bu listeyi onunla değiştir.
- İsim, layer'ın ne işe yaradığını söyler, neye benzediğini söylemez: `Fiyat özeti` olur, `Gri kutu` olmaz.
- Bölüm ve parça eğik çizgiyle ayrılır: `Sepet / Ürün satırı`.
- Tekrar eden satırlar aynı adı alır, sonuna sayı eklenmez.
- Dosyada kullanılan dil hangisiyse isimler de o dilde olur.

## Adımlar
1. Seçili frame'i ve içindeki layer'ları oku.
2. Yalnızca varsayılan isimleri seç: Frame, Group, Rectangle, Ellipse, Vector, sonunda sayı ya da "copy" olanlar ve başka araçtan aktarılınca gelen Container, Text, Button, Paragraph gibi genel adlar. İnsan eliyle verilmiş isimlere dokunma.
3. İkonun içindeki çizim parçalarını (Vector) tek tek adlandırma, ikonun kendisini adlandırman yeterli. Component instance'larının içine girme, gizli ve kilitli layer'ları listeye alma.
4. Her layer için içeriğine ve ekrandaki yerine bakarak isim öner. Ne olduğunu anlayamadığını tahmin etme, "Emin değilim" bölümüne koy.
5. Tabloyu göster ve dur. "Tamam" gelmeden devam etme. Kullanıcı baştan "sormadan değiştir" dediyse beklemeden 6. adıma geç, tabloyu sonunda ver.
6. Onaydan sonra yalnızca tablodaki isimleri değiştir, sonra kaç layer değiştiğini yaz. Yazma aracı yoksa değiştiremediğini söyle, tabloyu bırak.

## Çıktı
Tablo: Şu anki isim | Önerilen isim | Nerede. Tekrar eden kartları tek satırda topla ve kaç kez geçtiğini yaz. Altında "Emin değilim" listesi, her satırda tek soru.

## Yapma
- Layer silme, taşıma, gruplama ya da stilini değiştirme.
- Prototip bağlantısı olan bir layer'ın adını değiştireceksen bunu tabloda işaretle. Smart animate layer isimlerine göre eşleşir.
