---
name: arsiv-okuma
description: Şu durumlarda kullan - kullanıcı Osmanlı Arşivi'nde nüfus, temettuat, avarız veya tahrir defteri arıyor, eski yazı bir sayfanın fotoğrafını getiriyor, OCR veya yapay zekâ okuması karşılaştırıyor, defterde bulduğu bir adı ağaca eklemek istiyor.
---

# Arşiv okuma

Defterde ad bulmak kolay, o kişinin aileden olduğunu göstermek zordur. Bu skill iki işi ayırır.

## Önce zincire bak

En eski belgeli kişinin doğumunu defterin tarihiyle karşılaştır. Defter o kişinin doğumundan önceyse defterdeki kişi o olamaz ve arada eksik kuşak vardır; kullanıcıya ilk bunu söyle. Defter yine de incelenebilir, ama çıkan bütün adlar `adaylar/` altında kalır.

## Hangi defter

| Kayıt | Dönem | Ne verir | Sınırı |
|---|---|---|---|
| Nüfus defteri (`NFS.d`) | 1826-1881, yaygın olarak 1831 sonrası | Hane, ad, baba adı, yaş, bazen lakap ve eşkâl | İlk dönemde yalnız erkekler |
| Temettuat defteri (`ML.VRD.TMT.d`) | 1840-45 | Hane reisi, meslek, mal ve vergi | Her bölge için yok |
| Avarız defteri | 17-18. yüzyıl | Vergi haneleri | Kuşak bağı kurmaya nadiren yeter |
| Tahrir defteri | 15-17. yüzyıl | Yerleşim ve vergi mükellefleri | Aile değil, köy tarihi için |

Aramayı kaza ve köyün o dönemdeki adıyla yap; bütün yazım biçimlerini dene. Aynı adlı köyleri kaza adıyla ayır. Defter numarasını yalnızca katalogda gördüysen yaz. Kataloğa giriş, önizleme ve ücret için [kurumlar.md](../goc-rotasi/kurumlar.md) dosyasındaki Devlet Arşivleri bölümüne bak; giriş ve ödeme kullanıcınındır.

## Sayfayı okumak

1. Künyeyi `sablonlar/belge-kunyesi.md` örneğiyle `belgeler/` içine kaydet: kurum, fon, defter, sayfa. Görüntü veya numara yoksa kullanıcıdan iste.
2. Tam sayfa okutma kötü sonuç verir. Hane başlıklarını ve ad satırlarını tek tek kırp.
3. Aynı kırpıntıyı en az iki ayrı okuyucuyla karşılaştır. Görüntü sendeyse biri sen olabilirsin.
4. Yalnız aranan adı değil, sayfadaki bütün hane reislerini ve baba adlarını çıkar.
5. Her adı `adaylar/` altına okuma güveniyle yaz:

| Durum | Okuma güveni |
|---|---|
| Yapay zekâ okumalarından herhangi biri farklı | Düşük; bütün okumaları yaz |
| Bütün yapay zekâ okumaları aynı | Orta |
| Osmanlıca bilen biri görüntünün kendisinden okudu | Yüksek |

Okuma güveni yalnız adın doğru okunduğunu söyler, akrabalığı göstermez.

Yapay zekâ kalıp cümleleri iyi tahmin eder, adları uydurabilir. Akıcı bir okuma doğru okuma demek değildir.

## Ağaca eklemek

Ad `sonuclar/` altına ancak şu üçü birlikte varsa geçer:

- Okuma güveni yüksek.
- Yer, tarih ve en az bir ebeveyn, eş veya çocuk bağı uyuyor.
- Aradaki her kuşak belgeli.

Biri eksikse `sablonlar/aday-listesi.md` örneğiyle `adaylar/` altına yaz ve eksik olanı söyle. Kullanıcı aileye göstermek için acele ediyorsa ona paylaşabileceği doğru cümleyi ver: "Köyde bizimle ilgili olabilecek bir hane bulduk, bağlantıyı araştırıyoruz."
