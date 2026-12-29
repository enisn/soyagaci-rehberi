# Soyağacı Rehberi

Türkiye'den yola çıkarak kendi ailenin soyağacını ve kökenini araştırman için bir yapay zekâ rehberi. Ne bilmen gerektiğini o sorar: e-Devlet kaydından başlar, aile büyüklerine sorulacak soruları hazırlar, göç varsa hangi arşive nasıl başvuracağını gösterir ve bulduklarını kanıt derecesine göre kaydeder.

## İki kullanım yolu

### 1. Normal sohbette

ChatGPT, Claude veya Gemini gibi bir sohbet yeterli. [PROMPT.md](PROMPT.md) içindeki metni kopyalayıp yeni bir sohbete yapıştır. Sohbeti bitirirken "araştırma özeti ver" de; sonraki sohbete o özetle devam edersin.

### 2. Kendi araştırma klasörünle

Uzun araştırma için bu yol daha iyi: belgeler, anlatılar ve sonuçlar klasörlerde birikir, her oturum kaldığı yerden sürer. Klasördeki dosyalarla çalışabilen bir yapay zekâ uygulaması gerekir: [Claude Code](https://code.claude.com/docs), [Codex](https://developers.openai.com/codex) veya [Antigravity](https://antigravity.google). Üçü de aynı kuralları ve skill'leri kullanır.

1. Kopyanı oluştur:
   - GitHub hesabın varsa yukarıdaki **Use this template → Create a new repository** ile, **Private** seçerek.
   - Yoksa **Code → Download ZIP** ile indirip aç.
2. Klasörü uygulamada aç.
3. "Başlayalım" yaz.

> [!WARNING]
> Kendi kopyanı **Private** oluştur. Araştırma notlarında yaşayan akrabalarının bilgileri olur. Bu depoya da aile bilgisi içeren issue veya pull request gönderme.

## Nasıl ilerler

1. **Tanışma:** Hangi kol, bilinen en eski kişi, göç var mı, en yaşlı akraba kim.
2. **e-Devlet:** Yapay zekânın tarayıcısı varsa sayfayı o açar, sen yalnızca giriş yaparsın. Şifre ve SMS kodunu sohbete yazmazsın.
3. **Aile büyükleri:** Kişiye özel soru listesi. Bunu erteleme.
4. **Göç rotası:** Köyün eski ve yeni adı, Türkiye'deki göç belgeleri, gelinen ülkenin arşivi.
5. **Osmanlı kayıtları:** Nüfus ve temettuat defterleri, belgeli zincir o döneme ulaşınca.

## Kanıt etiketleri

| Etiket | Anlamı |
|---|---|
| Belgeli | Resmî kayıtta aynen yazıyor |
| Sözlü | Aileden aktarıldı |
| Aday | Kayıtta var, aileyle bağı kanıtlanmadı |
| Tahmin | Çıkarım, kaydı yok |

Aynı adı taşıyan birini bulmak akrabalık kanıtı değildir. Yer, tarih ve en az bir ebeveyn, eş veya çocuk bağı birlikte uymadan kimse ağaca eklenmez.

## Klasörler

```text
arastirma/
  DURUM.md          nerede kalındı, bilinen zincir, açık sorular
  basvurular/       dilekçe ve başvuru taslakları
  anne/  baba/      her kol ayrı
    belgeler/       görüntüler ve ses kayıtları (git'e girmez, ayrıca yedekle)
    sozlu-tarih/    büyüklerin anlattıkları
    adaylar/        bağı kanıtlanmamış kişiler
    sonuclar/       belgelenmiş zincir
sablonlar/          görüşme, belge ve kişi kayıt örnekleri
.agents/skills/     yapay zekânın izlediği dört yol
AGENTS.md           yapay zekânın uyduğu kurallar
CLAUDE.md           Claude Code'u AGENTS.md'ye yönlendirir
```

## Sınırlar

- Yapay zekâ yanılabilir. Kurumların hizmetleri, ücretleri ve adresleri değişebilir; başvurmadan önce resmî sayfadan kontrol et.
- Eski yazı okumaları yalnızca aday isim verir. Kesinleştirmek için Osmanlıca bilen birine doğrulat.
- Bu bir hukuk veya vatandaşlık danışmanlığı değildir.

## Katkı

Yanlış veya eskimiş bir kurum bilgisi görürsen, resmî kaynağıyla birlikte issue aç. Aile bilgini paylaşmadan nerede takıldığını yazman da yeterli.

## Lisans

[MIT](LICENSE)
