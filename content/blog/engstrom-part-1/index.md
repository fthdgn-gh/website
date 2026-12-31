---
title: "Engstrom, Part I: 2005 Yapımı Bir Oyunu Kopyalamadan Yeniden Yapmak"
slug: engstrom-part-1
date: 2026-12-31T01:00:00+03:00
description: Kaynak koduna sahip olmadığın bir oyunu, ortaya kendi kodun çıkacak şekilde nasıl yeniden yaparsın?
summary: Juiced'ı sahip olduğum her cihazda oynamak istedim. Kaynak kodu yok, o yüzden motorunu yeniden yazdım. Peki bu, kopyalamadan nasıl yapılır?
images:
  - banner.png
tags:
  - engstrom
  - juiced
  - tersine mühendislik
  - oyun geliştirme
  - dosya formatları
  - c++
---

{{< read-in >}}

![Engstrom](banner.png)

Juiced, Juice Games'in geliştirdiği, THQ'nun yayınladığı 2005 yapımı bir sokak yarışı oyunu. Ben de bu oyunu sahip olduğum her cihazda oynamak istedim. Sadece bilgisayarda değil; telefonda, PS5'te, hatta PS Vita'da. Biraz absürt bir hedef, farkındayım.

Oyunun PC sürümü 32-bit bir Windows programı ve kaynak kodu bende yok. Bu yüzden aşağı yukarı altı haftadır [Engstrom](https://github.com/fthdgn-gh/Engstrom) üzerinde çalışıyorum. Engstrom, sendeki Juiced kopyasının dosyalarını okuyup oyunu doğrudan cihazın üzerinde çalıştıran yeni bir oyun motoru. Kariyer, arcade yarışları, bölünmüş ekran ve LAN çalışıyor, ama hala parça parça orijinaliyle karşılaştırmaya devam ediyorum.

Anlatacak çok şey var, o yüzden bu beş bölümlük bir yazı dizisi olacak:

1. **2005 yapımı bir oyunu kopyalamadan yeniden yapmak** (şu an buradasın)
2. [Juiced'ın sürüşünü Juiced yapan ne?]({{< relref "engstrom-part-2" >}})
3. [Hissetmek yerine kanıtlamak]({{< relref "engstrom-part-3" >}})
4. [Windows'tan Switch 2'ye tek bir kod tabanı]({{< relref "engstrom-part-4" >}})
5. [Koca bir yarışı PS Vita'ya sığdırmak]({{< relref "engstrom-part-5" >}})

## İki çeşit dosya

Bir oyun, program ve veriden oluşur. Veri dediğimiz; arabalar, pistler, kaplamalar, sesler ve menüler. Program ise bütün bunlara anlam veren şey.

Engstrom programın yerine geçiyor, veriye ise dokunmuyor. Projenin içerisinde oyuna ait tek bir dosya bile yok. Kendi kopyanı getiriyorsun, Engstrom'a klasörünü gösteriyorsun, o da ihtiyacı olanı oradan okuyor.

Geriye iki problem kalıyor. Birincisi, bu veriyi okuyabilmem gerek. İkincisi ve çok daha zor olanı ise, orijinal oyunun bu veriyle ne yaptığını bilmem gerek.

## İlk kutuyu açmak

Juiced'ın verisinin çoğu `.dat` dosyalarında duruyor. Toplam 132 tane var ve içlerinde 27.161 dosya bulunuyor. Format beklediğimden daha uysal çıktı: küçük bir başlık, dosya başına 20 baytlık bir tablo ve en fazla 32 KB'lık zlib parçaları halinde içerik.

Yalnız ufak bir sıkıntı var. Tabloda dosya isimleri yok. Onun yerine her dosya için, isminden hesaplanmış bir sayı var:

```python
def name_hash(name):
    s = name.lower().encode("latin-1")
    h = 0
    for i in range(len(s) - 1):
        for j in range(i, len(s)):
            h += (s[i] + i) * (s[i] + 7) * (s[j] + 19) * (s[j] + j)
    return (h & 0xFFFFFFFF) % 0xEE6B2800
```

Oyunun isimlere ihtiyacı yok. Zaten `dynamic_350z.txt` dosyasını istediğini biliyor, sayıyı hesaplıyor (`0x4129E89F`) ve tabloda onu arıyor. Aynı soruyu sen sorarsan aynı cevabı alıyorsun: 818 baytlık sıkıştırılmış veri, açılınca bir Nissan 350Z'nin nasıl davrandığını anlatan 2.379 baytlık bir metin dosyası oluyor.

Ama ne soracağını *bilmiyorsan* gördüğün tek şey bir sayı listesi, ve sayıdan geriye doğru hesap yapıp ismi bulamıyorsun. Burada imdadıma topluluk yetişti. [Ekey'in aracı](https://github.com/Ekey/JCED.DAT.Tool) bilinen dosya yollarının bir listesiyle geliyor ve bu liste 25.573 dosyaya, yani yaklaşık %94'üne isim veriyor. Kendi okuyucumun çıktısını da topluluğun başka bir aracıyla, jTommy'nin JuicedUnDAT'ı ile karşılaştırdım, baytı baytına aynıydı.

İnsanlar yıllardır bu oyuna sahip çıkıyor. Yani ben sıfırdan başlamadım, bunu özellikle belirtmek isterim.

## Okumak, anlamak değildir

Şu 350Z dosyası düz metin, yani işin kolay kısmı bu diye düşünebilirsin. Aynı formatta, kısaltılmış ve sayılarını benim uydurduğum bir örnek vereyim:

```
[BeginWheel]
WheelId 0
WheelRadius 0.33
BrakeMu 1.2
[EndWheel]
[BeginWheel]
WheelId 1
[EndWheel]
```

Sence ikinci tekerleğin yarıçapı kaç?

Mantıklı bir okuyucu "belirtilmemiş, o zaman varsayılan değeri kullanayım" der. Ve yanılır. Oyun, dosyayı okurken kenarda tek bir kayıt tutuyor. `[BeginWheel]` bu kaydı temizlemiyor, `[EndWheel]` ise içinde ne varsa onu kopyalıyor. Yani ikinci tekerlek her şeyi birincisinden alıyor ve yarıçapı 0.33 oluyor.

Dosyanın içinde bunu söyleyen hiçbir şey yok. Yanlış yaparsan hata da almıyorsun, program da çökmüyor. Sadece bir tuhaf giden bir araban oluyor ve sen de sorunu lastik fiziğinde aramaya başlıyorsun.

Böyle bir projede asıl iş bu. Formatlar işin kolay yarısı. Diğer yarısı ise davranış, ve o sadece orijinal programın içerisinde yaşıyor.

## Önce yaz

Peki bir programın kodunu almadan davranışını nasıl alırsın?

Orijinali incelemenin adı tersine mühendislik, bunun daha süslü bir ismi yok. Önemli olan, öğrendiklerinle ne yaptığın. İlk zamanlarda bir kural belirledik ve bütün proje bunun üzerinde duruyor:

> Davranışı bir belgeye yaz, sonra o belgeden yola çıkarak kendi yapımızla kodla.

Belgeler oyunun *ne yaptığını* anlatıyor: ne hesaplanıyor, hangi veriden, hangi sırayla, hangi sayılarla. Kodunun nasıl düzenlendiğini anlatmıyor. Orijinalin fonksiyon isimleri, adresleri ve kodu projede yer almıyor.

Yukarıdaki örnek için belgede şu yazıyor (aslı İngilizce):

> **Değerler taşınır.** [...] bir blok, önceki bloğun değerleriyle başlar [...] ve boş bir blok kendinden öncekini tekrarlar.

Bunu uygulayan kod ise bizim, üzerinde de o belgeyi işaret eden bir yorum satırı var.

Bunun faydası sadece düzenli olması değil. Engstrom'un, orijinal oyunun adını bile duymadığı cihazlarda çalışması gerekiyor. Satır satır bir çeviri, 2005'ten kalma bir Windows programının bütün varsayımlarını da beraberinde getirirdi. Ayrıca bir şey ters gittiğinde iki ayrı soru sorabiliyorum: belge mi yanlış, yoksa kod belgenin dediğini mi yapmıyor?

Belgeler de projenin içerisinde, [`docs/formats`](https://github.com/fthdgn-gh/Engstrom/tree/main/docs/formats) klasöründe. Olur da bir gün kendi Juiced aracını yazmak istersen, benim koduma hiç bakmadan oradan başlayabilirsin.

## Ya kanıtla ya da işaretle

İkinci kural ise çekilen acılardan doğdu. Başlarda notların bazılarında tahminler vardı. Hem de mantıklı tahminler. Sorun şu ki, bir tahmin yazıya döküldüğü anda gerçekten ayırt edilemiyor. Sonra üzerine bir şey inşa ediyorsun, oyundaki gibi davranmıyor, ve vaktini o not hariç her yere bakarak harcıyorsun, çünkü güvendiğin şey o not.

O yüzden artık bir bilgi ya kanıtlanmıştır, ya da üzerinde bir etiket vardır: **Open:** (yani "açık"). Kanıtlanmış demek; orijinalin davranışında takip edilmiş, veri dosyalarında doğrulanmış ya da çalışan oyunda görülmüş demek. Geri kalan her şey etiketi alıyor, bunda utanılacak bir şey de yok.

Bu etiketi aratabiliyorsun. Ben bunu yazarken format belgelerinde yüzden fazlası vardı. Bu sayı hoşuma gidiyor. Projenin bitmesine yüz hata kaldığı anlamına gelmiyor, neyi bilmediğimi bildiğim anlamına geliyor.

## Gelelim yapay zeka konusuna

Commit'lere bakarsan ortak yazar olarak Claude'u göreceksin. Bu projeyi Claude Code ile birlikte yaptım ve bunu saklamak istemiyorum. Bu büyüklükte bir proje, bu kadar sürede başka türlü ortaya çıkmazdı.

Bu durum yukarıdaki iki kuralı daha az değil, daha çok önemli kılıyor. Bir yapay zeka çok inandırıcı bir tahmin yazabilir, hatta sen kahveni bitirmeden on tane yazabilir. "Ya kanıtla ya da işaretle" insanlar için iyi bir kural, bu şekilde çalışırken ise olmazsa olmaz. Sonucu karşılaştırabileceğin bir şeyin olması da öyle, ki üçüncü bölümün konusu tam olarak bu.

## Peki ya isim?

Oyundaki semtlerden birinin adı San Ricardo. Fakat oyunun kendi dosyalarında bu semtin pistleri, rotaları ve kameraları başka bir isim altında duruyor: `Engstrom`. Oyunu sadece oynadıysan bu ismi hiç görmezsin. O dosyaları okumak üzerine kurulu bir proje için de bana doğru isim gibi geldi.

## Sırada ne var?

Artık kutuyu açabiliyoruz ve içinde bulduklarımızı yazmak için bir yöntemimiz var. [Bir sonraki bölümde]({{< relref "engstrom-part-2" >}}) o küçük 350Z dosyasını alıp sürebileceğin bir şeye dönüştüreceğiz. İçinde bir lastik modeli, birkaç sürpriz ve pek de adil oynamayan rakipler var.

O zamana kadar bakmak istersen proje [burada](https://github.com/fthdgn-gh/Engstrom).
