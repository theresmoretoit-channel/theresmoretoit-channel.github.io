<!-- S01 -->
Pada November 2026,
Microsoft punya kabar baik
untuk pengguna Windows 11.
File Explorer, katanya,
sudah jauh lebih cepat.

<!-- S02 -->
Perusahaan itu akhirnya tahu
kenapa File Explorer terus macet,
tersendat, dan menampilkan
indikator loading yang tak ada habisnya.

<!-- S03 -->
Lalu perbaikannya?
Banyak proses yang mungkin butuh
jaringan atau disk
dipindahkan dari thread
yang menjalankan antarmuka pengguna.

<!-- S04 -->
Tunggu.
Mereka menjalankan itu
di thread antarmuka pengguna?

<!-- S05 -->
Rupanya, ya.
Mengecek apakah sebuah file tersedia
di OneDrive bisa menahan
thread yang justru menggambar jendela
dan merespons klikmu.

<!-- S06 -->
Bagi sebagian besar programmer yang membuat
aplikasi berantarmuka grafis,
ini salah satu aturan pertama
yang mereka pelajari.

<!-- S07 -->
Jadi bagaimana salah satu perusahaan
perangkat lunak terbesar di dunia
baru memperbaikinya pada 2026,
di salah satu programnya yang paling banyak dipakai?
Dan kenapa perbaikannya tidak sesederhana
"pakai saja thread lain"?

<!-- S08 -->
Kita mulai dari dasarnya.
Sebagian besar aplikasi berantarmuka grafis
punya satu thread utama
untuk antarmuka pengguna.

<!-- S09 -->
Thread itu menangani klik mouse,
input keyboard, dan event jendela,
dan memastikan apa yang kamu lihat
di layar selalu diperbarui.

<!-- S10 -->
Kamu mengklik sebuah folder.
Aplikasinya harus mendeteksi klik itu,
membuka folder, menampilkan isinya,
dan tetap siap untuk apa pun yang kamu lakukan berikutnya.

<!-- S11 -->
Semua itu lewat thread UI.
Dan satu thread hanya bisa mengerjakan
satu hal dalam satu waktu.

<!-- S12 -->
Kalau thread itu mulai menunggu sesuatu yang lambat,
ia tidak bisa merespons mouse-mu
selama menunggu.
Jendelanya masih ada,
tapi berhenti bereaksi.

<!-- S13 -->
Kamu klik.

<!-- S13b -->
Tidak terjadi apa-apa.

<!-- S13c -->
Kamu klik lagi.

<!-- S13d -->
Tetap tidak ada apa-apa.

<!-- S14 -->
Setelah sekitar lima detik,
Windows memutuskan
bahwa jendela itu tidak merespons,
dan menampilkan keterangan itu di bilah judul.

<!-- S15 -->
Prosesormu mungkin hampir menganggur.
SSD-mu mungkin baik-baik saja.
Itu tidak penting.
Satu-satunya thread yang berbicara denganmu
sedang sibuk menunggu.

<!-- S16 -->
Itulah sebabnya salah satu aturan pertama
dalam membangun antarmuka grafis adalah:
jangan pernah membuat thread UI menunggu
apa pun yang mungkin lambat.

<!-- S17 -->
Disk yang lambat. Drive jaringan.
Server jarak jauh. Perhitungan berat.
Pekerjaan seperti itu harus ditangani di tempat lain,
di thread latar belakang,
atau lewat panggilan asinkron.

<!-- S18 -->
Entah kamu mulai dengan C++ Builder,
Qt, atau aplikasi Android,
kamu pasti sudah mengenal aturan ini sejak awal.

<!-- S19 -->
Android bahkan mengawasinya.
Kalau thread utama sebuah aplikasi tidak merespons
input selama sekitar lima detik,
sistem menawarkan untuk menutup aplikasinya.

<!-- S20 -->
Karena pengguna tidak peduli
seberapa penting pekerjaan itu.
Kalau sudah diklik tapi tidak terjadi apa-apa,
aplikasinya terasa rusak.

<!-- S21 -->
Jadi kenapa tidak langsung saja memindahkan
semua proses yang makan waktu ke thread lain
dan beres?

<!-- S22 -->
Karena thread latar belakang
bisa menemukan jawabannya,
tapi tidak bisa begitu saja langsung mengakses jendela
dan mengubahnya.
Ia harus menyerahkan hasilnya
kembali ke thread UI.

<!-- S23 -->
Dan saat jawabannya tiba,
mungkin jawaban itu sudah tidak diperlukan.
Kamu mungkin sudah ada
di folder lain.
Programnya harus menyadari itu,
dan membuang jawaban lama.

<!-- S24 -->
Sementara itu, antarmukanya
harus menampilkan sesuatu.
Placeholder. Ikon berputar.
Item menu yang bertuliskan "memuat".

<!-- S25 -->
Memindahkan pekerjaan ke thread lain
adalah bagian yang mudah.
Bagian yang sulit adalah merancang aplikasi
agar siap menghadapi saat
ketika kamu belum tahu jawabannya.

<!-- S26 -->
Ingat itu,
karena di situlah tepatnya
File Explorer kesulitan.

<!-- S27 -->
Penjelasannya datang dari Ian LeGrow,
corporate vice president Microsoft
untuk inti Windows,
saat menjawab pertanyaan di Microsoft Ignite.

<!-- S28 -->
Salah satu contohnya adalah pertanyaan
yang terus diajukan Explorer.
Begini kata LeGrow:
"Oh, file OneDrive itu
tersedia atau tidak?
Saya cek lewat jaringan dulu."

<!-- S29 -->
Pikirkan apa artinya.
Kamu membuka sebuah folder.
Beberapa file di dalamnya
mungkin hanya ada di cloud.

<!-- S30 -->
Untuk mengetahuinya mungkin perlu jaringan.
Dan kalau pengecekan itu berjalan di thread UI,
seluruh jendela menunggu jawabannya.

<!-- S31 -->
LeGrow juga menyebut pengecekan disk
dan operasi lain
yang mungkin perlu mengakses
penyimpanan atau jaringan.

<!-- S32 -->
Hal yang sama terjadi
di menu klik kanan.
Beberapa itemnya
menampilkan "memuat, memuat,
memuat, memuat",
karena sedang mengambil sesuatu
dari jaringan.

<!-- S33 -->
Seperti digambarkan
situs teknologi Windows Latest,
menunya membesar
dan bergeser di bawah kursor
saat item-item itu selesai dimuat,
sehingga orang mengklik item yang salah.

<!-- S34 -->
Itulah bagian sulit yang tadi.
Menunya muncul
sebelum tahu apa isinya,
lalu susunannya berubah
tepat di bawah kursormu.

<!-- S35 -->
Bukan cuma lambat.
Tapi juga tidak enak dipakai.

<!-- S36 -->
LeGrow menyebut perbaikan itu
sebagai bersih-bersih besar-besaran.
Banyak hal yang mungkin butuh
jaringan atau pengecekan disk
dipindahkan ke thread terpisah.

<!-- S37 -->
Microsoft bilang ini menghilangkan
sekitar 80%
hal yang membuat Explorer macet.

<!-- S38 -->
Perhatikan apa arti angka itu.
Bukan berarti Explorer
80% lebih cepat.
Artinya 80%
penyebab macet
sudah hilang.

<!-- S39 -->
Jadi Explorer masih bisa macet.
Dan sejauh ini, belum ada orang di luar Microsoft
yang mengukur
seberapa besar sebenarnya manfaatnya.

<!-- S40 -->
Tetap saja, lihat apa perbaikannya.
Bukan mesin rendering baru.
Bukan sistem file baru.
Hanya memindahkan proses yang makan waktu dari thread
yang menjaga jendela tetap responsif.

<!-- S41 -->
Jadi bagaimana pekerjaan itu
bisa sampai di sana sejak awal?
Kita tidak perlu menebak.
LeGrow mengatakannya langsung:

<!-- S42 -->
"Yang terjadi seiring waktu
adalah hal-hal mulai ditambahkan ke thread UI
padahal seharusnya tidak ada di sana."

<!-- S43 -->
Seiring waktu.
Tidak ada yang duduk dan memutuskan
untuk membuat antarmuka
menunggu jaringan.

<!-- S43b -->
Perusahaan dengan uang
dan pengalaman sebanyak ini
tidak begitu saja lupa aturan
yang dipelajari pemula sejak awal.
Perusahaan itu perlahan menjauh dari aturan itu,
lewat tambahan-tambahan kecil, satu per satu.

<!-- S44 -->
File Explorer punya sejarah puluhan tahun.
Ia bukan sekadar jendela
yang menampilkan file di SSD-mu.

<!-- S45 -->
Ia berurusan dengan lokasi jaringan,
penyimpanan cloud, pratinjau,
detail file dan menu klik kanan,
dan banyak bagian Windows lainnya.

<!-- S46 -->
Masing-masing ditambahkan
oleh seseorang, pada suatu saat,
dan setiap tambahan
kemungkinan besar tampak aman kalau berdiri sendiri.

<!-- S47 -->
Seseorang mengambil jalan pintas.
Sebuah ketergantungan menjadi permanen.
Komponen yang awalnya sederhana
akhirnya bertanggung jawab
atas sepuluh hal yang tidak saling berhubungan.

<!-- S48 -->
Satu komponen memanggil komponen lain.
Komponen itu bertanya ke komponen lain lagi.
Dan di suatu tempat lebih jauh dalam rantai itu,
panggilan yang kelihatannya tidak berbahaya
menunggu jaringan.

<!-- S49 -->
Semuanya masih berfungsi
sebagian besar waktu,
jadi tidak ada yang mau ambil risiko
menyentuhnya.

<!-- S50 -->
Dan orang-orang memang menyadarinya.
Pada 2021, bahkan sebelum Windows 11 dirilis,
seorang penguji di forum Microsoft sendiri
bilang folder OneDrive di Explorer
butuh waktu lama sekali untuk terbuka,
dan kadang macet.

<!-- S51 -->
Microsoft memang sudah berusaha
membuat Explorer terasa lebih cepat.
Pada 2025, Microsoft mulai menguji
pemuatan Explorer di latar belakang,
bahkan sebelum kamu membukanya.
Dan pada Juni 2026,
sebuah pembaruan mempercepat peluncurannya.

<!-- S52 -->
Itu membuat jendelanya muncul lebih cepat.
Tapi itu tidak membantu
saat kamu mengklik kanan sebuah file
dan sebuah item menu mulai mencari
sesuatu di jaringan.

<!-- S53 -->
Ada perbedaan
antara membuat aplikasi
terlihat lebih cepat,
dan mengatasi penyebab
aplikasi itu terus macet.

<!-- S54 -->
Dan di sinilah ceritanya jadi
lebih menarik daripada soal thread.
Tidak ada yang salah
dengan File Explorer yang tahu soal OneDrive.

<!-- S55 -->
Menampilkan ikon awan kecil
di samping file itu integrasi.
Itulah yang kamu harapkan
dari pengelola file modern.

<!-- S56 -->
Masalahnya dimulai
ketika Explorer hanya bisa
menjawabmu kalau OneDrive
juga menjawab.
Itu bukan integrasi lagi.
Itu ketergantungan.

<!-- S57 -->
Pengelola file boleh bekerja
dengan layanan cloud.
Tapi ia tidak seharusnya membutuhkan layanan itu
hanya untuk membuka folder
atau menampilkan menu.

<!-- S58 -->
Silakan tanya cloud.
Tapi jangan menunggunya.
Tampilkan apa yang sudah kamu tahu,
dan isi sisanya
saat jawabannya datang.

<!-- S59 -->
Kalau jaringannya lambat,
ikon awan boleh muncul
sesaat kemudian.
Jendelanya tidak boleh.

<!-- S60 -->
Jadi masalah sebenarnya
bukan karena Microsoft
tidak tahu cara membuat
File Explorer cepat.

<!-- S61 -->
Microsoft membuat Windows,
alat yang dipakai orang
untuk membangun aplikasi Windows,
dan dokumentasi
yang memberi tahu mereka
agar tidak memblokir thread UI.

<!-- S62 -->
Masalahnya adalah
aturan dasar rekayasa perangkat lunak
tidak ditegakkan secara konsisten
seiring perangkat lunaknya berkembang.

<!-- S63 -->
Antarmuka yang responsif
seharusnya bukan sesuatu yang diumumkan
sebagai peningkatan performa.
Itu seharusnya syarat
yang harus dipenuhi setiap fitur baru.

<!-- S64 -->
Kadang peningkatan terbaik
bukanlah fitur tambahan.
Bukan asisten lain,
bukan panel rekomendasi lain,
bukan pula menu lain yang didesain ulang.

<!-- S65 -->
Kadang itu cuma soal memastikan
bahwa saat seseorang mengklik folder,
aplikasinya tidak menghabiskan
tiga detik berikutnya
untuk menunggu jaringan.

<!-- S66 -->
Microsoft bilang
sudah melakukan sebagian besar hal itu untuk Explorer.
Kalau terbukti, itu kabar baik.
Kita lihat bagaimana rasanya
setelah sampai ke semua orang.

<!-- S67 -->
Tapi pelajarannya berlaku lebih luas
dari sekadar satu pengelola file.
Perangkat lunak tidak tetap bagus
hanya karena setiap fitur berfungsi.
Ia tetap bagus kalau aturannya
berlaku untuk fitur keseratus
sama seperti untuk fitur pertama.

<!-- S68 -->
Jadi ini pertanyaan untukmu.
Program apa di komputermu
yang masih macet padahal tidak seharusnya,
dan menurutmu
apa yang sedang ia tunggu?
Tulis di kolom komentar.
