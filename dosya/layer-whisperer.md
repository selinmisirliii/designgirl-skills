---
name: layer-whisperer
description: Bir Figma ekranındaki "Frame 427" gibi layer isimlerini kurallı isimlere çevirir. Önce eski ve yeni isimleri tablo olarak gösterir, onaydan sonra değiştirir. Ekran developer'a gitmeden önce kullan. Component ya da değişken adı değiştirmek için kullanma.
compatibility: Figma MCP sunucusu bağlı olmalı. İsimleri Figma'da değiştirebilmesi için dosyada düzenleme yetkisi ve sunucunun yazma aracı gerekir; yoksa yalnızca tabloyu verir.
---

# Layer Whisperer

Dağınık layer isimleri için öneri çıkarır. Kullanıcı baştan "sormadan değiştir" demedikçe, onay almadan dosyada hiçbir şeyi değiştirmez.

## Kurulum
1. Projenin içinde `.claude/skills/layer-whisperer/` klasörünü aç ve bu dosyayı `SKILL.md` adıyla içine koy.
2. Claude Code'u o projede aç, Figma ekranının linkini ver ve "layer isimlerini düzelt" yaz.

## İsim kuralları
Ekibinin kuralı varsa bu listeyi onunla değiştir.
- İsim, layer'ın ne işe yaradığını söyler, neye benzediğini söylemez: `Fiyat özeti` olur, `Gri kutu` olmaz.
- Bölüm ve parça eğik çizgiyle ayrılır: `Sepet / Ürün satırı`.
- Tekrar eden satırlar aynı adı alır, sonuna sayı eklenmez.
- Dosyada kullanılan dil hangisiyse isimler de o dilde olur.

## Adımlar
1. Linkteki frame'i ve içindeki layer'ları oku. Link tek bir ekranı göstermiyorsa hangisi olduğunu sor.
2. Yalnızca varsayılan isimleri seç: Frame, Group, Rectangle, Ellipse, Vector, sonunda sayı ya da "copy" olanlar ve başka araçtan aktarılınca gelen Container, Text, Button, Paragraph gibi genel adlar. İnsan eliyle verilmiş isimlere dokunma.
3. Component instance'larının içine girme, gizli ve kilitli layer'ları listeye alma.
4. Her layer için içeriğine ve ekrandaki yerine bakarak isim öner. Ne olduğunu anlayamadığını tahmin etme, "Emin değilim" bölümüne koy.
5. Tabloyu göster ve dur. "Tamam" gelmeden devam etme. Kullanıcı baştan "sormadan değiştir" dediyse beklemeden 6. adıma geç, tabloyu sonunda ver.
6. Onaydan sonra yalnızca tablodaki isimleri değiştir, sonra kaç layer değiştiğini yaz. Yazma aracı yoksa değiştiremediğini söyle, tabloyu bırak.

## Çıktı
Tablo: Şu anki isim | Önerilen isim | Nerede. Altında "Emin değilim" listesi, her satırda tek soru.

## Yapma
- Layer silme, taşıma, gruplama ya da stilini değiştirme.
- Prototip bağlantısı olan bir layer'ın adını değiştireceksen bunu tabloda işaretle. Smart animate layer isimlerine göre eşleşir.
