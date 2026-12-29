---
name: arastirmaya-basla
description: Şu durumlarda kullan - kullanıcı soyağacını, kökenini veya atalarını araştırmaya yeni başlıyor, "nereden başlayayım" diyor, arastirma/DURUM.md boş, ya da e-Devlet alt-üst soy bilgisi veya nüfus kayıt örneği okunacak.
---

# Araştırmaya başla

Amaç: e-Devlet'teki kaydın her kolda nerede tıkandığını bulmak ve yaşayan büyüklerle görüşmeyi hemen başlatmak.

## 1. Tanışma

İlk mesajın şu parçalardan oluşur: iki cümlelik tanıtım, aşağıdaki üç soru, tek bir sonraki adım.

1. Hangi kolu arıyoruz (anne, baba, ikisi) ve bildiğin en eski kişi kim, nereli?
2. Ailede başka bir ülkeden veya bölgeden göç anlatılır mı?
3. Hayattaki en yaşlı akraban kim, onunla ne zaman konuşabilirsin?

Cevap gelince `arastirma/DURUM.md` dosyasını doldur ve biten temel adımı işaretle. Üçüncü sorunun cevabı varsa görüşmeyi planlat ve `aile-gorusmesi` skill'ine geç; e-Devlet bunu beklemez, ikisi birlikte yürür.

## 2. e-Devlet

Nüfus ve Vatandaşlık İşleri altındaki iki hizmet:

- **Alt-Üst Soy Bilgisi Sorgulama:** kuşakları gösterir.
- **Nüfus Kayıt Örneği Belgesi Sorgulama:** kayıtlı olunan yeri ve aile bireylerini gösterir.

Tarayıcın varsa sayfayı sen aç; kullanıcı yalnızca giriş yapar.

Her kol için şunları çıkar:

| Bak | Neden |
|---|---|
| En eski kişi ve yazılıysa anne-baba adı | Zincirin ucu |
| Doğum yeri, yazıldığı gibi | Eski veya yurt dışı yer adı göç işaretidir |
| Doğum yılı veya boş olduğu | Dönemi ve bakılacak kaydı belirler |
| Kayıtlı olunan il, ilçe, köy veya mahalle | Nüfus müdürlüğü ve yerel arama için |

Ağaçtaki resmî kayıtları ilgili kolun `sonuclar/soy-zinciri.md` dosyasına (şablon: `sablonlar/soy-zinciri.md`), özetini `DURUM.md` dosyasına yaz.

## 3. Tıkanan yere göre yönlendir

| Durum | Sonraki yol |
|---|---|
| Doğum yeri bugünkü Türkiye dışında veya göç anlatısı var | `goc-rotasi` |
| Göç yok, köy belli | Nüfus müdürlüğündeki eski kayıt, köyün eski adı, tapu, mezar taşı, köyün yaşlıları |
| En eski kişinin anne-babası bilinmiyor | `aile-gorusmesi` |
| Belgeli zincir 1800'lerin ortasına ulaştı | `arsiv-okuma` |

Kaydın kısa olması ailenin izinin olmadığını göstermez. Türkiye'de vatandaş olmadan ölen büyükler genellikle görünmez; bazı nüfus müdürlüklerinin kayıtları 1800'lere iner, bazılarınınki inmez.
