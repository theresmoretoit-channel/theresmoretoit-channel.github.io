# Lokalizace — 179 „Why Did Windows File Explorer Keep Freezing?“

Třináct překladů titulu a popisu; anglický originál je v `youtube.md`. Nahrává `tools/lokalizace.py`.

**Co se NEPŘEKLÁDÁ:**

- vlastní jména: Microsoft, Windows 11, Ignite, OneDrive, Ian LeGrow (uk *Ян ЛеҐроу* jako ve scénáři);
  ve zdrojích **jména autorů, institucí, názvy prací a médií** (I. LeGrow, R. Seiler, BRK396, Windows Latest,
  Windows Insider Blog, Microsoft Learn, Android Developers, KB5095093, Microsoft Tech Community);
  přeložené je jen úvodní slovo „Sources:“;
- **časy kapitol** (beze změny proti `youtube.md`, z `work/timing.json`); názvy kapitol se překládají;
- **odstavec o titulcích a americké stopě** — vložen doslova z tabulky v `docs/zverejneni.md`;
- **řádek s odkazem na web** — doplní `tools/odkaz_web.py`, ručně se nepíše;
- tagy (YouTube je per jazyk nemá).

**Registr:** podle `script.<kód>.md` — cs tyká, de/sv `du`, fr `tu`, es `tú`, it `tu`, pl `ty`, uk `ти`,
tr `sen`, id `kamu`; pt-BR `você`, fi `sinä`, vi `bạn` (popis diváka neoslovuje).
**Název programu podle lokalizovaných Windows a scénářů:** Resurssienhallinta / Explorateur de fichiers /
File Explorer (id, vi) / Esplora file / Datei-Explorer / Eksplorator plików / Explorador de Arquivos /
Dosya Gezgini / Провідник / Průzkumník / Explorador de archivos / Utforskaren.
**„Not Responding“** v popisu podle lokalizovaného Windows tam, kde ho znám (de *Keine Rückmeldung*,
fr *ne répond pas*, cs *nereaguje*…). Jediné číslo je *80 %* (v kapitole), zápis podle zvyku jazyka.

---

## Suomi (`fi`)

```
Miksi Windowsin Resurssienhallinta jumittui jatkuvasti?
```

```
Marraskuussa 2026 Microsoft ilmoitti, että Windows 11:n Resurssienhallinta oli muuttunut huomattavasti nopeammaksi. Yhtiö oli vihdoin selvittänyt, miksi ohjelma jumittui jatkuvasti, ja korjaus oli yllättävä: työ, joka saattaa tarvita verkkoa tai levyä, siirrettiin pois säikeestä, joka pyörittää käyttöliittymää. Se on yksi ensimmäisistä säännöistä, jotka ohjelmoijat oppivat.

Tämä video selittää, mikä käyttöliittymäsäie on, miksi ikkuna ”ei vastaa”, vaikka suoritin on lähes jouten, miksi aikaa vievän työn siirtäminen toiseen säikeeseen on vasta se helppo osa, mitä Microsoftin Ian LeGrow kertoi Ignitessa siitä, miten se työ alun perin päätyi sinne, ja missä kohtaa integraatio pilvipalveluun muuttuu riippuvuudeksi.

Lähteet I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Tekstitykset on kirjoitettu tätä videota varten, ei luotu automaattisesti. Toisena ääniraitana on amerikanenglanti.

Koko teksti, lähteet ja käännökset: https://theresmoretoit-channel.github.io/fi/videos/why-did-file-explorer-keep-freezing/

LUVUT
00:00 Microsoftin hyvät uutiset
00:59 Yksi säie käyttöliittymälle
01:38 Ei vastaa
02:49 Miksei vain toista säiettä?
03:38 ”Onko se OneDrive-tiedosto saatavilla?”
04:22 Ladataan, ladataan, ladataan
04:56 80 % jumien syistä
05:42 Miten se päätyi sinne?
07:03 Nopeammalta näyttäminen vai korjaus
07:49 Integraatio vai riippuvuus
08:41 Sääntö, ei ominaisuus
09:40 Sadas ominaisuus
```

## Français (`fr`)

```
Pourquoi l'Explorateur de fichiers de Windows se figeait-il sans arrêt ?
```

```
En novembre 2026, Microsoft a annoncé que l'Explorateur de fichiers de Windows 11 était devenu nettement plus rapide. L'entreprise avait enfin découvert pourquoi il n'arrêtait pas de se figer, et la correction avait de quoi surprendre : le travail qui peut nécessiter le réseau ou le disque a été retiré du thread qui fait tourner l'interface utilisateur. C'est l'une des toutes premières règles qu'apprennent les programmeurs.

Cette vidéo explique ce qu'est le thread d'interface, pourquoi une fenêtre « ne répond pas » alors que le processeur est presque inactif, pourquoi déplacer les opérations longues vers un autre thread n'est que la partie facile, ce qu'Ian LeGrow, de Microsoft, a dit à Ignite sur la façon dont ces opérations s'étaient retrouvées là, et à quel moment l'intégration d'un service cloud devient une dépendance.

Sources : I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Les sous-titres sont écrits pour cette vidéo, pas générés automatiquement. Une piste audio en anglais américain est disponible en seconde piste.

Transcription complète, sources et traductions : https://theresmoretoit-channel.github.io/fr/videos/why-did-file-explorer-keep-freezing/

CHAPITRES
00:00 La bonne nouvelle de Microsoft
00:59 Un seul thread pour l'interface
01:38 Ne répond pas
02:49 Pourquoi pas simplement un autre thread ?
03:38 « Ce fichier OneDrive est-il disponible ? »
04:22 Chargement, chargement, chargement
04:56 80 % des blocages
05:42 Comment c'est arrivé là ?
07:03 Paraître plus rapide ou être corrigé
07:49 Intégration ou dépendance
08:41 Une règle, pas une fonction
09:40 La centième fonction
```

## Bahasa Indonesia (`id`)

```
Kenapa File Explorer Windows Terus Macet?
```

```
Pada November 2026, Microsoft mengumumkan bahwa File Explorer di Windows 11 sudah jauh lebih cepat. Microsoft akhirnya tahu kenapa program itu terus macet, dan perbaikannya mengejutkan: pekerjaan yang mungkin butuh jaringan atau disk dipindahkan dari thread yang menjalankan antarmuka pengguna. Itu salah satu aturan pertama yang dipelajari programmer.

Video ini menjelaskan apa itu thread UI, kenapa sebuah jendela "tidak merespons" padahal prosesornya hampir menganggur, kenapa memindahkan pekerjaan yang makan waktu ke thread lain baru bagian yang mudah, apa yang dikatakan Ian LeGrow dari Microsoft di Ignite tentang bagaimana pekerjaan itu bisa sampai di sana, dan kapan integrasi dengan layanan cloud berubah menjadi ketergantungan.

Sumber: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Subtitel ditulis khusus untuk video ini, bukan dibuat secara otomatis. Tersedia juga trek audio kedua dalam bahasa Inggris Amerika.

Transkrip lengkap, sumber, dan terjemahan: https://theresmoretoit-channel.github.io/id/videos/why-did-file-explorer-keep-freezing/

BAB
00:00 Kabar baik dari Microsoft
00:59 Satu thread untuk antarmuka
01:38 Tidak merespons
02:49 Kenapa tidak pakai thread lain saja?
03:38 "File OneDrive itu tersedia atau tidak?"
04:22 Memuat, memuat, memuat
04:56 80% penyebab macet
05:42 Bagaimana bisa sampai di sana?
07:03 Terlihat lebih cepat vs. benar-benar diperbaiki
07:49 Integrasi atau ketergantungan
08:41 Aturan, bukan fitur
09:40 Fitur keseratus
```

## Italiano (`it`)

```
Perché Esplora file di Windows continuava a bloccarsi?
```

```
A novembre 2026 Microsoft ha annunciato che Esplora file di Windows 11 era diventato molto più veloce. L'azienda aveva finalmente scoperto perché continuava a bloccarsi, e la soluzione era sorprendente: il lavoro che può richiedere la rete o il disco è stato spostato fuori dal thread che gestisce l'interfaccia utente. È una delle primissime regole che imparano i programmatori.

Questo video spiega che cos'è il thread dell'interfaccia, perché una finestra «non risponde» mentre il processore è quasi inattivo, perché spostare le operazioni lunghe in un altro thread è solo la parte facile, che cosa ha detto Ian LeGrow di Microsoft a Ignite su come quelle operazioni ci fossero finite, e quando l'integrazione con un servizio cloud diventa dipendenza.

Fonti: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

I sottotitoli sono scritti per questo video, non generati automaticamente. Come seconda traccia audio è disponibile l’inglese americano.

Trascrizione completa, fonti e traduzioni: https://theresmoretoit-channel.github.io/it/videos/why-did-file-explorer-keep-freezing/

CAPITOLI
00:00 La buona notizia di Microsoft
00:59 Un solo thread per l'interfaccia
01:38 Non risponde
02:49 Perché non usare un altro thread?
03:38 «Quel file di OneDrive è disponibile?»
04:22 Caricamento, caricamento, caricamento
04:56 L'80% dei blocchi
05:42 Come ci è finito?
07:03 Sembrare più veloce o essere sistemato
07:49 Integrazione o dipendenza
08:41 Una regola, non una funzione
09:40 La centesima funzione
```

## Deutsch (`de`)

```
Warum ist der Datei-Explorer von Windows ständig eingefroren?
```

```
Im November 2026 kündigte Microsoft an, dass der Datei-Explorer in Windows 11 deutlich schneller geworden sei. Das Unternehmen hatte endlich herausgefunden, warum das Programm ständig einfror, und die Lösung überrascht: Arbeit, die womöglich das Netzwerk oder die Festplatte braucht, wurde aus dem Thread verlagert, der die Benutzeroberfläche betreibt. Das ist eine der ersten Regeln, die Programmierer lernen.

Dieses Video erklärt, was der UI-Thread ist, warum ein Fenster „Keine Rückmeldung“ meldet, während der Prozessor fast untätig ist, warum das Verlagern zeitaufwendiger Arbeit in einen anderen Thread nur der einfache Teil ist, was Ian LeGrow von Microsoft auf der Ignite darüber gesagt hat, wie diese Arbeit überhaupt dorthin kam, und wann aus der Integration eines Cloud-Dienstes eine Abhängigkeit wird.

Quellen: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Die Untertitel wurden für dieses Video geschrieben, nicht automatisch erzeugt. Als zweite Tonspur steht amerikanisches Englisch bereit.

Vollständiger Text, Quellen und Übersetzungen: https://theresmoretoit-channel.github.io/de/videos/why-did-file-explorer-keep-freezing/

KAPITEL
00:00 Gute Nachrichten von Microsoft
00:59 Ein Thread für die Oberfläche
01:38 Keine Rückmeldung
02:49 Warum nicht einfach ein anderer Thread?
03:38 „Ist diese OneDrive-Datei verfügbar?“
04:22 Wird geladen, wird geladen, wird geladen
04:56 80 Prozent der Hänger
05:42 Wie kam das dorthin?
07:03 Schneller wirken oder repariert sein
07:49 Integration oder Abhängigkeit
08:41 Eine Regel, keine Funktion
09:40 Die hundertste Funktion
```

## Polski (`pl`)

```
Dlaczego Eksplorator plików Windows ciągle się zawieszał?
```

```
W listopadzie 2026 roku Microsoft ogłosił, że Eksplorator plików w Windows 11 stał się znacznie szybszy. Firma w końcu odkryła, dlaczego program ciągle się zawieszał, a poprawka zaskakuje: pracę, która może wymagać sieci albo dysku, przeniesiono z wątku obsługującego interfejs użytkownika. To jedna z pierwszych zasad, jakich uczą się programiści.

Ten film wyjaśnia, czym jest wątek interfejsu, dlaczego okno „nie odpowiada”, choć procesor prawie nic nie robi, dlaczego przeniesienie czasochłonnej pracy do innego wątku to dopiero łatwa część, co Ian LeGrow z Microsoftu powiedział na Ignite o tym, jak ta praca w ogóle się tam znalazła, i kiedy integracja z usługą w chmurze zamienia się w zależność.

Źródła: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Napisy są pisane do tego filmu, nie generowane automatycznie. Jako druga ścieżka dźwiękowa dostępny jest angielski amerykański.

Pełna transkrypcja, źródła i tłumaczenia: https://theresmoretoit-channel.github.io/pl/videos/why-did-file-explorer-keep-freezing/

ROZDZIAŁY
00:00 Dobra wiadomość od Microsoftu
00:59 Jeden wątek dla interfejsu
01:38 Nie odpowiada
02:49 Czemu nie po prostu inny wątek?
03:38 „Czy ten plik z OneDrive jest dostępny?”
04:22 Ładowanie, ładowanie, ładowanie
04:56 80% przyczyn zawieszeń
05:42 Jak to się tam znalazło?
07:03 Wyglądać na szybszy czy być naprawionym
07:49 Integracja czy zależność
08:41 Zasada, nie funkcja
09:40 Setna funkcja
```

## Português (Brasil) (`pt-BR`)

```
Por que o Explorador de Arquivos do Windows vivia travando?
```

```
Em novembro de 2026, a Microsoft anunciou que o Explorador de Arquivos do Windows 11 tinha ficado bem mais rápido. A empresa finalmente tinha descoberto por que o programa vivia travando, e a correção surpreende: o trabalho que pode precisar da rede ou do disco foi tirado da thread que roda a interface do usuário. Essa é uma das primeiras regras que programadores aprendem.

Este vídeo explica o que é a thread da interface, por que uma janela "não está respondendo" enquanto o processador está quase ocioso, por que passar o trabalho demorado para outra thread é só a parte fácil, o que Ian LeGrow, da Microsoft, disse no Ignite sobre como esse trabalho foi parar lá, e quando a integração com um serviço de nuvem vira dependência.

Fontes: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

As legendas foram escritas para este vídeo, não geradas automaticamente. Como segunda faixa de áudio está disponível o inglês americano.

Transcrição completa, fontes e traduções: https://theresmoretoit-channel.github.io/pt-br/videos/why-did-file-explorer-keep-freezing/

CAPÍTULOS
00:00 A boa notícia da Microsoft
00:59 Uma thread para a interface
01:38 Não está respondendo
02:49 Por que não só usar outra thread?
03:38 "Esse arquivo do OneDrive está disponível?"
04:22 Carregando, carregando, carregando
04:56 80% dos travamentos
05:42 Como isso foi parar lá?
07:03 Parecer mais rápido ou estar corrigido
07:49 Integração ou dependência
08:41 Uma regra, não um recurso
09:40 O centésimo recurso
```

## Türkçe (`tr`)

```
Windows Dosya Gezgini neden sürekli donuyordu?
```

```
Kasım 2026'da Microsoft, Windows 11'deki Dosya Gezgini'nin belirgin şekilde hızlandığını duyurdu. Şirket sonunda programın neden sürekli donduğunu bulmuştu ve çözüm şaşırtıcıydı: ağa ya da diske ihtiyaç duyabilecek işler, kullanıcı arayüzünü çalıştıran iş parçacığından başka yere taşındı. Bu, programcıların öğrendiği ilk kurallardan biridir.

Bu video, arayüz iş parçacığının ne olduğunu, işlemci neredeyse boştayken bir pencerenin neden "yanıt vermiyor" dediğini, zaman alan işleri başka bir iş parçacığına taşımanın neden sadece kolay kısım olduğunu, Microsoft'tan Ian LeGrow'un Ignite'ta o işlerin oraya en başta nasıl girdiği hakkında ne söylediğini ve bir bulut hizmetiyle entegrasyonun ne zaman bağımlılığa dönüştüğünü anlatıyor.

Kaynaklar: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Altyazılar bu video için yazıldı, otomatik olarak oluşturulmadı. İkinci ses parçası olarak Amerikan İngilizcesi de mevcut.

Metnin tamamı, kaynaklar ve çeviriler: https://theresmoretoit-channel.github.io/tr/videos/why-did-file-explorer-keep-freezing/

BÖLÜMLER
00:00 Microsoft'tan iyi haber
00:59 Arayüz için tek bir iş parçacığı
01:38 Yanıt vermiyor
02:49 Neden basitçe başka bir iş parçacığı kullanmıyoruz?
03:38 "O OneDrive dosyası mevcut mu?"
04:22 Yükleniyor, yükleniyor, yükleniyor
04:56 Donmaların %80'i
05:42 Oraya nasıl girdi?
07:03 Daha hızlı görünmek mi, düzelmek mi
07:49 Entegrasyon mu, bağımlılık mı
08:41 Özellik değil, kural
09:40 Yüzüncü özellik
```

## Українська (`uk`)

```
Чому Провідник Windows постійно зависав?
```

```
У листопаді 2026 року Microsoft оголосив, що Провідник у Windows 11 став помітно швидшим. Компанія нарешті з'ясувала, чому програма постійно зависала, і виправлення дивує: роботу, якій може знадобитися мережа чи диск, винесли з потоку, що обслуговує інтерфейс користувача. Це одне з перших правил, які вивчають програмісти.

Це відео пояснює, що таке потік інтерфейсу, чому вікно «не відповідає», хоча процесор майже нічого не робить, чому перенесення тривалої роботи в інший потік — це лише легка частина, що Ян ЛеҐроу з Microsoft сказав на Ignite про те, як ця робота взагалі там опинилася, і коли інтеграція з хмарним сервісом перетворюється на залежність.

Джерела: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Субтитри написані для цього відео, а не згенеровані автоматично. Також доступна друга звукова доріжка — американською англійською.

Повний текст, джерела та переклади: https://theresmoretoit-channel.github.io/uk/videos/why-did-file-explorer-keep-freezing/

РОЗДІЛИ
00:00 Добра новина від Microsoft
00:59 Один потік для інтерфейсу
01:38 Не відповідає
02:49 Чому б не взяти інший потік?
03:38 «Той файл з OneDrive доступний?»
04:22 Завантаження, завантаження, завантаження
04:56 80 % причин зависань
05:42 Як воно там опинилося?
07:03 Здаватися швидшим чи бути виправленим
07:49 Інтеграція чи залежність
08:41 Правило, а не функція
09:40 Сота функція
```

## Tiếng Việt (`vi`)

```
Vì sao File Explorer của Windows cứ bị đơ?
```

```
Tháng 11 năm 2026, Microsoft thông báo File Explorer trên Windows 11 đã nhanh hơn đáng kể. Công ty cuối cùng đã tìm ra vì sao chương trình này cứ bị đơ, và cách sửa khá bất ngờ: những việc có thể cần đến mạng hoặc ổ đĩa đã được chuyển ra khỏi luồng chạy giao diện người dùng. Đó là một trong những quy tắc đầu tiên mà lập trình viên học được.

Video này giải thích luồng giao diện là gì, vì sao một cửa sổ "không phản hồi" trong khi bộ xử lý gần như rảnh rỗi, vì sao chuyển các tác vụ mất nhiều thời gian sang một luồng khác mới chỉ là phần dễ, Ian LeGrow của Microsoft đã nói gì tại Ignite về việc ban đầu các tác vụ này được đưa vào luồng giao diện như thế nào, và khi nào việc tích hợp với một dịch vụ đám mây trở thành sự phụ thuộc.

Nguồn: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Phụ đề được viết riêng cho video này, không phải tạo tự động. Có thể chọn tiếng Anh Mỹ ở bản âm thanh thứ hai.

Toàn văn, nguồn và bản dịch: https://theresmoretoit-channel.github.io/vi/videos/why-did-file-explorer-keep-freezing/

CHƯƠNG
00:00 Tin vui từ Microsoft
00:59 Một luồng cho giao diện
01:38 Không phản hồi
02:49 Sao không dùng luồng khác là xong?
03:38 "Tệp OneDrive đó có sẵn không?"
04:22 Đang tải, đang tải, đang tải
04:56 80% nguyên nhân gây treo
05:42 Nó lọt vào đó bằng cách nào?
07:03 Trông nhanh hơn hay đã được sửa
07:49 Tích hợp hay phụ thuộc
08:41 Một quy tắc, không phải tính năng
09:40 Tính năng thứ một trăm
```

## Čeština (`cs`)

```
Proč Průzkumník ve Windows pořád zamrzal?
```

```
V listopadu 2026 Microsoft oznámil, že Průzkumník souborů ve Windows 11 je podstatně rychlejší. Firma konečně zjistila, proč pořád zamrzal, a oprava překvapí: operace, ke kterým může být potřeba síť nebo disk, přesunuli pryč z vlákna, které obsluhuje uživatelské rozhraní. To je jedno z prvních pravidel, která se programátoři učí.

Video vysvětluje, co je UI vlákno, proč okno „nereaguje“, i když procesor skoro zahálí, proč je přesunout časově náročné operace do jiného vlákna jen ta snadná část, co řekl Ian LeGrow z Microsoftu na Ignite o tom, jak se ty operace do vlákna vůbec dostaly, a kdy se z integrace s cloudovou službou stává závislost.

Zdroje: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Titulky jsou psané pro tohle video, ne strojový přepis. Jako druhá zvuková stopa je k dispozici americká angličtina.

Celý text, zdroje a překlady: https://theresmoretoit-channel.github.io/cs/videos/why-did-file-explorer-keep-freezing/

KAPITOLY
00:00 Dobrá zpráva od Microsoftu
00:59 Jedno vlákno pro rozhraní
01:38 Nereaguje
02:49 Proč prostě nepoužít další vlákno?
03:38 „Je ten soubor na OneDrivu dostupný?“
04:22 Načítání, načítání, načítání
04:56 80 % příčin zamrzání
05:42 Jak se to tam dostalo?
07:03 Vypadat rychleji, nebo být opravený
07:49 Integrace, nebo závislost
08:41 Pravidlo, ne funkce
09:40 Stá funkce
```

## Español (`es`)

```
¿Por qué el Explorador de archivos de Windows se congelaba una y otra vez?
```

```
En noviembre de 2026, Microsoft anunció que el Explorador de archivos de Windows 11 se había vuelto bastante más rápido. La empresa por fin había descubierto por qué el programa se congelaba una y otra vez, y la solución sorprende: el trabajo que puede necesitar la red o el disco se sacó del hilo que ejecuta la interfaz de usuario. Es una de las primeras reglas que aprenden los programadores.

Este vídeo explica qué es el hilo de la interfaz, por qué una ventana «no responde» mientras el procesador está casi inactivo, por qué pasar a otro hilo las tareas que tardan es solo la parte fácil, qué dijo Ian LeGrow, de Microsoft, en Ignite sobre cómo acabaron ahí esas tareas, y cuándo la integración con un servicio en la nube se convierte en dependencia.

Fuentes: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Los subtítulos están escritos para este vídeo, no generados automáticamente. Como segunda pista de audio está disponible el inglés americano.

Transcripción completa, fuentes y traducciones: https://theresmoretoit-channel.github.io/es/videos/why-did-file-explorer-keep-freezing/

CAPÍTULOS
00:00 La buena noticia de Microsoft
00:59 Un hilo para la interfaz
01:38 No responde
02:49 ¿Por qué no usar otro hilo y listo?
03:38 «¿Ese archivo de OneDrive está disponible?»
04:22 Cargando, cargando, cargando
04:56 El 80 % de los bloqueos
05:42 ¿Cómo llegó ahí?
07:03 Parecer más rápido o estar arreglado
07:49 Integración o dependencia
08:41 Una regla, no una función
09:40 La función número cien
```

## Svenska (`sv`)

```
Varför frös Utforskaren i Windows hela tiden?
```

```
I november 2026 meddelade Microsoft att Utforskaren i Windows 11 hade blivit betydligt snabbare. Företaget hade äntligen kommit fram till varför programmet hela tiden frös, och lösningen överraskar: arbete som kan behöva nätverket eller disken flyttades bort från tråden som kör användargränssnittet. Det är en av de första regler som programmerare lär sig.

Den här videon förklarar vad UI-tråden är, varför ett fönster ”inte svarar” medan processorn nästan står still, varför det bara är den enkla delen att flytta tidskrävande arbete till en annan tråd, vad Microsofts Ian LeGrow sa på Ignite om hur det arbetet hamnade där från början, och när integration med en molntjänst blir ett beroende.

Källor: I. LeGrow and R. Seiler, Raising the Bar for Windows Quality, Microsoft Ignite 2026 (session BRK396 and its transcript); Windows Latest (2026); Windows Insider Blog (2025, 2026); Microsoft Learn, Preventing Hangs in Windows Applications; Microsoft Learn, Keep the UI thread responsive; Android Developers, ANRs; Microsoft Support, KB5095093 (2026); Microsoft Tech Community (2021).

Undertexterna är skrivna för den här videon, inte automatgenererade. Som andra ljudspår finns amerikansk engelska.

Hela texten, källor och översättningar: https://theresmoretoit-channel.github.io/sv/videos/why-did-file-explorer-keep-freezing/

KAPITEL
00:00 Microsofts goda nyheter
00:59 En tråd för gränssnittet
01:38 Svarar inte
02:49 Varför inte bara en annan tråd?
03:38 ”Är den där OneDrive-filen tillgänglig?”
04:22 Laddar, laddar, laddar
04:56 80 procent av låsningarna
05:42 Hur hamnade det där?
07:03 Se snabbare ut eller vara åtgärdad
07:49 Integration eller beroende
08:41 En regel, inte en funktion
09:40 Den hundrade funktionen
```
