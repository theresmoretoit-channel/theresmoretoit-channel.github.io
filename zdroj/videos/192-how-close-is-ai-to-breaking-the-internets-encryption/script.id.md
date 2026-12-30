<!-- S01 -->
Pada November 2026, sebuah rumor beredar di internet.
Salah satu lab AI besar, katanya,
diam-diam sudah membobol RSA,
salah satu gembok tertua
yang masih dipakai internet.

<!-- S02 -->
Elon Musk membalas:
“Aku sudah dengar ini dari beberapa orang.”
Seorang ilmuwan komputer terkenal menulis
bahwa ia “hampir sepenuhnya yakin”
lab-lab itu menyimpan temuan yang bakal menggemparkan
dunia kriptografi.

<!-- S03 -->
Lalu, pada 2 Desember,
Gedung Putih, NSA, dan CISA
mengeluarkan pernyataan bersama.
Menurut pernyataan itu, perusahaan AI Amerika
telah mengungkapkan temuan
yang berdampak pada sebagian kriptografi
yang saat ini digunakan.

<!-- S04 -->
Kriptografi yang mana?
Mereka tidak bilang.

<!-- S05 -->
Jadi, seberapa dekat AI
dengan kemampuan membobol enkripsi internet?
Mari mulai dari bagian
yang benar-benar bisa kita ukur.

<!-- S06 -->
Pada September 2026,
sebuah rekor publik pecah.
Seorang peneliti yang memakai Claude,
model AI buatan Anthropic,
di komputer milik Anthropic,
memfaktorkan bilangan RSA terbesar
yang pernah difaktorkan secara terbuka.

<!-- S08 -->
Untuk memahami arti rekor itu,
kita perlu tahu apa sebenarnya RSA itu.

<!-- S09 -->
Ambil dua bilangan prima
lalu kalikan keduanya.
Itu gampang.
Ponsel bisa melakukannya untuk bilangan raksasa
dalam sepersekian detik.

<!-- S10 -->
Sekarang lakukan sebaliknya.
Ini hasil kalinya.
Cari dua bilangan primanya.

<!-- S11 -->
Untuk 15, jawabannya 3 kali 5.
Untuk bilangan dengan 617 digit,
tak ada yang tahu cara cepatnya.

<!-- S11b -->
Kenapa harus bilangan prima?
Bilangan prima tidak bisa dipecah
menjadi perkalian bilangan-bilangan yang lebih kecil.
Jadi hasil kali dua bilangan prima besar
hanya bisa diurai dengan satu cara:
kembali menjadi dua bilangan itu juga.
Tak ada faktor kecil yang bisa ditemukan lebih dulu.

<!-- S11c -->
Dan kamu tidak bisa mencoba semuanya satu per satu.
Jumlah bilangan prima sebesar itu
kira-kira angka 1 diikuti 305 nol.
Itu jauh lebih banyak daripada jumlah atom
di seluruh alam semesta.

<!-- S12 -->
Itulah seluruh triknya.
Bilangan besarnya bersifat publik.
Dua bilangan primanya tetap rahasia.
Siapa pun yang tahu keduanya bisa tanda tangan atas namamu
dan membaca apa yang dikirim kepadamu.

<!-- S13 -->
Bilangan 617 digit seperti itu
disebut RSA-2048.
Kunci sebesar ini masih dipakai sehari-hari,
misalnya di banyak sertifikat
yang dipakai situs web untuk membuktikan identitasnya.

<!-- S14 -->
Jadi, cara paling langsung untuk membobol RSA
adalah memecah bilangan publik itu
kembali menjadi dua bilangan primanya.
Itulah inti dari rekor-rekor tadi.

<!-- S15 -->
Orang sudah mencobanya
selama hampir lima puluh tahun.
Dan ada papan skor yang terus diperbarui:
daftar bilangan yang dijadikan tantangan terbuka,
masing-masing lebih besar dari sebelumnya.

<!-- S16 -->
Pada Februari 2020,
sebuah tim berisi enam peneliti
memecah bilangan sepanjang 829 bit.
Beban komputasinya setara dengan
kerja satu inti prosesor
selama 2700 tahun,
dan beban itu dibagi ke banyak mesin.

<!-- S17 -->
Lalu, tidak ada apa-apa.
Selama enam tahun,
rekor itu bertahan.

<!-- S18 -->
Pada 3 September 2026,
rekor itu pecah.
Eric Lu,
bersama agen AI bernama Devin,
memecah bilangan sepanjang 862 bit.

<!-- S19 -->
Enam belas hari kemudian,
rekor itu pecah lagi.
Steve Weis, bersama Claude,
memecah bilangan sepanjang 896 bit.

<!-- S20 -->
Enam tahun tanpa apa-apa,
lalu dua rekor dalam enam belas hari,
keduanya dengan AI.

<!-- S21 -->
Kalau kamu cuma melihat itu,
sepertinya jelas ke mana arahnya.

<!-- S22 -->
Tapi lihat apa yang sebenarnya dilakukan AI.

<!-- S23 -->
Kedua rekor itu dicapai dengan metode yang sama:
saringan medan bilangan umum.
Itu cara terbaik yang diketahui siapa pun
untuk memecah bilangan besar,
dan sudah begitu sejak tahun 1990-an.

<!-- S24 -->
Tak satu pun AI menemukan metode baru.
Lu menulis bahwa pada dasarnya
tidak ada kemajuan algoritmik.
Weis menulis bahwa pekerjaan itu tidak
benar-benar memperbaiki metodenya sendiri.

<!-- S25 -->
Yang dilakukan AI adalah pekerjaan rekayasa.
AI menulis ulang perangkat lunaknya
agar berjalan di cip grafis
alih-alih di prosesor biasa.

<!-- S26 -->
Lalu AI menjalankan komputasinya
di sela-sela pekerjaan lain,
di mesin-mesin yang tanpa tugas ini
akan menganggur begitu saja.

<!-- S27 -->
Weis memakai hingga 2048 cip,
selama sekitar sepuluh hari.
Kalau dihitung dengan harga pasar,
biaya komputasi Lu sekitar 400 ribu dolar.

<!-- S28 -->
Itu kemajuan nyata.
Dalam kedua kasus, seorang peneliti dan AI
menyesuaikan perangkat lunak khusus
untuk perangkat keras baru,
dan memecahkan rekor yang sudah berumur enam tahun.

<!-- S29 -->
Tapi itu tetap metode lama yang sama,
hanya berjalan lebih cepat.
Dan lebih cepat pun akhirnya mentok.

<!-- S30 -->
Setiap bit tambahan
tidak menambah beban dengan jumlah yang sama.
Beban komputasinya naik jauh lebih cepat
daripada bilangannya.

<!-- S31 -->
Naik dari 896 bit ke 1024
membuat tugasnya kira-kira 30 kali lebih berat.
Lu memperkirakan bahwa memecah
bilangan 1024 bit saat ini
akan menelan biaya sekitar 30 juta dolar.

<!-- S32 -->
Dan naik dari 1024 ke 2048,
ukuran yang benar-benar melindungi web,
membuatnya kira-kira
satu miliar kali lebih berat lagi.

<!-- S33 -->
Satu miliar kali 30 juta dolar.
Itu ratusan kali lipat
seluruh ekonomi dunia.

<!-- S34 -->
Kedua peneliti mengatakannya terus terang.
Rekor mereka tidak membahayakan
kunci standar 2048 bit yang dipakai saat ini.

<!-- S35 -->
Jadi, menurut ukuran ini,
AI sama sekali belum dekat.

<!-- S36 -->
Tapi ada dua catatan penting.

<!-- S37 -->
Yang pertama adalah kunci-kunci lama.
Weis menulis bahwa komputasinya menunjukkan
kunci 1024 bit kini dalam jangkauan
banyak organisasi
yang punya cip grafis
sebanyak isi sebuah pusat data.

<!-- S38 -->
Kunci-kunci itu sudah dipensiunkan bertahun-tahun lalu.
Tapi pensiun tidak sama dengan hilang.
Sebagian perangkat dan sistem lama
masih memakainya,
dan tidak selalu bisa diperbarui.

<!-- S38b -->
Kalau kamu sendiri masih memakai kunci 1024 bit,
misalnya kunci login SSH lama,
sekarang saat yang tepat untuk menggantinya.

<!-- S39 -->
Pada November 2026,
Google DeepMind melaporkan
bahwa agen AI menemukan cara baru
untuk menyerang persis kunci jenis itu.

<!-- S40 -->
Yang satu menyasar cara RSA membuat tanda tangan,
tanpa memecah bilangannya sama sekali.
Di atas kertas, cara itu membuat pemalsuan tanda tangan
kira-kira 1600 kali lebih murah,
dalam satu kondisi tertentu.
Saat benar-benar dijalankan pada uji yang sudah dikenal,
cara itu membuat bebannya
sekitar tiga setengah kali lebih ringan.

<!-- S41 -->
Yang lain memang menyasar bilangannya.
Kalau kamu sudah memecah
banyak kunci sebesar ini,
memecah setiap kunci tambahan akan
sekitar 30 kali lebih murah.
Lagi-lagi, hanya di atas kertas.

<!-- S42 -->
Keduanya tidak menyentuh kunci 2048 bit.
Tapi perhatikan apa yang berubah.
Kali ini, AI tidak sekadar
menjalankan metode lama lebih cepat.
AI menemukan pendekatan matematis yang lebih baik.
Setidaknya di atas kertas.

<!-- S43 -->
Dan itulah catatan kedua.

<!-- S44 -->
Semua yang sudah kita ukur sejauh ini
mengandaikan metodenya tetap sama.
Hanya perangkat kerasnya yang membaik.

<!-- S45 -->
Belum pernah ada yang membuktikan
bahwa memecah bilangan besar itu sulit.
Kita hanya tahu bahwa belum ada
yang menemukan cara cepatnya.

<!-- S46 -->
Dan kita sudah pernah dikejutkan sebelumnya.

<!-- S47 -->
Pada 1977, tiga penemu RSA
membuat tantangan di Scientific American:
sebuah pesan yang dikunci dengan bilangan
sepanjang 129 digit.

<!-- S48 -->
Salah satu dari mereka, Ron Rivest,
memperkirakan bahwa memecah
bilangan kira-kira sebesar itu akan butuh waktu
40 kuadriliun tahun.

<!-- S49 -->
Tujuh belas tahun kemudian,
tantangan itu terpecahkan.

<!-- S50 -->
Pada 1994,
sekitar 600 sukarelawan bekerja sama.
Komputasinya sendiri butuh delapan bulan.
Pesan tersembunyinya berbunyi:
“Kata-kata ajaibnya adalah squeamish ossifrage.”

<!-- S51 -->
Komputer memang sudah makin cepat.
Tapi yang terutama berubah adalah metodenya.
Perkiraan itu bukan cuma meleset beberapa bit.
Perkiraan itu meleset
karena seseorang punya ide yang lebih baik.

<!-- S52 -->
Jadi “seberapa dekat”
tidak benar-benar bisa diukur dalam bit.
Metode yang lebih baik
bukan satu bit lebih dekat atau satu bit lebih jauh.
Metode itu entah ada,
entah tidak.

<!-- S53 -->
Dan di sinilah rumor tadi kembali.

<!-- S54 -->
Ilmuwan yang bilang
“hampir sepenuhnya yakin”
belakangan menambahkan bahwa hal-hal yang ia yakini
masih jauh dari cara cepat
untuk memfaktorkan bilangan besar.
Rumor, tulisnya,
tetaplah rumor, tetaplah rumor.

<!-- S55 -->
Tapi pada 5 Desember,
Anthropic dan OpenAI
mengeluarkan pernyataan bersama.

<!-- S56 -->
Para peneliti di kedua perusahaan,
yang bekerja terpisah,
telah menemukan kelemahan
“pada sebagian kriptografi
yang melindungi internet”,
saat menguji model
yang belum dirilis ke publik.

<!-- S56b -->
Mereka telah melaporkannya
kepada pemerintah AS.
Inilah temuan-temuan
di balik pernyataan 2 Desember.

<!-- S57 -->
Kelemahan itu, tulis mereka,
“ada pada matematika yang mendasarinya
dan selalu ada sejak dulu.”

<!-- S58 -->
Mereka bilang temuan itu
bukan ancaman langsung bagi publik,
dan tidak memengaruhi
standar pascakuantum yang baru,
yang “bergantung pada prinsip matematika lain
yang tidak memiliki kelemahan yang sama”.

<!-- S58b -->
Mereka tidak bilang
kriptografi mana yang terdampak.
Dan mereka tidak akan memublikasikan caranya.

<!-- S59 -->
Mereka mengatakan satu hal lagi.
Kedua perusahaan mempercepat
peralihan sistem mereka sendiri
ke kriptografi pascakuantum,
yang dirancang tahan terhadap komputer kuantum masa depan.
Semula dijadwalkan beberapa tahun lagi,
kini dimajukan ke paruh pertama 2027.

<!-- S59b -->
Lalu apa hubungannya dengan komputer kuantum?
Pada 1994, matematikawan bernama Peter Shor
menemukan cara cepat untuk memecah bilangan besar.
Tapi cara itu butuh komputer kuantum yang besar,
dan sampai kini komputer sebesar itu belum ada.

<!-- S59c -->
Kriptografi pascakuantum berarti gembok baru,
yang dibangun di atas matematika yang berbeda,
yang tak bisa dibobol cepat oleh metode apa pun yang dikenal,
di komputer jenis apa pun.

<!-- S60 -->
Semua itu tidak berarti RSA sudah jebol.
Itu hanya menunjukkan apa yang dilakukan kedua perusahaan itu
dengan sistem mereka sendiri.

<!-- S63 -->
Jadi, seberapa dekat AI
dengan kemampuan membobol enkripsi internet?

<!-- S64 -->
Dengan brute force,
jaraknya mustahil ditempuh.
Dengan ide baru,
tak ada yang tahu di luar lab.

<!-- S65 -->
Jadi pertanyaan sebenarnya bukan
seberapa sulit membobol gembok itu hari ini.
Melainkan seberapa cepat kita bisa mengganti gemboknya,
begitu seseorang menemukan idenya.

<!-- S66 -->
Jadi, ini pertanyaan untukmu.
Kalau sebuah lab menemukan cara
untuk membobol enkripsi yang dipakai semua orang,
haruskah lab itu memublikasikan metodenya,
atau merahasiakannya?
Tulis jawabanmu di kolom komentar.
