---
title: "Engstrom, Part II: Juiced'ın Sürüşünü Juiced Yapan Ne?"
slug: engstrom-part-2
date: 2026-12-31T02:00:00+03:00
description: Bir metin dosyası, bir lastik modeli, birkaç sürpriz ve adil oynamayan rakipler
summary: Juiced'daki her araba aslında bir metin dosyası. Bu dosya nasıl sürülebilir bir şeye dönüşüyor ve rakiplerinin yer çekimi neden seninkinden fazla?
tags:
  - engstrom
  - juiced
  - araba fiziği
  - lastik modeli
  - oyun yapay zekası
  - oyun geliştirme
---

{{< read-in >}}

[Önceki bölümde]({{< relref "engstrom-part-1" >}}) oyunun arşivlerini açtık, bir Nissan 350Z'yi anlatan küçük bir metin dosyası bulduk ve bir kural koyduk: önce davranışı yaz, sonra kodla. Şimdi o dosyayı yola çıkaralım.

Bu projede doğru olması gereken tek bir şey seçecek olsam, bunu seçerdim. Bir yarış oyununda eksik bir parçacık efektini affedebilirsin. Ama araba o zamanki gibi hissettirmiyorsa, içinde aynı arabalar olan başka bir oyun oynuyorsun demektir.

## Araba dediğin bir metin dosyası

Bu şekilde tanımlanmış 59 araba ve araba çeşidi var, hepsini Notepad ile açıp okuyabiliyorsun. Kütle, ağırlık dağılımı, motorun tork eğrisi, vites oranları, yaylar, amortisörler, lastiklerin tutuşu, tekerleklerin ne kadar döndüğü... Hepsi orada.

Dosyanın söylemediği şey ise saniyede altmış kere ne olduğu:

1. Pedallara ve direksiyona bak.
2. Arabada varsa ABS ve çekiş kontrolü araya girsin.
3. Şanzıman otomatikse vitesi seç.
4. Tekerlekler ve gövde neye değiyor, onu bul.
5. Bütün kuvvetleri topla: yer çekimi, süspansiyon, lastikler, motor, frenler, hava.
6. Arabayı bir adım ilerlet.

Oyun bu son madde için RK4 denen bir yöntem kullanıyor. "Şu anda kuvvetler ne?" diye bir kere sorup ileri atlamak yerine, adım boyunca dört kere soruyor ve cevapları harmanlıyor. Daha masraflı, ama sert yaylar bu sayede sakin kalıyor.

## Dört parça lastik

Arabada hissettiğin her şey, lastiklerin yola değdiği dört küçük noktadan geçiyor. O yüzden asıl soru şu: bir lastik ne kadar kuvvet üretir?

Bu, kaymaya bağlı. Bir lastik ancak baktığı yönden birazcık farklı bir yöne gidiyorsa kuvvet üretiyor. Direksiyonu biraz çevirirsen lastik biraz yana kayıyor ve seni geri itiyor. Daha çok kayma, daha çok kuvvet... ama bir yere kadar. Ondan sonra lastik bırakıyor ve daha çok kaymak sana daha az kuvvet veriyor.

Juiced bunun için bilinen bir formülü, Pacejka'nın "Sihirli Formül"ünü (Magic Formula) kullanıyor. Adı gerçekten bu, çünkü fizikten türetilmiş değil, gerçek lastiklere çok iyi uyan bir eğri. Özü de şu:

```
F = D · sin(C · atan((1 − E) · B · σ + E · atan(B · σ)))
```

`σ` kayma miktarı; `B`, `C`, `D` ve `E` ise arabanın dosyasından geliyor. Kuvvetin ne kadar çabuk arttığını, nereye kadar çıktığını ve sonrasında nasıl düştüğünü bunlar belirliyor.

Oyun yanlamasına ve boylamasına kaymayı tek bir `σ` içerisinde birleştiriyor. Aynı anda hem sonuna kadar fren yapıp hem de sonuna kadar dönememenin sebebi bu. Lastiğin tek bir bütçesi var, sen ise onu iki şeye birden harcıyorsun.

Araba neredeyse dururken bu formül saçmalıyor, o yüzden oyun 8 m/s'nin altında onu hiç kullanmıyor. Onun yerine düz kayma sürtünmesine geçiyor, 8 ile 10 m/s arasında da ikisini harmanlıyor. Kayma çok büyüdüğünde de aynısı oluyor. Yani Juiced'da yan yan gitme hissinin önemli bir kısmı o meşhur formülden değil, bu geçişten geliyor.

## Gerçekçi olmayan sayılar

Buraya kadar anlattıklarım bir simülatöre de ait olabilirdi. Sonra sayılara bakmaya başlıyorsun.

**Yer çekimi arabaya göre değişiyor.** Her dosyada bir `LocalGravity` değeri var. Oyunun temel yer çekimi 10 m/s², 350Z ise bunu 1.5 ile çarpıyor, yani 15 m/s²'lik bir gezegende yaşıyor. Süspansiyon ve lastikler de bununla birlikte ölçekleniyor. Araba yere yapışıyor, zıpladıktan sonra çabucak iniyor ve aslında hakkı olandan daha fazla tutunuyor.

**Ters dönemiyorsun.** Her karenin sonunda arabanın eğimi 60 dereceyle sınırlanıyor. Üstüne bir de görünmez bir yay, eğimli yolda bile arabayı sürekli dik tutmaya çalışıyor.

**Hava herkese aynı.** Formatta hava direnci için bir değer var, ama hiçbir araba dosyası bunu belirtmiyor. Bu yüzden küçük bir hatchback de, süper spor bir araba da aynı varsayılan değeri kullanıyor: 1.55.

Bunların hiçbiri hata değil. Bu, sürmesi eğlenceli bir oyun yapmaya çalışan ve numaralarını sen fark etmeyecek kadar iyi saklayan bir ekip.

## Hataya benzeyenler

Bazıları ise... bence sadece gözden kaçmış.

En sevdiğim, lastik yükseltmeleriyle ilgili olan. Daha iyi lastikler alıyorsun ve araban yanlamasına daha iyi tutunuyor. Oyunda bir de lastik aşınması var: kaydıkça tutuş biraz azalıyor. Oyun bunu hesaplamak için lastiğin ilk tutuşunu aklında tutuyor ve aşınmaya göre düşürüyor.

Sorun şu ki, aklında tuttuğu değer yükseltmeden *önceki* değer. Yani yarıştaki ilk ciddi kaymanda, aşınmış tutuş yükseltilmiş olanın üzerine yazılıyor ve parasını verdiğin o lastiklerin bonusu yarışın sonuna kadar yok oluyor.

Frenlerde de benzer bir durum var. Fren pedalına ilk dokunduğunda dört tekerlek birden son tekerleğin, yani bir arka tekerleğin fren gücünü alıyor. Çoğu arabada bu, ön frenlerin dosyada yazandan daha zayıf olması demek.

Bir de arabanın öne arkaya fazla yatmasını engellemek için yazılmış bir kod var, fakat ancak kendi hesabının hiçbir zaman ulaşamayacağı bir açıdan sonra devreye giriyor. 2005'ten beri her karede çalışıyor ve bugüne kadar hiçbir şey yapmamış.

Peki oyunu yeniden yaparken bunlarla ne yapıyorsun? Olduğu gibi bırakıyorsun. Hepsini. Lastikleri "düzeltseydim" arabalar orijinalinden daha iyi tutunurdu ve her yarış farklı oynanırdı. 21 yıl önce oyunla birlikte çıkmış bir hata artık hata değildir, oyunun sürüşü odur.

## Rakiplerin adil oynamıyor

Diğer arabalar da seninle aynı fiziği kullanıyor. Oyunun yapay zekası aynı pedallara basıyor, aynı direksiyonu çeviriyor. İki istisna dışında.

**Yer çekimleri daha fazla.** Oyun, rakiplerin `LocalGravity` değerini 1.2 ile çarpıyor. Eylemsizlikleri aynı kalırken yola daha sert bastırılıyorlar, bu da daha fazla tutuş demek. Sana da ufak bir ayar yapılıyor ama sadece 0.05 kadar: arkadan itişli arabalarda yukarı, dört çekerlerde aşağı.

**Bir nevi ray üzerinde gidiyorlar.** Bir rakip 10 m/s'den hızlıysa ve yarış çizgisine yeterince yakınsa, oyun arabayı o çizgiye doğru düpedüz taşıyor. Direksiyonla ya da bir kuvvetle değil, doğrudan konumunu değiştirerek, saniyede 80 santimetreye kadar. Virajlardan nasıl bu kadar düzgün çıktıklarını merak ettiysen, cevabın bir kısmı bu.

Lastik bant (rubber band) dedikleri şey de var. Arkanda kalan rakip daha yetenekli hale geliyor, önünde olan ise ne kadar uzaktaysa yeteneğinden o kadar kaybediyor ve gazı hafifçe bırakıyor.

Ama haklarını da yemeyeyim, çünkü içeride çok hoş bir şey daha var. Her sürücünün bir çeşit panik göstergesi bulunuyor. Atakta olan bir sürücünün hemen arkasına yapıştığında bu gösterge doluyor ve doldukça hata yapma ihtimali artıyor: ya biraz yalpalıyor ya da tamamen spin atıyor. Arabaların üzerinde yanıp sönen o "!" işareti, göstergenin neredeyse dolduğu anlamına geliyor. Yani sana öyle gelmiyor, onları gerçekten baskı altına alıp hataya zorlayabiliyorsun.

## Saniyede altmış kere

Bütün bu hissi etkileyen son bir şey kaldı: zaman.

Orijinal oyun normalde arabaları her karede bir kere hareket ettiriyor ve saniyede 60 kare ile sınırlı. Benim ekranım ise 120 Hz. Aynısını yapsaydım, fizik ekranına göre farklı adımlarla çalışırdı. Her adımdaki ufak bir fark da farklı giden bir araba demek.

Bu yüzden Engstrom fiziği her zaman tam 60 Hz'de çalıştırıyor. Ekranın daha hızlıysa arabalar son iki adımın arasında bir yerde çiziliyor. Görüntü akıcı oluyor, sürüş ise hangi cihazda olduğunu umursamıyor.

## İyi de, doğru mu?

Yukarıdakilerin hepsi, hala açık olan noktalarla birlikte [`car-dynamics.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/formats/car-dynamics.md) ve [`opponents.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/formats/opponents.md) belgelerinde yazılı (İngilizce).

Her şey yerine oturduğunda sürdüm ve doğru hissettirdi. Yer yer sinir bozucu, ama aslına sadık bir şekilde.

"Doğru hissettirdi" demenin sıkıntısı şu ki, pek bir değeri yok. Doğru hissettirmesini zaten istiyordum. O yüzden [bir sonraki bölümde]({{< relref "engstrom-part-3" >}}) iki oyunu yan yana koyup aradaki farkı ölçeceğiz, hem de santimetre cinsinden. Meğer nitroda bir yanlışlık varmış, onu da bu ölçüm ortaya çıkardı.
