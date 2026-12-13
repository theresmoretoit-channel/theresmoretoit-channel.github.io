# Lokalizace — 201 „Why Can Quitting Alcohol Kill You?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`
— **až po Codexu nad všemi překlady scénáře** (proběhl 2026-12-13, commit 87e5a3b6f).

**Co se NEPŘEKLÁDÁ:**

- vlastní jména (Dry January, Lexington, Kentucky); v ukrajinštině se v souvislém textu přepisují
  jako ve `script.uk.md` (Лексингтон, Кентуккі);
- ve zdrojích **autoři, názvy časopisů, knih, institucí a dokumentů** (Alcohol Change UK, Dry January
  policies, NICE CG100/CG115, NHS Alcohol misuse – Treatment, ASAM Clinical Practice Guideline…,
  American Family Physician, JAMA, Alcohol Health & Research World, Tracts on Delirium Tremens,
  Quarterly Journal of Studies on Alcohol, INHN, Science & Practice Perspectives, FDA Drug Safety
  Communication, NEJM, Addiction, Substance Abuse Treatment, Prevention, and Policy); přeložené je
  jen úvodní „Sources:“ a spojka „and“ mezi dvěma položkami (NICE CG100 a CG115, Lindblad a Olsson),
  „et al.“ zůstává;
- **časy kapitol** (beze změny proti `youtube.md`, z `work/timing.json`); názvy kapitol se překládají;
- **odstavec o titulcích a americké stopě** — vložen doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** zatím chybí — doplní ho `tools/odkaz_web.py`, ručně se nepíše;
- tagy (YouTube je per jazyk nemá).

Věta o public domain se překládá; jediný archivní snímek je S31 (public domain), takže zní
„všechny archivní snímky“, bez „ostatní“ a bez bloku IMAGE CREDITS.

**Terminologie podle `script.<kód>.md`:** titul = první polovina otázky ze S05 daného jazyka (výjimka cs: S05 *„konec s alkoholem“* zní
jako titul nepřirozeně, podle Codexu přeformulováno na *„když přestanete s alkoholem“*) (jako
anglický titul, bez „when quitting heroin rarely does“) a bez úvodní spojky (*siis / Alors / Jadi /
Allora / also / To / Então / Peki / То ж / Vậy / tedy / Så*). Dry January jako v S01: fi *tipaton
tammikuu, Dry January*, tr *Kuru Ocak*, uk *«Сухий січень»*, cs *Suchý leden*, vi *Dry January (Tháng
Một không rượu)*, ostatní anglicky; v tr, uk a cs je v popisu navíc anglický název v závorce, ať ho
divák najde. Brzda a plyn podle S08 (cs *brzda / plyn*, de *Bremse / Gaspedal*, fr/es/pt-BR/it
*frein, freno / accélérateur, acelerador, acceleratore*, pl *hamulec / pedał gazu*, uk *гальмо /
педаль газу*, tr *fren / gaz pedalı*, id *rem / pedal gas*, vi *phanh / chân ga*, fi *jarru /
kaasupoljin*, sv *broms / gaspedal*). Odvykání podle S15 (cs *odvykací stav*, de *Entzug*, fr
*sevrage*, it/es/pt-BR *astinenza / abstinencia / abstinência*, pl *objawy odstawienia*, uk *синдром
відміни*, tr *yoksunluk*, id *gejala putus alkohol*, vi *hội chứng cai*, fi *vieroitus(oireet)*, sv
*abstinens*). *Delirium tremens* všude latinsky, i v ukrajinštině (jako S21). Rada (S55–S56) převzatá
ze scénáře každého jazyka, jen zkrácená na dvě věty jako anglický popis. Registr jako ve scénářích
(cs vykání, de *Sie*, fr *vous*, it *voi*, pl *wy*, uk *ви*, tr *siz*, id *Anda*; es *tú*, pt-BR
*você*, sv *du*, fi *sinä*, vi *bạn*). Popis neprozrazuje mechanismus (adaptace mozku), stejně jako
anglický: jen pokládá otázky.

---

## Suomi (`fi`)

```
Miksi alkoholin lopettaminen voi tappaa?
```

```
Joka tammikuu moni lopettaa juomisen kuukaudeksi. Ja tipattoman tammikuun, Dry Januaryn, sääntösivulla on varoitus, jonka useimmat ohittavat: kliinisesti alkoholiriippuvaiset ihmiset voivat kuolla, jos he lopettavat juomisen äkillisesti. Heroiinin lopettaminen on kurjaa, mutta yksinään se tappaa harvoin. Miksi alkoholi sitten on erilainen?

Video seuraa, mitä runsas päivittäinen juominen tekee aivojen jarrulle ja kaasupolkimelle, mitä tapahtuu viimeistä juomaa seuraavina päivinä ja miksi delirium tremens iskee juuri silloin, kun pahin näyttää olevan ohi. Sitten historiaa: englantilainen lääkäri, joka antoi taudille nimen vuonna 1813 ja syytti siitä juomista, liittovaltion sairaalassa Kentuckyssa tehty tutkimus, joka osoitti syyksi lopettamisen, miksi heroiinin vaara kulkee toiseen suuntaan ja miksi jotkut sairaalat hoitivat aikoinaan vieroitusoireita antamalla lisää alkoholia.

Jos juot runsaasti joka päivä ja sinua tärisyttää, hikoiluttaa tai voit huonosti, kun olet ilman, älä lopeta äkillisesti omin päin. Hanki ensin lääkärin apua.

Lähteet: Alcohol Change UK, Dry January policies; NICE CG100 ja CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad ja Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/why-can-quitting-alcohol-kill-you/

LUVUT
00:00 Varoitus sääntösivulla
00:51 Jarru ja kaasupoljin
01:32 Miltä toleranssi näyttää
01:53 Kun alkoholi viedään pois
02:15 Vieroituksen aikataulu
02:57 Delirium tremens
03:38 1813: lääkäri antaa taudille nimen
04:27 Todiste Lexingtonista
05:02 Entä heroiini?
05:52 Jarru kaikkialla aivoissa
06:26 Heroiinin vaara kulkee toiseen suuntaan
07:05 Vieroitusoireiden hoito alkoholilla
07:36 Nykyinen hoito
07:54 Mitä tämä tarkoittaa käytännössä
08:13 Takaisin sääntösivulle

Kaikki arkistokuvat ovat tekijänoikeusvapaita (public domain).
```

---

## Français (`fr`)

```
Pourquoi arrêter l'alcool peut-il tuer ?
```

```
Chaque année en janvier, beaucoup de gens arrêtent de boire pendant un mois. Et sur la page du règlement du Dry January, il y a un avertissement que la plupart ne lisent pas : les personnes cliniquement dépendantes à l'alcool peuvent mourir si elles arrêtent de boire brutalement. Le sevrage de l'héroïne est pénible, mais à lui seul, il tue rarement. Alors pourquoi l'alcool est-il différent ?

Cette vidéo suit ce qu'une forte consommation quotidienne fait au frein et à l'accélérateur du cerveau, ce qui se passe dans les jours qui suivent le dernier verre, et pourquoi le delirium tremens survient juste au moment où le pire semble passé. Puis l'histoire : le médecin anglais qui a donné un nom à la maladie en 1813 et l'attribuait à la boisson, l'étude d'un hôpital fédéral du Kentucky qui a montré que c'était l'arrêt qui était en cause, pourquoi le danger de l'héroïne va dans l'autre sens, et pourquoi certains hôpitaux traitaient autrefois le sevrage avec encore de l'alcool.

Si vous buvez beaucoup tous les jours et que vous tremblez, transpirez ou vous sentez mal quand vous ne buvez pas, n'arrêtez pas d'un coup sans aide. Demandez d'abord une aide médicale.

Sources : Alcohol Change UK, Dry January policies; NICE CG100 et CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad et Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/why-can-quitting-alcohol-kill-you/

CHAPITRES
00:00 L'avertissement de la page du règlement
00:51 Le frein et l'accélérateur
01:32 À quoi ressemble la tolérance
01:53 Retirer l'alcool
02:15 Le calendrier du sevrage
02:57 Le delirium tremens
03:38 1813 : un médecin lui donne un nom
04:27 La preuve de Lexington
05:02 Et l'héroïne ?
05:52 Un frein dans tout le cerveau
06:26 Le danger de l'héroïne va dans l'autre sens
07:05 Soigner le sevrage avec de l'alcool
07:36 Le traitement actuel
07:54 Ce que ça veut dire concrètement
08:13 Retour à la page du règlement

Toutes les images d'archives sont dans le domaine public.
```

---

## Bahasa Indonesia (`id`)

```
Kenapa berhenti minum alkohol bisa membunuh Anda?
```

```
Setiap Januari, banyak orang berhenti minum alkohol selama sebulan. Dan di halaman aturan Dry January ada satu peringatan yang dilewatkan kebanyakan dari mereka: orang yang secara klinis bergantung pada alkohol bisa meninggal jika tiba-tiba berhenti minum. Berhenti dari heroin memang menyiksa, tetapi dengan sendirinya jarang mematikan. Lalu, apa yang membuat alkohol berbeda?

Video ini menelusuri apa yang terjadi pada rem dan pedal gas otak jika seseorang minum banyak setiap hari, apa yang terjadi pada hari-hari setelah minuman terakhir, dan mengapa delirium tremens datang tepat ketika yang terburuk tampaknya sudah lewat. Lalu sejarahnya: dokter Inggris yang menamai penyakit ini pada tahun 1813 dan menyalahkan kebiasaan minum, studi dari sebuah rumah sakit federal di Kentucky yang menunjukkan bahwa penyebabnya justru berhenti minum, mengapa bahaya heroin justru berlawanan arah, dan mengapa beberapa rumah sakit dulu mengatasi gejala putus alkohol dengan lebih banyak alkohol.

Jika Anda minum banyak setiap hari, dan Anda gemetar, berkeringat, atau merasa sakit saat tidak minum, jangan berhenti mendadak seorang diri. Cari bantuan medis dulu.

Sumber: Alcohol Change UK, Dry January policies; NICE CG100 dan CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad dan Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/why-can-quitting-alcohol-kill-you/

BAB
00:00 Peringatan di halaman aturan
00:51 Rem dan pedal gas
01:32 Seperti apa toleransi itu
01:53 Saat alkohol dihentikan
02:15 Urutan waktu gejala putus alkohol
02:57 Delirium tremens
03:38 1813: seorang dokter memberinya nama
04:27 Bukti dari Lexington
05:02 Bagaimana dengan heroin?
05:52 Rem di seluruh otak
06:26 Bahaya heroin berlawanan arah
07:05 Mengatasi putus alkohol dengan alkohol
07:36 Pengobatan masa kini
07:54 Apa artinya dalam praktik
08:13 Kembali ke halaman aturan

Semua gambar arsip berada dalam domain publik.
```

---

## Italiano (`it`)

```
Perché smettere di bere può uccidere?
```

```
Ogni gennaio, tante persone smettono di bere per un mese. E nella pagina delle regole del Dry January c'è un avvertimento che quasi tutti saltano: le persone con una dipendenza clinica dall'alcol possono morire se smettono di bere di colpo. Smettere con l'eroina è un tormento, ma di per sé raramente uccide. Allora perché l'alcol è diverso?

Questo video segue che cosa succede al freno e all'acceleratore del cervello quando si beve molto ogni giorno, che cosa accade nei giorni dopo l'ultimo bicchiere e perché il delirium tremens arriva proprio quando il peggio sembra passato. Poi la storia: il medico inglese che nel 1813 diede un nome alla malattia e ne attribuì la colpa al bere, lo studio di un ospedale federale del Kentucky che dimostrò che a scatenarla è lo smettere, perché il pericolo dell'eroina va nella direzione opposta e perché un tempo alcuni ospedali curavano l'astinenza con altro alcol.

Se bevete molto ogni giorno e vi vengono tremori, sudori o state male quando non bevete, non smettete all'improvviso da soli. Prima chiedete aiuto medico.

Fonti: Alcohol Change UK, Dry January policies; NICE CG100 e CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad e Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/why-can-quitting-alcohol-kill-you/

CAPITOLI
00:00 L'avvertimento nella pagina delle regole
00:51 Il freno e l'acceleratore
01:32 Com'è la tolleranza
01:53 Togliere l'alcol
02:15 La tabella di marcia dell'astinenza
02:57 Il delirium tremens
03:38 1813: un medico le dà un nome
04:27 La prova di Lexington
05:02 E l'eroina?
05:52 Un freno in tutto il cervello
06:26 Il pericolo dell'eroina va nella direzione opposta
07:05 Curare l'astinenza con l'alcol
07:36 La cura di oggi
07:54 Cosa vuol dire in pratica
08:13 Ritorno alla pagina delle regole

Tutte le immagini d'archivio sono di pubblico dominio.
```

---

## Deutsch (`de`)

```
Warum kann ein Alkoholentzug tödlich sein?
```

```
Jeden Januar hören viele Menschen für einen Monat auf zu trinken. Und auf der Regelseite von Dry January steht eine Warnung, die die meisten überspringen: Menschen, die klinisch alkoholabhängig sind, können sterben, wenn sie plötzlich aufhören zu trinken. Ein Heroinentzug ist eine Qual, aber für sich allein tötet er selten. Warum ist es beim Alkohol also anders?

Dieses Video verfolgt, was tägliches starkes Trinken mit der Bremse und dem Gaspedal des Gehirns macht, was in den Tagen nach dem letzten Drink passiert und warum das Delirium tremens genau dann kommt, wenn das Schlimmste überstanden scheint. Dann die Geschichte: der englische Arzt, der der Krankheit 1813 ihren Namen gab und das Trinken dafür verantwortlich machte, die Studie aus einem Bundeskrankenhaus in Kentucky, die zeigte, dass es am Aufhören liegt, warum die Gefahr bei Heroin in die andere Richtung verläuft und warum manche Kliniken den Entzug früher mit noch mehr Alkohol behandelten.

Wenn Sie jeden Tag viel trinken und zittrig werden, schwitzen oder sich krank fühlen, wenn Sie eine Weile keinen Alkohol trinken, hören Sie nicht plötzlich auf eigene Faust auf. Holen Sie sich zuerst ärztliche Hilfe.

Quellen: Alcohol Change UK, Dry January policies; NICE CG100 und CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad und Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/why-can-quitting-alcohol-kill-you/

KAPITEL
00:00 Die Warnung auf der Regelseite
00:51 Bremse und Gaspedal
01:32 So sieht Toleranz aus
01:53 Der Alkohol fällt weg
02:15 Der Zeitplan des Entzugs
02:57 Delirium tremens
03:38 1813: Ein Arzt gibt ihr einen Namen
04:27 Der Beweis aus Lexington
05:02 Und Heroin?
05:52 Eine Bremse im ganzen Gehirn
06:26 Bei Heroin liegt die Gefahr andersherum
07:05 Entzug mit Alkohol behandeln
07:36 Die heutige Behandlung
07:54 Was das in der Praxis heißt
08:13 Zurück zur Regelseite

Alle Archivbilder sind gemeinfrei.
```

---

## Polski (`pl`)

```
Dlaczego odstawienie alkoholu może zabić?
```

```
Co roku w styczniu mnóstwo ludzi przestaje pić na miesiąc. A na stronie z zasadami Dry January jest ostrzeżenie, które większość z nich pomija: osoby klinicznie uzależnione od alkoholu mogą umrzeć, jeśli nagle przestaną pić. Odstawienie heroiny to męka, ale samo w sobie rzadko zabija. Czym więc różni się alkohol?

Ten film pokazuje, co codzienne picie dużych ilości alkoholu robi z hamulcem i pedałem gazu mózgu, co dzieje się w dniach po ostatnim drinku i dlaczego delirium tremens przychodzi akurat wtedy, gdy wydaje się, że najgorsze już minęło. Potem historia: angielski lekarz, który w 1813 roku nadał tej chorobie nazwę i winą obarczył picie, badanie z federalnego szpitala w Kentucky, które pokazało, że chodzi o odstawienie, dlaczego niebezpieczeństwo heroiny działa w drugą stronę i dlaczego niektóre szpitale leczyły kiedyś objawy odstawienia jeszcze większą ilością alkoholu.

Jeśli codziennie dużo pijecie i trzęsiecie się, pocicie albo źle się czujecie, kiedy nie pijecie, nie przestawajcie nagle na własną rękę. Najpierw poszukajcie pomocy lekarskiej.

Źródła: Alcohol Change UK, Dry January policies; NICE CG100 i CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad i Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/why-can-quitting-alcohol-kill-you/

ROZDZIAŁY
00:00 Ostrzeżenie na stronie z zasadami
00:51 Hamulec i pedał gazu
01:32 Jak wygląda tolerancja
01:53 Odstawienie alkoholu
02:15 Harmonogram objawów odstawienia
02:57 Delirium tremens
03:38 1813: lekarz nadaje jej nazwę
04:27 Dowód z Lexington
05:02 A co z heroiną?
05:52 Hamulec w całym mózgu
06:26 Niebezpieczeństwo heroiny działa w drugą stronę
07:05 Leczenie objawów odstawienia alkoholem
07:36 Dzisiejsze leczenie
07:54 Co to oznacza w praktyce
08:13 Powrót do strony z zasadami

Wszystkie zdjęcia archiwalne są w domenie publicznej.
```

---

## Português (Brasil) (`pt-BR`)

```
Por que largar o álcool pode matar?
```

```
Todo janeiro, muita gente para de beber por um mês. E na página de regras do Dry January tem um aviso que a maioria pula: pessoas com dependência clínica de álcool podem morrer se pararem de beber de repente. Largar a heroína é um sofrimento, mas, por si só, raramente mata. Então por que o álcool é diferente?

Este vídeo acompanha o que beber muito todo dia faz com o freio e o acelerador do cérebro, o que acontece nos dias depois da última dose e por que o delirium tremens chega bem quando o pior parece ter passado. Depois, a história: o médico inglês que deu nome à doença em 1813 e pôs a culpa na bebida, o estudo de um hospital federal no Kentucky que mostrou que o problema era parar, por que o perigo da heroína vai no sentido oposto e por que alguns hospitais já trataram a abstinência com mais álcool.

Se você bebe muito todo dia e fica trêmulo, suando ou passando mal quando fica sem beber, não pare de repente por conta própria. Procure ajuda médica primeiro.

Fontes: Alcohol Change UK, Dry January policies; NICE CG100 e CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad e Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/why-can-quitting-alcohol-kill-you/

CAPÍTULOS
00:00 O aviso na página de regras
00:51 O freio e o acelerador
01:32 Como é a tolerância
01:53 Tirando o álcool
02:15 O cronograma da abstinência
02:57 Delirium tremens
03:38 1813: um médico dá nome à doença
04:27 A prova de Lexington
05:02 E a heroína?
05:52 Um freio no cérebro inteiro
06:26 O perigo da heroína vai no sentido oposto
07:05 Tratando a abstinência com álcool
07:36 O tratamento de hoje
07:54 O que isso quer dizer na prática
08:13 De volta à página de regras

Todas as imagens de arquivo estão em domínio público.
```

---

## Türkçe (`tr`)

```
Alkolü bırakmak neden öldürebilir?
```

```
Her ocak ayında pek çok insan bir ay boyunca içkiyi bırakıyor. Ve Kuru Ocak'ın (Dry January) kurallar sayfasında, çoğunun atlayıp geçtiği bir uyarı var: klinik düzeyde alkol bağımlısı olan kişiler, içkiyi aniden bırakırlarsa ölebilir. Eroini bırakmak berbat bir şeydir, ama tek başına nadiren öldürür. Peki alkolü farklı kılan ne?

Bu video, her gün çok içmenin beynin frenine ve gaz pedalına ne yaptığını, son içkiden sonraki günlerde neler olduğunu ve delirium tremensin neden tam da en kötüsü geride kalmış gibi göründüğünde geldiğini anlatıyor. Ardından tarih: 1813'te hastalığa adını veren ve suçu içkiye yükleyen İngiliz doktor, Kentucky'deki bir federal hastaneden çıkan ve asıl sebebin bırakmak olduğunu gösteren çalışma, eroinin tehlikesinin neden ters yönde işlediği ve bazı hastanelerin bir zamanlar yoksunluğu neden daha fazla alkolle tedavi ettiği.

Her gün çok içiyorsanız ve içmediğinizde titriyor, terliyor ya da kendinizi kötü hissediyorsanız, tek başınıza aniden bırakmayın. Önce tıbbi yardım alın.

Kaynaklar: Alcohol Change UK, Dry January policies; NICE CG100 ve CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad ve Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/why-can-quitting-alcohol-kill-you/

BÖLÜMLER
00:00 Kurallar sayfasındaki uyarı
00:51 Fren ve gaz pedalı
01:32 Tolerans neye benzer
01:53 Alkol kesilince
02:15 Yoksunluğun takvimi
02:57 Delirium tremens
03:38 1813: Bir doktor ona ad veriyor
04:27 Lexington'dan gelen kanıt
05:02 Peki ya eroin?
05:52 Bütün beyindeki fren
06:26 Eroinin tehlikesi ters yönde
07:05 Yoksunluğu alkolle tedavi etmek
07:36 Bugünkü tedavi
07:54 Pratikte bunun anlamı
08:13 Kurallar sayfasına dönüş

Tüm arşiv görselleri kamu malıdır.
```

---

## Українська (`uk`)

```
Чому відмова від алкоголю може вбити?
```

```
Щосічня багато людей кидають пити на місяць. А на сторінці з правилами челенджу «Сухий січень» (Dry January) є попередження, яке більшість із них пропускає: люди з клінічною алкогольною залежністю можуть померти, якщо раптово кинуть пити. Відмова від героїну — це мука, але сама по собі вона рідко вбиває. То чим же відрізняється алкоголь?

Це відео простежує, що щоденне пиття великих доз алкоголю робить із гальмом і педаллю газу в мозку, що відбувається в дні після останньої чарки і чому delirium tremens настає саме тоді, коли здається, що найгірше вже позаду. Далі історія: англійський лікар, який 1813 року дав цій хворобі назву й звинуватив у ній пиття, дослідження з федеральної лікарні в Кентуккі, яке показало, що причина саме в припиненні, чому небезпека героїну діє у зворотний бік і чому деякі лікарні колись лікували синдром відміни ще більшою кількістю алкоголю.

Якщо ви щодня багато п'єте і вас трусить, ви пітнієте чи вам зле, коли ви без алкоголю, не кидайте різко самотужки. Спершу зверніться по медичну допомогу.

Джерела: Alcohol Change UK, Dry January policies; NICE CG100 і CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad і Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/why-can-quitting-alcohol-kill-you/

РОЗДІЛИ
00:00 Попередження на сторінці з правилами
00:51 Гальмо і педаль газу
01:32 Як виглядає толерантність
01:53 Коли алкоголь забирають
02:15 Розклад синдрому відміни
02:57 Delirium tremens
03:38 1813: лікар дає їй назву
04:27 Доказ із Лексингтона
05:02 А що з героїном?
05:52 Гальмо в усьому мозку
06:26 Небезпека героїну діє у зворотний бік
07:05 Лікування синдрому відміни алкоголем
07:36 Сучасне лікування
07:54 Що це означає на практиці
08:13 Назад до сторінки з правилами

Усі архівні зображення перебувають у суспільному надбанні.
```

---

## Tiếng Việt (`vi`)

```
Tại sao cai rượu có thể giết bạn?
```

```
Mỗi tháng Một, rất nhiều người ngừng uống rượu bia trong một tháng. Và trên trang quy định của Dry January (Tháng Một không rượu) có một lời cảnh báo mà phần lớn họ bỏ qua: những người bị phụ thuộc rượu về mặt lâm sàng có thể tử vong nếu đột ngột ngừng uống. Cai heroin rất khổ sở, nhưng tự bản thân nó hiếm khi gây tử vong. Vậy rượu khác ở chỗ nào?

Video này theo dõi việc uống nhiều rượu mỗi ngày tác động thế nào lên chiếc phanh và chân ga của não, điều gì xảy ra trong những ngày sau ly rượu cuối cùng, và tại sao delirium tremens lại đến đúng lúc tưởng như điều tồi tệ nhất đã qua. Rồi đến lịch sử: vị bác sĩ người Anh đã đặt tên cho căn bệnh vào năm 1813 và đổ lỗi cho việc uống rượu, nghiên cứu từ một bệnh viện liên bang ở Kentucky cho thấy nguyên nhân là việc ngừng uống, tại sao mối nguy của heroin lại theo chiều ngược lại, và tại sao có thời một số bệnh viện chữa hội chứng cai bằng thêm rượu.

Nếu bạn uống nhiều mỗi ngày, và bạn bị run, đổ mồ hôi hoặc thấy người khó chịu khi không uống, đừng tự mình ngừng đột ngột. Hãy tìm trợ giúp y tế trước.

Nguồn: Alcohol Change UK, Dry January policies; NICE CG100 và CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad và Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/why-can-quitting-alcohol-kill-you/

CHƯƠNG
00:00 Lời cảnh báo trên trang quy định
00:51 Phanh và chân ga
01:32 Sự dung nạp trông như thế nào
01:53 Khi ngừng rượu
02:15 Lịch trình của hội chứng cai
02:57 Delirium tremens
03:38 1813: một bác sĩ đặt tên cho nó
04:27 Bằng chứng từ Lexington
05:02 Còn heroin thì sao?
05:52 Chiếc phanh cho toàn bộ não
06:26 Mối nguy của heroin theo chiều ngược lại
07:05 Chữa hội chứng cai bằng rượu
07:36 Cách điều trị ngày nay
07:54 Điều này có nghĩa gì trong thực tế
08:13 Quay lại trang quy định

Tất cả các hình ảnh lưu trữ đều thuộc phạm vi công cộng.
```

---

## Čeština (`cs`)

```
Proč vás může zabít, když přestanete s alkoholem?
```

```
Každý leden spousta lidí na měsíc přestane pít. A na stránce s pravidly Suchého ledna (Dry January) je varování, které většina z nich přeskočí: lidé, kteří jsou klinicky závislí na alkoholu, mohou zemřít, když náhle přestanou pít. Odvykání heroinu je utrpení, ale samo o sobě zabíjí jen vzácně. Čím se tedy liší alkohol?

Video sleduje, co s brzdou a plynem mozku udělá, když člověk každý den hodně pije, co se děje ve dnech po poslední skleničce a proč delirium tremens přichází právě ve chvíli, kdy to vypadá, že nejhorší je za námi. Pak historie: anglický lékař, který nemoci v roce 1813 dal jméno a vinu přičítal pití, studie z federální nemocnice v Kentucky, která ukázala, že na vině je konec pití, proč nebezpečí heroinu běží opačným směrem a proč některé nemocnice kdysi léčily odvykací stav dalším alkoholem.

Pokud každý den hodně pijete a třesete se, potíte nebo je vám zle, když nějakou dobu nepijete, nepřestávejte náhle a sami. Nejdřív vyhledejte lékařskou pomoc.

Zdroje: Alcohol Change UK, Dry January policies; NICE CG100 a CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad a Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/why-can-quitting-alcohol-kill-you/

KAPITOLY
00:00 Varování na stránce s pravidly
00:51 Brzda a plyn
01:32 Jak vypadá tolerance
01:53 Když alkohol zmizí
02:15 Jak probíhá odvykací stav
02:57 Delirium tremens
03:38 1813: lékař jí dává jméno
04:27 Důkaz z Lexingtonu
05:02 A co heroin?
05:52 Brzda v celém mozku
06:26 Nebezpečí heroinu běží opačně
07:05 Léčba odvykání alkoholem
07:36 Dnešní léčba
07:54 Co to znamená v praxi
08:13 Zpátky ke stránce s pravidly

Všechny archivní snímky jsou volné dílo.
```

---

## Español (`es`)

```
¿Por qué dejar el alcohol puede matarte?
```

```
Cada enero, mucha gente deja de beber durante un mes. Y en la página de normas del Dry January hay una advertencia que la mayoría se salta: las personas con una dependencia clínica del alcohol pueden morir si dejan de beber de golpe. Dejar la heroína es un suplicio, pero, por sí solo, rara vez mata. Entonces, ¿qué tiene de diferente el alcohol?

Este vídeo sigue lo que beber mucho a diario le hace al freno y al acelerador del cerebro, qué pasa en los días posteriores a la última copa y por qué el delirium tremens llega justo cuando parece que lo peor ya ha pasado. Luego, la historia: el médico inglés que le puso nombre a la enfermedad en 1813 y culpó a la bebida, el estudio de un hospital federal de Kentucky que demostró que la causa era dejarlo, por qué el peligro de la heroína va en sentido contrario y por qué algunos hospitales trataban antes la abstinencia con más alcohol.

Si bebes mucho todos los días y tiemblas, sudas o te encuentras mal cuando no bebes, no lo dejes de golpe por tu cuenta. Busca primero ayuda médica.

Fuentes: Alcohol Change UK, Dry January policies; NICE CG100 y CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad y Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/why-can-quitting-alcohol-kill-you/

CAPÍTULOS
00:00 La advertencia de la página de normas
00:51 El freno y el acelerador
01:32 Así se ve la tolerancia
01:53 Quitar el alcohol
02:15 El calendario de la abstinencia
02:57 El delirium tremens
03:38 1813: un médico le pone nombre
04:27 La prueba de Lexington
05:02 ¿Y la heroína?
05:52 Un freno en todo el cerebro
06:26 El peligro de la heroína va en sentido contrario
07:05 Tratar la abstinencia con alcohol
07:36 El tratamiento actual
07:54 Qué significa en la práctica
08:13 De vuelta a la página de normas

Todas las imágenes de archivo son de dominio público.
```

---

## Svenska (`sv`)

```
Varför kan det döda dig att sluta med alkohol?
```

```
Varje januari slutar många att dricka i en månad. Och på regelsidan för Dry January finns en varning som de flesta hoppar över: personer som är kliniskt alkoholberoende kan dö om de plötsligt slutar dricka. Att sluta med heroin är plågsamt, men i sig dödar det sällan. Så varför är alkohol annorlunda?

Videon följer vad det gör med hjärnans broms och gaspedal att dricka mycket varje dag, vad som händer dagarna efter det sista glaset och varför delirium tremens kommer just när det värsta verkar vara över. Sedan historien: den engelske läkaren som gav sjukdomen dess namn 1813 och skyllde på drickandet, studien från ett federalt sjukhus i Kentucky som visade att det är själva slutandet, varför heroinets fara går åt andra hållet och varför vissa sjukhus förr behandlade abstinens med ännu mer alkohol.

Om du dricker mycket varje dag och blir skakig, svettig eller mår dåligt när du låter bli, sluta inte tvärt på egen hand. Sök medicinsk hjälp först.

Källor: Alcohol Change UK, Dry January policies; NICE CG100 och CG115; NHS, Alcohol misuse – Treatment; ASAM Clinical Practice Guideline on Alcohol Withdrawal Management (2020); S. M. Tiglao et al., American Family Physician (2021); Lindblad och Olsson, JAMA (1976); H. C. Becker, Alcohol Health & Research World (1998); T. Sutton, Tracts on Delirium Tremens (1813); H. Isbell et al., Quarterly Journal of Studies on Alcohol (1955); Martin, INHN (2019); T. R. Kosten, T. P. George, Science & Practice Perspectives (2002); FDA Drug Safety Communication (2020); I. A. Binswanger et al., NEJM (2007); E. L. Merrall et al., Addiction (2010); S. P. Sattar et al., Substance Abuse Treatment, Prevention, and Policy (2006); M. F. Mayo-Smith, JAMA (1997).

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/why-can-quitting-alcohol-kill-you/

KAPITEL
00:00 Varningen på regelsidan
00:51 Bromsen och gaspedalen
01:32 Så ser tolerans ut
01:53 När alkoholen försvinner
02:15 Abstinensens tidsschema
02:57 Delirium tremens
03:38 1813: en läkare ger den ett namn
04:27 Beviset från Lexington
05:02 Och heroin då?
05:52 En broms i hela hjärnan
06:26 Heroinets fara går åt andra hållet
07:05 Att behandla abstinens med alkohol
07:36 Dagens behandling
07:54 Vad det betyder i praktiken
08:13 Tillbaka till regelsidan

Alla arkivbilder är fria från upphovsrätt (public domain).
```
