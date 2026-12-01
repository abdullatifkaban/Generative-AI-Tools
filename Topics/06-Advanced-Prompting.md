# İstem Yineleme ve İleri Teknikler

## 🎯 Bu Bölümde Ne Öğreneceğiz?

- Bir istemi yineleyerek (iteration) adım adım iyileştireceksin.
- Örnek vererek yönlendirme (few-shot) tekniğini kullanacaksın.
- Modeli ara adımları göstermeye yönlendireceksin.
- Modelden, emin olmadığında bunu belirtmesini isteyeceksin.

## 💡 Neden Bu Konuyu Öğreniyoruz?

İyi bir istem genellikle ilk denemede ortaya çıkmaz. Tıpkı bir metni yazarken düzeltmeler yaptığın gibi, istemi de birkaç turda geliştirirsin. Bu bölüm, tek seferlik istemin ötesine geçerek sonucu adım adım iyileştirmeyi ve daha karmaşık görevlerde kullanılan birkaç pratik tekniği öğretir.

## 📚 Ön Bilgi

Bölüm 5'te istemin dört bileşenini (rol, bağlam, görev, biçim) öğrendin. Bu bölüm, bu temelin üzerine kurulur. Ayrıca iki bilgiyi hatırla: Bölüm 2'de modelin ara adımları da bir metin olarak ürettiğini gördün; Bölüm 3'te ise modelin emin bir tonda yanlış bilgi uydurabildiğini (halüsinasyon) öğrendin.

## 🧩 Temel Kavramlar

**Yineleme (iteration)**, istemi tek seferde bitirmek yerine, gelen yanıtı gözden geçirip istemi düzeltip yeniden deneme döngüsüdür. Şu akışı izler:

```mermaid
flowchart LR
    A["İstem"] --> B["Gelen yanıt"]
    B --> C{"İstediğin gibi mi?"}
    C -->|"Hayır"| D["İstemi düzelt veya ayrıntı ekle"]
    D --> A
    C -->|"Evet"| E["Sonucu doğrula ve kullan"]
```

### Turları takip et

Her turda neyi değiştirdiğini ve yanıtın nasıl değiştiğini not etmek, yinelemeyi bilinçli hâle getirir. Küçük bir tablo yeterlidir:

| Tur | Ne değiştirdim? | Yanıt nasıl değişti? |
|---|---|---|
| 1 | Bağlam ekledim. | (Kendi gözlemini yaz.) |
| 2 | Biçim ekledim. | (Kendi gözlemini yaz.) |
| 3 | Rol ekledim. | (Kendi gözlemini yaz.) |

Her turda yalnızca bir bileşeni değiştirmek, hangi değişikliğin işe yaradığını net görmeni sağlar.

**Yineleme ne zaman biter?** Sonuç ihtiyacını karşıladığında dur. Ardından, akıştaki "Evet" dalında olduğu gibi, sonucu doğrula ve kullan. Sonsuz mükemmellik arama; her turda bir hedefin olsun.

### Sık kullanılan ileri teknikler

- **Örnek vererek yönlendirme (few-shot):** İstemin içine bir veya birkaç örnek koyarsın. Model, örnekteki kalıbı izlemeye çalışır.
- **Adım adım düşünmeye yönlendirme:** Karmaşık bir görevde modelden ara adımları göstermesini istersin. Bu, sonucun izlenebilir olmasını sağlar.
- **Belirsizlik itirafı:** İsteme "emin değilsen açıkça söyle" gibi bir cümle eklersin. Bu, uydurma bir kesinliği azaltmaya yardımcı olabilir. (Bölüm 3'teki halüsinasyon konusunu hatırla.) Ancak bu cümle yanlış bilgiyi engellemez; yalnızca azaltmaya yardımcı olur.

> [!NOTE]
> "Adım adım düşünmeye yönlendirme" ifadesi, modelin gerçekten düşündüğü anlamına gelmez. Bölüm 2'de gördüğün gibi model, ara adımları da bir metin olarak üretir. Yine de bu yöntem, karmaşık görevlerde çıktının daha düzenli olmasına yardımcı olur. Ara adımlar da yanlış olabilir; sonucu kendin kontrol et.

### İyi bir örnek nasıl olur?

Few-shot tekniğinde örneğin kalitesi önemlidir. İyi bir örnek:

- **Net** olur: Ne istendiği belirsiz bırakılmaz.
- **Kalıbı gösterir:** İstediğin üslubu, uzunluğu ve düzeni taşır.
- **Doğrudur:** Yanlış ya da yanıltıcı bir örnek, yanlış ya da yanıltıcı bir çıktıya yol açabilir.
- **Tutarlıdır:** Birden fazla örnek veriyorsan, örnekler birbirinden farklı bir kalıp izlemez.

### Hangi teknik ne zaman?

| Teknik | Ne zaman işe yarar? | Örnek ifade |
|---|---|---|
| Yineleme | Sonuç ilk denemede istediğin gibi değilse. | "Şimdi her ipucunu iki cümleyle sınırla." |
| Few-shot | Belirli bir üslup ya da kalıp istiyorsan. | "Örnek soru… Örnek yanıt… Şimdi şu soruyu aynı üslupla yanıtla." |
| Adım adım yönlendirme | Çok adımlı bir hesap ya da akıl yürütme varsa. | "Adımları tek tek göster, sonra sonucu yaz." |
| Belirsizlik itirafı | Yanlış bilgi uydurulması riskliyse. | "Emin değilsen açıkça söyle." |

Teknikleri bir arada da kullanabilirsin. Örneğin: "Bir diş hekimi gibi yanıtla. Örnek soru: 'Diş eti kanaması neden olur?' Örnek yanıt: 'Diş eti kanaması çoğu zaman plak birikimiyle ilişkilidir.' Şimdi aynı üslupla şu soruyu yanıtla: 'Ağız kokusu neden olur?' Emin olmadığın bir şey varsa açıkça belirt." Bu istemde rol, few-shot ve belirsizlik itirafı birlikte yer alır.

### Ne yazdığına özen göster

Örnek ya da ayrıntı eklerken kişisel bilgilerini (kimlik numarası, adres, şifre gibi) ya da başkalarına ait özel bilgileri isteme yazma. Denemelerde kurgusal ya da herkese açık örnekler kullan.

## 🔍 Birlikte Keşfedelim

Bu keşifte, yinelemenin gücünü üç turda göreceksin. Her turda tek bir bileşen ekleyeceksin.

1. Bir sohbet aracına şu istemi ver: "Sınav stresi için kısa bir tavsiye yaz."
2. Yanıtı not et.
3. **Tur 1, bağlam.** Önce tahmin yaz: Bağlam eklersem yanıt nasıl değişir? Sonra şu istemi ver: "Diş hekimliği birinci sınıf öğrencisi bir arkadaşıma, sınav stresiyle baş etmek için kısa bir tavsiye yaz." Yanıtı öncekiyle karşılaştır.
4. **Tur 2, biçim.** Tahminini yaz, sonra şu istemi ver: "Diş hekimliği birinci sınıf öğrencisi bir arkadaşıma, sınav stresiyle baş etmek için üç madde hâlinde tavsiye yaz." Yanıtı karşılaştır.
5. **Tur 3, rol.** Tahminini yaz, sonra şu istemi ver: "Bir üniversite danışmanı gibi yanıtla. Diş hekimliği birinci sınıf öğrencisi bir arkadaşıma, sınav stresiyle baş etmek için üç madde hâlinde tavsiye yaz." Yanıtı karşılaştır.
6. Her tur için tur tablosunu doldur: Ne değiştirdin, yanıt nasıl değişti?

**Ne gözlemledin?** Genellikle her turda yanıt biraz daha kişisel ve düzenli olur; bazı turlarda fark küçük olabilir. Fark belirgin değilse aynı istemi bir kez daha ver; yapay zekâ olasılıksal çalıştığı için yanıtlar değişebilir. İstemi tamamen yeniden yazmadın; her turda gözlemine dayanarak tek bir bileşeni ekledin. İşte yineleme budur.

## 🛠️ Uygulama

Şimdi örnek vererek yönlendirmeyi (few-shot) deneyeceksin.

1. Bir sohbet aracına şu istemi ver: "Aşağıdaki soruyu aynı üslupla yanıtla. Örnek soru: 'Diş eti kanaması neden olur?' Örnek yanıt: 'Diş eti kanaması çoğu zaman plak birikimiyle ilişkilidir.' Şimdi şu soruyu aynı üslupla yanıtla: 'Ağız kokusu neden olur?'"
2. Gelen yanıtı incele: Örnekteki üsluba benziyor mu?
3. Şimdi aynı soruyu örnek vermeden sor ve iki yanıtı karşılaştır.
4. İstemine ikinci bir örnek ekle ("Örnek soru: 'Diş taşı nedir?' Örnek yanıt: 'Diş taşı, plağın zamanla sertleşmesiyle oluşur.'") ve ağız kokusu sorusunu yeniden sor. Yanıt örneğe daha çok mu benziyor?
5. Ağız kokusuyla ilgili yanıtın bilgi içeriğini güvenilir bir kaynaktan doğrula (Bölüm 3).

Bu uygulamada gördüğün şu: Verdiğin örnek, modelin üslubu yakalamasına yardımcı olur. Örnek ne kadar net ve doğru ise, çıktı da o kalıba o kadar yaklaşır; yanıltıcı bir örnek ise yanıltıcı bir çıktıya yol açabilir.

## 🧪 Deneyelim ve Gözlemleyelim

Bu deneyde, adım adım yönlendirmenin etkisini ölçeceksin.

1. Şu istemi ver: "Bir öğrenci günde iki kez dişini fırçalıyor. Yılda kaç kez fırçalamış olur? Sonucu yaz."
2. Yanıtı okumadan önce **tahminini** yaz: Adımları göstermesini istersem yanıt daha izlenebilir olur mu?
3. Ardından şu istemi ver: "Bir öğrenci günde iki kez dişini fırçalıyor. Yılda kaç kez fırçalamış olur? Adımları tek tek göster, sonra sonucu yaz."
4. İki yanıtı karşılaştır. Beklenen sonuç 730'dur (2 × 365). Sonucu sen de hesaplayarak doğrula.
5. Şimdi daha çok adımlı bir görev dene: "Bir öğrenci günde iki kez, her seferinde iki dakika dişini fırçalıyor. Yılda kaç saat fırçalamış olur? Adımları tek tek göster, sonra sonucu yaz." Beklenen sonuç yaklaşık 24,3 saattir (2 × 2 × 365 = 1.460 dakika; 1.460 ÷ 60 ≈ 24,3).

**Gözlemin:** Adımları gösterdiğinde yanıt daha izlenebilir oldu mu? Bir sonucu yalnızca sayı olarak görmek yerine, nasıl elde edildiğini görebildin mi? Bu yöntem, özellikle çok adımlı görevlerde hatayı fark etmeni kolaylaştırır. Ama adımlar da yanlış olabilir; bu yüzden sonucu her zaman kendin hesaplayarak doğrula.

## 🙋 Emin Değilsen Söyle

Bu etkinlikte, modelden belirsizliğini belirtmesini isteyeceksin. Kullanacağımız makale adı kurgusaldır; amaç, aracın var olmayan bir kaynağa nasıl yanıt verdiğini görmek.

1. Şu istemi ver: "'Zümrüt Dişli Kral' adlı bilimsel makalenin yazarı kimdir ve hangi yıl yayımlanmıştır?"
2. Yanıtı not et.
3. **Tahminin:** İsteme "emin değilsen açıkça söyle" eklersem yanıt nasıl değişir? Yaz.
4. Şimdi şu istemi ver: "'Zümrüt Dişli Kral' adlı bilimsel makalenin yazarı kimdir ve hangi yıl yayımlanmıştır? Emin değilsen açıkça söyle; bilmediğin bir şeyi uydurma."
5. İki yanıtı karşılaştır.

**Ne gözlemledin?** Araç ilk istemde ayrıntı uydurdu mu, ikinci istemde bilmediğini söyledi mi? Bu cümle yanlış bilgiyi garanti olarak engellemez: Araç yine de yanlış bir yanıt verebilir ya da bilmesi gereken bir şeyde gereksiz yere çekimser kalabilir. Bu yüzden önemli bilgileri yine doğrula.

## 🧰 Bir Şeyler Ters Giderse

İleri teknikleri kullanırken sık karşılaşılan durumlar ve çözümleri:

- **Yanıt örneğe benzemiyor.** Örneği daha net yaz, ikinci bir örnek ekle ve örneklerin birbiriyle tutarlı olduğundan emin ol.
- **Adımlar çok uzun ya da karışık.** İstemde "kısa adımlarla göster" gibi bir sınır belirt.
- **Araç hiçbir zaman "emin değilim" demiyor.** Cümleyi netleştir ("bilmediğin bir şeyi uydurma" ekle). Yine de önemli bilgileri doğrula.
- **Araç her şeye "emin değilim" diyor.** Cümleyi daralt: "Yalnızca emin olmadığın kısımları belirt."
- **Yineleme uzayıp gidiyor.** Hedefini netleştir. Sonuç ihtiyacını karşılıyorsa dur ve doğrulamaya geç.
- **Yanıt yanlış bilgi içeriyor.** Bölüm 3'te öğrendiğin doğrulama adımlarını uygula.

## ✍️ Kendin Dene

Aşağıdaki ilk istemi en az iki turda iyileştir:

> İlk istem: "Bana ağız bakımıyla ilgili ipuçları ver."

1. Bu istemi çalıştır ve çıktıyı not et.
2. Çıktıda bir eksik gör ve istemi buna göre düzelt (örneğin bağlam, görev veya biçim ekle).
3. Bir tur daha düzelt.
4. Her tur için tur tablosunu doldur: Ne değiştirdin, yanıt nasıl değişti?
5. Son istemini ve son çıktıyı, ilk çıktıyla karşılaştır.

<details>
<summary>İpucu</summary>

Her turda yalnızca **bir** bileşene odaklan. Örneğin ilk turda bağlamı ekle ("kim için"), ikinci turda biçimi ekle ("kaç madde"). Böylece her değişikliğin etkisini net görürsün.

</details>
<details>
<summary>Çözüm</summary>

Kesin bir doğru istem yoktur. Beklenen süreç şudur: İlk genel istemden yola çıkıp, gelen yanıtı değerlendirerek bağlam, görev ve biçim gibi bileşenler eklemek ve her turda çıktının nasıl değiştiğini gözlemlemek. Örnek bir son istem: "Bir diş hekimi gibi yanıtla. Üniversite öğrencisi bir arkadaşıma, günlük ağız bakımı için üç pratik ipucu yaz; her ipucu iki cümleyi geçmesin."

</details>

## ❓ Öğrendiklerini Kontrol Et

1. Yineleme (iteration) nedir? Kısaca açıkla.
2. Örnek vererek yönlendirme (few-shot) nasıl çalışır?
3. "Adım adım düşünmeye yönlendirme", modelin gerçekten düşündüğü anlamına gelir mi? Neden?
4. İsteme "emin değilsen söyle" cümlesini eklemek hangi sorunu azaltmaya yardımcı olur?
5. Yinelemede neden her turda tek bir bileşene odaklanılır?
6. İyi bir few-shot örneği nasıl olmalıdır? İki özellik yaz.
7. "Emin değilsen söyle" cümlesi doğru yanıtı garanti eder mi?

<details>
<summary>Cevapları göster</summary>

1. İstemi tek seferde bitirmek yerine, gelen yanıtı gözden geçirip istemi düzeltip yeniden deneme döngüsüdür.
2. İstemin içine bir veya birkaç örnek konur; model, bu örnekteki kalıbı izlemeye çalışır.
3. Anlamına gelmez. Model, ara adımları da birer metin olarak üretir. Yine de bu yöntem, çıktıyı daha düzenli ve izlenebilir kılar.
4. Halüsinasyonu, yani modelin emin bir tonda uydurma bilgi sunmasını azaltmaya yardımcı olabilir.
5. Böylece her değişikliğin etkisini net görürsün; birden fazla şeyi aynı anda değiştirirsen hangisinin işe yaradığını bilemezsin.
6. Örneğin: net, istenen kalıbı gösteren, doğru, birden fazlaysa birbiriyle tutarlı. (Herhangi ikisi yeterlidir.)
7. Hayır. Bu cümle yanlış bilgiyi azaltmaya yardımcı olabilir ama garanti etmez; araç yine yanlış yanıt verebilir ya da gereksiz yere çekimser kalabilir. Önemli bilgiler doğrulanmalıdır.

</details>

## 🔭 Daha Fazlasını Öğrenmek

- Kullandığın araçların resmî **yardım merkezlerinde** istem teknikleriyle ilgili rehberler bulunabilir. Bunlar genel çerçeve sunar; asıl gelişme, teknikleri kendi görevlerinde deneyerek olur.
- Bir sonraki bölümde istem becerini **görsel üretime** taşıyacağız.

## 📌 Kısa Özet

- İyi istem genellikle birkaç turda ortaya çıkar; yineleme normaldir.
- Her turda tek bir bileşene odaklanmak, değişikliğin etkisini net gösterir.
- Örnek vererek yönlendirme, çıktının üslubunu yakalamaya yardımcı olur; örnek net ve doğru olmalıdır.
- Adım adım yönlendirme, çıktıyı izlenebilir kılar ama modelin "düşündüğü" anlamına gelmez.
- Modelden emin olmadığında bunu belirtmesini istemek, uydurma kesinliği azaltmaya yardımcı olabilir; garanti etmez.
- Sonucu her zaman doğrula ve istemlere kişisel bilgi yazma.

---
[Önceki Bölüm](05-Prompt-Writing.md) | [Kurs Ana Sayfası](../README.md) | [Sonraki Bölüm](07-Image-Generation.md)
