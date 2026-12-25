<!-- S01 -->
Marraskuussa 2026
Microsoftilla oli hyviä uutisia
Windows 11:n käyttäjille.
Resurssienhallinta oli yhtiön mukaan
muuttunut huomattavasti nopeammaksi.

<!-- S02 -->
Yhtiö oli vihdoin selvittänyt,
miksi se jatkuvasti jumittui,
nyki ja näytti
loputtomia latausilmaisimia.

<!-- S03 -->
Ja korjaus?
Suuri osa toiminnoista, joihin saatetaan tarvita
verkkoa tai levyä,
siirrettiin pois säikeestä,
joka pyörittää käyttöliittymää.

<!-- S04 -->
Hetkinen.
Tekivätkö he tuota työtä
käyttöliittymän säikeessä?

<!-- S05 -->
Ilmeisesti kyllä.
Sen tarkistaminen, onko tiedosto saatavilla
OneDrivessa, saattoi pysäyttää
juuri sen säikeen, joka piirtää ikkunan
ja vastaa klikkauksiisi.

<!-- S06 -->
Useimmille ohjelmoijille, jotka tekevät
graafisia sovelluksia,
tämä on yksi ensimmäisistä säännöistä,
jotka he ylipäätään oppivat.

<!-- S07 -->
Miten siis yksi maailman suurimmista
ohjelmistoyhtiöistä
päätyy korjaamaan tämän vuonna 2026,
yhdessä käytetyimmistä ohjelmistaan?
Ja miksi korjaus ei ole niin yksinkertainen kuin
”käytä vain toista säiettä”?

<!-- S08 -->
Aloitetaan perusteista.
Useimmissa graafisissa sovelluksissa
on yksi pääsäie
käyttöliittymää varten.

<!-- S09 -->
Se käsittelee hiiren klikkaukset,
näppäimistön syötteen ja ikkunatapahtumat,
ja pitää ajan tasalla sen,
mitä näet ruudulla.

<!-- S10 -->
Klikkaat kansiota.
Sovelluksen pitää huomata klikkaus,
avata kansio, näyttää sen sisältö
ja olla valmis siihen, mitä teet seuraavaksi.

<!-- S11 -->
Kaikki tuo kulkee UI-säikeen kautta.
Ja säie pystyy tekemään
vain yhden asian kerrallaan.

<!-- S12 -->
Jos se alkaa odottaa jotain hidasta,
se ei pysty reagoimaan hiireesi
odottaessaan.
Ikkuna on yhä paikallaan,
mutta se lakkaa reagoimasta.

<!-- S13 -->
Klikkaat.

<!-- S13b -->
Mitään ei tapahdu.

<!-- S13c -->
Klikkaat uudestaan.

<!-- S13d -->
Ei vieläkään mitään.

<!-- S14 -->
Noin viiden sekunnin jälkeen
Windows päättää,
että ikkuna ei vastaa,
ja kertoo sen otsikkopalkissa.

<!-- S15 -->
Suorittimesi voi olla lähes jouten.
SSD-levysi voi olla täysin kunnossa.
Sillä ei ole väliä.
Se ainoa säie, joka puhuu kanssasi,
on jumissa odottamassa.

<!-- S16 -->
Siksi yksi graafisen käyttöliittymän
rakentamisen ensimmäisistä säännöistä on:
älä koskaan pakota UI-säiettä odottamaan
mitään, mikä voi olla hidasta.

<!-- S17 -->
Hidas levy. Verkkoasema.
Etäpalvelin. Raskas laskenta.
Sellainen työ kuuluu muualle,
taustasäikeeseen
tai asynkroniseen kutsuun.

<!-- S18 -->
Aloitit sitten C++ Builderilla,
Qt:llä tai Android-sovelluksella,
törmäsit tähän sääntöön varhain.

<!-- S19 -->
Android jopa valvoo sitä.
Jos sovelluksen pääsäie ei vastaa
syötteeseen noin viiteen sekuntiin,
järjestelmä tarjoutuu sulkemaan sovelluksen.

<!-- S20 -->
Koska käyttäjiä ei kiinnosta,
kuinka tärkeää työ on.
Jos klikkaus ei tee mitään,
sovellus tuntuu rikkinäiseltä.

<!-- S21 -->
Miksei sitten vain siirretä
kaikkia aikaa vieviä tehtäviä toiseen säikeeseen,
niin asia olisi sillä selvä?

<!-- S22 -->
Koska taustasäie
voi löytää vastauksen,
mutta se ei voi noin vain kurottaa ikkunaan
ja muuttaa sitä.
Sen täytyy antaa tulos
takaisin UI-säikeelle.

<!-- S23 -->
Ja kun vastaus vihdoin saapuu,
sitä ei ehkä enää tarvita.
Saatat olla jo
toisessa kansiossa.
Ohjelman pitää huomata se
ja heittää vanha vastaus pois.

<!-- S24 -->
Sillä välin käyttöliittymän
pitää näyttää jotain.
Paikkamerkki. Latauspyörä.
Valikon kohta, jossa lukee ”ladataan”.

<!-- S25 -->
Työn siirtäminen toiseen säikeeseen
on se helppo osa.
Vaikeaa on suunnitella
se, mitä tapahtuu silloin,
kun et vielä tiedä vastausta.

<!-- S26 -->
Pidä se mielessä,
koska juuri siinä
Resurssienhallinta kompasteli.

<!-- S27 -->
Selitys tuli Ian LeGrow’lta,
Microsoftin varajohtajalta,
joka vastaa Windowsin ytimestä,
kun hän vastasi kysymyksiin Microsoft Ignitessa.

<!-- S28 -->
Yksi esimerkki oli kysymys,
jota Resurssienhallinta kysyi yhä uudelleen.
LeGrow’n sanoin:
”Ai, onko se OneDrive-tiedosto
saatavilla vai ei?
Tarkistan sen verkosta.”

<!-- S29 -->
Mieti, mitä se tarkoittaa.
Avaat kansion.
Osa sen tiedostoista
saattaa olla olemassa vain pilvessä.

<!-- S30 -->
Sen selvittämiseen voidaan tarvita verkkoa.
Ja jos tarkistus ajetaan UI-säikeessä,
koko ikkuna odottaa vastausta.

<!-- S31 -->
LeGrow mainitsi myös levytarkistukset
ja muut toiminnot,
jotka saattavat vaatia
tallennustilan tai verkon käyttöä.

<!-- S32 -->
Sama tapahtui
pikavalikossa.
Osassa sen kohdista
luki ”ladataan, ladataan,
ladataan, ladataan”,
koska ne hakivat asioita
verkosta.

<!-- S33 -->
Kuten teknologiasivusto Windows Latest
asian kuvasi,
valikko kasvoi
ja siirtyili kohdistimen alla
sitä mukaa kuin kohdat latautuivat,
joten ihmiset klikkasivat väärää kohtaa.

<!-- S34 -->
Siinä on se aiemmin mainittu vaikea osa.
Valikko ilmestyi
ennen kuin se tiesi, mitä siinä on,
ja järjesti sitten kohtansa uudelleen
kohdistimen alla.

<!-- S35 -->
Se ei ole vain hidasta.
Sitä on epämiellyttävä käyttää.

<!-- S36 -->
LeGrow kuvasi korjausta
perusteelliseksi siivoukseksi.
Moni asia, johon saatetaan tarvita
verkkoa tai levytarkistusta,
siirrettiin erillisiin säikeisiin.

<!-- S37 -->
Microsoftin mukaan tämä poisti
noin 80 prosenttia
siitä, mikä sai Resurssienhallinnan jumittumaan.

<!-- S38 -->
Huomaa, mitä luku tarkoittaa.
Se ei tarkoita, että Resurssienhallinta
olisi 80 prosenttia nopeampi.
Se tarkoittaa, että 80 prosenttia
jumittumisen syistä
on poissa.

<!-- S39 -->
Osa jumeista siis jää.
Eikä kukaan Microsoftin ulkopuolella
ole vielä mitannut,
kuinka paljon se oikeasti auttaa.

<!-- S40 -->
Katso silti, mistä korjauksessa on kyse.
Ei uusi renderöintimoottori.
Ei uusi tiedostojärjestelmä.
Vain aikaa vievien tehtävien siirtäminen pois säikeestä,
joka pitää ikkunan hengissä.

<!-- S41 -->
Miten se työ sitten
ylipäätään päätyi sinne?
Meidän ei tarvitse arvailla.
LeGrow sanoi sen suoraan:

<!-- S42 -->
”Ajan mittaan kävi niin,
että UI-säikeeseen lisättiin asioita,
joiden ei olisi pitänyt olla siellä.”

<!-- S43 -->
Ajan mittaan.
Kukaan ei istunut alas ja päättänyt,
että käyttöliittymä
odottaa verkkoa.

<!-- S43b -->
Yhtiö, jolla on näin paljon rahaa
ja kokemusta,
ei vain unohtanut sääntöä,
jonka aloittelijat oppivat jo alussa.
Se lipsui säännöstä vähitellen,
yksi pieni lisäys kerrallaan.

<!-- S44 -->
Resurssienhallinnalla on vuosikymmenten historia.
Se ei ole vain ikkuna,
joka näyttää SSD-levysi tiedostot.

<!-- S45 -->
Se hoitaa verkkosijainnit,
pilvitallennuksen, esikatselut,
tiedostojen tiedot ja pikavalikot
sekä monet muut Windowsin osat.

<!-- S46 -->
Jokaisen niistä joku
lisäsi jossain vaiheessa,
ja jokainen lisäys
näytti luultavasti yksinään harmittomalta.

<!-- S47 -->
Joku oikaisee.
Riippuvuudesta tulee pysyvä.
Alun perin yksinkertainen komponentti
päätyy vastaamaan
kymmenestä toisiinsa liittymättömästä asiasta.

<!-- S48 -->
Yksi komponentti kutsuu toista.
Se puolestaan kysyy seuraavalta.
Ja jossain alempana ketjussa
viattoman näköinen kutsu
odottaa verkkoa.

<!-- S49 -->
Kaikki toimii yhä
useimmiten,
joten kukaan ei halua ottaa riskiä
ja koskea siihen.

<!-- S50 -->
Ja ihmiset kyllä huomasivat sen.
Vuonna 2021, jo ennen Windows 11:n julkaisua,
eräs testaaja Microsoftin omilla foorumeilla
kertoi, että OneDrive-kansioiden avaaminen
Resurssienhallinnassa kesti ikuisuuden
ja että ne joskus jumittuivat.

<!-- S51 -->
Microsoft kyllä yritti
saada Resurssienhallinnan tuntumaan nopeammalta.
Vuonna 2025 se alkoi testata
Resurssienhallinnan lataamista taustalla
jo ennen kuin edes avaat sen.
Ja kesäkuussa 2026
päivitys nopeutti sen käynnistymistä.

<!-- S52 -->
Sen ansiosta ikkuna ilmestyy aiemmin.
Mutta se ei auta,
kun klikkaat tiedostoa hiiren oikealla
ja valikon kohta lähtee etsimään
jotain verkosta.

<!-- S53 -->
On eri asia
saada sovellus
näyttämään nopeammalta
kuin poistaa syy siihen,
miksi se jatkuvasti jumittuu.

<!-- S54 -->
Ja tässä kohtaa päästään
säikeitä kiinnostavampaan kysymykseen.
Siinä ei ole mitään vikaa,
että Resurssienhallinta tietää OneDrivesta.

<!-- S55 -->
Pienen pilvikuvakkeen näyttäminen
tiedoston vieressä on integraatiota.
Sitä odottaisi
modernilta tiedostonhallinnalta.

<!-- S56 -->
Ongelma alkaa,
kun se, vastaako OneDrive,
ratkaisee, pystyykö Resurssienhallinta
vastaamaan sinulle.
Se ei ole enää integraatiota.
Se on riippuvuutta.

<!-- S57 -->
Tiedostonhallinta voi toimia
pilvipalvelun kanssa.
Sen ei pitäisi tarvita sitä palvelua
vain avatakseen kansion
tai näyttääkseen valikon.

<!-- S58 -->
Kysy toki pilveltä.
Mutta älä odota sitä.
Näytä se, minkä jo tiedät,
ja täydennä loput,
kun vastaus tulee.

<!-- S59 -->
Jos verkko on hidas,
pilvikuvake voi ilmestyä
hetkeä myöhemmin.
Ikkunan ei pitäisi.

<!-- S60 -->
Todellinen ongelma ei siis ollut se,
ettei Microsoft
olisi tiennyt, miten
Resurssienhallinnasta saa nopean.

<!-- S61 -->
Microsoft tekee Windowsin,
työkalut, joilla ihmiset
rakentavat Windows-sovelluksia,
ja dokumentaation,
joka käskee heitä
olemaan tukkimatta UI-säiettä.

<!-- S62 -->
Ongelma oli se,
että ohjelmistokehityksen perussäännön
noudattamista ei valvottu johdonmukaisesti
ohjelmiston kehittyessä.

<!-- S63 -->
Nopeasti reagoivaa käyttöliittymää
ei pitäisi esitellä
suorituskykyparannuksena.
Sen pitäisi olla vaatimus,
joka jokaisen uuden ominaisuuden on täytettävä.

<!-- S64 -->
Joskus paras parannus
ei ole taas uusi ominaisuus.
Ei taas uusi avustaja,
taas uusi suosituspaneeli
eikä taas uudelleen suunniteltu valikko.

<!-- S65 -->
Joskus kyse on vain siitä,
että kun joku klikkaa kansiota,
sovellus ei käytä
seuraavia kolmea sekuntia
verkon odottamiseen.

<!-- S66 -->
Microsoft sanoo
tehneensä Resurssienhallinnassa nyt suuren osan siitä.
Jos tämä pitää paikkansa, se on hyvä uutinen.
Katsotaan, miltä se tuntuu,
kun päivitys on kaikilla.

<!-- S67 -->
Mutta opetus ulottuu
yhtä tiedostonhallintaa laajemmalle.
Ohjelmisto ei pysy hyvänä
vain siksi, että jokainen ominaisuus toimii.
Se pysyy hyvänä, kun säännöt
pätevät sadanteen ominaisuuteen
yhtä lailla kuin ensimmäiseen.

<!-- S68 -->
Joten tässä sinulle kysymys.
Mikä ohjelma tietokoneellasi
jumittuu yhä, vaikka ei pitäisi,
ja mitä luulet
sen odottavan?
Kerro minulle kommenteissa.
