---
name: contrast-police
description: Bir Figma ekranındaki yazıların kontrast oranını hesaplar, WCAG 2.2 AA sınırının altında kalanları listeler ve paletten en yakın rengi önerir. Kullanıcı Figma'da ekranı seçip "bunu kontrol et" ya da "kontrastı kontrol et" deyince kullan. Tam bir erişilebilirlik denetimi yerine geçmez.
compatibility: Figma'nın kendi agent'ında ya da Figma desktop MCP sunucusu bağlı Claude Code'da çalışır. Yalnızca ekran görüntüsü verilirse renkler tahminidir ve sonuç kesin sayılmaz.
---

# Contrast Police

Yazıların okunup okunmadığını hesapla kontrol eder. Dosyada hiçbir rengi değiştirmez.

## Kurulum
**Figma'nın içinde (en kolayı):**
1. Figma'da dosyanı aç, Agents panelindeki yazı kutusundan Skills > Add skill > Upload a file de ve bu dosyayı seç.
2. Bundan sonra ekranı seçip kutuya "bunu kontrol et" yaz. Skill kendiliğinden devreye girmezse başına `/contrast-police` ekle.

Figma'nın agent'ı AI kredisi harcar.

**Claude Code'da:**
1. Bu dosyayı projende `.claude/skills/contrast-police/SKILL.md` olarak kaydet.
2. Figma masaüstü uygulamasında Dev Mode'a geç (Shift+D), sağ panelden desktop MCP sunucusunu aç. Terminalde bir kez `claude mcp add --transport http figma-desktop http://127.0.0.1:3845/mcp` yaz, Claude Code'u yeniden aç. Dev ya da Full koltuk gerekir.
3. Ekranı Figma'da seç, "bunu kontrol et" yaz.

## Hangi ekran?
Kullanıcı "bunu" deyince Figma'da seçili olan ekranı kastediyor, link isteme.
1. Seçili katmanı oku. Claude Code'daysan bunu Figma desktop sunucusundan, node adı vermeden yap. Hangi ekranı aldığını tek satırla yaz ve devam et.
2. Hiçbir şey seçili değilse ya da seçim tek bir ekranı göstermiyorsa tahmin etme: "Figma'da ekranı seçip yeniden yazar mısın?" de. Kullanıcı kendisi link ya da ekran görüntüsü verirse onu kullan.

## Sınırlar (WCAG 2.2 AA, 1.4.3)
- Normal yazı: en az 4,5:1.
- Büyük yazı: en az 3:1. Büyük yazı 24 px ve üstü ya da kalın 18,5 px ve üstüdür.
- Oran yuvarlanmaz: 4,49 geçmez.
- İkon gibi kullanılan karakterler (★, +, −) yazı sayılmaz. Bilgi taşıyor ya da bir düğmeyi tanıtıyorsa en az 3:1 (WCAG 1.4.11).
- Pasif butonlar, logolar ve süs amaçlı yazılar bu kuralın dışında. Listeye alma, altta ayrıca say.

## Adımlar
1. Seçili ekranda her yazının rengini, saydamlığını, boyutunu, kalınlığını ve arkasındaki zemini oku. Yazıda ya da zeminde saydamlık varsa önce görünen rengi hesapla.
2. Oranı kod çalıştırarak hesapla, göz kararı yazma. Kod çalıştıramıyorsan aşağıdaki formülü adım adım uygula ve sonucun başına "yaklaşık" yaz. Her kanal için c = değer / 255; c 0,04045'ten küçük ya da eşitse c / 12,92, değilse ((c + 0,055) / 1,055)^2,4. Parlaklık L = 0,2126 R + 0,7152 G + 0,0722 B. Oran = (açık L + 0,05) / (koyu L + 0,05).
3. Sınırın altında kalan her yazı için sınırı geçen en yakın rengi öner. Önce bu ekranda kullanılan renklere, sonra dosyadaki renk stillerine ve değişkenlere bak; dosyada başka markanın renkleri varsa onları önerme. En yakın, aynı renk ailesinde açıklığı en az değişendir. Uygunu yoksa "palette yok" yaz, yeni renk uydurma.
4. Fotoğraf, video ya da renk geçişi üstündeki yazıyı hesaplama. "Gözle bak" listesine koy.

## Çıktı
Tablo: Yazı | Şu anki oran | Gereken | Öneri ve yeni oran. En düşük oran üstte, aynı stildeki yazılar tek satırda. Altında "Gözle bak" listesi ve kontrol dışı bıraktıkların.

Sınırın altında yazı çıkmadıysa bunu açıkça söyle, bulgu uydurma. `edge-case-hunter` da kuruluysa sonunda eksik hâlleri de bakmamı ister misin diye sor.

Hangi yazının değişeceğine designer karar verir.
