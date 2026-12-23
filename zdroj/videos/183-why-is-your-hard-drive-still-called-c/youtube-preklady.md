# Lokalizace — 183 „Why Does Windows Still Call Your Hard Drive C:?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`.

**Co se NEPŘEKLÁDÁ:**

- vlastní jména a zkratky: IBM, CP/M, QDOS, MS-DOS, PC XT, NEC PC-98, Unix, Windows NT, Vista
  (skloňují se jen tam, kde to jazyk běžně dělá: cs *Unixem*, pl *QDOS-a*, fi *CP/M:ään*);
  *„Quick and Dirty Operating System“* zůstává anglicky v uvozovkách, kapitola 02:24 „Quick and Dirty“ taky;
- ve zdrojích **jména autorů, institucí, názvy dokumentů, data a čísla KB**; přeložené je jen úvodní slovo
  „Sources:“, zbytek řádku je doslova jako v `youtube.md`;
- **časy kapitol** (beze změny proti `youtube.md`, z `work/timing.json`); názvy kapitol se překládají
  podle toho, jak se pasáže jmenují ve `script.<kód>.md`;
- v kreditech obrázků **názvy snímků a kód licence CC0**; přeložené je nadpis, „Archive photos via
  Wikimedia Commons“, „public domain“ a spojka;
- **odstavec o titulcích a americké stopě** — vložen doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** — doplní `tools/odkaz_web.py`, ručně se nepíše;
- tagy (YouTube je per jazyk nemá).

**Registr** podle `script.<kód>.md` (popis oslovuje jen imperativem *„Open This PC“* a v titulu *„your“*):
cs ty, de du, es tú, fr tu, it tu, pt-BR você, pl ty, sv du, fi sinä, uk ти, tr sen, id kamu, vi bạn.
**„This PC“** oficiálním názvem z lokalizovaných Windows 10/11 (cs „Tento počítač“, de „Dieser PC“,
fr « Ce PC », es Este equipo, it Questo PC, pt-BR Este Computador, pl „Ten komputer”, sv ”Den här datorn”,
fi ”Tämä tietokone”, uk «Цей ПК», tr "Bu bilgisayar"); id a vi nechávají anglické „This PC“.
**Titul** je otázka s tvarem `C:`; popis drží výhrady z `youtube.md` („often A“, „the installer“).

---

## Suomi (`fi`)

```
Miksi Windows kutsuu kiintolevyäsi yhä C:ksi?
```

```
Avaa ”Tämä tietokone” melkein millä tahansa Windows-koneella, ja asemien luettelo alkaa C:stä. A:ta ja B:tä ei ole, ei upouudessa kannettavassa eikä palvelimessa. Lyhyt vastaus on levykkeet: ensimmäisessä IBM PC:ssä ei ollut kiintolevyä lainkaan, sen levykeasemat olivat A ja B, ja kun PC XT toi mukanaan kiintolevyn vuonna 1983, se sai seuraavan vapaan kirjaimen.

Mutta se selittää vain vuoden 1983. Levykeasemat alkoivat kadota uusista PC-koneista jo vuonna 2003, joten miksi asemien luettelo ei alkanut A:sta? Video palaa vuoteen 1974 ja CP/M:ään, josta kirjaimet tulivat, sekä QDOSiin (”Quick and Dirty Operating System”), josta tuli MS-DOS ja joka tehtiin yhteensopivaksi ensimmäisestä päivästä lähtien. Sitä verrataan Unixiin, jossa asemakirjaimia ei ole koskaan ollut, ja NECin PC-98-tietokoneisiin Japanissa, joissa kiintolevy oli usein A. Sitten video käy läpi ohjelmat, joiden koodiin C: oli kirjoitettu suoraan, sen, mikä meni rikki, kun Windows päätyi asemaan D tai E, sen, miksi asennusohjelma on Vistasta lähtien pitänyt Windowsin C:ssä, ja sen, mitä C: oikeastaan on Windows NT:n sisällä: ei levy lainkaan, vaan pelkkä nimi, joka osoittaa levyyn.

Lähteet: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/why-is-your-hard-drive-still-called-c/

LUVUT
00:00 Mihin A ja B katosivat?
01:46 Takaisin vuoteen 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: ei kirjaimia lainkaan
03:46 Japanissa kiintolevy oli A
04:47 C: kirjoitettuna koodiin
05:39 Kun Windows ei ollut C:ssä
06:19 A ja B nykyään
06:43 Windows NT:n sisällä
07:42 Levyt kansioiden sisällä
08:18 Miksi se on siis yhä C?

KUVAT
Arkistokuvat Wikimedia Commonsista: IBM 5150 PC (tekijänoikeudeton), IBM PC XT 5160 ja PC-9801 computer set (CC0).
```

## Français (`fr`)

```
Pourquoi Windows appelle-t-il encore ton disque dur C: ?
```

```
Ouvre « Ce PC » sur presque n'importe quel ordinateur Windows : la liste des lecteurs commence à C. Pas de A, pas de B, que ce soit sur un portable flambant neuf ou sur un serveur. La réponse courte, ce sont les disquettes : le premier IBM PC n'avait pas de disque dur du tout, ses lecteurs de disquettes étaient A et B, et quand le PC XT a ajouté un disque dur en 1983, celui-ci a reçu la lettre libre suivante.

Mais ça n'explique que 1983. Les lecteurs de disquettes ont commencé à disparaître des PC neufs dès 2003, alors pourquoi la liste n'a-t-elle pas été décalée ? La vidéo remonte à CP/M en 1974, d'où viennent les lettres, et à QDOS, le « Quick and Dirty Operating System » devenu MS-DOS, conçu pour être compatible dès le premier jour. Elle le compare à Unix, qui n'a jamais eu de lettres de lecteur, et aux ordinateurs PC-98 de NEC au Japon, où le disque dur était souvent A. Puis elle s'intéresse aux programmes dans lesquels C: était écrit en dur, à ce qui cassait quand Windows se retrouvait sur D ou E, à la raison pour laquelle l'installeur garde Windows sur C depuis Vista, et à ce qu'est vraiment C: à l'intérieur de Windows NT : pas du tout le disque, juste un nom qui pointe vers lui.

Sources : IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/why-is-your-hard-drive-still-called-c/

CHAPITRES
00:00 Où sont passés A et B ?
01:46 Retour en 1974 : CP/M
02:24 Quick and Dirty
03:14 Unix : aucune lettre
03:46 Au Japon, le disque dur était A
04:47 C: écrit en dur dans le code
05:39 Quand Windows n'était pas sur C
06:19 A et B aujourd'hui
06:43 À l'intérieur de Windows NT
07:42 Des disques dans des dossiers
08:18 Alors, pourquoi toujours C ?

CRÉDITS DES IMAGES
Photos d'archives via Wikimedia Commons : IBM 5150 PC (domaine public), IBM PC XT 5160 et PC-9801 computer set (CC0).
```

## Bahasa Indonesia (`id`)

```
Kenapa Windows masih menyebut hard disk-mu C:?
```

```
Buka "This PC" di hampir semua komputer Windows, dan daftar drive-nya langsung mulai dari C. Tidak ada A dan tidak ada B, baik di laptop yang masih baru maupun di server. Jawaban singkatnya adalah disket: IBM PC pertama sama sekali tidak punya hard disk, drive disketnya adalah A dan B, dan ketika PC XT menambahkan hard disk pada 1983, hard disk itu mendapat huruf berikutnya yang belum digunakan.

Tapi itu hanya menjelaskan tahun 1983. Drive disket mulai menghilang dari PC baru sejak 2003, jadi kenapa daftarnya tidak bergeser? Video ini mundur ke CP/M pada 1974, asal huruf-huruf itu, dan ke QDOS, "Quick and Dirty Operating System" yang kemudian menjadi MS-DOS dan sejak hari pertama dibuat agar kompatibel. Video ini membandingkannya dengan Unix, yang tidak pernah punya huruf drive, dan dengan komputer PC-98 buatan NEC di Jepang, tempat hard disk sering menjadi A. Lalu video ini membahas program dengan C: yang ditulis langsung di dalam kodenya, apa yang rusak ketika Windows malah terpasang di D atau E, kenapa sejak Vista installer menempatkan Windows di C, dan apa sebenarnya C: di dalam Windows NT: sama sekali bukan disk, hanya nama yang menunjuk ke disk itu.

Sumber: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/why-is-your-hard-drive-still-called-c/

BAB
00:00 Ke mana perginya A dan B?
01:46 Kembali ke 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: sama sekali tanpa huruf
03:46 Di Jepang, hard disk adalah A
04:47 C: ditulis langsung ke kode
05:39 Saat Windows tidak di C
06:19 A dan B sekarang
06:43 Di dalam Windows NT
07:42 Disk di dalam folder
08:18 Jadi, kenapa masih C?

KREDIT GAMBAR
Foto arsip dari Wikimedia Commons: IBM 5150 PC (domain publik), IBM PC XT 5160 dan PC-9801 computer set (CC0).
```

## Italiano (`it`)

```
Perché Windows chiama ancora il tuo disco rigido C:?
```

```
Apri "Questo PC" su quasi qualsiasi computer con Windows e l'elenco delle unità parte dalla C. Non c'è la A e non c'è la B, su un portatile nuovo di zecca come su un server. La risposta breve sono i floppy: il primo IBM PC non aveva alcun disco rigido, le sue unità floppy erano la A e la B, e quando nel 1983 il PC XT aggiunse un disco rigido, questo ricevette la lettera libera successiva.

Ma questo spiega solo il 1983. Le unità floppy hanno cominciato a sparire dai PC nuovi già nel 2003: perché allora l'elenco non è ripartito dalla A? Il video torna a CP/M nel 1974, da cui vengono le lettere, e a QDOS, il "Quick and Dirty Operating System" che diventò MS-DOS e che fu costruito per essere compatibile fin dal primo giorno. Lo confronta con Unix, che non ha mai avuto lettere di unità, e con i computer PC-98 di NEC in Giappone, dove il disco rigido era spesso la A. Poi guarda ai programmi che avevano C: scritto direttamente nel codice, a cosa si rompeva quando Windows finiva sulla D o sulla E, al perché da Vista l'installer tiene Windows sulla C, e a cosa sia davvero C: dentro Windows NT: non è affatto il disco, solo un nome che punta al disco.

Fonti: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/why-is-your-hard-drive-still-called-c/

CAPITOLI
00:00 Dove sono finite la A e la B?
01:46 Ritorno al 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: niente lettere
03:46 In Giappone il disco rigido era la A
04:47 C: scritto nel codice
05:39 Quando Windows non era sulla C
06:19 La A e la B oggi
06:43 Dentro Windows NT
07:42 Dischi dentro le cartelle
08:18 Allora, perché è ancora la C?

CREDITI DELLE IMMAGINI
Foto d'archivio da Wikimedia Commons: IBM 5150 PC (pubblico dominio), IBM PC XT 5160 e PC-9801 computer set (CC0).
```

## Deutsch (`de`)

```
Warum nennt Windows deine Festplatte immer noch C:?
```

```
Öffne „Dieser PC“ auf fast jedem Windows-Rechner, und die Liste der Laufwerke beginnt bei C. Es gibt kein A und kein B, auf einem nagelneuen Laptop genauso wie auf einem Server. Die kurze Antwort lautet: Disketten. Der erste IBM PC hatte überhaupt keine Festplatte, seine Diskettenlaufwerke waren A und B, und als der PC XT 1983 eine Festplatte mitbrachte, bekam sie den nächsten freien Buchstaben.

Aber das erklärt nur 1983. Diskettenlaufwerke verschwanden schon ab 2003 aus neuen PCs – warum ist die Liste also nicht nachgerückt? Das Video geht zurück zu CP/M im Jahr 1974, woher die Buchstaben stammen, und zu QDOS, dem „Quick and Dirty Operating System“, aus dem MS-DOS wurde und das vom ersten Tag an auf Kompatibilität ausgelegt war. Es vergleicht das mit Unix, das nie Laufwerksbuchstaben hatte, und mit NECs PC-98-Computern in Japan, wo die Festplatte oft A war. Dann geht es um Programme, die C: fest im Code hatten, um das, was kaputtging, wenn Windows auf D oder E landete, darum, warum der Installer Windows seit Vista auf C hält, und darum, was C: in Windows NT eigentlich ist: gar nicht die Festplatte, sondern nur ein Name, der auf sie zeigt.

Quellen: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/why-is-your-hard-drive-still-called-c/

KAPITEL
00:00 Wo sind A und B geblieben?
01:46 Zurück ins Jahr 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: überhaupt keine Buchstaben
03:46 In Japan war die Festplatte A
04:47 C: fest im Code
05:39 Wenn Windows nicht auf C lag
06:19 A und B heute
06:43 Im Inneren von Windows NT
07:42 Laufwerke in Ordnern
08:18 Warum also immer noch C?

BILDNACHWEISE
Archivfotos über Wikimedia Commons: IBM 5150 PC (gemeinfrei), IBM PC XT 5160 und PC-9801 computer set (CC0).
```

## Polski (`pl`)

```
Dlaczego Windows wciąż nazywa twój dysk twardy C:?
```

```
Otwórz „Ten komputer” na prawie każdym pececie z Windowsem, a lista dysków zaczyna się od C. Nie ma A ani B – ani na zupełnie nowym laptopie, ani na serwerze. Krótka odpowiedź brzmi: dyskietki. Pierwszy IBM PC w ogóle nie miał dysku twardego, jego stacje dyskietek to były A i B, a kiedy w 1983 roku PC XT dostał dysk twardy, ten otrzymał kolejną wolną literę.

Ale to wyjaśnia tylko rok 1983. Stacje dyskietek zaczęły znikać z nowych pecetów już w 2003 roku, więc czemu lista nie przesunęła się do przodu? Film cofa się do CP/M z 1974 roku, skąd wzięły się litery, i do QDOS-a, „Quick and Dirty Operating System”, który stał się MS-DOS-em i od pierwszego dnia był budowany z myślą o zgodności. Porównuje to z systemem Unix, który nigdy nie miał liter dysków, i z komputerami PC-98 firmy NEC w Japonii, gdzie dysk twardy często miał literę A. Potem przygląda się programom, które miały C: wpisane na sztywno w kodzie, temu, co się psuło, gdy Windows lądował na D albo E, temu, dlaczego od Visty instalator trzyma Windows na C, i temu, czym C: naprawdę jest wewnątrz Windows NT: wcale nie dyskiem, tylko nazwą, która na niego wskazuje.

Źródła: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/why-is-your-hard-drive-still-called-c/

ROZDZIAŁY
00:00 Gdzie się podziały A i B?
01:46 Powrót do 1974 roku: CP/M
02:24 Quick and Dirty
03:14 Unix: zero liter
03:46 W Japonii dysk twardy miał literę A
04:47 C: wpisane w kod
05:39 Kiedy Windows nie był na C
06:19 A i B dzisiaj
06:43 Wewnątrz Windows NT
07:42 Dyski w folderach
08:18 Więc dlaczego wciąż C?

ZDJĘCIA
Zdjęcia archiwalne z Wikimedia Commons: IBM 5150 PC (domena publiczna), IBM PC XT 5160 i PC-9801 computer set (CC0).
```

## Português (Brasil) (`pt-BR`)

```
Por que o Windows ainda chama o seu disco rígido de C:?
```

```
Abra o "Este Computador" em quase qualquer PC com Windows e a lista de unidades começa no C. Não existe A nem B, tanto num notebook novinho quanto num servidor. A resposta curta são os disquetes: o primeiro IBM PC não tinha disco rígido nenhum, as unidades de disquete dele eram A e B, e quando o PC XT ganhou um disco rígido em 1983, ele ficou com a próxima letra livre.

Mas isso só explica 1983. Os drives de disquete começaram a sumir dos PCs novos lá em 2003, então por que a lista não passou a começar no A? O vídeo volta ao CP/M em 1974, de onde vieram as letras, e ao QDOS, o "Quick and Dirty Operating System" que virou MS-DOS e foi feito para ser compatível desde o primeiro dia. Ele compara isso com o Unix, que nunca teve letras de unidade, e com os computadores PC-98 da NEC no Japão, onde o disco rígido muitas vezes era o A. Depois olha para os programas que tinham C: escrito direto no código, o que quebrava quando o Windows ia parar no D ou no E, por que desde o Vista o instalador mantém o Windows no C, e o que o C: realmente é dentro do Windows NT: não é o disco, é só um nome que aponta para ele.

Fontes: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/why-is-your-hard-drive-still-called-c/

CAPÍTULOS
00:00 Cadê o A e o B?
01:46 De volta a 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: nenhuma letra
03:46 No Japão, o disco rígido era o A
04:47 C: escrito no código
05:39 Quando o Windows não estava no C
06:19 O A e o B hoje
06:43 Por dentro do Windows NT
07:42 Discos dentro de pastas
08:18 Então, por que ainda é C?

CRÉDITOS DAS IMAGENS
Fotos de arquivo via Wikimedia Commons: IBM 5150 PC (domínio público), IBM PC XT 5160 e PC-9801 computer set (CC0).
```

## Türkçe (`tr`)

```
Windows sabit diskine neden hâlâ C: diyor?
```

```
Neredeyse herhangi bir Windows bilgisayarda "Bu bilgisayar"ı aç; sürücü listesi C'den başlar. A da yok, B de yok; yepyeni bir dizüstünde de, bir sunucuda da. Kısa cevap disketler: ilk IBM PC'de hiç sabit disk yoktu, disket sürücüleri A ve B'ydi ve 1983'te PC XT'ye sabit disk eklendiğinde, disk sıradaki boş harfi aldı.

Ama bu yalnızca 1983'ü açıklıyor. Disket sürücüleri yeni PC'lerden daha 2003'te kaybolmaya başladı; o hâlde liste neden A'dan başlamadı? Video, harflerin geldiği yere, 1974'teki CP/M'e ve QDOS'a uzanıyor: MS-DOS'a dönüşen ve ilk günden uyumlu olacak şekilde yapılan "Quick and Dirty Operating System". Bunu, hiç sürücü harfi olmamış Unix ile ve sabit diskin sıklıkla A olduğu Japonya'daki NEC'in PC-98 bilgisayarlarıyla karşılaştırıyor. Ardından koduna doğrudan C: yazılmış programlara, Windows D'ye ya da E'ye düştüğünde nelerin bozulduğuna, yükleyicinin Vista'dan beri Windows'u neden C'de tuttuğuna ve C:'nin Windows NT'nin içinde aslında ne olduğuna bakıyor: diskin kendisi değil, yalnızca ona işaret eden bir ad.

Kaynaklar: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/why-is-your-hard-drive-still-called-c/

BÖLÜMLER
00:00 A ile B nereye gitti?
01:46 1974'e dönüş: CP/M
02:24 Quick and Dirty
03:14 Unix: hiç harf yok
03:46 Japonya'da sabit disk A'ydı
04:47 Koda yazılmış C:
05:39 Windows C'de olmayınca
06:19 Bugün A ve B
06:43 Windows NT'nin içinde
07:42 Klasörlerin içindeki diskler
08:18 Peki neden hâlâ C?

GÖRSEL KAYNAKLARI
Wikimedia Commons'tan arşiv fotoğrafları: IBM 5150 PC (kamu malı), IBM PC XT 5160 ve PC-9801 computer set (CC0).
```

## Українська (`uk`)

```
Чому Windows досі називає твій жорсткий диск C:?
```

```
Відкрий «Цей ПК» майже на будь-якому комп’ютері з Windows — і список дисків починається з C. Немає ні A, ні B: ні на новенькому ноутбуці, ні на сервері. Коротка відповідь — дискети: перший IBM PC узагалі не мав жорсткого диска, його дисководи були A і B, а коли 1983 року PC XT отримав жорсткий диск, тому дісталася наступна вільна літера.

Але це пояснює лише 1983 рік. Дисководи почали зникати з нових ПК ще у 2003 році, то чому список не зсунувся вперед? Відео повертається до CP/M 1974 року, звідки взялися літери, і до QDOS — «Quick and Dirty Operating System», яка стала MS-DOS і від самого початку розроблялася з розрахунком на сумісність. Воно порівнює це з Unix, де літер дисків ніколи не було, і з комп’ютерами PC-98 від NEC у Японії, де жорсткому диску часто призначали літеру A. Далі йдеться про програми, у коді яких C: було прописано напряму, про те, що ламалося, коли Windows опинялася на D чи E, про те, чому з часів Vista інсталятор тримає Windows на C, і про те, чим насправді є C: усередині Windows NT: зовсім не диском, а лише ім’ям, яке на нього вказує.

Джерела: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/why-is-your-hard-drive-still-called-c/

РОЗДІЛИ
00:00 Куди поділися A і B?
01:46 Назад у 1974 рік: CP/M
02:24 Quick and Dirty
03:14 Unix: жодних літер
03:46 У Японії жорсткий диск був A
04:47 C: просто в коді
05:39 Коли Windows була не на C
06:19 A і B сьогодні
06:43 Усередині Windows NT
07:42 Диски всередині папок
08:18 То чому досі C?

АВТОРСТВО ЗОБРАЖЕНЬ
Архівні фото з Wikimedia Commons: IBM 5150 PC (суспільне надбання), IBM PC XT 5160 і PC-9801 computer set (CC0).
```

## Tiếng Việt (`vi`)

```
Tại sao Windows vẫn gọi ổ cứng của bạn là C:?
```

```
Mở "This PC" trên gần như bất kỳ máy tính Windows nào, danh sách ổ đĩa sẽ bắt đầu từ C. Không có A, cũng không có B, dù là laptop mới tinh hay máy chủ. Câu trả lời ngắn gọn là đĩa mềm: chiếc IBM PC đầu tiên hoàn toàn không có ổ cứng, các ổ đĩa mềm của nó là A và B, và khi PC XT bổ sung ổ cứng vào năm 1983, ổ cứng nhận chữ cái còn trống tiếp theo.

Nhưng điều đó chỉ giải thích năm 1983. Ổ đĩa mềm bắt đầu biến mất khỏi PC mới từ tận năm 2003, vậy sao danh sách không dồn lên? Video quay về CP/M năm 1974, nơi các chữ cái này bắt nguồn, và QDOS, "Quick and Dirty Operating System", về sau trở thành MS-DOS và được làm để tương thích ngay từ ngày đầu. Video so sánh điều đó với Unix, vốn chưa bao giờ có ký tự ổ đĩa, và với dòng máy PC-98 của NEC ở Nhật Bản, nơi ổ cứng thường là A. Sau đó video xem xét các chương trình có C: viết thẳng trong mã, những gì trục trặc khi Windows nằm ở ổ D hoặc E, vì sao từ Vista trình cài đặt giữ Windows ở C, và C: thực ra là gì bên trong Windows NT: hoàn toàn không phải ổ đĩa, chỉ là một cái tên trỏ tới nó.

Nguồn: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/why-is-your-hard-drive-still-called-c/

CHƯƠNG
00:00 A và B đã đi đâu?
01:46 Quay về năm 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: không có chữ cái nào
03:46 Ở Nhật Bản, ổ cứng là A
04:47 C: viết thẳng vào mã
05:39 Khi Windows không nằm ở C
06:19 A và B ngày nay
06:43 Bên trong Windows NT
07:42 Ổ đĩa bên trong thư mục
08:18 Vậy sao vẫn là C?

NGUỒN HÌNH ẢNH
Ảnh lưu trữ từ Wikimedia Commons: IBM 5150 PC (phạm vi công cộng), IBM PC XT 5160 và PC-9801 computer set (CC0).
```

## Čeština (`cs`)

```
Proč Windows pořád označuje tvůj pevný disk jako C:?
```

```
Otevři „Tento počítač“ skoro na jakémkoli PC s Windows a seznam disků začíná u C. Žádné A ani B, na úplně novém notebooku stejně jako na serveru. Krátká odpověď zní: diskety. První IBM PC neměl pevný disk vůbec, jeho disketové mechaniky byly A a B, a když v roce 1983 přibyl pevný disk v PC XT, dostal další volné písmeno.

Jenže to vysvětluje jen rok 1983. Disketové mechaniky začaly z nových PC mizet už v roce 2003, tak proč se seznam neposunul? Video se vrací k CP/M z roku 1974, odkud písmena pocházejí, a k QDOS, „Quick and Dirty Operating System“, ze kterého se stal MS-DOS a který byl od začátku navržený s ohledem na kompatibilitu. Srovnává to s Unixem, který písmena disků nikdy neměl, a s japonskými počítači PC-98 od NEC, kde byl pevný disk často A. Pak se dívá na programy, které měly C: zapsané přímo v kódu, na to, co se rozbilo, když Windows skončil na D nebo na E, proč instalátor od Visty drží Windows na C a co C: uvnitř Windows NT doopravdy je: vůbec ne disk, jen jméno, které na něj ukazuje.

Zdroje: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/why-is-your-hard-drive-still-called-c/

KAPITOLY
00:00 Kam se poděla A a B?
01:46 Zpátky do roku 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: žádná písmena
03:46 V Japonsku byl pevný disk A
04:47 C: rovnou v kódu
05:39 Když Windows nebyl na C
06:19 A a B dnes
06:43 Uvnitř Windows NT
07:42 Disky uvnitř složek
08:18 Tak proč pořád C?

OBRÁZKY
Archivní fotografie z Wikimedia Commons: IBM 5150 PC (volné dílo), IBM PC XT 5160 a PC-9801 computer set (CC0).
```

## Español (`es`)

```
¿Por qué Windows sigue llamando C: a tu disco duro?
```

```
Abre «Este equipo» en casi cualquier ordenador con Windows y la lista de unidades empieza en la C. No hay A ni B, ni en un portátil recién comprado ni en un servidor. La respuesta corta son los disquetes: el primer IBM PC no tenía disco duro, sus disqueteras eran la A y la B, y cuando el PC XT añadió un disco duro en 1983, este recibió la siguiente letra libre.

Pero eso solo explica 1983. Las disqueteras empezaron a desaparecer de los PC nuevos ya en 2003, así que ¿por qué no se corrió la lista? El vídeo vuelve a CP/M en 1974, de donde salieron las letras, y a QDOS, el «Quick and Dirty Operating System» que se convirtió en MS-DOS y que se diseñó para ser compatible desde el primer día. Lo compara con Unix, que nunca tuvo letras de unidad, y con los ordenadores PC-98 de NEC en Japón, donde el disco duro a menudo era la A. Después repasa los programas que tenían C: escrito directamente en su código, qué fallaba cuando Windows acababa en la D o en la E, por qué desde Vista el instalador mantiene Windows en la C, y qué es realmente C: dentro de Windows NT: no es el disco en absoluto, solo un nombre que apunta a él.

Fuentes: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/why-is-your-hard-drive-still-called-c/

CAPÍTULOS
00:00 ¿Adónde fueron la A y la B?
01:46 De vuelta a 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: ninguna letra
03:46 En Japón, el disco duro era la A
04:47 C: escrito en el código
05:39 Cuando Windows no estaba en la C
06:19 La A y la B hoy
06:43 Dentro de Windows NT
07:42 Discos dentro de carpetas
08:18 Entonces, ¿por qué sigue siendo C?

CRÉDITOS DE IMÁGENES
Fotos de archivo vía Wikimedia Commons: IBM 5150 PC (dominio público), IBM PC XT 5160 y PC-9801 computer set (CC0).
```

## Svenska (`sv`)

```
Varför kallar Windows fortfarande din hårddisk för C:?
```

```
Öppna ”Den här datorn” i nästan vilken Windows-dator som helst, så börjar listan över enheter på C. Det finns inget A och inget B, varken på en helt ny laptop eller på en server. Det korta svaret är disketter: den första IBM PC:n hade ingen hårddisk alls, dess diskettstationer var A och B, och när PC XT fick en hårddisk 1983 fick den nästa lediga bokstav.

Men det förklarar bara 1983. Diskettstationerna började försvinna från nya pc-datorer redan 2003, så varför flyttades inte listan fram? Videon går tillbaka till CP/M 1974, där bokstäverna kom ifrån, och till QDOS, ”Quick and Dirty Operating System”, som blev MS-DOS och byggdes för att vara kompatibelt från första dagen. Den jämför det med Unix, som aldrig har haft enhetsbokstäver, och med NEC:s PC-98-datorer i Japan, där hårddisken ofta var A. Sedan tittar den på programmen som hade C: inskrivet direkt i koden, vad som gick sönder när Windows hamnade på D eller E, varför installationsprogrammet sedan Vista håller Windows på C, och vad C: egentligen är inuti Windows NT: inte disken alls, bara ett namn som pekar på den.

Källor: IBM press release, 12 August 1981; Digital Research, CP/M 2.2 Operating System Manual; Computer History Museum; Tim Paterson, An Inside Look at MS-DOS (BYTE, June 1983); Tim Paterson interview (Softalk); Dennis Ritchie, The Evolution of the Unix Time-sharing System; Dennis Ritchie and Ken Thompson, The UNIX Time-Sharing System (CACM, 1974); NEC (official account, November 2016; Windows 95 manual for PC-98); eWeek (2003); Microsoft Learn (Mount Manager, Introduction to MS-DOS Device Names, Change a drive letter, DriveInfo); Microsoft KB 307889 and Q125859; Jeremy Kuhne, DOS to NT: A Path's Journey; Raymond Chen, The Old New Thing.

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/why-is-your-hard-drive-still-called-c/

KAPITEL
00:00 Vart tog A och B vägen?
01:46 Tillbaka till 1974: CP/M
02:24 Quick and Dirty
03:14 Unix: inga bokstäver alls
03:46 I Japan var hårddisken A
04:47 C: inskrivet i koden
05:39 När Windows inte låg på C
06:19 A och B i dag
06:43 Inuti Windows NT
07:42 Diskar inuti mappar
08:18 Så varför fortfarande C?

BILDKÄLLOR
Arkivfoton via Wikimedia Commons: IBM 5150 PC (allmän egendom), IBM PC XT 5160 och PC-9801 computer set (CC0).
```
