<!-- S01 -->
Paragraf ini tentang menara gereja.
Siapa pembangunnya di Inggris abad pertengahan,
dan bagaimana caranya.

<!-- S02 -->
Para peneliti memberikan teks seperti ini
kepada sebuah model AI kecil
dan memintanya terus menulis.

<!-- S03 -->
Lalu mereka melatih model baru
dengan apa yang ditulis model pertama.
Lalu satu model lagi,
dengan apa yang ditulis model kedua.

<!-- S04 -->
Sembilan generasi kemudian,
saat diberi paragraf yang sama,
model itu menulis ini.

<!-- S05 -->
Terwelu berekor hitam.
Terwelu berekor putih.
Terwelu berekor biru.
Terwelu berekor merah.
Terwelu berekor ku...
dan di situ kutipannya berhenti, di tengah kata.

<!-- S06 -->
Sejujurnya, model pertama
juga tidak terlalu bagus.
Model itu mungil,
dan sudah keliru soal gereja-gereja itu
sejak awal.

<!-- S07 -->
Tapi bukan kesalahannya yang penting.
Yang penting adalah pergeserannya.
Setiap generasi belajar
dari generasi sebelumnya,
dan setiap kali,
ada sesuatu yang hilang.

<!-- S08 -->
Jadi, kenapa sebuah model melupakan
apa yang dulu ia ketahui?
Dan apa yang ia lupakan lebih dulu?

<!-- S09 -->
Model itu tidak mendadak gila dalam semalam.
Mula-mula, diam-diam ia melupakan
hal-hal yang langka.

<!-- S10 -->
Ahli statistik menyebut hal-hal langka
di tepi sebuah distribusi
sebagai “ekor”.
Mengingat semua terwelu tadi,
itu kebetulan.
Tapi kebetulan yang pas.

<!-- S11 -->
Untuk melihat seberapa cepat itu terjadi,
kami menjalankan simulasi sederhana
dari mekanisme yang sama.
Bukan eksperimen dari makalah itu.
Hanya gagasan di baliknya.

<!-- S12 -->
Ambil 10.000 kata.
Beberapa sering muncul,
sebagian besar jarang.
Tulis teks sepanjang 100.000 kata,
dan pakai setiap kata sesering
kemunculannya yang sebenarnya.

<!-- S13 -->
Lalu buat daftar kata baru
hanya dari teks itu,
dan tulis teks berikutnya dari daftar itu.

<!-- S14 -->
Setelah satu generasi saja,
14% kosakata
sudah hilang.
Setiap kata yang lenyap
adalah kata yang langka.

<!-- S15 -->
Dan kenapa tak ada yang akan sadar?
Dalam teks biasa, kata-kata yang hilang itu
jumlahnya hanya sekitar 2%
dari semua kata yang dipakai.

<!-- S16 -->
Dalam simulasi ini,
begitu sebuah kata hilang dari data,
kata itu tak bisa diteruskan lagi.
Generasi berikutnya tak pernah melihatnya,
jadi tak pernah mempelajarinya.

<!-- S17 -->
Itulah seluruh masalahnya
dalam satu kalimat.
Model hanya pernah melihat sampel,
dan sampel tak pernah menunjukkan gambaran utuh.

<!-- S18 -->
Ini cara paling jelas untuk melihatnya.
Bentuk paling terkenal dalam statistik:
kurva lonceng.
Sebagian besar nilai ada di tengah,
makin ke tepi makin sedikit.

<!-- S19 -->
Ambil 100 titik acak darinya.
Hitung kurva baru dari titik-titik itu.
Ambil 100 titik acak baru
dari kurva itu.
Lalu ulangi.

<!-- S20 -->
Setiap kali,
kurva barunya jadi
sedikit terlalu lebar,
atau sedikit terlalu sempit.
Murni kebetulan.
Mestinya semua itu akan impas.

<!-- S21 -->
Ternyata tidak.
Setelah 50 generasi,
dalam percobaan yang tipikal,
nilai-nilai yang jauh dari tengah
menjadi lebih dari 20 kali lebih langka
dibanding saat awal.

<!-- S22 -->
Setelah 100 generasi,
varians kurva itu
tinggal sedikit di atas sepertiga
dari nilai awalnya.

<!-- S23 -->
Nah, ini bagian yang aneh.

<!-- S24 -->
Kami menjalankan semuanya
10.000 kali.
Dan kalau kamu menghitung rata-rata variansnya
di semua percobaan itu,
hasilnya tetap persis di titik awal.

<!-- S25 -->
Itu bukan keanehan simulasi kami.
Untuk pengambilan sampel berulang semacam ini,
hal itu dijamin secara matematis.
Namun hampir setiap percobaan
sedang runtuh.

<!-- S26 -->
Percobaan demi percobaan,
kurvanya makin sempit.
Dan masing-masing bergeser ke tempat lain.
Yang satu berakhir di sini.
Yang lain, di sana.

<!-- S27 -->
Rata-ratanya tetap stabil
karena segelintir percobaan
melebar luar biasa,
dan mengimbangi
semua percobaan yang menyusut.

<!-- S28 -->
Setelah 1.000 generasi,
96 dari 100 percobaan
telah menyusut di bawah sepersepuluh
dari varians awalnya.

<!-- S29 -->
Untuk model sederhana ini,
para peneliti telah membuktikan
di mana ujungnya.
Dengan probabilitas satu,
variansnya menuju nol.
Setiap percobaan menjadi satu puncak yang sempit.
Hanya saja, puncaknya berbeda setiap kali.

<!-- S30 -->
Jadi rata-ratanya sebenarnya tidak berbohong.
Ia menggambarkan dunia
yang tak dicapai oleh satu percobaan pun.

<!-- S31 -->
Dan itulah sebabnya ini sulit sekali dikenali.
Setiap generasi terlihat
hampir persis seperti sebelumnya.
Setiap langkah sangat kecil,
dan kurvanya bisa melebar atau menyempit.

<!-- S32 -->
Tapi langkah-langkah itu tidak saling meniadakan.
Semuanya menumpuk.
Dan tepi-tepinya hilang lebih dulu.

<!-- S33 -->
Jadi, itulah mekanismenya.
Pertanyaan sebenarnya adalah
apakah siklus ini benar-benar terjadi.

<!-- S34 -->
Perusahaan AI melatih model mereka
dengan salinan web yang sangat besar.
Dan web makin dipenuhi
teks yang ditulis oleh AI.

<!-- S35 -->
Satu analisis menelaah 55.000
artikel berbahasa Inggris
dari salah satu arsip web publik itu.
Pada 2025, sekitar separuh artikel baru
sebagian besar ditulis oleh AI.

<!-- S36 -->
Tapi angkanya tidak naik lagi.
Selama sekitar setahun,
angkanya tetap di sekitar separuh.
Dan detektor AI kadang juga menandai
tulisan manusia,
jadi sikapi angka pastinya dengan hati-hati.

<!-- S37 -->
Mungkin kamu pernah mendengar angka yang lebih besar.
Hingga 90% dari semua yang ada di internet
bisa jadi dibuat oleh AI pada 2026.

<!-- S38 -->
Angka itu berasal dari laporan tahun 2022
oleh Europol, badan kepolisian Uni Eropa.
Sumber angka itu adalah sebuah catatan kaki
yang merujuk ke sebuah buku.

<!-- S39 -->
Dalam versi revisi tahun 2024,
kalimat itu sudah hilang.
Laporan itu hanya menyebutkan
bahwa babnya telah diperbarui.
Dan sekarang sudah 2026.

<!-- S40 -->
Ada satu hal lagi yang perlu kamu tahu.
Kami tak menemukan satu pun kasus terdokumentasi
tentang model AI komersial
yang memburuk karena teks AI
di web.

<!-- S41 -->
Dan eksperimen di awal
video ini berskala kecil.
Model mungil, dilatih ulang sembilan kali.
Keruntuhan total menjadi satu puncak
ditunjukkan pada model matematika yang lebih sederhana.

<!-- S42 -->
Jadi keruntuhan model memang benar-benar ada
sebagai mekanisme.
Apakah itu sedang terjadi
pada AI yang kamu pakai sekarang,
itu masih pertanyaan terbuka.

<!-- S43 -->
Jadi aturan yang paling jelas adalah:
jauhkan teks buatan AI dari pelatihan.
Hanya saja, beberapa perusahaan AI
justru melakukan sebaliknya.

<!-- S44 -->
Pada Desember 2024,
Microsoft merilis model bernama Phi-4.
40% teks
yang dipakai untuk melatihnya
ditulis oleh model AI lain.

<!-- S45 -->
Dengan sengaja.
Dan berhasil.
Dalam pengujian Microsoft, mengulang
teks buatan AI itu beberapa kali
hasilnya lebih baik daripada menambah teks baru
dari web.

<!-- S46 -->
Jadi AI bisa belajar dari AI.
Bukan itu masalahnya.

<!-- S47 -->
Bukan berarti 40%
adalah angka yang aman untuk semua.
Itu berhasil karena cara
teks itu dibuat.

<!-- S48 -->
Teks itu ditulis oleh model yang lebih kuat
daripada model yang sedang dilatih.
Teks itu disaring dan diperiksa.
Bahan dasarnya adalah teks tulisan manusia.
Dan data buatan manusia
tak pernah dikeluarkan dari data latih.

<!-- S49 -->
Bandingkan itu dengan siklus
dalam makalah di Nature.
Di sana, setiap generasi belajar
dari generasi sebelumnya.
Tidak ada yang diperiksa,
dan dalam versi paling kerasnya,
data aslinya dibuang.

<!-- S50 -->
Dan bagian terakhir itulah
yang ternyata paling penting.

<!-- S51 -->
Pada 2024, tim lain
menjalankan siklus itu lagi dengan satu perubahan.
Alih-alih mengganti data lama
dengan yang baru,
mereka menyimpan semuanya,
dan terus menambahkan data baru.

<!-- S52 -->
Saat datanya diganti,
kesalahannya terus membesar,
generasi demi generasi.
Saat datanya ditumpuk,
kesalahannya berhenti naik.
Dalam perhitungan mereka,
kesalahannya bahkan tak pernah bisa berlipat dua.

<!-- S53 -->
Simulasi kecil kami juga menunjukkan hal yang sama.
Cukup pertahankan 10 nilai baru
di setiap 100 nilai,
dan kurvanya masih belum runtuh
setelah 1.000 generasi.

<!-- S54 -->
Berapa banyak data buatan AI yang aman
masih diperdebatkan.
Sebagian peneliti bilang sebagian besarnya bisa aman,
asalkan disaring.
Satu makalah teoretis berpendapat
bahwa dalam kondisi tertentu,
bahkan 1% pun bisa merugikan.

<!-- S55 -->
Tapi dalam satu hal mereka sepakat.
Buang data asli buatan manusia,
dan tepi-tepinya akan lenyap.

<!-- S56 -->
Dan tepi-tepi itu bukan sekadar angka.
Penulis makalah di Nature menunjukkan
bahwa peristiwa langka sering kali justru
yang penting bagi kelompok terpinggirkan.

<!-- S57 -->
Teks buatan AI tidak akan hilang
dengan sendirinya.
Kalau teks buatan manusia mau dipertahankan,
seseorang harus menyimpannya,
dan mencatat dari mana asalnya.

<!-- S58 -->
Jadi kalau AI bisa belajar
dari ciptaannya sendiri,
bagaimana kita memastikan
kelak ia tidak akan melupakan
dunia yang menciptakannya?

<!-- S59 -->
Jadi, ini pertanyaan untukmu.
Haruskah data buatan AI
sampai menggantikan data buatan manusia
dalam pelatihan?
Dan kalau ya, menurutmu di mana batasnya?
Tulis di kolom komentar.
