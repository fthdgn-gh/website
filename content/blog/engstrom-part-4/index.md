---
title: "Engstrom, Part IV: Windows'tan Switch 2'ye Tek Bir Kod Tabanı"
slug: engstrom-part-4
date: 2026-12-31T04:00:00+03:00
description: Üç küçük arayüz, çok küçük bir konsol ve bir liste dolusu sürpriz
summary: Aynı oyun bilgisayarda, telefonda, PS5'te ve Switch 2'de çalışıyor. Kodun yaklaşık %95'inin hangisinde olduğundan haberi yok. Asıl hikayeler ise geri kalanında.
tags:
  - engstrom
  - juiced
  - port
  - cross platform
  - sdl
  - homebrew
  - oyun geliştirme
---

{{< read-in >}}

[İlk bölümde]({{< relref "engstrom-part-1" >}}) Juiced'ı sahip olduğum her cihazda oynamak istediğimi söylemiştim. [İkinci]({{< relref "engstrom-part-2" >}}) ve [üçüncü]({{< relref "engstrom-part-3" >}}) bölümlerde oynadığımız şeyin gerçekten Juiced olduğundan emin olduk. Şimdi sıra işin absürt kısmında.

Engstrom; Windows, Linux ve macOS'te, Android telefonlarda, iPhone ve iPad'de, homebrew olarak da PS5, PS Vita ve Switch 2'de çalışıyor. İşlemcileri farklı, grafik API'ları farklı, hatta dosyanın ne olduğu konusundaki fikirleri bile farklı.

Oyunu sekiz kere yazmadım tabii ki. Peki ne kadarı farklı?

## Üç küçük kapı

Projedeki C++ kodu yaklaşık 121.000 satır. Grafikle, pencereyle, kontrol cihazlarıyla ve sesle konuşan kısımlar bunun 6.000 satırından az. Yani %5 civarı.

Arkasındaki kural basit: **oyun, platformu asla görmüyor.** Gördüğü sadece üç arayüz var.

- `gfx::Device` bir şeyler çiziyor. Al sana bir kaplama, al sana bir model, şu şekilde çiz.
- `platform::` pencereyi, kontrol cihazlarını, zamanı ve klasörleri veriyor.
- `audio::Output` oyunun zaten karıştırıp hazırladığı sesi çalıyor.

Bir arabanın nasıl kaydığına ya da bir rakibin nasıl paniklediğine karar veren kodun, bilgisayarda mı yoksa telefonda mı olduğundan haberi yok. İstese de soramıyor.

Dürüst olayım, tertemiz de değil. Ağ, thread'ler ve oyunun klasörünü bulmak da sistemi biraz tanımayı gerektiriyor, Android ise bir miktar Java istiyor. Ama her biri kendi sade arayüzünün arkasında, yani dağınıklık olduğu yerde kalıyor.

Kapıların arkasındaki ağır işin çoğunu [SDL3](https://www.libsdl.org/) yapıyor. Pencere, kontrol ve ses her yerde ondan, GPU API'ı da benim yerime Vulkan, Direct3D 12 ya da Metal ile konuşuyor. Bugün böyle bir işe başlayacaksan gözüm kapalı tavsiye ederim.

## Kararı en küçük olan versin

Burada düşmesi çok kolay bir hata var: her şeyi rahat rahat bilgisayarında tasarlıyorsun, sonra da küçük cihaza sığdırmaya çalışıyorsun.

Ben tersinden gittim. Oyunun tamamını çalıştıran en küçük hedef PS Vita: 2011'den kalma, 32-bit, 512 MB bellekli bir el konsolu. Bu yüzden grafik arayüzü sadece Vita'nın yapabildiklerini sunuyor, diğer herkes de bununla idare ediyor.

Kulağa kısıtlama gibi geliyor, öyle de, ama iyi bir kısıtlama. Arayüzün en küçük cihaza sığıyorsa diğerlerine bedavadan sığıyor. Aynı yerden çıkan birkaç kural daha var:

- **Dosyalar alan alan okunuyor.** Dosyayı yükleyip "bu bellek bloğu artık bir araba" demek çok cazip. Yazdığın makinede çalışıyor da, ta ki boyutların ve boşlukların farklı olduğu bir işlemciyle karşılaşana kadar.
- **Sonuç son ondalığa bağlı olamaz.** Farklı işlemciler ve derleyiciler sayıları azıcık farklı yuvarlıyor. Geçen bölümdeki kayıtlı yarışlar başka bir makinede zamanla birbirinden ayrılıyor, o yüzden orada birebir konumları değil, bitiş zamanlarını ve sırasını karşılaştırıyorum.
- **Küçük cihazlar çözünürlükten ve efektlerden kaybeder.** Arabadan, kurallardan ya da fizikten asla. Vita'daki yarış, aynı yarış.

## Uzun bir gece

Kapılar doğru yerdeyse yeni bir platforma geçmek çoğunlukla onu derleyebilmekten ibaret. Commit geçmişi bu konuda epey komik.

28 Kasım'da, saat 01:11'de macOS için bir commit var. Bir saat bile geçmeden, 02:09'da "PS5: build setup, first try" adında bir tane daha. 02:22'de konsoldan 2 GB bellek istemişim. 02:24'te bir commit daha var, çünkü konsol hayır demiş. 03:15'e gelindiğinde otomatik derlemesi bile hazırmış. Aynı günün akşamında da ilk Vita commit'leri başlıyor.

Switch 2 bir hafta sonra geldi, Android ve iOS da ondan sonra.

Tabii "açılıyor" ile "çalışıyor" çok farklı şeyler. Geri kalan %5'in alacağını tahsil etmeye geldiği yer de tam burası.

## 342. çizim

SDL'i güncelledikten sonra oyun Windows'ta yarışın ortasında çökmeye başladı.

Yeni sürüm artık Vulkan yerine Direct3D 12'yi tercih ediyormuş. Direct3D 12'de kullanacağın kaplamaları önce bir tabloya yazman gerekiyor ve SDL'in kaplama ayarları için tuttuğu tabloda 2.048 yer var. SDL oraya yazmadan önce tablonun dolu olup olmadığına bakıyordu.

Yarıştaki bir çizim tek seferde 6 kayıt yazıyor. 341 çizimden sonra 2.046 yer dolmuş oluyor. Tablo dolu mu? Hayır, 2 yer daha var. Böylece 342. çizim, 6 kaydını 2 yere yazmaya çalışıyor ve yarış orada bitiyor.

Doğru soru "dolu mu?" değil, "*buna* yetecek kadar yer var mı?" olmalıydı. Bunu da ancak tek bir karede yeterince çok şey çizince öğreniyorsun. Kendi derlememizde küçük bir yamayla düzelttim, bir yandan da Vulkan'ı yeniden adıyla istemeye başladım.

## Herkesin kendi kuralı var

Sürprizlerin çoğu hata değildi. Sadece cihazlar işleri kendi bildikleri gibi yapıyordu:

- **PS5** bir programa kendi adını söylemiyor. Oyunun yaptığı ilk iş, dosyalarını bulmak için kendi yoluna bakmaktı ve orada hiçbir şey yoktu.
- **Galaxy Z Flip7** telefonu katladığında oyunu baştan başlatıyordu. İki ekranının piksel yoğunluğu farklı ve Android'in buna varsayılan cevabı uygulamayı kapatıp yeniden açmak.
- **iPhone** bir oyunun kapanmasını pek beklemiyor. Dünya kurulduğundan beri her C++ programının yaptığı gibi programdan çıktığımda siyah bir ekranla baş başa kaldım. Artık kendini düzgünce kapatıyor.
- **Bazı GPU'lar oyunun kaplamalarını okuyamıyor.** Juiced bunların çoğunu bilgisayarın standart formatı olan DXT ile saklıyor. Desteklenmediği yerde yüklenirken açılıyorlar ve dört ila sekiz kat fazla bellek kaplıyorlar.

## Bir LAN oyununu bulamamanın üç yolu

En sevdiklerim LAN yarışlarıyla ilgili olanlar, çünkü hepsinde kod doğruydu ve yine de çalışmıyordu.

Ağda oyun bulmak teoride basit. Bir cihaz herkese "orada kimse var mı?" diye bağırıyor, oyunu kuran da cevap veriyor.

**Android**, uygulama özellikle istemediği sürece pil tasarrufu için bu bağırışları çöpe atıyor. Yani telefon bir oyuna katılabiliyordu, ama oyunu kuran kendisiyse onu kimse göremiyordu.

**PS5** bir programın istediği portu seçmesine izin vermiyor. Orijinal oyunun kullandığı port reddedildi, denediğim diğerlerinin neredeyse hepsi de öyle. Sonunda bir tane sabit port çalıştı, bir de konsolun kendi seçtikleri. O yüzden aramanın oralara da bakmayı öğrenmesi gerekti.

**Switch 2** en sinsisiydi. Bir şey gönderilmediğinde Wi-Fi'ı uykuya dalıyor ve uyurken neredeyse hiçbir şey duymuyor. Ölçtüm: 25 aramadan 1'i ulaşıyordu. Ama arada bir kendisi de bir şey gönderirse hepsi ulaşıyordu. Bu yüzden artık sen oyun kurup beklerken konsol, modemine saniyede yaklaşık yedi kere tek bir bayt gönderiyor. Tek amacı uyanık kalmak.

## Telefonun tuşu yok

Görüntüyü telefona getirmek işin kolay yarısıydı. Juiced klavye ya da oyun kolu için yapılmış, telefonda ise ikisi de yok.

Menülerde ekranın üstüne sahte bir oyun kolu çizmek istemedim. Doğrudan oyunun kendi menülerine dokunuyorsun. Oyun hangi satırı nereye çizdiğini zaten biliyor, yani parmağının altında hangisi olduğunu da söyleyebiliyor.

Yarışlarda telefonu direksiyon gibi çeviriyorsun, pedallar da başparmaklarının altında. Düzen yarış tipine göre değişiyor: Sprint'te en büyük tuş vites, çünkü Sprint'in olayı o. Show Off'ta ise burnout için gaza ve frene aynı anda basan bir tuş var.

Bunların hepsi bir klavye tuşuyla ya da bir tetikle aynı yere varıyor. Oyun sadece "direksiyon, %30 sola" görüyor, bunun eğilmiş bir telefondan geldiğini bilmiyor.

## Her şey test edilmedi

Bir değişikliği her gönderdiğimde bütün bu sürümler otomatik olarak derleniyor, yani birini bozduysam hemen öğreniyorum. Ama derlenen bir oyun çalışan bir oyun demek değil, benim de sadece iki elim var.

O yüzden dürüst olayım: Switch 2'de tam bir yarışın hızını henüz ölçmedim. LAN, iPhone'da denenmedi. PS5'te bir efekt ilk kez kullanıldığında görüntü takılabiliyor. Bunlar da belgelerde, çalışan şeylerin hemen yanında yazılı.

## Değdi mi?

2005 yapımı bir yarış oyununa sekiz platformda kimsenin ihtiyacı yok. Ama her yeni platform bir şey ortaya çıkardı: diğerlerinde saklanan bir hata ya da yaptığımın farkında olmadığım bir varsayım. Kod, hayır diyen o PS5 ve katlanan o telefon sayesinde daha iyi.

Ve yeni bir cihazda açıldığını görmek hala bütün bu işin en güzel yanı.

Yalnız bir cihazı es geçtim. Kararı en küçük olan versin dedim ama nasıl gittiğini anlatmadım. PS Vita'daki ilk yarış saniyede 3 ila 5 kareyle çalıştı. [Son bölümde]({{< relref "engstrom-part-5" >}}) gidip bunu düzelteceğiz.

Bu bölümün detayları [`architecture.md`](https://github.com/fthdgn-gh/Engstrom/blob/main/docs/port/architecture.md) belgesinde, her platformun da hemen yanında kendi sayfası var (İngilizce).
