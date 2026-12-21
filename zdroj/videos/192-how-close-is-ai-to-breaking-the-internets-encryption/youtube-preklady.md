# Lokalizace — 192 „How Close Is AI to Breaking the Internet's Encryption?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`
— **až po Codexu nad všemi překlady scénáře**.

**Co se NEPŘEKLÁDÁ:**

- vlastní jména (RSA, Ron Rivest, Anthropic, OpenAI, NSA, CISA, Scientific American); skloňují se
  jen tam, kde to dělá scénář (*RSA:n*, *RSA'yı*);
- ve zdrojích **názvy institucí, publikací, autorů a časopisů**; přeložené je jen úvodní slovo „Sources:“;
- **časy kapitol** (beze změny proti `youtube.md`, z `work/timing.json`); názvy kapitol se překládají;
- v IMAGE CREDITS **název snímku, autor a licence**; přeložený je jen nadpis, „via Wikimedia Commons“
  a „Licence:“ (jediná licence, proto jednotné číslo); věta o public domain chybí, jiné archivní
  snímky video nemá;
- **odstavec o titulcích a americké stopě** — vložen doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** — doplnil `tools/odkaz_web.py`, ručně se nepíše;
- tagy (YouTube je per jazyk nemá).

**Terminologie podle `script.<kód>.md`:** titul = otázka ze S63 daného jazyka; fáma/huhu/rumeur…
podle S01; „two catches“ podle S36 (cs *dva háčky*, de *zwei Haken*, fr *deux hics*, sv *två hakar*,
uk *дві заковики*, pt-BR *dois poréns*, es *dos pegas*); 40 kvadrilionů let podle S48 (10¹⁵:
cs *biliard*, de *Billiarden*, fr *millions de milliards*, es *40.000 billones*, vi *triệu tỷ*);
postkvantová kryptografie podle S59c (fi *kvanttiturvallinen kryptografia*). Registr jako ve
scénářích (tykání; fi *sinä*, vi *bạn*) — popis ale diváka přímo neoslovuje. Čísla: 862 a 896 bitů,
1024 (de *1.024-Bit* jako ve scénáři); „six years / sixteen days“ slovem, fi a vi „16“ jako ve
scénáři (S20). Data podle zvyku jazyka. Popis neprozrazuje odpověď, stejně jako anglický.

---

## Suomi (`fi`)

```
Kuinka lähellä tekoäly on internetin salauksen murtamista?
```

```
Marraskuussa 2026 netissä levisi huhu: yksi suurista tekoälylaboratorioista olisi hiljaa murtanut RSA:n, yhden vanhimmista lukoista, joita internet yhä käyttää. 2. joulukuuta Valkoinen talo, NSA ja CISA kertoivat, että amerikkalaiset tekoälyyhtiöt olivat ilmoittaneet löydöistä, jotka vaikuttavat osaan nykyään käytössä olevasta kryptografiasta, mutta eivät kertoneet mihin. Jo syyskuussa kuusi vuotta voimassa ollut julkinen ennätys lukujen jakamisessa alkutekijöihin oli kaatunut kahdesti 16 päivässä, molemmilla kerroilla tekoälyn avulla. Kuinka lähellä tekoäly siis on internetin salauksen murtamista?

Video kertoo, mitä RSA oikeastaan on ja miksi se perustuu alkulukuihin, mitä 862- ja 896-bittisten ennätysten taustalla ollut tekoäly todella teki, miksi nopeampi laskenta törmää seinään, miksi vanhat 1024-bittiset avaimet ovat eri asia, mitä tekemistä asian kanssa on vuoden 1977 haasteella Scientific Americanissa ja mitä Anthropic ja OpenAI sanoivat yhteisessä lausunnossaan 5. joulukuuta 2026. Matkan varrella: kvanttitietokoneet ja se, mitä kvanttiturvallinen kryptografia tarkoittaa.

Video perustuu siihen, mitä oli julkisesti tiedossa 6. joulukuuta 2026.

Lähteet: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/how-close-is-ai-to-breaking-the-internets-encryption/

LUVUT
00:00 Huhu
01:03 Mitä RSA oikeastaan on
02:35 Kuusi vuotta, sitten kaksi ennätystä
03:32 Mitä tekoäly todella teki
04:35 Miksi nopeus törmää seinään
05:33 Kaksi muttaa
07:21 40 biljardia vuotta
08:19 Takaisin huhuun
09:38 Kvanttitietokoneet ja uudet lukot
10:11 Kuinka lähellä siis ollaan?

KUVALÄHTEET
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
Wikimedia Commonsin kautta
Lisenssi: creativecommons.org/licenses/by-sa/4.0
```

---

## Français (`fr`)

```
À quel point l'IA est-elle près de casser le chiffrement d'Internet ?
```

```
En novembre 2026, une rumeur a circulé en ligne : un des grands labos d'IA aurait discrètement cassé RSA, l'un des plus vieux verrous qu'Internet utilise encore. Le 2 décembre, la Maison-Blanche, la NSA et la CISA ont annoncé que des entreprises américaines d'IA avaient signalé des découvertes touchant une partie de la cryptographie utilisée aujourd'hui, sans préciser laquelle. Dès septembre, un record public de factorisation qui tenait depuis six ans était tombé deux fois en seize jours, les deux fois avec l'IA. Alors, à quel point l'IA est-elle près de casser le chiffrement d'Internet ?

Cette vidéo explique ce qu'est vraiment RSA et pourquoi il repose sur les nombres premiers, ce qu'a réellement fait l'IA à l'origine des records de 862 et 896 bits, pourquoi calculer plus vite finit par se heurter à un mur, pourquoi les vieilles clés de 1024 bits sont une autre histoire, ce qu'un défi lancé en 1977 dans Scientific American vient faire là-dedans, et ce qu'Anthropic et OpenAI ont dit dans leur déclaration commune du 5 décembre 2026. Au passage : les ordinateurs quantiques, et ce que veut dire « cryptographie post-quantique ».

La vidéo reflète ce qui était public au 6 décembre 2026.

Sources : S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/how-close-is-ai-to-breaking-the-internets-encryption/

CHAPITRES
00:00 La rumeur
01:03 Ce qu'est vraiment RSA
02:35 Six ans, puis deux records
03:32 Ce que l'IA a vraiment fait
04:35 Pourquoi la vitesse se heurte à un mur
05:33 Deux hics
07:21 40 millions de milliards d'années
08:19 Retour à la rumeur
09:38 Ordinateurs quantiques et nouveaux verrous
10:11 Alors, à quel point en est-elle proche ?

CRÉDITS DES IMAGES
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
via Wikimedia Commons
Licence : creativecommons.org/licenses/by-sa/4.0
```

---

## Bahasa Indonesia (`id`)

```
Seberapa dekat AI dengan kemampuan membobol enkripsi internet?
```

```
Pada November 2026, sebuah rumor beredar di internet: salah satu lab AI besar katanya diam-diam sudah membobol RSA, salah satu gembok tertua yang masih dipakai internet. Pada 2 Desember, Gedung Putih, NSA, dan CISA menyatakan bahwa perusahaan AI Amerika telah mengungkapkan temuan yang berdampak pada sebagian kriptografi yang digunakan saat ini, tanpa menyebut yang mana. Sebelumnya, pada September, sebuah rekor publik faktorisasi bilangan yang bertahan enam tahun sudah pecah dua kali dalam enam belas hari, dua-duanya dengan AI. Jadi, seberapa dekat AI dengan kemampuan membobol enkripsi internet?

Video ini membahas apa sebenarnya RSA dan mengapa RSA dibangun di atas bilangan prima, apa yang sebenarnya dilakukan AI di balik rekor 862 bit dan 896 bit, mengapa komputasi yang lebih cepat akhirnya mentok, mengapa kunci lama 1024 bit adalah cerita lain, apa hubungannya dengan sebuah tantangan di Scientific American tahun 1977, dan apa yang dikatakan Anthropic dan OpenAI dalam pernyataan bersama mereka pada 5 Desember 2026. Video ini juga membahas komputer kuantum dan arti kriptografi pascakuantum.

Video ini mencerminkan informasi yang sudah diketahui publik per 6 Desember 2026.

Sumber: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/how-close-is-ai-to-breaking-the-internets-encryption/

BAB
00:00 Rumor
01:03 Apa sebenarnya RSA
02:35 Enam tahun, lalu dua rekor
03:32 Apa yang sebenarnya dilakukan AI
04:35 Kenapa komputasi lebih cepat akhirnya mentok
05:33 Dua catatan penting
07:21 40 kuadriliun tahun
08:19 Kembali ke rumor
09:38 Komputer kuantum dan gembok baru
10:11 Jadi, seberapa dekat?

KREDIT GAMBAR
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
melalui Wikimedia Commons
Lisensi: creativecommons.org/licenses/by-sa/4.0
```

---

## Italiano (`it`)

```
Quanto è vicina l'IA a violare la crittografia di Internet?
```

```
A novembre 2026 è girata una voce online: uno dei grandi laboratori di IA avrebbe violato in silenzio RSA, una delle serrature più vecchie che Internet usa ancora. Il 2 dicembre la Casa Bianca, la NSA e la CISA hanno dichiarato che aziende americane di IA avevano comunicato scoperte che hanno un impatto su una parte della crittografia in uso oggi, senza dire quale. Già a settembre un record pubblico di fattorizzazione che resisteva da sei anni era caduto due volte in sedici giorni, entrambe le volte con l'IA. Allora, quanto è vicina l'IA a violare la crittografia di Internet?

Questo video spiega che cos'è davvero RSA e perché si basa sui numeri primi, che cosa ha fatto davvero l'IA dietro i record di 862 e 896 bit, perché calcolare più in fretta ha un limite, perché le vecchie chiavi di 1024 bit sono un'altra storia, che cosa c'entra una sfida lanciata nel 1977 su Scientific American, e che cosa hanno detto Anthropic e OpenAI nella loro dichiarazione congiunta del 5 dicembre 2026. Strada facendo: i computer quantistici, e che cosa significa crittografia post-quantistica.

Il video riflette ciò che era pubblico al 6 dicembre 2026.

Fonti: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/how-close-is-ai-to-breaking-the-internets-encryption/

CAPITOLI
00:00 La voce
01:03 Che cos'è davvero RSA
02:35 Sei anni, poi due record
03:32 Che cosa ha fatto davvero l'IA
04:35 Perché la velocità ha un limite
05:33 Due intoppi
07:21 40 milioni di miliardi di anni
08:19 Ritorno alla voce
09:38 Computer quantistici e nuove serrature
10:11 Allora, quanto è vicina?

CREDITI DELLE IMMAGINI
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
tramite Wikimedia Commons
Licenza: creativecommons.org/licenses/by-sa/4.0
```

---

## Deutsch (`de`)

```
Wie nah ist KI daran, die Verschlüsselung des Internets zu knacken?
```

```
Im November 2026 verbreitete sich online ein Gerücht: Eines der großen KI-Labore habe heimlich RSA geknackt, eines der ältesten Schlösser, die das Internet noch benutzt. Am 2. Dezember erklärten das Weiße Haus, die NSA und die CISA, amerikanische KI-Firmen hätten Entdeckungen gemeldet, die sich auf einen Teil der derzeit eingesetzten Kryptografie auswirken – ohne zu sagen, auf welchen. Schon im September war ein öffentlicher Faktorisierungsrekord, der sechs Jahre gehalten hatte, zweimal in sechzehn Tagen gefallen, beide Male mit KI. Wie nah ist KI also daran, die Verschlüsselung des Internets zu knacken?

Dieses Video zeigt, was RSA eigentlich ist und warum es auf Primzahlen beruht, was die KI hinter den Rekorden mit 862 und 896 Bit tatsächlich getan hat, warum schnelleres Rechnen an Grenzen stößt, warum alte 1.024-Bit-Schlüssel eine andere Geschichte sind, was eine Aufgabe aus dem Scientific American von 1977 damit zu tun hat und was Anthropic und OpenAI in ihrer gemeinsamen Erklärung vom 5. Dezember 2026 gesagt haben. Außerdem geht es um Quantencomputer und darum, was Post-Quanten-Kryptografie bedeutet.

Das Video gibt den öffentlichen Stand vom 6. Dezember 2026 wieder.

Quellen: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/how-close-is-ai-to-breaking-the-internets-encryption/

KAPITEL
00:00 Das Gerücht
01:03 Was RSA eigentlich ist
02:35 Sechs Jahre, dann zwei Rekorde
03:32 Was die KI tatsächlich getan hat
04:35 Warum schnelleres Rechnen an Grenzen stößt
05:33 Zwei Haken
07:21 40 Billiarden Jahre
08:19 Zurück zum Gerücht
09:38 Quantencomputer und neue Schlösser
10:11 Wie nah also?

BILDNACHWEISE
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
über Wikimedia Commons
Lizenz: creativecommons.org/licenses/by-sa/4.0
```

---

## Polski (`pl`)

```
Jak blisko złamania szyfrowania internetu jest AI?
```

```
W listopadzie 2026 w sieci rozeszła się plotka: jedno z dużych laboratoriów AI miało po cichu złamać RSA, jeden z najstarszych zamków, których internet wciąż używa. 2 grudnia Biały Dom, NSA i CISA ogłosiły, że amerykańskie firmy AI zgłosiły odkrycia mające wpływ na część obecnie używanej kryptografii, ale nie powiedziały, na którą. Już we wrześniu publiczny rekord w rozkładaniu liczb na czynniki, który utrzymywał się sześć lat, padł dwa razy w szesnaście dni, za każdym razem z pomocą AI. Jak blisko złamania szyfrowania internetu jest więc AI?

Ten film pokazuje, czym właściwie jest RSA i dlaczego opiera się na liczbach pierwszych, co naprawdę zrobiła AI przy rekordach 862 i 896 bitów, dlaczego przyspieszanie obliczeń ma swoje granice, dlaczego stare klucze 1024-bitowe to inna historia, co ma z tym wspólnego wyzwanie z 1977 roku w Scientific American i co Anthropic i OpenAI powiedziały we wspólnym oświadczeniu z 5 grudnia 2026. Po drodze: komputery kwantowe i to, co oznacza kryptografia postkwantowa.

Film opisuje to, co było publicznie wiadome na dzień 6 grudnia 2026.

Źródła: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/how-close-is-ai-to-breaking-the-internets-encryption/

ROZDZIAŁY
00:00 Plotka
01:03 Czym właściwie jest RSA
02:35 Sześć lat, potem dwa rekordy
03:32 Co naprawdę zrobiła AI
04:35 Dlaczego przyspieszanie ma swoje granice
05:33 Dwa haczyki
07:21 40 biliardów lat
08:19 Powrót do plotki
09:38 Komputery kwantowe i nowe zamki
10:11 Więc jak blisko?

ŹRÓDŁA ZDJĘĆ
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
z Wikimedia Commons
Licencja: creativecommons.org/licenses/by-sa/4.0
```

---

## Português (Brasil) (`pt-BR`)

```
Quão perto a IA está de quebrar a criptografia da internet?
```

```
Em novembro de 2026, um boato se espalhou pela internet: um dos grandes laboratórios de IA teria quebrado o RSA em silêncio, uma das fechaduras mais antigas que a internet ainda usa. Em 2 de dezembro, a Casa Branca, a NSA e a CISA afirmaram que empresas americanas de IA tinham revelado descobertas que afetam parte da criptografia usada atualmente, sem dizer qual. Já em setembro, um recorde público de fatoração que durava seis anos tinha caído duas vezes em dezesseis dias, as duas vezes com IA. Então, quão perto a IA está de quebrar a criptografia da internet?

Este vídeo mostra o que o RSA é de fato e por que ele se baseia em números primos, o que a IA por trás dos recordes de 862 e 896 bits realmente fez, por que calcular mais rápido tem um limite, por que as chaves antigas de 1024 bits são outra história, o que um desafio lançado em 1977 na Scientific American tem a ver com isso, e o que a Anthropic e a OpenAI disseram na declaração conjunta de 5 de dezembro de 2026. O vídeo também fala de computadores quânticos e do que quer dizer criptografia pós-quântica.

O vídeo reflete o que era público em 6 de dezembro de 2026.

Fontes: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/how-close-is-ai-to-breaking-the-internets-encryption/

CAPÍTULOS
00:00 O boato
01:03 O que o RSA é de fato
02:35 Seis anos, depois dois recordes
03:32 O que a IA realmente fez
04:35 Por que a velocidade tem um limite
05:33 Dois poréns
07:21 40 quatrilhões de anos
08:19 De volta ao boato
09:38 Computadores quânticos e fechaduras novas
10:11 Então, quão perto?

CRÉDITOS DAS IMAGENS
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
via Wikimedia Commons
Licença: creativecommons.org/licenses/by-sa/4.0
```

---

## Türkçe (`tr`)

```
Yapay zekâ, internetin şifrelemesini kırmaya ne kadar yakın?
```

```
Kasım 2026'da internette bir söylenti yayıldı: büyük yapay zekâ laboratuvarlarından biri, internetin hâlâ kullandığı en eski kilitlerden biri olan RSA'yı sessizce kırmıştı. 2 Aralık'ta Beyaz Saray, NSA ve CISA, Amerikan yapay zekâ şirketlerinin şu anda kullanılan kriptografinin bir kısmını etkileyen keşifler bildirdiğini açıkladı, ama hangisi olduğunu söylemedi. Daha eylülde, altı yıldır kırılamayan, kamuoyuna duyurulmuş bir çarpanlara ayırma rekoru on altı günde iki kez kırılmıştı, ikisinde de yapay zekâyla. Peki yapay zekâ, internetin şifrelemesini kırmaya ne kadar yakın?

Bu video RSA'nın aslında ne olduğunu ve neden asal sayılara dayandığını, 862 ve 896 bitlik rekorların arkasındaki yapay zekânın gerçekte ne yaptığını, daha hızlı hesaplamanın neden bir sınırı olduğunu, eski 1024 bitlik anahtarların neden ayrı bir hikâye olduğunu, 1977'de Scientific American'da başlatılan bir meydan okumanın bununla ne ilgisi olduğunu ve Anthropic ile OpenAI'ın 5 Aralık 2026 tarihli ortak açıklamasında ne dediğini anlatıyor. Videoda ayrıca kuantum bilgisayarlara ve kuantum sonrası kriptografinin ne demek olduğuna değiniliyor.

Video, 6 Aralık 2026 itibarıyla kamuya açık olan bilgileri yansıtıyor.

Kaynaklar: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/how-close-is-ai-to-breaking-the-internets-encryption/

BÖLÜMLER
00:00 Söylenti
01:03 RSA aslında ne?
02:35 Altı yıl, sonra iki rekor
03:32 Yapay zekâ gerçekte ne yaptı?
04:35 Hızın neden bir sınırı var?
05:33 İşin iki “aması”
07:21 40 katrilyon yıl
08:19 Söylentiye dönüş
09:38 Kuantum bilgisayarlar ve yeni kilitler
10:11 Peki ne kadar yakın?

GÖRSEL KAYNAKLARI
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
Wikimedia Commons aracılığıyla
Lisans: creativecommons.org/licenses/by-sa/4.0
```

---

## Українська (`uk`)

```
Наскільки ШІ близький до злому шифрування інтернету?
```

```
У листопаді 2026 року інтернетом поширилася чутка: одна з великих лабораторій ШІ нібито тихцем зламала RSA, один із найстаріших замків, якими інтернет досі користується. 2 грудня Білий дім, NSA і CISA заявили, що американські компанії ШІ повідомили про відкриття, які впливають на частину криптографії, що використовується нині, але не уточнили, на яку саме. Ще у вересні публічний рекорд із розкладання чисел на множники, що протримався шість років, упав двічі за шістнадцять днів, обидва рази з ШІ. То наскільки ШІ близький до злому шифрування інтернету?

Це відео пояснює, що таке RSA насправді і чому в його основі лежать прості числа, що насправді зробив ШІ, який стоїть за рекордами у 862 і 896 бітів, чому швидші обчислення впираються в стіну, чому старі 1024-бітні ключі — зовсім інша історія, до чого тут виклик, оголошений 1977 року в Scientific American, і що Anthropic та OpenAI сказали у спільній заяві 5 грудня 2026 року. Також ідеться про квантові комп'ютери й про те, що означає постквантова криптографія.

Відео відображає те, що було публічно відомо станом на 6 грудня 2026 року.

Джерела: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/how-close-is-ai-to-breaking-the-internets-encryption/

РОЗДІЛИ
00:00 Чутка
01:03 Що таке RSA насправді
02:35 Шість років, а потім два рекорди
03:32 Що насправді зробив ШІ
04:35 Чому швидкість упирається в стіну
05:33 Дві заковики
07:21 40 квадрильйонів років
08:19 Знову про чутку
09:38 Квантові комп'ютери і нові замки
10:11 То наскільки близько?

АВТОРИ ЗОБРАЖЕНЬ
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
з Wikimedia Commons
Ліцензія: creativecommons.org/licenses/by-sa/4.0
```

---

## Tiếng Việt (`vi`)

```
AI còn cách việc bẻ khóa mã hóa của internet bao xa?
```

```
Tháng 11 năm 2026, một tin đồn lan truyền trên mạng: một trong các phòng thí nghiệm AI lớn đã âm thầm bẻ khóa RSA, một trong những ổ khóa lâu đời nhất mà internet vẫn còn dùng. Ngày 2 tháng 12, Nhà Trắng, NSA và CISA cho biết các công ty AI Mỹ đã báo cáo những phát hiện ảnh hưởng đến một số phương pháp mật mã đang được sử dụng, nhưng không nói là phương pháp nào. Trước đó, vào tháng 9, một kỷ lục được công bố về phân tích số ra thừa số nguyên tố, đứng vững suốt sáu năm, đã bị phá hai lần trong 16 ngày, cả hai lần đều có AI tham gia. Vậy AI còn cách việc bẻ khóa mã hóa của internet bao xa?

Video này tìm hiểu RSA thật ra là gì và vì sao nó dựa trên số nguyên tố, AI đứng sau các kỷ lục 862 bit và 896 bit đã thực sự làm gì, vì sao tăng tốc tính toán rồi cũng chạm giới hạn, vì sao các khóa cũ 1024 bit lại là chuyện khác, một thử thách đăng trên Scientific American năm 1977 thì liên quan gì, và Anthropic cùng OpenAI đã nói gì trong tuyên bố chung ngày 5 tháng 12 năm 2026. Video cũng nói về máy tính lượng tử và giải thích mật mã hậu lượng tử nghĩa là gì.

Video phản ánh những gì đã được công bố tính đến ngày 6 tháng 12 năm 2026.

Nguồn: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/how-close-is-ai-to-breaking-the-internets-encryption/

CHƯƠNG
00:00 Tin đồn
01:03 RSA thật ra là gì
02:35 Sáu năm, rồi hai kỷ lục
03:32 AI thực sự đã làm gì
04:35 Vì sao tăng tốc rồi cũng chạm giới hạn
05:33 Hai điều đáng lưu ý
07:21 40 triệu tỷ năm
08:19 Quay lại tin đồn
09:38 Máy tính lượng tử và những ổ khóa mới
10:11 Vậy còn bao xa?

NGUỒN HÌNH ẢNH
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
qua Wikimedia Commons
Giấy phép: creativecommons.org/licenses/by-sa/4.0
```

---

## Čeština (`cs`)

```
Jak blízko je AI k prolomení šifrování internetu?
```

```
V listopadu 2026 se internetem šířila fáma: jedna z velkých AI laboratoří prý potichu prolomila RSA, jeden z nejstarších zámků, které internet dodnes používá. 2. prosince Bílý dům, NSA a CISA oznámily, že americké AI firmy nahlásily objevy, které mají dopad na část dnes používané kryptografie. Na kterou, neřekly. Už v září přitom dvakrát za šestnáct dní padl veřejný rekord v rozkladu čísel na prvočinitele, který šest let nikdo nepřekonal, pokaždé s pomocí AI. Jak blízko je tedy AI k prolomení šifrování internetu?

Video ukazuje, co RSA vlastně je a proč stojí na prvočíslech, co doopravdy udělala AI, která stála za rekordy s 862 a 896 bity, proč rychlejší počítání narazí na zeď, proč jsou staré 1024bitové klíče jiný příběh, co s tím má společného výzva z roku 1977 v časopise Scientific American a co řekly Anthropic a OpenAI ve společném prohlášení z 5. prosince 2026. Dojde i na kvantové počítače a na to, co znamená postkvantová kryptografie.

Video odpovídá tomu, co bylo veřejně známo k 6. prosinci 2026.

Zdroje: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/how-close-is-ai-to-breaking-the-internets-encryption/

KAPITOLY
00:00 Fáma
01:03 Co je vlastně RSA
02:35 Šest let nic, pak dva rekordy
03:32 Co AI doopravdy udělala
04:35 Proč rychlost narazí na zeď
05:33 Dva háčky
07:21 40 biliard let
08:19 Zpátky k fámě
09:38 Kvantové počítače a nové zámky
10:11 Jak blízko tedy?

ZDROJE OBRÁZKŮ
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
z Wikimedia Commons
Licence: creativecommons.org/licenses/by-sa/4.0
```

---

## Español (`es`)

```
¿Cuánto le falta a la IA para romper el cifrado de internet?
```

```
En noviembre de 2026 corrió un rumor por internet: uno de los grandes laboratorios de IA habría roto RSA en secreto, uno de los candados más antiguos que internet todavía usa. El 2 de diciembre, la Casa Blanca, la NSA y la CISA dijeron que empresas estadounidenses de IA habían revelado descubrimientos que afectan a parte de la criptografía que se usa actualmente, sin decir cuál. Ya en septiembre, un récord público de factorización que llevaba seis años en pie había caído dos veces en dieciséis días, las dos veces con IA. Entonces, ¿cuánto le falta a la IA para romper el cifrado de internet?

Este vídeo explica qué es realmente RSA y por qué se basa en números primos, qué hizo de verdad la IA detrás de los récords de 862 y 896 bits, por qué calcular más rápido choca contra un muro, por qué las viejas claves de 1024 bits son otra historia, qué tiene que ver un desafío publicado en 1977 en Scientific American, y qué dijeron Anthropic y OpenAI en su comunicado conjunto del 5 de diciembre de 2026. Por el camino: los ordenadores cuánticos, y qué significa criptografía poscuántica.

El vídeo refleja lo que era público a 6 de diciembre de 2026.

Fuentes: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/how-close-is-ai-to-breaking-the-internets-encryption/

CAPÍTULOS
00:00 El rumor
01:03 Qué es realmente RSA
02:35 Seis años, y luego dos récords
03:32 Qué hizo de verdad la IA
04:35 Por qué la velocidad choca contra un muro
05:33 Dos pegas
07:21 40.000 billones de años
08:19 De vuelta al rumor
09:38 Ordenadores cuánticos y candados nuevos
10:11 Entonces, ¿cuánto le falta?

CRÉDITOS DE LAS IMÁGENES
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
vía Wikimedia Commons
Licencia: creativecommons.org/licenses/by-sa/4.0
```

---

## Svenska (`sv`)

```
Hur nära är AI att knäcka internets kryptering?
```

```
I november 2026 spreds ett rykte på nätet: ett av de stora AI-labben skulle i tysthet ha knäckt RSA, ett av de äldsta låsen som internet fortfarande använder. Den 2 december meddelade Vita huset, NSA och CISA att amerikanska AI-företag hade rapporterat upptäckter som påverkar en del av den kryptografi som används i dag, utan att säga vilken. Redan i september hade ett offentligt faktoriseringsrekord som stått sig i sex år fallit två gånger på sexton dagar, båda gångerna med AI. Så hur nära är AI att knäcka internets kryptering?

Videon går igenom vad RSA egentligen är och varför det bygger på primtal, vad AI:n bakom rekorden på 862 och 896 bitar faktiskt gjorde, varför snabbare beräkningar till slut når en gräns, varför gamla 1024-bitarsnycklar är en annan historia, vad en utmaning i Scientific American från 1977 har med saken att göra, och vad Anthropic och OpenAI sa i sitt gemensamma uttalande den 5 december 2026. Dessutom handlar det om kvantdatorer och om vad postkvantkryptografi betyder.

Videon speglar det som var offentligt känt den 6 december 2026.

Källor: S. Weis, RSA-896 factorisation (2026); E. Lu, Cognition, RSA-260 factorisation (2026); F. Boudot, P. Gaudry, A. Guillevic, N. Heninger, E. Thomé, P. Zimmermann, RSA-250 factorisation (2020); Office of the National Cyber Director, NSA and CISA, joint statement on encryption (2 December 2026); Anthropic and OpenAI, joint statement on cryptography (5 December 2026); S. Aaronson, Shtetl-Optimized (2026); Google DeepMind results as reported by Interesting Engineering (2026); M. Gardner, Mathematical Games, Scientific American (August 1977); D. Atkins, M. Graff, A. K. Lenstra, P. C. Leyland, RSA-129 announcement (1994); C. Pomerance, Notices of the AMS (1996); P. W. Shor, FOCS (1994); NIST SP 800-131A Rev. 2 and FIPS 203–205; ctlogs.dev and Scott Helme, certificate surveys (2026); Fortune; IMF World Economic Outlook.

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/how-close-is-ai-to-breaking-the-internets-encryption/

KAPITEL
00:00 Ryktet
01:03 Vad RSA egentligen är
02:35 Sex år, sedan två rekord
03:32 Vad AI:n faktiskt gjorde
04:35 Varför snabbare beräkningar når en gräns
05:33 Två hakar
07:21 40 biljarder år
08:19 Tillbaka till ryktet
09:38 Kvantdatorer och nya lås
10:11 Så hur nära?

BILDKÄLLOR
Ronald L Rivest photo — Ronald L. Rivest, CC BY-SA 4.0
via Wikimedia Commons
Licens: creativecommons.org/licenses/by-sa/4.0
```
