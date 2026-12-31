---
title: "Engstrom, Part III: Hissetmek Yerine Kanıtlamak"
slug: engstrom-part-3
date: 2026-12-31T03:00:00+03:00
description: Hiçbir zaman aynı şeyi iki kere yapmayan iki oyunu nasıl karşılaştırırsın?
summary: Araba doğru hissettiriyordu ama bu bir kanıt değil. Ben de orijinal oyunla kendi sürümümü yan yana koyup aradaki farkı santimetre cinsinden ölçtüm.
tags:
  - engstrom
  - juiced
  - test
  - ölçüm
  - araba fiziği
  - oyun geliştirme
---

{{< read-in >}}

[Geçen sefer]({{< relref "engstrom-part-2" >}}) bir metin dosyasını arabaya dönüştürdük. Orijinalin lastik modeli, tuhaf yer çekimi, hatta hataları bile içinde. Ve doğru hissettiriyordu.

Ama "doğru hissettiriyor" demenin bir sorunu var: ne itiraz edebiliyorsun ne de geliştirebiliyorsun. Yarın bir şeyi değiştirsem ve hala doğru hissettirse, daha iyi mi yaptım yoksa daha kötü mü? Bana bir sayı lazımdı.

## Akla ilk gelen yol çalışmıyor

İlk akla gelen fikir basit. Orijinal oyunda bir sürüş kaydet; pedala her basış, direksiyonun her hareketi dahil. Sonra aynı girdiyi Engstrom'da oynat. Bak bakalım iki araba da aynı yere varıyor mu?

Varmıyor. İşin can sıkıcı tarafı, benim sürümüm kusursuz olsaydı da varmayacaktı.

Limitte dönülen bir virajı düşün. Araba bir santimetre daha soldaysa kaldırıma bir an önce değiyor. Bu onu azıcık döndürüyor, bir sonraki viraja biraz farklı bir açıyla giriyor, on saniye sonra da duvarda. Oynattığın girdi ise artık orada olmayan bir arabaya ait.

Orijinal oyun da kendini birebir tekrarlamıyor zaten. Uzun süren kareleri daha fazla fizik adımına bölüyor, yani sonuç her karenin ne kadar sürdüğüne bağlı. Rastgele sayılarını da zamana göre başlatıyor. Yeniden yapılmış sürüm ne kadar iyi olursa olsun, iki sürüş saniyeler içinde birbirinden ayrılıyor.

Yani koca bir sürüşü karşılaştırmak sana ikisinin farklı olduğunu söylüyor, ki bunu zaten biliyordun. Neden farklı olduğunu ya da ne kadar farklı olduğunu söylemiyor.

## Yarım saniye yarım saniye

İşin püf noktası, hatanın büyümesine izin vermemek.

1. Orijinal sürüşten bir an al: araba nerede, ne kadar hızlı, nasıl dönüyor, her tekerlek ne kadar hızlı dönüyor, motor devri ne, hangi viteste.
2. Engstrom'daki arabayı tam olarak o duruma getir.
3. Yarım saniye boyunca orijinaldeki kontrollerin aynısını ver.
4. İki araba birbirinden ne kadar uzakta, not et.
5. Hepsini unut, çeyrek saniye ileri git ve yine orijinalin durumundan başla.

Her pencere temiz başladığı için bir virajdaki hata turun geri kalanını mahvedemiyor. Bir dakika civarındaki bir sürüşten tek bir umutsuz deney yerine, birbirinden bağımsız 250'den fazla küçük deney çıkıyor.

Üstelik *nereye* bakman gerektiğini de söylüyor. Her pencere, arabanın o sırada ne yaptığına göre etiketleniyor: düz gidiyor, viraj alıyor, fren yapıyor, havada, duvara değiyor. Sadece frenli olanlar kötüyse kodun hangi kısmını açacağını biliyorsun.

## Önce cetveli kontrol et

Yeni bir cetvelle bir şey ölçmeden önce, cetvelin kendisini kontrol etmek gerekiyor.

Bu yüzden Engstrom'u ilk karşılaştırdığım oyun yine Engstrom oldu. Kendi sürüşlerinden birini kaydedip aynı işlemden geçirdim. Cevabın sıfır çıkması gerekiyordu, çok da yaklaştı: medyan 0,01 cm. O sayı 5 cm çıksaydı ondan sonraki her şey değersiz olacaktı, ben de suçu fizikte arayacaktım.

Bu adımı ne kadar tavsiye etsem az. Sıkıcı, ama geri kalanına inanabilmemin sebebi bu.

## Karşılaştıracak bir şey bulmak

Şimdi bana orijinalden bir sürüş lazımdı.

Meğer oyunun içinde birkaç tane hazır varmış. Başlangıç ekranında kendi haline bırakırsan demo yarışları oynatmaya başlıyor ve bunlar orijinalin kendi arabalarının kayıtları. Harika!

Yok, pek değil. Kayıtlar arabanın konumunu saniyede sadece dört kere tutuyor. Gaz üçte birlik adımlarla saklanmış, fren ise ya var ya yok. Hız diye bir şey hiç yok, onu konumlardan hesaplamam gerekti. Bir de üstüne arabaları yapay zeka sürüyor, ki geçen bölümden bildiğin üzere o da çizgisine doğru çekiliyor.

Sırf bu kabalığın neye mal olduğunu görmek için Engstrom'un kendi kayıtlarından birini aynı derecede kabalaştırdım. Yarım metre civarı çıktı. Demodaki arabalar ise bunun iki katına kadar varan değerler verdi, bu da demek oluyor ki... aslında hiçbir şey. Benim sürümümden de olabilir, kayıttan da. "Sonuçsuz" diye not düşüp devam ettim.

Bana asıl gereken, orijinal oyunun kendisiydi: çalışırken ve direksiyonda biri varken.

## Çalışan bir oyunu okumak

Bunun için ayrı, küçük bir araç yazdık. Orijinal oyun çalışırken her karede arabanın durumunu oyunun belleğinden okuyup bir metin dosyasına kaydediyor. Sadece okuyor, oyunda hiçbir şeyi değiştirmiyor.

Kulağa basit geliyor ama içinde bir tuzak var. Bir karenin başında arabaya baktığında onun *şu anda* nerede olduğunu görüyorsun, ama yanında gördüğün kontroller *az önce biten* adımda kullanılanlar. İkisini birlikte kaydedersen her örnek, durumu yanlış kontrollerle eşleştirmiş oluyor. Aradaki fark tek bir kare, yani yaklaşık 17 milisaniye, ve bu da iyi bir sürümü her yerde birazcık kötü göstermeye yetiyor.

O yüzden bir karenin durumunu, bir sonraki karede görünen kontrollerle eşleştirmek gerekiyor. Bu, sonuçlara bakarak asla bulamayacağın türden bir hata, çünkü sonuçlar gayet inandırıcı görünürdü.

Sonra sürdüm. East Angel'da bir Nissan 350Z, pistte tek başına, iki kere: birinde normal bir insan gibi, diğerinde ise kaydırabildiğim kadar kaydırıp el frenini çekebildiğim kadar çekerek.

## Nitro

Sonuçlar daha baştan iyiydi. Normal sürüşte pencerelerin yarısı orijinalin yaklaşık 4 cm yakınında bitiyordu.

Ama bazılarında fark 60 cm'ye kadar çıkıyordu ve bunların ortak bir noktası vardı: nitro açıktı ve motor devir sınırına yakındı.

Nitronun motorun devir sınırını yükselttiğini biliyordum, Engstrom da bunu yapıyordu. Bilmediğim, orijinalin bunu *nasıl* yaptığıydı. Bir motorun torku bir eğriyle, yani bir nokta listesiyle tarif ediliyor: şu devirde şu kadar tork, bu devirde bu kadar. Oyun, motorun son noktanın ötesine geçmesine izin vermekle kalmıyor. O son noktayı alıp %45 daha ileriye taşıyor.

Kulağa aynı şey gibi geliyor ama değil. Son nokta kayınca ona giden çizgi de esniyor. Böylece motor eski sınırın yakınında daha fazla tork üretiyor, yani tam da düğmeye bastığında olduğun yerde. Bu olmayınca benim arabam yarım saniyede 2,5 m/s'ye kadar geride kalabiliyordu.

Düzeltmesi birkaç satırdı. Normal sürüşte pencerelerin en kötü onda birinde hata 16,2 cm'den başlıyordu. Düzeltmeden sonra bu 9,0 cm'ye indi.

Bunu kimse bildirmedi. Bir sayı etrafındakilerden daha büyük olduğu için buldum.

## Şu anki durum

| Sürüş | Pencere | Yarısı şu kadar yakın | 10'da 9'u şu kadar yakın |
|---|---|---|---|
| Normal | 257 | 3,1 cm | 9,0 cm |
| Kaydırma ve el freni | 261 | 3,0 cm | 11,4 cm |

Gözünde canlansın diye söyleyeyim, 100 km/s hızla giden bir araba yarım saniyede neredeyse 14 metre yol alıyor.

Bazı şeyler hiç düzeltme gerektirmeden doğru çıktı. Mesela çekiş kontrolü ve ABS, orijinaldekiyle aynı karelerde devreye giriyor.

Bazıları ise henüz orada değil. Kaydırmalı sürüşün en kötü pencereleri daha kötü: viraj alırken ya da fren yaparken, on pencereden birinde araba saniyede en az 8 ila 11 derece farklı dönüyor. Vites değişimi olan pencerelerde de fark diğerlerinin yaklaşık iki katı. Yani çok kayan lastiklerde, el freninde ve vites geçişlerinde hala tam doğru olmayan bir şey var, ne olduğunu da henüz bilmiyorum. Ayrıca şimdiye kadar tek bir arabayı ölçtüm, o da arkadan itişli.

Sana "aynı orijinali gibi" demektense bu tabloyu göstermeyi tercih ederim.

## Böyle kalmasını sağlamak

Daha basit, ikinci bir güvenlik ağı daha var. Projenin içinde altı tane kayıtlı yarış duruyor. Her birinin yanında nasıl geçtiğini anlatan bir dosya var: bitiş sırası, tur zamanları, temaslar ve her arabanın beş saniyede bir nerede olduğu. Fizikte ya da yapay zekada bir şey değiştiğinde bu yarışlar yeniden koşturulup karşılaştırılıyor.

Bu bana sürüşün *doğru* olup olmadığını söyleyemez. Sadece bir şeyin *değiştiğini* söyler. Ama sormaya değer bir soru, çünkü sürüşle ilgisi olmaması gereken bir değişikliğin burada hiç görünmemesi lazım.

Nitro düzeltmesi altısını da değiştirdi. Bu sefer bilerek.

## Bundan ne öğrendim?

Bir gün böyle bir projeye daha başlarsam ölçümü en başta yapacağım. Her şey yerine oturmuş, ben de onay ararken değil; bana hala ne yapmam gerektiğini söyleyebilecekken.

Bunun için bir oyunu yeniden yapıyor olmana da gerek yok. Projende mutlaka doğru olması gereken bir şey varsa, onu sayıya dökmenin bir yolunu bul. Ve o sayıya güvenmeden önce, cevabını zaten bildiğin bir şeyi ölç.

[Bir sonraki bölümde]({{< relref "engstrom-part-4" >}}) fiziği rahat bırakıp aynı kodun nasıl Windows'ta, telefonda, PS5'te ve Switch 2'de çalıştığını konuşacağız. Sayıların geri kalanını merak edersen bu bölümün detayları [`fidelity.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/port/fidelity.md) belgesinde (İngilizce).
