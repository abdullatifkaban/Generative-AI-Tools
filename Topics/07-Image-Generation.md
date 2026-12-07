# Görsel Üretim Araçları

## 🎯 Bu Bölümde Ne Öğreneceğiz?

- Görsel üretim araçlarını tanıyacak ve birbirleriyle karşılaştıracaksın.
- Bir görsel için istem yazacaksın.
- Üretilen görseli belirli ölçütlere göre değerlendireceksin.
- İstemi değiştirerek görseli iyileştireceksin.

## 💡 Neden Bu Konuyu Öğreniyoruz?

Görsel üretim araçları, metinle tarif ettiğin bir sahneyi kısa sürede görsele çevirir. Sunum, poster veya ders materyali hazırlarken bu güç işine yarar. Ancak araç, senin kafandaki görüntüyü birebir okumaz; yalnızca yazdığın istemi yorumlar. Bu yüzden görselde kontrolün sende olması için istemi bilinçli yazmayı öğrenmelisin.

## 📚 Ön Bilgi

Bölüm 5 ve 6'da istem yazmayı ve istemi yineleyerek iyileştirmeyi öğrendin. Bu beceriler görsel üretimde de aynen geçerlidir. Ayrıca iki bilgiyi hatırla: Bölüm 3'te yapay zekânın olasılıksal çalıştığını ve çıktının doğrulanması gerektiğini gördün; Bölüm 6'da ise her turda tek bir bileşene odaklanmanın değişikliğin etkisini net gösterdiğini öğrendin.

## 🧩 Temel Kavramlar

Yaygın, web tabanlı görsel üretim araçları şunlardır:

| Araç | Geliştirici | Not |
|---|---|---|
| DALL-E | OpenAI | Bazı sohbet araçlarıyla birlikte kullanılır |
| Midjourney | Midjourney | Genellikle ücretli plan gerektirir |
| Stable Diffusion | Açık kaynak topluluğu | Farklı uygulamalar üzerinden çalışır |
| Adobe Firefly | Adobe | Adobe ürünleriyle bütünleşiktir |

> [!NOTE]
> Bu araçlardan bazıları yalnızca ücretli planla tam özellik sunar. Ücretsiz bir deneme kotası ya da sınırlı ücretsiz kullanım bulunabilir. Güncel durumu aracın kendi sayfasından kontrol et.

### Görsel aracı nasıl seçilir?

Bölüm 4'te metin araçları için yaptığın gibi, görsel aracı seçerken de ölçütlere bak. Araç adları değişse bile bu ölçütler geçerli kalır:

- **Ücretsiz kota:** Ücretsiz kullanımda kaç görsel üretebiliyorsun?
- **Hesap gerekliliği:** Kullanmadan önce giriş yapman gerekiyor mu?
- **Ek özellikler:** Oran seçimi ya da düzenleme gibi seçenekler sunuyor mu?
- **Stil çeşitliliği:** İstediğin stili yakalayabiliyor mu?
- **Türkçe istem desteği:** Türkçe istemi doğru anlıyor mu, yoksa İngilizce istem mi daha iyi sonuç veriyor?
- **Güncel durum:** Bu bilgilerin hepsini aracın kendi sayfasından kontrol et.

### Görsel isteminin bileşenleri

Bir görsel istemi, metin istemine benzer ama görselin özelliklerine odaklanır. Şu bileşenleri düşünebilirsin:

| Bileşen | Sorduğu soru | Örnek |
|---|---|---|
| Konu | Ne görünecek? | "masada duran bir diş fırçası" |
| Stil | Nasıl görünecek? | "düz vektör çizim, pastel renkler" |
| Kompozisyon | Nasıl çerçevelenecek? | "yakın plan, üstten görünüm, açık renkli boş arka plan" |
| Oran | Hangi en-boy oranında? | "yatay, 16:9" |
| Olumsuz | Ne olmasın? | "yazı olmasın" |

### Örnek istemi bileşenlerine ayır

Aşağıdaki örnek Türkçe istemde beş bileşeni de bulabilirsin:

| Bileşen | İstemdeki karşılığı |
|---|---|
| Konu | "ağız bakım ürünleri: bir diş fırçası, bir diş ipi kutusu ve bir bardak" |
| Stil | "düz (flat) vektör çizimi, yumuşak pastel renkler" |
| Kompozisyon | "açık renkli bir arka plan, düzenli bir sıra, yumuşak gölgeler, dengeli kompozisyon, boş arka plan" |
| Oran | "16:9" |
| Olumsuz | "metin, harf, etiket veya filigran içermez" |

<details>
<summary>Örnek Türkçe İstem</summary>

```text
Açık renkli bir arka plan üzerinde düzenli bir sıra halinde dizilmiş ağız bakım ürünleri: bir diş fırçası, bir diş ipi kutusu ve bir bardak; yumuşak gölgeler, dengeli kompozisyon, boş arka plan, düz (flat) vektör çizimi, yumuşak pastel renkler; metin, harf, etiket veya filigran içermez, 16:9
```
</details>
<details>
<summary>Örnek İngilizce İstem</summary>

```text
A neat row of oral care items on a light background: a toothbrush, a dental floss box, and a glass, soft shadows, balanced composition, empty background, flat vector illustration, soft pastel colors, no text, no letters, no labels, no watermark, 16:9
```
</details>

![Ağız bakımı nesnelerini gösteren örnek görsel](../Assets/07-Oral-Care-Example.jpeg)

### Görsel üretim döngüsü

Bölüm 6'daki yineleme döngüsü görselde de aynen işler. Her turda görseli dört ölçütle değerlendirir, gerekirse tek bir bileşeni düzeltirsin:

```mermaid
flowchart LR
    A["İstem"] --> B["Görsel"]
    B --> C["Dört ölçütle değerlendir"]
    C --> D{"İstediğin gibi mi?"}
    D -->|"Hayır"| E["Tek bileşeni düzelt"]
    E --> A
    D -->|"Evet"| F["Kontrol et ve kullan"]
```

### Üretilen görseli değerlendirme

Üretilen bir görseli şu ölçütlerle değerlendirebilirsin:

- **Amaca uygunluk:** İstediğin sahneyi gerçekten gösteriyor mu?
- **Netlik:** Ana konu anlaşılıyor mu, yoksa karışık mı?
- **Bozulmalar:** Eller, yüzler veya nesne biçimleri bozuk mu?
- **Yazı sorunu:** Görsele eklenen metinler birçok araçta hatalı çıkabilir; bu yüzden istemde "yazı olmasın" demek yararlıdır.

Değerlendirmeni kayda geçirmek için küçük bir tablo kullanabilirsin:

| Ölçüt | Evet / hayır | Ne yapacağım? |
|---|---|---|
| Amaca uygunluk | | |
| Netlik | | |
| Bozulmalar | | |
| Yazı sorunu | | |

> [!NOTE]
> "Yazı olmasın" gibi olumsuz bir ifade, yazının çıkmayacağını garanti etmez. Görseli yine de kontrol et. Araçlar zamanla gelişir; güncel durumu kendi denemelerinle gör.

### Sorumlu kullanım ve veri paylaşımı

- İstemlerine kişisel bilgilerini (kimlik numarası, adres gibi) ya da başkalarının fotoğraf ve isimlerini yazma.
- Gerçek kişilerin, markaların ya da telifli karakterlerin görüntüsünü üretmeye çalışma; araçlar bunları sıklıkla reddeder.
- Üretilen görselin kullanım koşulları araca göre değişir. Görseli sunumda ya da başka bir yerde kullanmadan önce aracın kurallarına bak.

## 🔍 Birlikte Keşfedelim

Bu keşifte, istemin görseli nasıl belirlediğini göreceksin.

1. Ücretsiz bir görsel üretim aracı aç (ücretsiz kotası olan bir araç yeterlidir).
2. Şu zayıf istemi ver: "Bir diş çiz."
3. Gelen görseli incele.
4. **Tahminin:** İsteme stil, kompozisyon ve arka plan eklersem görsel nasıl değişir? Yaz.
5. Şimdi şu güçlü istemi ver: "Düz vektör çizim stilinde, pastel renklerle, açık arka plan üzerinde tek bir azı dişi; yakın plan ve ortalanmış; görselde yazı olmasın."
6. İki görseli karşılaştır.

**Ne gözlemledin?** Genellikle güçlü istemin görseli, istediğin stile ve düzene daha yakın olur. Bu fark büyük ölçüde aracın değil, **isteğinin ayrıntısından** gelir. Fark belirgin değilse aynı istemi bir kez daha ver; görsel araçları da olasılıksal çalışır ve her seferinde farklı sonuç üretebilir.

## 🛠️ Uygulama

Şimdi bir görsel istemini yineleyerek iyileştireceksin. Her adımda yeni eklenen kısım, bir önceki istemin üzerine eklenir.

1. Şu istemle başla: "Ders çalışan bir öğrenci çiz."
2. Görseli al ve değerlendir: Konu anlaşılıyor mu? Bozuk bir ayrıntı var mı?
3. **Stil** ekle: "Düz vektör çizim stilinde, ders çalışan bir öğrenci."
4. **Kompozisyon** ekle: "Düz vektör çizim stilinde, ders çalışan bir öğrenci; önündeki masada açık bir kitap; geniş açı."
5. **Oran** ekle: "Düz vektör çizim stilinde, ders çalışan bir öğrenci; önündeki masada açık bir kitap; geniş açı; yatay, 16:9."
6. **Olumsuz** ekle: "Düz vektör çizim stilinde, ders çalışan bir öğrenci; önündeki masada açık bir kitap; geniş açı; yatay, 16:9; görselde yazı olmasın."
7. Her turda görselin nasıl değiştiğini şu tabloya not et:

| Tur | Ne ekledim? | Görsel nasıl değişti? |
|---|---|---|
| 1 | Stil | |
| 2 | Kompozisyon | |
| 3 | Oran | |
| 4 | Olumsuz | |

Bu uygulamada, istemi adım adım zenginleştirdikçe görselin genellikle hedefine yaklaştığını göreceksin; bazı turlarda fark küçük olabilir. Görsel üretimde de yineleme, en güçlü araçlarından biridir.

## 🧪 Deneyelim ve Gözlemleyelim

Bu deneyde yalnızca **stil** kelimesinin etkisini ölçeceksin.

1. Şu istemi ver: "Bir kalp şekli çiz."
2. Görselleri görmeden önce **tahminini** yaz: Aynı konuyu farklı stillerle istersem görseller ne kadar farklı olur?
3. Ardından aynı konuyu farklı stillerle iste: "sulu boya stilinde", "düz vektör çizim stilinde", "karakalem çizim stilinde".
4. Dört görseli yan yana koy.

**Gözlemin:** Aynı konu, stil kelimesiyle ne kadar farklı göründü? Tahminin doğru çıktı mı? Bu, görsel isteminde stil bileşeninin ne kadar güçlü olduğunu gösterir. İleride kendi materyallerin için bir "stil seçimi" yaparken bu bilgi işine yarayacak.

## ⚖️ Araç ve Dil Karşılaştırması

Bu etkinlikte, aynı istemin farklı araçlarda ya da farklı dillerde nasıl görseller verdiğini göreceksin.

1. Yukarıdaki Örnek Türkçe İstem'i ve Örnek İngilizce İstem'i kopyala.
2. İki ücretsiz araç açabiliyorsan aynı istemi iki araca ver. Tek araç yeterse Türkçe ve İngilizce istemi aynı araçta dene.
3. **Tahminin:** Hangi görsel istediğime daha yakın olur? Yaz.
4. Görselleri dört ölçütle (amaca uygunluk, netlik, bozulmalar, yazı sorunu) değerlendirme tablosunda karşılaştır.

**Gözlemin:** İki araç ya da iki dil arasında fark gördün mü? Hangi görsel hangi ölçütte daha iyiydi? "Hangisi daha iyi" sorusunun tek bir cevabı yoktur; doğru soru, bu görev için hangisinin sana daha uygun olduğudur. Sonuçlar araca ve zamana göre değişebilir.

## 🧰 Bir Şeyler Ters Giderse

Görsel üretiminde sık karşılaşılan durumlar ve çözümleri:

- **Araç isteği reddediyor.** Gerçek kişileri, markaları veya telifli karakterleri istemek reddedilmeye yol açar. Konuyu genel ve özgün biçimde yeniden yaz.
- **Yazı bozuk çıkıyor.** Görsel araçları, özellikle Türkçe yazıları sıklıkla hatalı üretebilir. İstemde "yazı olmasın" ifadesini kullan ve görseli yine kontrol et; yazıyı ayrı bir araçla ekle.
- **Eller veya yüzler bozuk.** Konuyu sadeleştir ya da kompozisyonu değiştir (örneğin yakın plan yerine geniş açı).
- **Ücretsiz kota bitti.** Beklemeyi ya da farklı bir ücretsiz aracı denemeyi seç.
- **Araç hesap istiyor.** Bazı araçlar kullanmadan önce giriş ister. Hesap açmak istemiyorsan hesapsız kullanılabilen başka bir aracı dene.
- **Görsel istediğim gibi değil.** Pes etme; yinele. Hangi ölçütte sorun var, bul ve tek bir bileşeni düzeltip yeniden dene.
- **Aynı istem her seferinde farklı görsel verdi.** Bu normaldir; görsel araçları olasılıksal çalışır. Beğendiğin sonuca ulaşana kadar yineleyebilirsin.

## ✍️ Kendin Dene

Bir ders konusu için **tanıtıcı bir görsel** üret. Örneğin "düzenli diş kontrolü" temasını seç.

1. Beş bileşeni de (konu, stil, kompozisyon, oran, olumsuz) içeren bir istem yaz.
2. Görseli üret.
3. Görseli dört ölçütle değerlendir: amaca uygunluk, netlik, bozulma, yazı. Değerlendirme tablosunu doldur.
4. Gerekirse istemi düzelt ve yeniden üret.

<details>
<summary>İpucu</summary>

Değerlendirirken en kritik soru şudur: "Bu görsel, dersin konusunu hiç bilmeyen birine ne anlatır?" Görsel tek başına anlaşılmıyorsa, istemi konuyu daha belirgin gösterecek biçimde düzelt.

</details>
<details>
<summary>Çözüm</summary>

Kesin bir doğru görsel veya istem yoktur. Beklenen süreç: Beş bileşeni içeren bir istem yazmak, görseli üretmek, dört ölçütle değerlendirmek ve gerekiyorsa istemi en az bir kez düzeltmek. Örnek bir istem: "Düz vektör çizim stilinde, pastel renklerle, açık arka plan üzerinde bir diş hekimi koltuğu ve yanında duran bir takvim; geniş açı; yatay, 16:9; görselde yazı olmasın."

Bu istem beş bileşeni de içerir: konu (diş hekimi koltuğu ve takvim), stil (düz vektör, pastel), kompozisyon (açık arka plan, geniş açı), oran (16:9), olumsuz (yazı olmasın).

</details>

## ❓ Öğrendiklerini Kontrol Et

1. Bu bölümde adı geçen iki görsel üretim aracını yaz.
2. Bir görsel isteminin bileşenlerinden üçünü söyle.
3. Üretilen bir görseli hangi ölçütlerle değerlendirirsin?
4. Görsel araçlarında yazı neden sorun çıkarabilir ve bunu nasıl önlersin?
5. "Bir diş çiz." isteminde hangi bileşenler eksik?
6. Üretilen görselde eller ya da yüzler bozuk çıkarsa ne yaparsın?
7. İlk görsel istediğin gibi değilse ne yaparsın?

<details>
<summary>Cevapları göster</summary>

1. Örnek: DALL-E, Midjourney, Stable Diffusion, Adobe Firefly. (Herhangi ikisi yeterlidir.)
2. Örneğin: konu, stil, kompozisyon. (Oran ve olumsuz da kabul edilir.)
3. Amaca uygunluk, netlik, bozulmalar ve yazı sorunu.
4. Çünkü araçlar metinleri, özellikle Türkçe metinleri, sıklıkla hatalı üretebilir. Önlemek için istemde "yazı olmasın" demek ve yazıyı ayrı bir araçla eklemek gerekir; yine de görseli kontrol etmek şarttır.
5. Stil, kompozisyon, oran ve olumsuz eksiktir; konu da belirsizdir (hangi diş, nasıl bir diş?).
6. Konuyu sadeleştiririm ya da kompozisyonu değiştiririm (örneğin yakın plan yerine geniş açı).
7. Pes etmem, yinelerim: Hangi ölçütte sorun olduğunu bulur, tek bir bileşeni düzeltip yeniden üretirim.

</details>

## 🔭 Daha Fazlasını Öğrenmek

- Kullandığın görsel aracının resmî **yardım merkezinde** istem yazımı örnekleri ve kullanım kuralları bulunabilir.
- Bir sonraki bölümde görselin ötesine geçip **ses ve video** üretim araçlarını inceleyeceğiz.

## 📌 Kısa Özet

- Görsel üretim araçları, metinle tarif edilen sahneyi görsele çevirir.
- Bir görsel istemi konu, stil, kompozisyon, oran ve olumsuz bileşenlerinden oluşur.
- Üretilen görsel, amaca uygunluk, netlik, bozulma ve yazı ölçütleriyle değerlendirilir.
- Yazı üretmek birçok görsel aracında hatalı çıkabilir; "yazı olmasın" demek yardımcı olur ama garanti etmez.
- Görselde de yineleme, hedefe ulaşmanın en güçlü yollarından biridir.
- Kişisel bilgi yazma; gerçek kişi, marka ve telifli karakter isteme; kullanım koşullarına bak.

---
[Önceki Bölüm](06-Advanced-Prompting.md) | [Kurs Ana Sayfası](../README.md) | [Sonraki Bölüm](08-Audio-Video-Generation.md)
