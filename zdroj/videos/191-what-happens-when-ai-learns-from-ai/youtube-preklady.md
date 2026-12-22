# Lokalizace — 191 „What Happens When AI Learns From AI?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`.

**Co se NEPŘEKLÁDÁ:**

- vlastní jména a názvy (Microsoft, Phi-4, Nature, Europol);
- ve zdrojích **autoři, názvy článků a zpráv, časopisy a instituce** (Shumailov et al., Nature 631,
  Graphite, Europol Innovation Lab…); přeložené je jen úvodní slovo „Sources:“, poznámka
  „(2022 and 2024 versions)“ a věta „The simulations are our own.“;
- **časy kapitol** (beze změny proti `youtube.md`, z `work/timing.json`); názvy kapitol se překládají;
- **odstavec o titulcích a americké stopě** — vložen doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** — doplní `tools/odkaz_web.py`, ručně se nepíše;
- tagy (YouTube je per jazyk nemá).

**Terminologie podle `script.<kód>.md`:** kolaps modelu (S42: fi *mallin romahdus*, fr *effondrement des
modèles*, id *keruntuhan model*, de *Modellkollaps*, tr *model çöküşü*, uk *колапс моделі*, vi *sự sụp đổ mô
hình*), zvonová křivka (S18), zajíci z S05 (fi *jänikset*, fr *lièvres*, id *terwelu*, it *lepri*, de *Hasen*,
pl *zające*, pt-BR *lebres*, tr *tavşanlar*, uk *зайці*, vi *thỏ rừng*, es *liebres*, sv *harar*), okraje
z S56 v poslední kapitole, smyčka z S51. Registr jako ve scénářích (tykání; fi *sinä*, vi *bạn*) — popis
ale diváka přímo neoslovuje. Čísla číslicí podle zvyklostí jazyka a jako ve scénáři (10 000, 1 000, 90 %);
čeština „tisíckrát“ slovem, protože „1000krát“ se v souvislém textu nepíše. Popis neprozrazuje víc než
anglický: „jediná změna v trénovací smyčce“ nejmenuje hromadění dat.

---

## Suomi (`fi`)

```
Mitä tapahtuu, kun tekoäly oppii tekoälyltä?
```

```
Tutkijat kouluttivat pienen tekoälymallin toisen tekoälymallin kirjoittamalla tekstillä ja toistivat saman yhä uudelleen. Yhdeksän sukupolven jälkeen keskiaikaisia kirkontorneja käsittelevästä kappaleesta oli tullut luettelo jäniksistä, joilla on eriväriset hännät. Samaan aikaan verkko täyttyy tekoälyn kirjoittamasta tekstistä, ja se teksti päätyy seuraavien mallien koulutusdataan. Mitä siis tapahtuu, kun tekoäly oppii tekoälyltä? Unohtaako se vähitellen maailman? Ja jos unohtaa, mikä katoaa ensimmäisenä?

Video seuraa mekanismia sen ilmiön takana, jota tutkijat kutsuvat mallin romahdukseksi, muutaman yksinkertaisen simulaation avulla: 10 000 sanaa, kellokäyrä, josta otetaan uusi otos 1 000 kertaa peräkkäin, ja keskiarvo, joka kertoo totuuden mutta johtaa silti harhaan. Sitten se kysyy, tapahtuuko mitään tästä tekoälylle, jota käytämme nykyään: mistä on peräisin väite, jonka mukaan 90 prosenttia internetistä olisi pian tekoälyn tuottamaa, miksi Microsoft koulutti mallin tarkoituksella tekoälyn kirjoittamalla tekstillä ja mitä yksi ainoa muutos koulutussilmukkaan saa aikaan.

Lähteet: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (versiot vuosilta 2022 ja 2024). Simulaatiot ovat omiamme.

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/what-happens-when-ai-learns-from-ai/

LUVUT
00:00 Kirkontornit ja jänikset
00:53 Mitä malli unohtaa ensimmäisenä?
01:15 10 000 sanaa
02:18 Kellokäyrä
03:03 Keskiarvo, joka ei liiku
04:13 Miksi sitä on niin vaikea huomata
04:30 Tapahtuuko sitä oikeasti?
05:09 90 prosenttia kaikesta?
06:10 Koulutus tekoälytekstillä tarkoituksella
07:19 Korvata vai säilyttää
08:11 Miksi reunoilla on väliä
```

---

## Français (`fr`)

```
Que se passe-t-il quand l'IA apprend de l'IA ?
```

```
Des chercheurs ont entraîné un petit modèle d'IA sur un texte écrit par un autre modèle d'IA, puis ont recommencé, encore et encore. Neuf générations plus tard, un paragraphe sur les clochers d'églises médiévales était devenu une liste de lièvres aux queues colorées. Pendant ce temps, le web se remplit de textes écrits par l'IA, et ces textes finissent dans les données d'entraînement des modèles suivants. Alors, que se passe-t-il quand l'IA apprend de l'IA ? Oublie-t-elle peu à peu le monde ? Et si oui, qu'est-ce qui disparaît en premier ?

Cette vidéo décortique le mécanisme de ce que les chercheurs appellent l'effondrement des modèles, à l'aide de quelques simulations simples : 10 000 mots, une courbe en cloche rééchantillonnée 1 000 fois, et une moyenne qui dit vrai et induit pourtant en erreur. Elle se demande ensuite si quoi que ce soit de tout cela arrive à l'IA que nous utilisons aujourd'hui : d'où vient l'affirmation selon laquelle 90 % d'internet sera généré par l'IA, pourquoi Microsoft a délibérément entraîné un modèle sur des textes écrits par l'IA, et quel effet produit un seul changement dans la boucle d'entraînement.

Sources : I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024) ; S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023) ; M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024) ; E. Dohmatob et al., Strong Model Collapse (2024) ; Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024) ; R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025) ; M. Abdin et al., Phi-4 Technical Report, Microsoft (2024) ; Graphite, AI Now Writes as Many Online Articles as Humans (2026) ; Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (versions de 2022 et 2024). Les simulations ont été réalisées par nos soins.

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/what-happens-when-ai-learns-from-ai/

CHAPITRES
00:00 Clochers et lièvres
00:53 Qu'est-ce qu'un modèle oublie en premier ?
01:15 10 000 mots
02:18 La courbe en cloche
03:03 La moyenne qui ne bouge pas
04:13 Pourquoi c'est si difficile à repérer
04:30 Est-ce que ça arrive vraiment ?
05:09 90 % de tout ?
06:10 Entraîner sur du texte d'IA, exprès
07:19 Remplacer ou garder
08:11 Pourquoi les extrémités comptent
```

---

## Bahasa Indonesia (`id`)

```
Apa yang terjadi jika AI belajar dari AI?
```

```
Para peneliti melatih sebuah model AI kecil dengan teks yang ditulis oleh model AI lain, lalu mengulanginya lagi, dan lagi. Sembilan generasi kemudian, sebuah paragraf tentang menara gereja abad pertengahan berubah menjadi daftar terwelu dengan ekor warna-warni. Sementara itu, web makin dipenuhi teks buatan AI, dan teks itu akhirnya masuk ke data pelatihan model-model berikutnya. Jadi, apa yang terjadi jika AI belajar dari AI? Apakah ia perlahan-lahan melupakan dunia? Dan kalau iya, apa yang hilang lebih dulu?

Video ini menelusuri mekanisme di balik apa yang oleh para peneliti disebut keruntuhan model, lewat beberapa simulasi sederhana: 10.000 kata, kurva lonceng yang disampel ulang 1.000 kali, dan rata-rata yang jujur tetapi tetap menyesatkan. Lalu video ini bertanya apakah hal-hal ini sedang terjadi pada AI yang kita pakai sekarang: dari mana asal klaim bahwa 90% internet akan dibuat oleh AI, mengapa Microsoft sengaja melatih sebuah model dengan teks buatan AI, dan apa akibat satu perubahan saja pada siklus pelatihan.

Sumber: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (versi 2022 dan 2024). Simulasinya kami buat sendiri.

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/what-happens-when-ai-learns-from-ai/

BAB
00:00 Menara gereja dan terwelu
00:53 Apa yang pertama kali dilupakan model?
01:15 10.000 kata
02:18 Kurva lonceng
03:03 Rata-rata yang tidak bergerak
04:13 Mengapa ini sulit dikenali
04:30 Apakah ini benar-benar terjadi?
05:09 90% dari segalanya?
06:10 Sengaja dilatih dengan teks AI
07:19 Mengganti atau menyimpan
08:11 Mengapa bagian tepi penting
```

---

## Italiano (`it`)

```
Cosa succede quando l'IA impara dall'IA?
```

```
Dei ricercatori hanno addestrato un piccolo modello di IA su testi scritti da un altro modello di IA, poi hanno ripetuto il processo, ancora e ancora. Nove generazioni dopo, un paragrafo sui campanili medievali era diventato un elenco di lepri dalle code colorate. Intanto il web si sta riempiendo di testi scritti dall'IA, e quei testi finiscono nei dati di addestramento dei modelli successivi. Allora, cosa succede quando l'IA impara dall'IA? Dimentica piano piano il mondo? E se sì, cosa sparisce per primo?

Questo video illustra il meccanismo alla base di quello che i ricercatori chiamano collasso del modello, con alcune semplici simulazioni: 10.000 parole, una curva a campana ricampionata 1.000 volte e una media che dice la verità ma trae comunque in inganno. Poi il video si chiede se qualcosa di tutto questo stia succedendo all'IA che usiamo oggi: da dove viene l'affermazione che il 90% di internet sarà generato dall'IA, perché Microsoft ha addestrato apposta un modello su testi scritti dall'IA e che effetto ha una sola modifica al ciclo di addestramento.

Fonti: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (versioni del 2022 e del 2024). Le simulazioni sono nostre.

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/what-happens-when-ai-learns-from-ai/

CAPITOLI
00:00 Campanili e lepri
00:53 Cosa dimentica per primo un modello?
01:15 10.000 parole
02:18 La curva a campana
03:03 La media che non si muove
04:13 Perché è così difficile accorgersene
04:30 Sta succedendo davvero?
05:09 Il 90% di tutto?
06:10 Addestrare sui testi dell'IA, apposta
07:19 Sostituire o tenere
08:11 Perché i bordi contano
```

---

## Deutsch (`de`)

```
Was passiert, wenn KI von KI lernt?
```

```
Forscher trainierten ein kleines KI-Modell mit Text, den ein anderes KI-Modell geschrieben hatte, und wiederholten den Vorgang immer wieder. Neun Generationen später war aus einem Absatz über mittelalterliche Kirchtürme eine Liste von Hasen mit bunten Schwänzen geworden. Gleichzeitig füllt sich das Web mit KI-Text, und dieser Text landet in den Trainingsdaten der nächsten Modelle. Was passiert also, wenn KI von KI lernt? Vergisst sie nach und nach die Welt? Und wenn ja, was verschwindet zuerst?

Das Video verfolgt den Mechanismus hinter dem, was Forscher Modellkollaps nennen, mit ein paar einfachen Simulationen: 10.000 Wörter, eine Glockenkurve, aus der 1.000-mal neue Stichproben gezogen werden, und ein Durchschnitt, der die Wahrheit sagt und trotzdem in die Irre führt. Dann fragt es, ob irgendetwas davon mit der KI passiert, die wir heute nutzen: woher die Behauptung stammt, dass 90 Prozent des Internets künftig KI-generiert sein werden, warum Microsoft ein Modell absichtlich mit KI-Text trainiert hat und was eine einzige Änderung an der Trainingsschleife bewirkt.

Quellen: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (Fassungen von 2022 und 2024). Die Simulationen stammen von uns.

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/what-happens-when-ai-learns-from-ai/

KAPITEL
00:00 Kirchtürme und Hasen
00:53 Was vergisst ein Modell zuerst?
01:15 10.000 Wörter
02:18 Die Glockenkurve
03:03 Der Durchschnitt, der sich nicht bewegt
04:13 Warum es so schwer zu erkennen ist
04:30 Passiert das wirklich?
05:09 90 Prozent von allem?
06:10 Absichtlich mit KI-Text trainiert
07:19 Ersetzen oder behalten
08:11 Warum die Ränder zählen
```

---

## Polski (`pl`)

```
Co się dzieje, gdy AI uczy się od AI?
```

```
Badacze wytrenowali mały model AI na tekście napisanym przez inny model AI, a potem zrobili to jeszcze raz i jeszcze raz. Dziewięć pokoleń później akapit o średniowiecznych wieżach kościelnych zamienił się w listę zajęcy o kolorowych ogonach. Tymczasem internet zapełnia się tekstami napisanymi przez AI, a te teksty trafiają do danych treningowych kolejnych modeli. Co więc się dzieje, gdy AI uczy się od AI? Czy powoli zapomina świat? A jeśli tak, co znika najpierw?

Film pokazuje mechanizm zjawiska, które badacze nazywają kolapsem modelu, na kilku prostych symulacjach: 10 000 słów, krzywa dzwonowa, z której 1000 razy z rzędu losuje się nowe próbki, i średnia, która mówi prawdę, a mimo to wprowadza w błąd. Potem pyta, czy coś z tego dzieje się z AI, której używamy dzisiaj: skąd wzięło się twierdzenie, że 90% internetu będzie generowane przez AI, dlaczego Microsoft celowo wytrenował model na tekstach napisanych przez AI i co daje jedna zmiana w pętli treningowej.

Źródła: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (wersje z 2022 i 2024 roku). Symulacje są nasze.

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/what-happens-when-ai-learns-from-ai/

ROZDZIAŁY
00:00 Wieże kościelne i zające
00:53 Co model zapomina najpierw?
01:15 10 000 słów
02:18 Krzywa dzwonowa
03:03 Średnia, która stoi w miejscu
04:13 Dlaczego tak trudno to zauważyć
04:30 Czy to się naprawdę dzieje?
05:09 90% wszystkiego?
06:10 Celowy trening na tekstach z AI
07:19 Zastąpić czy zachować
08:11 Dlaczego krańce mają znaczenie
```

---

## Português (Brasil) (`pt-BR`)

```
O que acontece quando a IA aprende com a IA?
```

```
Pesquisadores treinaram um pequeno modelo de IA com texto escrito por outro modelo de IA, depois fizeram isso de novo, e de novo. Nove gerações depois, um parágrafo sobre torres de igrejas medievais tinha virado uma lista de lebres com caudas coloridas. Enquanto isso, a web está se enchendo de texto escrito por IA, e esse texto acaba nos dados de treinamento dos próximos modelos. Então, o que acontece quando a IA aprende com a IA? Ela vai esquecendo o mundo aos poucos? E, se for assim, o que desaparece primeiro?

Este vídeo acompanha o mecanismo por trás do que os pesquisadores chamam de colapso de modelos, com algumas simulações simples: 10.000 palavras, uma curva em sino reamostrada 1.000 vezes e uma média que diz a verdade e mesmo assim engana. Depois, pergunta se algo disso está acontecendo com a IA que usamos hoje: de onde veio a afirmação de que 90% da internet será gerada por IA, por que a Microsoft treinou de propósito um modelo com texto escrito por IA e que efeito tem uma única mudança no ciclo de treinamento.

Fontes: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (versões de 2022 e 2024). As simulações são nossas.

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/what-happens-when-ai-learns-from-ai/

CAPÍTULOS
00:00 Torres de igreja e lebres
00:53 O que um modelo esquece primeiro?
01:15 10.000 palavras
02:18 A curva em sino
03:03 A média que não se mexe
04:13 Por que é tão difícil perceber
04:30 Isso está acontecendo mesmo?
05:09 90% de tudo?
06:10 Treinar com texto de IA de propósito
07:19 Substituir ou guardar
08:11 Por que as extremidades importam
```

---

## Türkçe (`tr`)

```
Yapay zekâ yapay zekâdan öğrenirse ne olur?
```

```
Araştırmacılar küçük bir yapay zekâ modelini başka bir yapay zekâ modelinin yazdığı metinle eğitti, sonra aynısını tekrar tekrar yaptı. Dokuz nesil sonra, Orta Çağ kilise kuleleri hakkındaki bir paragraf, rengârenk kuyruklu tavşanların listesine dönüşmüştü. Bu arada web giderek yapay zekânın yazdığı metinlerle doluyor ve bu metinler sonraki modellerin eğitim verisine giriyor. Peki yapay zekâ yapay zekâdan öğrenirse ne olur? Dünyayı yavaş yavaş unutur mu? Unutursa, ilk önce ne kaybolur?

Bu video, araştırmacıların model çöküşü dediği olgunun ardındaki mekanizmayı birkaç basit simülasyonla izliyor: 10.000 kelime, 1.000 kez yeniden örneklenen bir çan eğrisi ve doğruyu söyleyip yine de yanıltan bir ortalama. Ardından bunlardan herhangi birinin bugün kullandığımız yapay zekâda yaşanıp yaşanmadığını soruyor: İnternetin %90'ının yapay zekâ ürünü olacağı iddiası nereden çıktı, Microsoft neden bir modeli bilerek yapay zekânın yazdığı metinle eğitti ve eğitim döngüsündeki tek bir değişiklik neye yol açıyor?

Kaynaklar: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (2022 ve 2024 sürümleri). Simülasyonlar bize ait.

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/what-happens-when-ai-learns-from-ai/

BÖLÜMLER
00:00 Kilise kuleleri ve tavşanlar
00:53 Bir model ilk önce neyi unutur?
01:15 10.000 kelime
02:18 Çan eğrisi
03:03 Kıpırdamayan ortalama
04:13 Fark etmek neden bu kadar zor
04:30 Bu gerçekten yaşanıyor mu?
05:09 Her şeyin %90'ı mı?
06:10 Bilerek yapay zekâ metniyle eğitim
07:19 Değiştirmek mi, saklamak mı?
08:11 Kenarlar neden önemli
```

---

## Українська (`uk`)

```
Що відбувається, коли ШІ вчиться в ШІ?
```

```
Дослідники навчили маленьку модель ШІ на тексті, який написала інша модель ШІ, а потім повторили це знову і знову. Через дев'ять поколінь абзац про середньовічні церковні вежі перетворився на список зайців із різнокольоровими хвостами. Тим часом веб заповнюється текстом, написаним ШІ, і цей текст потрапляє в навчальні дані наступних моделей. То що відбувається, коли ШІ вчиться в ШІ? Чи він поступово забуває світ? І якщо так, що зникає першим?

Відео простежує механізм того, що дослідники називають колапсом моделі, на кількох простих симуляціях: 10 000 слів, дзвоноподібна крива, за якою 1000 разів поспіль генерують нову вибірку, і середнє, яке каже правду, але все одно вводить в оману. Потім воно запитує, чи відбувається щось із цього з ШІ, яким ми користуємося сьогодні: звідки взялося твердження, що 90 % інтернету буде згенеровано ШІ, чому Microsoft навмисно навчила модель на тексті, написаному ШІ, і до чого призводить одна-єдина зміна в петлі навчання.

Джерела: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (версії 2022 і 2024 років). Симуляції — наші власні.

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/what-happens-when-ai-learns-from-ai/

РОЗДІЛИ
00:00 Церковні вежі й зайці
00:53 Що модель забуває першим?
01:15 10 000 слів
02:18 Дзвоноподібна крива
03:03 Середнє, яке не рухається
04:13 Чому це так важко помітити
04:30 Чи це справді відбувається?
05:09 90 % усього?
06:10 Навмисне навчання на тексті від ШІ
07:19 Замінити чи зберегти
08:11 Чому краї важливі
```

---

## Tiếng Việt (`vi`)

```
Điều gì xảy ra khi AI học từ AI?
```

```
Các nhà nghiên cứu huấn luyện một mô hình AI nhỏ bằng văn bản do một mô hình AI khác viết, rồi lặp lại, rồi lại lặp lại. Chín thế hệ sau, một đoạn văn về tháp chuông nhà thờ thời trung cổ đã biến thành một danh sách thỏ rừng với những chiếc đuôi đủ màu. Trong khi đó, trên web ngày càng có nhiều văn bản do AI viết, và những văn bản đó rồi cũng đi vào dữ liệu huấn luyện của các mô hình tiếp theo. Vậy điều gì xảy ra khi AI học từ AI? Liệu nó có dần quên đi thế giới? Và nếu có, thứ gì mất đi trước tiên?

Video này tìm hiểu cơ chế của hiện tượng mà giới nghiên cứu gọi là sự sụp đổ mô hình, qua vài mô phỏng đơn giản: 10.000 từ, một đường cong hình chuông được lấy mẫu lại 1.000 lần, và một giá trị trung bình nói đúng sự thật mà vẫn gây hiểu lầm. Sau đó, video đặt câu hỏi liệu điều này có đang xảy ra với AI chúng ta dùng hôm nay hay không: tuyên bố rằng 90% internet sẽ do AI tạo ra bắt nguồn từ đâu, vì sao Microsoft cố ý huấn luyện một mô hình bằng văn bản do AI viết, và chỉ một thay đổi trong vòng lặp huấn luyện thì tạo ra khác biệt gì.

Nguồn: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (bản năm 2022 và 2024). Các mô phỏng do chúng tôi tự thực hiện.

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/what-happens-when-ai-learns-from-ai/

CHƯƠNG
00:00 Tháp nhà thờ và thỏ rừng
00:53 Mô hình quên điều gì trước tiên?
01:15 10.000 từ
02:18 Đường cong hình chuông
03:03 Giá trị trung bình không nhúc nhích
04:13 Vì sao rất khó nhận ra
04:30 Điều này có thật sự đang xảy ra?
05:09 90% mọi thứ?
06:10 Cố ý huấn luyện bằng văn bản AI
07:19 Thay thế hay giữ lại
08:11 Vì sao phần rìa quan trọng
```

---

## Čeština (`cs`)

```
Co se stane, když se AI učí od AI?
```

```
Vědci trénovali malý model AI na textu, který napsal jiný model AI, a pak to zopakovali znovu a znovu. O devět generací později se z odstavce o středověkých kostelních věžích stal seznam zajíců s barevnými ocasy. Mezitím se web plní textem, který napsala AI, a ten text končí v trénovacích datech dalších modelů. Co se tedy stane, když se AI učí od AI? Zapomíná postupně na svět? A pokud ano, co zmizí jako první?

Video na několika jednoduchých simulacích sleduje mechanismus jevu, kterému vědci říkají kolaps modelu: 10 000 slov, zvonová křivka, z níž se tisíckrát po sobě vybírá nový vzorek, a průměr, který říká pravdu, a přesto klame. Pak se ptá, jestli se něco z toho děje s AI, kterou dnes používáme: odkud se vzalo tvrzení, že 90 % internetu bude dílem AI, proč Microsoft záměrně trénoval model na textu od AI a co udělá jediná změna v trénovací smyčce.

Zdroje: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (verze z let 2022 a 2024). Simulace jsou naše vlastní.

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/what-happens-when-ai-learns-from-ai/

KAPITOLY
00:00 Kostelní věže a zajíci
00:53 Co model zapomene jako první?
01:15 10 000 slov
02:18 Zvonová křivka
03:03 Průměr, který se nehne
04:13 Proč je tak těžké si toho všimnout
04:30 Děje se to doopravdy?
05:09 90 % všeho?
06:10 Záměrné trénování na textu od AI
07:19 Nahradit, nebo nechat
08:11 Proč na okrajích záleží
```

---

## Español (`es`)

```
¿Qué pasa cuando la IA aprende de la IA?
```

```
Unos investigadores entrenaron un modelo de IA pequeño con texto escrito por otro modelo de IA, y luego lo repitieron una y otra vez. Nueve generaciones después, un párrafo sobre torres de iglesias medievales se había convertido en una lista de liebres con colas de colores. Mientras tanto, la web se está llenando de texto escrito por IA, y ese texto acaba en los datos de entrenamiento de los próximos modelos. Entonces, ¿qué pasa cuando la IA aprende de la IA? ¿Olvida poco a poco el mundo? Y si es así, ¿qué se pierde primero?

Este vídeo sigue el mecanismo detrás de lo que los investigadores llaman colapso de modelos, con unas cuantas simulaciones sencillas: 10 000 palabras, una campana de Gauss remuestreada 1000 veces y una media que dice la verdad y aun así engaña. Después se pregunta si algo de esto le está pasando a la IA que usamos hoy: de dónde salió la afirmación de que el 90 % de internet estará generado por IA, por qué Microsoft entrenó a propósito un modelo con texto escrito por IA y qué efecto tiene un solo cambio en el bucle de entrenamiento.

Fuentes: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (versiones de 2022 y 2024). Las simulaciones son nuestras.

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/what-happens-when-ai-learns-from-ai/

CAPÍTULOS
00:00 Torres de iglesia y liebres
00:53 ¿Qué olvida primero un modelo?
01:15 10 000 palabras
02:18 La campana de Gauss
03:03 La media que no se mueve
04:13 Por qué es tan difícil de detectar
04:30 ¿Está pasando de verdad?
05:09 ¿El 90 % de todo?
06:10 Entrenar con texto de IA a propósito
07:19 Sustituir o conservar
08:11 Por qué importan los extremos
```

---

## Svenska (`sv`)

```
Vad händer när AI lär sig av AI?
```

```
Forskare tränade en liten AI-modell på text som en annan AI-modell hade skrivit, och sedan upprepade de det, gång på gång. Nio generationer senare hade ett stycke om medeltida kyrktorn blivit en lista över harar med färgglada svansar. Samtidigt fylls webben av AI-skriven text, och den texten hamnar i träningsdatan för kommande modeller. Så vad händer när AI lär sig av AI? Börjar den långsamt glömma världen? Och i så fall, vad försvinner först?

Videon följer mekanismen bakom det som forskare kallar modellkollaps, med några enkla simuleringar: 10 000 ord, en klockkurva som samplas om 1 000 gånger och ett medelvärde som talar sanning men ändå vilseleder. Sedan frågar den om något av detta händer med den AI vi använder i dag: varifrån påståendet kom att 90 % av internet kommer att vara AI-genererat, varför Microsoft medvetet tränade en modell på AI-skriven text och vad en enda ändring i träningsloopen leder till.

Källor: I. Shumailov et al., AI models collapse when trained on recursively generated data, Nature 631 (2024); S. Alemohammad et al., Self-Consuming Generative Models Go MAD (2023); M. Gerstgrasser et al., Is Model Collapse Inevitable? (2024); E. Dohmatob et al., Strong Model Collapse (2024); Y. Feng et al., Beyond Model Collapse: Scaling Up with Synthesized Data Requires Verification (2024); R. Schaeffer et al., Position: Model Collapse Does Not Mean What You Think (2025); M. Abdin et al., Phi-4 Technical Report, Microsoft (2024); Graphite, AI Now Writes as Many Online Articles as Humans (2026); Europol Innovation Lab, Facing reality? Law enforcement and the challenge of deepfakes (versionerna från 2022 och 2024). Simuleringarna är våra egna.

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/what-happens-when-ai-learns-from-ai/

KAPITEL
00:00 Kyrktorn och harar
00:53 Vad glömmer en modell först?
01:15 10 000 ord
02:18 Klockkurvan
03:03 Medelvärdet som inte rör sig
04:13 Varför det är så svårt att upptäcka
04:30 Händer det på riktigt?
05:09 90 % av allt?
06:10 Medvetet tränad på AI-text
07:19 Ersätta eller behålla
08:11 Varför kanterna spelar roll
```
