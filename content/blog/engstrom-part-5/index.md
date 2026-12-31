---
title: "Engstrom, Part V: Koca Bir Yarışı PS Vita'ya Sığdırmak"
slug: engstrom-part-5
date: 2026-12-31T05:00:00+03:00
description: Yarıştan tek bir araba bile eksiltmeden, saniyede 3 kareden 20'ye
summary: PS Vita'daki ilk yarış saniyede 3 ila 5 kareyle çalıştı. Bu yazı nasıl hızlandığını ve akla ilk gelen şüphelilerin neden masum çıktığını anlatıyor.
tags:
  - engstrom
  - juiced
  - ps vita
  - homebrew
  - performans
  - profiling
  - oyun geliştirme
---

{{< read-in >}}

[Geçen bölümde]({{< relref "engstrom-part-4" >}}) kararı en küçük cihazın verdiğini söylemiştim. Bu da o cihazın hikayesi.

PS Vita'nın, kibarca rica edersen 444 MHz'de çalışan bir işlemcisi var. Bir oyun dört çekirdeğinden üçünü kullanabiliyor. 512 MB belleğinin de yaklaşık 356 MB'ı bize kalıyor. Üzerinde çalıştırmak istediğim oyun ise 2005'te eli yüzü düzgün bir bilgisayar istiyordu.

28 Kasım akşamı ilk yarış çalıştı. Altı araba, koca bir pist, her şey yerli yerinde ve hepsi doğru çizilmiş.

Saniyede 3 ila 5 kareyle.

## Bir karenin bedeli

Saniyede 30 kare için her şeyin 33 milisaniyede bitmesi gerekiyor. Benimkiler 200 civarı sürüyordu.

Akla gelen ilk şüpheli fizik. Altı araba, her birinde bir lastik modeli ve süspansiyon, böyle bir işlemcide... Yaklaşık 9 milisaniye çıktı. Bedava değil, ama sorun da o değil.

Asıl sorun çok daha sıkıcıydı. Bir yarışta her karede yaklaşık 2.100 şey çiziliyor: bir yol parçası, bir bina, bir tekerlek, bir cam. İşlemcinin her biri için grafik çipine neyi nasıl çizeceğini söylemesi gerekiyor. Bu söyleme işi de 80 mikrosaniye civarı sürüyordu.

80 mikrosaniye hiçbir şey değil. 2.100 kere 80 mikrosaniye ise 170 milisaniye.

## Bile bile yanlış yola girmek

Buraya nasıl geldiğimi anlatmam lazım. Engstrom diğer her yerde SDL'in GPU API'ı üzerinden çiziyor, onun da altında Vulkan olması gerekiyor. Vita'da Vulkan yok, ama bunu sağlayan vkvita adında etkileyici bir proje var. Bu da elimdeki kodu Vita'da neredeyse olduğu gibi çalıştırabileceğim anlamına geliyordu.

Çalıştı da! Bir akşam sürdü ve o kadar erken bir aşamada bakabileceğim doğru bir görüntümün olmasını ona borçluyum. Ama her çizim, her biri kendi defterini tutan iki katmandan geçiyordu ve o 80 mikrosaniye de oraya gidiyordu.

Bir seçenek daha vardı: Vita'ya yapılan portların çoğunun kullandığı [vitaGL](https://github.com/Rinnegatamante/vitaGL). Ama bu, grafik kısmını sırf bu cihaz için yeniden yazmak demekti. Buna girişmeden önce emin olmak istedim ve bir yarışın çizdiği şekilde 2.000 şey çizmekten başka bir iş yapmayan minik bir program yazdım. vitaGL ile her biri 18 mikrosaniye sürdü.

Karar vermek için bu kadarı yetti. Geçen bölümdeki "üç küçük kapı" da karşılığını tam burada verdi, çünkü birini oyunun ruhu duymadan değiştirebildim.

## Shader'lar şişmandı

Testler sırasında bir şey daha fark ettim. Ekranda çok az şey varken bile bazılarını çizmek çok yavaştı.

Shader dediğimiz, her piksel için çalışan küçük bir program. Bilgisayarda her şeyi yapabilen büyük bir tane var: sis, saydamlık, birkaç hata ayıklama görünümü. Bir yüzeyin bunlardan bazılarına ihtiyacı yoksa o kısmı atlayıp geçiyor. Modern bir ekran kartı bunu fark etmiyor bile.

Vita ediyor. O yüzden ona her yüzey tipi için ayrı, içinde sadece o yüzeye gerekenlerin olduğu kendi shader'larını yazdık. 500 küçük yüzeyle yapılan bir testte bir kare şu kadar sürdü (17 ms, ekranın çıkabildiği en yüksek hız):

| Yüzey | Ortak shader | Vita'nın kendi shader'ı |
|---|---|---|
| Düz | 137 ms | 17 ms |
| Kaplamalı | 218 ms | 21 ms |
| Asfalt | 267 ms | 50 ms |

Bu arada Vita bu shader'ları konsolun üzerinde kendisi derliyor. Derleyicisi biraz kaprisli. Gayet geçerli bazı shader'larda tek söylediği "fatal internal error" oluyor. Sebeplerinden biri, bir değişkene `row` adını vermemmiş.

Kendine ait grafik kodu ve kendi shader'larıyla aynı yarış saniyede yaklaşık 10 kareye çıktı. İki üç kat hızlı, ama hala iyi değil.

## Kendine değil, makineye sor

Bu noktada elimde bir fikir listesi vardı. Hepsi kulağa mantıklı geliyordu ve üzerlerinde bir hafta harcayabilirdim. Onun yerine oyuna, yarış sırasında kendi üzerinde küçük deneyler yaptırdım, her 10 saniyede bir diğerine geçerek.

En iyisi şuydu: her şeyi her zamanki gibi çiz, ama her biri sadece tek bir piksele dokunsun. İşlemci bütün işini yapıyor, grafik çipi ise neredeyse hiçbir şey yapmıyor. Darboğaz grafik çipi olsaydı oyunun bir anda hızlanması gerekirdi.

Hiçbir şey değişmedi.

Yani artık bizi yavaşlatan grafik çipi değildi ve pikselleri ucuzlatmak için harcayacağım her saat boşa gidecekti. Sınır, işlemciydi ve onun kaç kere "şunu çiz" dediğiydi. Ondan sonra geriye sadece iki soru kaldı: bunu daha hızlı söyleyebilir miyim, ve daha az söyleyebilir miyim?

## Daha hızlı söylemek

Bu kısım bir sürü ufak şeyden oluşuyor. Zaten ayarlı olanı yeniden ayarlama. Değişmemiş bir değeri tekrar gönderme.

En sevdiğim, bu sonuncusunun kontrolü. Değerlerin değişip değişmediğini anlamak için iki bellek bloğunu `memcmp` ile karşılaştırıyordum. Bu, olabildiğince hızlı olmasını bekleyeceğin standart bir fonksiyon. Vita'daki standart kütüphanede ise baytları teker teker karşılaştırıyor. Onları sayı olarak, yani dörder bayt karşılaştırmak daha hızlı çıktı.

Bunların hepsi birlikte, her çizimde bana düşen payı 13 mikrosaniyeden 9,5'e, yarışı da saniyede 15 ila 23 kareye getirdi.

Çizimle hiç ilgisi olmayan şeyler de vardı. Bir menü her karede arka plan videosunu arıyordu, video yoksa da bütün hafıza kartını baştan tarıyordu. Bir başkası aynı logoyu tekrar tekrar arıyordu. Bilgisayarda bunu asla göremezsin, disk çok hızlı. Bütün platformlar için geçerli olan bir kural da böyle doğdu: bir karenin içinde dosyaya erişmek yok, asla.

## Daha az söylemek

O çizimlerin yaklaşık üçte biri asıl görüntü için bile değildi. Arabanın üzerindeki yansımalar içindi. Boyanın parlaması için oyun etrafı altı yöne doğru tekrar tekrar çiziyor. Vita'da ise artık her karede tek bir yönü çiziyor ve sırayla dönüyor. Yansıma birkaç kare geriden geliyor, fark edebilirsen aşk olsun.

Bir de yağmur vardı. Islak zemindeki bir yarış saniyede 8-9 kareyle çalışıyordu ve sürenin yaklaşık üçte biri tekerleklerden sıçrayan suya gidiyordu. Orijinal oyunda tam da bunun için, 2005'in zayıf bilgisayarları düşünülerek konmuş bir detay ayarı var. Vita'da onu kıstım. Her şeyi grafik çipini beklemek zorunda bırakan bir parlaklık ölçümünü de düzeltince yarış iki kat hızlandı. Geliştiriciler 21 yıl önce aynı yoldan geçmiş bile.

En büyüğü ise pistti. Bir pistin on parçası aynı malzemeyi kullanıyorsa onları tek tek çizmenin bir anlamı yok. Yüklerken bir kere birbirine yapıştırıp hepsini tek seferde çizebiliyorsun. Bilgisayarda pistin çizim sayısı 360-660 arasından 170-290 arasına indi. Üstelik bu Vita'ya özel bir numara da değil, artık bütün platformlar böyle çiziyor.

## Nereye vardı?

| Yarış | Önce | Sonra |
|---|---|---|
| Kuru, 6 araba | 3-5 fps | 15-23 fps |
| Islak, 4 araba | 8-9 fps | 20-23 fps |
| İlk kariyer yarışı, kuru, 2 araba | | 29-31 fps |

Bunlar farklı yarışlar, o yüzden tabloyu yukarıdan aşağıya okuma. Mesela kuru olan en son pistler birbirine yapıştırılmadan önce ölçüldü, yani şimdi biraz daha iyi olmalı. Sadece yeniden ölçmedim.

Henüz 30 değil, en azından önemli olan yerde değil. Ama oynanıyor ve oyunun tamamı orada: kariyer, videolar, müzikler, aynı sayıda araba ve saniyede 60 kere çalışan aynı fizik. Yarıştan hiçbir şey çıkarılmadı. Vazgeçtiğimiz şey biraz su, boyadaki bir parça ışıltı ve yansımanın biraz tazeliği.

Kusursuz da değil. Pistlerden birinde uzaktaki bazı tepeler siyah ve parçaları eksik çiziliyordu, sadece Vita'da. O da hala listede, diğer her şey gibi yazılı duruyor.

## Bundan ne öğrendim?

**İlk şüpheliler masumdu.** Sorun fizik değildi, shader'lar düzeldikten sonra pikseller de değildi. Deneyler ucuzdu, tahmin yürütmek ise pahalıya patlayacaktı.

**İlk sürümün doğru sürüm olması gerekmiyordu.** vkvita yolu hız açısından çıkmaz sokaktı ama bana karşılaştırabileceğim doğru bir görüntü verdi. Yenisi bir şeyi yanlış çizdiğinde doğrusunun neye benzediğini biliyordum.

**Yavaş cihaz diğerlerini de iyileştiriyor.** Birbirine yapıştırılan pistler, her karede okunmayan dosyalar... Artık hepsi bütün platformlarda var ve bilgisayarda olsam bunları aramak aklıma bile gelmezdi.

## Yolun sonu

Beş bölüm böylece bitti. İçinde isim olmayan bir arşiv açtık, bir metin dosyasını arabaya çevirdik, orijinaliyle santimetre santimetre tartıştık, sekiz platforma gittik ve hepsini 2011'den kalma bir el konsoluna sığdırdık.

Bütün projeyi tek cümleye sığdırmam gerekse şu olurdu: bildiğini yaz, ölçebildiğini ölç, geri kalanı konusunda da dürüst ol.

Bunların hiçbirini tek başıma yapmadım. Araçları ve modlarıyla Juiced'ı bunca yıl yaşatanlara, SDL, VitaSDK, vitaGL, vkvita ve bütün o açık homebrew araçlarının arkasındakilere, ve hala bu kadar zahmete değen bir oyun yaptığı için Juice Games'e teşekkürler.

Bir köşede Juiced kopyan duruyorsa [Engstrom burada](https://github.com/fthdgn-gh/Engstrom). Git ve bir iki pink slip kaybet.
