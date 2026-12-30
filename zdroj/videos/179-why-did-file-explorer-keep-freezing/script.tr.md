<!-- S01 -->
Kasım 2026'da
Microsoft'un Windows 11 kullanıcılarına
iyi bir haberi vardı.
Dosya Gezgini, dediğine göre,
belirgin şekilde hızlanmıştı.

<!-- S02 -->
Şirket sonunda
neden sürekli donduğunu,
takıldığını ve
bitmeyen yükleme göstergeleri gösterdiğini bulmuştu.

<!-- S03 -->
Peki çözüm?
Ağa ya da diske erişim gerektirebilecek
işlerin büyük bir kısmı,
kullanıcı arayüzünü çalıştıran
iş parçacığından başka yere taşındı.

<!-- S04 -->
Bir dakika.
Bunları arayüz
iş parçacığında mı çalıştırıyorlardı?

<!-- S05 -->
Görünüşe göre, evet.
Bir dosyanın OneDrive'da
erişilebilir olup olmadığını kontrol etmek,
pencereyi çizen ve tıklamalarına yanıt veren
iş parçacığının ta kendisini bekletebiliyordu.

<!-- S06 -->
Grafik arayüzlü uygulamalar geliştiren
programcıların çoğu için
bu, öğrendikleri
ilk kurallardan biridir.

<!-- S07 -->
Peki dünyanın en büyük
yazılım şirketlerinden biri
bunu nasıl oluyor da 2026'da,
en çok kullanılan programlarından birinde düzeltiyor?
Ve çözüm neden
"başka bir iş parçacığı kullan, olsun bitsin" kadar basit değil?

<!-- S08 -->
Temelden başlayalım.
Grafik arayüzlü uygulamaların çoğunda
kullanıcı arayüzü için
tek bir ana iş parçacığı vardır.

<!-- S09 -->
Fare tıklamalarını,
klavye girişini ve pencere olaylarını o işler,
ekranda gördüklerinin
güncel kalmasını da o sağlar.

<!-- S10 -->
Bir klasöre tıklıyorsun.
Uygulama tıklamayı fark etmeli,
klasörü açmalı, içeriğini göstermeli
ve sonra ne yaparsan yap ona hazır olmalı.

<!-- S11 -->
Bunların hepsi arayüz iş parçacığından geçer.
Ve bir iş parçacığı
aynı anda yalnızca tek bir iş yapabilir.

<!-- S12 -->
Yavaş bir şeyi beklemeye başlarsa,
beklediği sürece
farene yanıt veremez.
Pencere hâlâ oradadır,
ama tepki vermeyi bırakır.

<!-- S13 -->
Tıklıyorsun.

<!-- S13b -->
Hiçbir şey olmuyor.

<!-- S13c -->
Yine tıklıyorsun.

<!-- S13d -->
Hâlâ hiçbir şey.

<!-- S14 -->
Yaklaşık beş saniye sonra
Windows
pencerenin yanıt vermediğine karar verir
ve bunu başlık çubuğuna yazar.

<!-- S15 -->
İşlemcin neredeyse boşta olabilir.
SSD'n gayet sağlam olabilir.
Fark etmez.
Seninle konuşan tek iş parçacığı
beklemekle meşgul.

<!-- S16 -->
İşte bu yüzden grafik arayüz geliştirmenin
ilk kurallarından biri şudur:
Arayüz iş parçacığını yavaş olabilecek
hiçbir şey için bekletme.

<!-- S17 -->
Yavaş bir disk. Bir ağ sürücüsü.
Uzak bir sunucu. Büyük bir hesaplama.
Bu tür işler başka yerde yapılmalı:
bir arka plan iş parçacığında
ya da eşzamansız bir çağrıyla.

<!-- S18 -->
İster C++ Builder ile başlamış ol,
ister Qt ya da bir Android uygulamasıyla,
bu kuralla erkenden karşılaşmışsındır.

<!-- S19 -->
Android bunu takip bile eder.
Bir uygulamanın ana iş parçacığı
yaklaşık beş saniye boyunca girdiye yanıt vermezse
sistem uygulamayı kapatmayı önerir.

<!-- S20 -->
Çünkü kullanıcılar
işin ne kadar önemli olduğunu umursamaz.
Bir tıklama hiçbir şey yapmıyorsa,
uygulama bozuk gibi gelir.

<!-- S21 -->
O zaman neden zaman alan tüm işleri
basitçe başka bir iş parçacığına taşıyıp
işi bitirmiyoruz?

<!-- S22 -->
Çünkü arka plan iş parçacığı
cevabı bulabilir,
ama öylece pencereye erişip
onu değiştiremez.
Sonucu arayüz iş parçacığına
geri iletmesi gerekir.

<!-- S23 -->
Ve cevap geldiğinde
artık gerekli olmayabilir.
Sen çoktan
başka bir klasöre geçmiş olabilirsin.
Program bunu fark etmeli
ve eski cevabı çöpe atmalı.

<!-- S24 -->
Bu arada arayüzün
bir şey göstermesi gerekir.
Bir yer tutucu. Dönen bir simge.
"Yükleniyor" yazan bir menü öğesi.

<!-- S25 -->
İşi başka bir iş parçacığına taşımak
işin kolay kısmıdır.
Zor olan,
cevabı henüz bilmediğin anı
hesaba katarak tasarlamaktır.

<!-- S26 -->
Bunu aklında tut,
çünkü Dosya Gezgini
tam da burada zorlandı.

<!-- S27 -->
Açıklamayı, Microsoft'un Windows çekirdeğinden
sorumlu kurumsal başkan yardımcısı
Ian LeGrow, Microsoft Ignite'ta
soruları yanıtlarken yaptı.

<!-- S28 -->
Örneklerden biri, Gezgin'in
durmadan sorduğu bir soruydu.
LeGrow'un sözleriyle:
"Ah, o OneDrive dosyası
erişilebilir mi, değil mi?
Ağ üzerinden kontrol edeyim."

<!-- S29 -->
Bunun ne demek olduğunu düşün.
Bir klasör açıyorsun.
İçindeki dosyaların bazıları
yalnızca bulutta var olabilir.

<!-- S30 -->
Bunu öğrenmek için ağa erişmek gerekebilir.
Ve bu kontrol arayüz iş parçacığında çalışıyorsa,
bütün pencere cevabı bekler.

<!-- S31 -->
LeGrow ayrıca disk kontrollerinden
ve depolamaya ya da ağa
erişmesi gerekebilecek
başka işlemlerden de söz etti.

<!-- S32 -->
Aynı şey
sağ tık menüsünde de oluyordu.
Bazı öğeleri
"yükleniyor, yükleniyor,
yükleniyor, yükleniyor" diyordu,
çünkü ağdan
bir şeyler getiriyorlardı.

<!-- S33 -->
Teknoloji sitesi Windows Latest'in
anlattığına göre,
o öğeler yüklendikçe
menü büyüyor
ve imlecin altında kayıyordu,
bu yüzden insanlar yanlış öğeye tıklıyordu.

<!-- S34 -->
Bu, az önceki zor kısım.
Menü,
içinde ne olacağını daha bilmeden açıldı,
sonra da öğeleri imlecin altında
yer değiştirdi.

<!-- S35 -->
Sadece yavaş değil.
Kullanması da tatsız.

<!-- S36 -->
LeGrow düzeltmeyi
kapsamlı bir temizlik olarak tanımladı.
Ağ erişimi ya da disk kontrolü
gerektirebilecek pek çok şey
ayrı iş parçacıklarına taşındı.

<!-- S37 -->
Microsoft bununla Gezgin'deki
donmaya yol açan şeylerin
yaklaşık %80'inden kurtulduğunu söylüyor.

<!-- S38 -->
Bu sayının ne anlama geldiğine dikkat et.
Gezgin'in %80 daha hızlı olduğu
anlamına gelmiyor.
Donmaların nedenlerinin
%80'inin
ortadan kalktığı anlamına geliyor.

<!-- S39 -->
Yani bazı donmalar hâlâ devam ediyor.
Ve şimdiye kadar Microsoft dışından kimse
bunun gerçekte ne kadar işe yaradığını
ölçmedi.

<!-- S40 -->
Yine de düzeltmenin ne olduğuna bak.
Yeni bir görüntüleme motoru değil.
Yeni bir dosya sistemi değil.
Yalnızca zaman alan işleri, pencereyi
çalışır tutan iş parçacığından uzaklaştırmak.

<!-- S41 -->
Peki o iş
oraya en başta nasıl girdi?
Tahmin etmemize gerek yok.
LeGrow bunu açıkça söyledi:

<!-- S42 -->
"Zamanla olan şuydu:
arayüz iş parçacığına,
orada olmaması gereken şeyler eklendi."

<!-- S43 -->
Zamanla.
Kimse oturup da
arayüzün ağı beklemesine
karar vermedi.

<!-- S43b -->
Bu kadar parası
ve deneyimi olan bir şirket,
yeni başlayanların erkenden öğrendiği
bir kuralı öylece unutmadı.
O kuraldan uzaklaştı,
her seferinde küçük bir eklemeyle.

<!-- S44 -->
Dosya Gezgini'nin onlarca yıllık bir geçmişi var.
O, sadece SSD'ndeki dosyaları
gösteren bir pencere değil.

<!-- S45 -->
Ağ konumları,
bulut depolama, önizlemeler,
dosya ayrıntıları ve sağ tık menüleriyle
ve Windows'un daha birçok parçasıyla uğraşıyor.

<!-- S46 -->
Bunların her biri
birileri tarafından, bir noktada eklendi
ve her ekleme
tek başına muhtemelen zararsız görünüyordu.

<!-- S47 -->
Bir kestirmeden gidilir.
Bir bağımlılık kalıcı hâle gelir.
Başta basit olan bir bileşen
sonunda birbiriyle ilgisiz
on şeyden sorumlu olur.

<!-- S48 -->
Bir bileşen başka birini çağırır.
O da başka bir bileşene sorar.
Ve zincirin bir yerinde
masum görünen bir çağrı
ağı bekler.

<!-- S49 -->
Her şey hâlâ
çoğu zaman çalışıyor,
bu yüzden kimse ona müdahale etme
riskini almak istemiyor.

<!-- S50 -->
Ve insanlar bunu fark etti.
2021'de, Windows 11 daha çıkmadan,
Microsoft'un kendi forumlarındaki bir test kullanıcısı
Gezgin'deki OneDrive klasörlerinin
açılmasının çok uzun sürdüğünü
ve bazen donduğunu yazdı.

<!-- S51 -->
Microsoft, Gezgin'in daha hızlı görünmesi için
gerçekten uğraştı.
2025'te Gezgin'i
sen daha açmadan
arka planda yüklemeyi test etmeye başladı.
Haziran 2026'da da
bir güncelleme açılışını hızlandırdı.

<!-- S52 -->
Bu, pencerenin daha erken açılmasını sağlar.
Ama bir dosyaya sağ tıkladığında
bir menü öğesi ağda
bir şey aramaya gidiyorsa
bunun faydası olmaz.

<!-- S53 -->
Bir uygulamayı
daha hızlıymış gibi göstermekle,
sürekli takılmasının
nedenini ortadan kaldırmak
arasında fark var.

<!-- S54 -->
Ve işte burada konu
iş parçacıklarından daha ilginç hâle geliyor.
Dosya Gezgini'nin OneDrive'dan
haberdar olmasında yanlış bir şey yok.

<!-- S55 -->
Bir dosyanın yanında küçük bir bulut simgesi
göstermek entegrasyondur.
Modern bir dosya yöneticisinden
beklediğin şey de budur.

<!-- S56 -->
Sorun,
OneDrive'ın cevap verip vermemesi
Gezgin'in sana cevap verip veremeyeceğini
belirlediğinde başlar.
Bu artık entegrasyon değil.
Bu bağımlılık.

<!-- S57 -->
Bir dosya yöneticisi
bir bulut hizmetiyle çalışabilir.
Ama sırf bir klasörü açmak
ya da bir menüyü göstermek için
o hizmete ihtiyaç duymamalı.

<!-- S58 -->
Buluta sor, elbette.
Ama onu bekleme.
Zaten bildiğini göster,
geri kalanını da
cevap geldiğinde doldur.

<!-- S59 -->
Ağ yavaşsa,
bulut simgesi
bir an sonra görünebilir.
Pencere ise gecikmemeli.

<!-- S60 -->
Yani asıl sorun,
Microsoft'un
Dosya Gezgini'ni nasıl hızlı yapacağını
bilmemesi değildi.

<!-- S61 -->
Microsoft Windows'u,
insanların Windows uygulamaları
geliştirmek için kullandığı araçları
ve onlara
arayüz iş parçacığını bloklamamalarını
söyleyen belgeleri üretiyor.

<!-- S62 -->
Sorun şuydu:
temel bir mühendislik kuralı,
yazılım geliştikçe
tutarlı biçimde uygulanmadı.

<!-- S63 -->
Hızlı tepki veren bir arayüz,
performans iyileştirmesi olarak
duyurulan bir şey olmamalı.
Her yeni özelliğin karşılaması gereken
bir gereklilik olmalı.

<!-- S64 -->
Bazen en iyi iyileştirme
yeni bir özellik eklemek değildir.
Bir asistan daha,
bir öneri paneli daha
ya da yeniden tasarlanmış bir menü daha değil.

<!-- S65 -->
Bazen mesele sadece,
biri bir klasöre tıkladığında
uygulamanın sonraki
üç saniyeyi
ağı bekleyerek geçirmemesini sağlamaktır.

<!-- S66 -->
Microsoft,
Gezgin'de bu işin büyük kısmını yaptığını söylüyor.
Bu doğru çıkarsa, iyi haber.
Herkese ulaştığında
nasıl hissettireceğini göreceğiz.

<!-- S67 -->
Ama buradan çıkarılacak ders
tek bir dosya yöneticisiyle sınırlı değil.
Yazılım, sırf her özellik çalıştığı için
kaliteli kalmaz.
Kurallar yüzüncü özelliğe de
ilk özelliğe olduğu kadar
uygulandığında kaliteli kalır.

<!-- S68 -->
O zaman sana bir sorum var.
Bilgisayarındaki hangi program
donmaması gerekirken hâlâ donuyor,
ve sence
neyi bekliyor?
Yorumlarda bana yaz.
