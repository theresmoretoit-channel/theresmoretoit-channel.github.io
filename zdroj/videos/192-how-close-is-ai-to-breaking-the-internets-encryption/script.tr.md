<!-- S01 -->
Kasım 2026'da internette bir söylenti yayıldı.
Söylentiye göre büyük yapay zekâ laboratuvarlarından biri
RSA'yı sessizce kırmıştı.
Yani internetin hâlâ kullandığı
en eski kilitlerden birini.

<!-- S02 -->
Elon Musk yanıt verdi:
“Bunu birkaç kişiden duydum.”
Tanınmış bir bilgisayar bilimci de
“neredeyse emin” olduğunu yazdı:
laboratuvarlar elinde bomba gibi bulgular tutuyordu,
hem de kriptografi için.

<!-- S03 -->
Sonra, 2 Aralık'ta
Beyaz Saray, NSA ve CISA
ortak bir açıklama yaptı.
Açıklamaya göre Amerikan yapay zekâ şirketleri
bazı keşifler bildirmişti;
bu keşifler, şu anda kullanılan
kriptografinin bir kısmını etkiliyordu.

<!-- S04 -->
Hangi kriptografiyi?
Söylemediler.

<!-- S05 -->
Peki yapay zekâ, internetin şifrelemesini
kırmaya ne kadar yakın?
Önce gerçekten ölçebildiğimiz
kısımdan başlayalım.

<!-- S06 -->
Eylül 2026'da
herkese açık bir rekor kırıldı.
Bir araştırmacı, Claude'u kullanarak,
yani Anthropic'in yapay zekâ modelini,
Anthropic'in bilgisayarlarında,
şimdiye kadar herkesin önünde kırılmış
en büyük RSA sayısını kırdı.

<!-- S08 -->
Bu rekorun ne anlama geldiğini görmek için
RSA'nın aslında ne olduğuna bakmamız gerek.

<!-- S09 -->
İki asal sayı al
ve onları birbiriyle çarp.
Bu kolay.
Bir telefon bunu devasa sayılarla bile
saniyenin küçük bir kesrinde yapar.

<!-- S10 -->
Şimdi tersini yap.
İşte çarpım.
İki asal sayıyı bul.

<!-- S11 -->
15 için cevap 3 çarpı 5.
617 basamaklı bir sayı içinse
bunu hızlıca yapmanın yolunu kimse bilmiyor.

<!-- S11b -->
Neden asal sayı olmak zorunda?
Bir asal sayı, daha küçük sayıların
çarpımı olarak yazılamaz.
Yani iki büyük asalın çarpımı
yalnızca tek bir şekilde ayrışır:
yine o iki asala.
Önce bulunabilecek küçük bir çarpan yok.

<!-- S11c -->
Hepsini tek tek deneyemezsin de.
O büyüklükteki asal sayıların sayısı
kabaca 1'in ardından 305 sıfır gelen bir sayı.
Bu, tüm evrendeki atomların
sayısından çok daha fazla.

<!-- S12 -->
Bütün numara bu.
Büyük sayı herkese açık.
İki asal sayı gizli kalıyor.
Onları bilen, senin adına imza atabilir
ve sana gönderilenleri okuyabilir.

<!-- S13 -->
617 basamaklı böyle bir sayıya
RSA-2048 denir.
Bu boyuttaki anahtarlar hâlâ her gün kullanılıyor,
örneğin pek çok sertifikada;
web siteleri bunlarla kim olduklarını kanıtlıyor.

<!-- S14 -->
Yani RSA'yı kırmanın en doğrudan yolu
o herkese açık sayıyı
yeniden iki asal çarpanına ayırmak.
Rekorlar da tam olarak bununla ilgili.

<!-- S15 -->
İnsanlar bunu
neredeyse elli yıldır deniyor.
Ve sürekli güncellenen bir skor tablosu var:
herkese açık meydan okuma sayılarından bir liste,
her biri bir öncekinden daha büyük.

<!-- S16 -->
Şubat 2020'de
altı araştırmacıdan oluşan bir ekip
829 bitlik bir sayıyı çarpanlarına ayırdı.
Bu, kabaca
tek bir bilgisayar çekirdeğinin
2700 yıl çalışmasına denk bir hesaplamaydı
ve birçok makineye dağıtılmıştı.

<!-- S17 -->
Sonra hiçbir şey.
Altı yıl boyunca
o rekor bozulmadı.

<!-- S18 -->
3 Eylül 2026'da
rekor kırıldı.
Eric Lu,
Devin adlı bir yapay zekâ ajanıyla çalışarak,
862 bitlik bir sayıyı çarpanlarına ayırdı.

<!-- S19 -->
On altı gün sonra
rekor yine kırıldı.
Steve Weis, Claude ile çalışarak,
896 bitlik bir sayıyı çarpanlarına ayırdı.

<!-- S20 -->
Altı yıl boyunca hiçbir şey,
sonra on altı günde iki rekor,
ikisi de yapay zekâyla.

<!-- S21 -->
Sadece buna bakarsan,
işin nereye gittiği apaçık görünüyor.

<!-- S22 -->
Ama yapay zekânın gerçekte ne yaptığına bak.

<!-- S23 -->
İki rekor da aynı yöntemi kullandı:
genel sayı cismi eleği.
Büyük bir sayıyı çarpanlarına ayırmanın
bilinen en iyi yolu bu,
ve 1990'lardan beri de öyle.

<!-- S24 -->
İki yapay zekâ da yeni bir yöntem bulmadı.
Lu'nun yazdığına göre
esasen hiçbir algoritmik ilerleme yoktu.
Weis'e göre ise bu çalışma
yöntemin kendisini kayda değer ölçüde iyileştirmedi.

<!-- S25 -->
Yapay zekânın yaptığı mühendislikti.
Yazılımı yeniden yazdı,
grafik çiplerinde çalışsın diye,
sıradan işlemcilerin yerine.

<!-- S26 -->
Sonra hesaplamayı
başka işlerin arasındaki boşluklarda çalıştırdı,
yani aksi hâlde
boşta bekleyecek makinelerde.

<!-- S27 -->
Weis 2048'e kadar çip kullandı,
yaklaşık on gün boyunca.
Lu'nun hesaplaması, piyasa fiyatlarıyla,
yaklaşık 400 bin dolara mal olurdu.

<!-- S28 -->
Bu gerçek bir ilerleme.
İki durumda da bir araştırmacı ve bir yapay zekâ
uzmanlık gerektiren bir yazılımı
yeni donanıma uyarladı
ve altı yıllık bir rekoru kırdı.

<!-- S29 -->
Ama bu, aynı eski yöntem,
sadece daha hızlı çalışıyor.
Ve hız bir duvara çarpıyor.

<!-- S30 -->
Her ek bit
sabit bir miktar iş eklemiyor.
İş, sayının kendisinden
çok daha hızlı büyüyor.

<!-- S31 -->
896 bitten 1024 bite çıkmak
işi kabaca 30 kat zorlaştırıyor.
Lu'nun tahminine göre
1024 bitlik bir sayıyı bugün ayırmak
yaklaşık 30 milyon dolara mal olurdu.

<!-- S32 -->
1024'ten 2048'e çıkmak ise,
yani web'i gerçekten koruyan boyuta,
işi kabaca
bir milyar kat daha zorlaştırıyor.

<!-- S33 -->
Bir milyar çarpı 30 milyon dolar.
Bu, tüm dünya ekonomisinin
yüzlerce katı.

<!-- S34 -->
İki araştırmacı da bunu açıkça söyledi.
Rekorları,
bugünün standart 2048 bitlik anahtarlarını tehlikeye atmıyor.

<!-- S35 -->
Yani bu ölçüye göre
yapay zekâ hiç de yakın değil.

<!-- S36 -->
Ama işin iki “aması” var.

<!-- S37 -->
Birincisi eski anahtarlar.
Weis, hesaplamasının şunu gösterdiğini yazdı:
1024 bitlik anahtarlar artık
pek çok kuruluşun ulaşabileceği yerde,
veri merkezi büyüklüğünde
grafik çipi filosu olan kuruluşların.

<!-- S38 -->
Bu anahtarlar yıllar önce emekliye ayrıldı.
Ama emekli olmak, yok olmak demek değil.
Bazı eski cihazlar ve sistemler
onları hâlâ kullanıyor
ve her zaman güncellenemiyorlar.

<!-- S38b -->
Sen de hâlâ 1024 bitlik bir anahtar kullanıyorsan,
mesela eski bir SSH giriş anahtarı,
şimdi onu değiştirmenin tam zamanı.

<!-- S39 -->
Kasım 2026'da
Google DeepMind'ın bildirdiğine göre
yapay zekâ ajanları yeni yollar bulmuştu:
tam da bu anahtarlara saldırmanın.

<!-- S40 -->
Biri RSA'nın imza atma şeklini hedef aldı,
sayıyı hiç çarpanlarına ayırmadan.
Kâğıt üzerinde imza sahteciliğini
kabaca 1600 kat ucuzlattı,
belirli bir senaryoda.
Bilinen bir testte gerçekten çalıştırılınca ise
gereken işi
yaklaşık üç buçuk kat azalttı.

<!-- S41 -->
Diğeri ise gerçekten sayıların peşine düştü.
Zaten bu boyutta
çok sayıda anahtarı ayırıyorsan,
her ek anahtar
yaklaşık 30 kat daha ucuza gelirdi.
Yine, sadece kâğıt üzerinde.

<!-- S42 -->
İkisi de 2048 bitlik anahtarlara dokunmuyor.
Ama neyin değiştiğine dikkat et.
Bu sefer yapay zekâ sadece
eski bir yöntemi daha hızlı çalıştırmadı.
Daha iyi bir matematik buldu.
En azından kâğıt üzerinde.

<!-- S43 -->
Ve işte ikinci “ama” bu.

<!-- S44 -->
Şimdiye kadar ölçtüğümüz her şey
yöntemin aynı kaldığını varsayıyor.
Yalnızca donanım gelişiyor.

<!-- S45 -->
Büyük sayıları ayırmanın zor olduğunu
bugüne kadar kimse kanıtlamadı.
Sadece kimsenin
henüz hızlı bir yol bulmadığını biliyoruz.

<!-- S46 -->
Ve daha önce de şaşırdık.

<!-- S47 -->
1977'de RSA'nın üç mucidi
Scientific American'da bir meydan okuma başlattı:
129 basamaklı bir sayıyla
kilitlenmiş bir mesaj.

<!-- S48 -->
İçlerinden biri, Ron Rivest,
şöyle bir tahminde bulundu:
yaklaşık bu büyüklükte bir sayıyı ayırmak
40 katrilyon yıl sürerdi.

<!-- S49 -->
On yedi yıl sonra
bu başarıldı.

<!-- S50 -->
1994'te
yaklaşık 600 gönüllü birlikte çalıştı.
Hesaplamanın kendisi sekiz ay sürdü.
Gizli mesaj şöyleydi:
“Sihirli sözcükler squeamish ossifrage.”

<!-- S51 -->
Bilgisayarlar hızlanmıştı, evet.
Ama asıl değişen yöntemdi.
Tahmin birkaç bitle şaşmadı.
Şaştı,
çünkü biri daha iyi bir fikir buldu.

<!-- S52 -->
Yani “ne kadar yakın” sorusu
aslında bitlerle ölçülemez.
Daha iyi bir yöntem
biraz daha yakın ya da biraz daha uzak olmaz.
Ya vardır,
ya da yoktur.

<!-- S53 -->
Ve söylenti işte burada geri dönüyor.

<!-- S54 -->
“Neredeyse emin” olduğunu
söyleyen bilim insanı,
sonradan şunu ekledi: emin olduğu kısımlar
büyük sayıları hızla çarpanlarına ayıracak
bir yöntemin çok gerisinde kalıyordu.
Söylenti, diye yazdı,
söylentidir, söylentidir.

<!-- S55 -->
Ama 5 Aralık'ta
Anthropic ve OpenAI
ortak bir açıklama yaptı.

<!-- S56 -->
İki şirketteki araştırmacılar,
birbirinden bağımsız çalışarak,
zayıflıklar bulmuştu:
“internetin güvenliğini sağlayan
kriptografinin bir kısmında”,
henüz kamuya açık olmayan
modelleri test ederken.

<!-- S56b -->
Bunları
ABD hükümetine bildirmişlerdi.
2 Aralık'taki açıklamanın arkasında
bu keşifler vardı.

<!-- S57 -->
Yazdıklarına göre bu zayıflıklar
“temeldeki matematikte bulunuyor
ve başından beri vardı.”

<!-- S58 -->
Söylediklerine göre bulgular
kamu için acil bir tehdit değil
ve şunları etkilemiyor:
yeni kuantum sonrası standartlar.
Bunlar “farklı matematik ilkelerine dayanıyor
ve aynı zayıflıkları taşımıyor.”

<!-- S58b -->
Söylemedikleri şu:
hangi kriptografinin etkilendiği.
Ve bunu nasıl yaptıklarını yayımlamayacaklar.

<!-- S59 -->
Bir şey daha söylediler.
İki şirket de öne çekiyor:
kendi sistemlerinin
kuantum sonrası kriptografiye geçişini,
yani gelecekteki kuantum bilgisayarlara dayanacak şifrelemeye,
birkaç yıl sonrasından
2027'nin ilk yarısına.

<!-- S59b -->
Peki kuantum bilgisayarlar işin neresinde?
1994'te Peter Shor adlı bir matematikçi
büyük sayıları hızla ayırmanın bir yolunu buldu.
Ama bunun için büyük bir kuantum bilgisayar gerekiyor
ve henüz kimse yeterince büyüğünü yapamadı.

<!-- S59c -->
Kuantum sonrası kriptografi, yeni kilitler demek:
farklı bir matematiğe dayanan,
bilinen hiçbir yöntemin hızla açamadığı kilitler,
hangi tür bilgisayarda olursa olsun.

<!-- S60 -->
Bunların hiçbiri RSA'nın kırıldığını söylemiyor.
Sadece iki şirketin
kendi sistemleriyle ne yaptığını gösteriyor.

<!-- S63 -->
Peki yapay zekâ, internetin şifrelemesini
kırmaya ne kadar yakın?

<!-- S64 -->
Kaba kuvvetle:
akıl almayacak kadar uzak.
Yeni bir fikirle:
laboratuvarların dışında kimse bilmiyor.

<!-- S65 -->
Yani asıl soru,
kilidi bugün açmanın ne kadar zor olduğu değil.
Asıl soru, kilitleri ne kadar hızlı değiştirebileceğimiz,
biri o fikri bulduğu anda.

<!-- S66 -->
O zaman sana bir soru.
Bir laboratuvar, herkesin kullandığı
şifrelemeyi kırmanın yolunu bulsa,
yöntemi yayımlamalı mı,
yoksa gizli mi tutmalı?
Yorumlarda bana yaz.
