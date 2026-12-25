<!-- S01 -->
W listopadzie 2026 roku
Microsoft miał dobrą wiadomość
dla użytkowników Windows 11.
Eksplorator plików, jak twierdził,
stał się znacznie szybszy.

<!-- S02 -->
Firma w końcu odkryła,
dlaczego ciągle się zawieszał,
przycinał i pokazywał
niekończące się wskaźniki ładowania.

<!-- S03 -->
A poprawka?
Dużą część pracy, która może wymagać
sieci albo dysku,
przeniesiono z wątku,
który obsługuje interfejs użytkownika.

<!-- S04 -->
Chwila.
To oni robili to
w wątku interfejsu użytkownika?

<!-- S05 -->
Najwyraźniej tak.
Sprawdzanie, czy plik jest dostępny
w OneDrive, mogło wstrzymać
ten sam wątek, który rysuje okno
i reaguje na twoje kliknięcia.

<!-- S06 -->
Dla większości programistów, którzy tworzą
aplikacje graficzne,
to jedna z pierwszych zasad,
jakich się w ogóle uczą.

<!-- S07 -->
Jak to się więc dzieje, że jedna z największych
firm programistycznych na świecie
naprawia to w 2026 roku,
w jednym ze swoich najczęściej używanych programów?
I dlaczego poprawka nie jest tak prosta jak
„po prostu użyj innego wątku”?

<!-- S08 -->
Zacznijmy od podstaw.
Większość aplikacji graficznych
ma jeden główny wątek
dla interfejsu użytkownika.

<!-- S09 -->
Obsługuje kliknięcia myszą,
klawiaturę i zdarzenia okna
oraz dba o to, żeby to,
co widzisz na ekranie, było aktualne.

<!-- S10 -->
Klikasz folder.
Aplikacja musi zauważyć kliknięcie,
otworzyć folder, pokazać jego zawartość
i być gotowa na wszystko, co zrobisz dalej.

<!-- S11 -->
Wszystko to przechodzi przez wątek UI.
A wątek może robić
tylko jedną rzecz naraz.

<!-- S12 -->
Jeśli zacznie czekać na coś powolnego,
nie może reagować na mysz,
dopóki czeka.
Okno wciąż tam jest,
ale przestaje reagować.

<!-- S13 -->
Klikasz.

<!-- S13b -->
Nic się nie dzieje.

<!-- S13c -->
Klikasz znowu.

<!-- S13d -->
Dalej nic.

<!-- S14 -->
Po mniej więcej pięciu sekundach
Windows uznaje,
że okno nie odpowiada,
i pisze to na jego pasku tytułu.

<!-- S15 -->
Twój procesor może prawie nic nie robić.
Twój SSD może być w idealnym stanie.
To bez znaczenia.
Jedyny wątek, który z tobą rozmawia,
jest zajęty czekaniem.

<!-- S16 -->
Dlatego jedna z pierwszych zasad
budowania interfejsu graficznego brzmi:
nigdy nie każ wątkowi UI czekać
na nic, co może być powolne.

<!-- S17 -->
Wolny dysk. Dysk sieciowy.
Zdalny serwer. Duże obliczenia.
Takie operacje trzeba robić gdzie indziej:
w wątku w tle
albo przez wywołanie asynchroniczne.

<!-- S18 -->
Czy zaczynałeś od C++ Buildera,
Qt, czy aplikacji na Androida,
na tę zasadę trafiłeś wcześnie.

<!-- S19 -->
Android wręcz tego pilnuje.
Jeśli główny wątek aplikacji nie odpowiada
na dane wejściowe przez około pięć sekund,
system proponuje jej zamknięcie.

<!-- S20 -->
Bo użytkowników nie obchodzi,
jak ważna jest ta praca.
Jeśli kliknięcie nic nie robi,
aplikacja wydaje się zepsuta.

<!-- S21 -->
To czemu po prostu nie przenieść
wszystkich czasochłonnych operacji do innego wątku
i mieć spokój?

<!-- S22 -->
Bo wątek w tle
może znaleźć odpowiedź,
ale nie może tak po prostu sięgnąć do okna
i go zmienić.
Musi przekazać wynik
z powrotem do wątku UI.

<!-- S23 -->
A zanim odpowiedź dotrze,
może już nie być potrzebna.
Możesz już być
w innym folderze.
Program musi to zauważyć
i odrzucić starą odpowiedź.

<!-- S24 -->
W międzyczasie interfejs
musi coś pokazywać.
Element zastępczy. Kółko ładowania.
Pozycję menu z napisem „ładowanie”.

<!-- S25 -->
Przeniesienie pracy do innego wątku
to ta łatwa część.
Trudne jest zaprojektowanie tego,
co ma się dziać w chwili,
kiedy jeszcze nie znasz odpowiedzi.

<!-- S26 -->
Zapamiętaj to,
bo właśnie tu
Eksplorator plików miał problem.

<!-- S27 -->
Wyjaśnił to Ian LeGrow,
wiceprezes Microsoftu
odpowiedzialny za rdzeń Windows,
odpowiadając na pytania na Microsoft Ignite.

<!-- S28 -->
Jednym z przykładów było pytanie,
które Eksplorator ciągle sobie zadawał.
Słowami LeGrowa:
„Och, czy ten plik z OneDrive
jest dostępny, czy nie?
Sprawdzę to przez sieć”.

<!-- S29 -->
Pomyśl, co to oznacza.
Otwierasz folder.
Niektóre pliki w nim
mogą istnieć tylko w chmurze.

<!-- S30 -->
Sprawdzenie tego może wymagać dostępu do sieci.
A jeśli to sprawdzenie odbywa się w wątku UI,
całe okno czeka na odpowiedź.

<!-- S31 -->
LeGrow wspomniał też o sprawdzaniu dysku
i innych operacjach,
które mogą wymagać dostępu
do pamięci masowej albo sieci.

<!-- S32 -->
To samo działo się
w menu kontekstowym.
Niektóre jego pozycje
pokazywały „ładowanie, ładowanie,
ładowanie, ładowanie”,
bo pobierały coś
z sieci.

<!-- S33 -->
Jak opisał to
serwis technologiczny Windows Latest,
menu rosło
i przesuwało się pod kursorem,
w miarę jak wczytywały się te pozycje,
więc ludzie klikali niewłaściwą pozycję.

<!-- S34 -->
To ta trudna część, o której była mowa.
Menu pojawiło się,
zanim wiedziało, co w nim będzie,
a potem jego pozycje się przestawiły
tuż pod kursorem.

<!-- S35 -->
To nie tylko działa powoli.
Korzystanie z tego jest po prostu nieprzyjemne.

<!-- S36 -->
LeGrow opisał tę poprawkę
jako gruntowne porządki.
Wiele rzeczy, które mogą wymagać
sieci albo sprawdzenia dysku,
przeniesiono do osobnych wątków.

<!-- S37 -->
Microsoft twierdzi, że w ten sposób pozbył się
około 80%
rzeczy powodujących zawieszanie się Eksploratora.

<!-- S38 -->
Zwróć uwagę, co oznacza ta liczba.
Nie oznacza, że Eksplorator
jest o 80% szybszy.
Oznacza, że 80%
przyczyn zawieszeń
zniknęło.

<!-- S39 -->
Część zawieszeń więc zostaje.
I jak dotąd nikt spoza Microsoftu
nie zmierzył,
jak bardzo to naprawdę pomaga.

<!-- S40 -->
Mimo to spójrz, czym jest ta poprawka.
Nie nowym silnikiem renderowania.
Nie nowym systemem plików.
Przeniesieniem czasochłonnych operacji z wątku,
który utrzymuje okno przy życiu.

<!-- S41 -->
Jak więc ta praca
w ogóle się tam znalazła?
Nie musimy zgadywać.
LeGrow powiedział to wprost:

<!-- S42 -->
„Z czasem stało się tak,
że do wątku UI dodawano rzeczy,
których nie powinno tam być”.

<!-- S43 -->
Z czasem.
Nikt nie usiadł i nie zdecydował,
że interfejs
będzie czekał na sieć.

<!-- S43b -->
Firma z takimi pieniędzmi
i doświadczeniem
nie zapomniała po prostu zasady,
której początkujący uczą się na samym początku.
Oddalała się od niej
z każdym kolejnym drobnym dodatkiem.

<!-- S44 -->
Eksplorator plików ma za sobą dziesięciolecia historii.
To nie jest tylko okno,
które pokazuje pliki na twoim SSD.

<!-- S45 -->
Obsługuje lokalizacje sieciowe,
pamięć w chmurze, podglądy,
szczegóły plików i menu kontekstowe
oraz wiele innych części Windows.

<!-- S46 -->
Każdą z nich ktoś
w którymś momencie dodał,
a każdy taki dodatek
pewnie sam w sobie wyglądał niewinnie.

<!-- S47 -->
Ktoś idzie na skróty.
Zależność staje się trwała.
Komponent, który na początku był prosty,
w końcu odpowiada
za dziesięć niezwiązanych ze sobą rzeczy.

<!-- S48 -->
Jeden komponent wywołuje drugi.
Ten z kolei zwraca się do kolejnego.
A gdzieś dalej w tym łańcuchu
niewinnie wyglądające wywołanie
czeka na sieć.

<!-- S49 -->
Wszystko nadal działa,
przynajmniej zwykle,
więc nikt nie chce ryzykować
i czegokolwiek tam ruszać.

<!-- S50 -->
I ludzie to zauważyli.
W 2021 roku, jeszcze przed premierą Windows 11,
jeden z testerów na forach samego Microsoftu
pisał, że foldery OneDrive w Eksploratorze
otwierają się całą wieczność
i czasem się zawieszają.

<!-- S51 -->
Microsoft próbował sprawić,
żeby Eksplorator wydawał się szybszy.
W 2025 roku zaczął testować
ładowanie Eksploratora w tle,
zanim w ogóle go otworzysz.
A w czerwcu 2026 roku
aktualizacja przyspieszyła jego uruchamianie.

<!-- S52 -->
Dzięki temu okno pojawia się wcześniej.
Ale to nie pomaga,
kiedy klikasz plik prawym przyciskiem,
a pozycja menu musi najpierw
pobrać coś z sieci.

<!-- S53 -->
Jest różnica
między tym, żeby aplikacja
wyglądała na szybszą,
a usunięciem przyczyny,
dla której ciągle się zacina.

<!-- S54 -->
I tu robi się
ciekawiej niż z wątkami.
Nie ma nic złego w tym,
że Eksplorator plików wie o OneDrive.

<!-- S55 -->
Pokazanie małej ikonki chmurki
obok pliku to integracja.
Właśnie tego oczekujesz
od nowoczesnego menedżera plików.

<!-- S56 -->
Problem zaczyna się wtedy,
gdy od tego, czy OneDrive odpowie,
zależy, czy Eksplorator
może odpowiedzieć tobie.
To już nie jest integracja.
To jest zależność.

<!-- S57 -->
Menedżer plików może współpracować
z usługą w chmurze.
Nie powinien jednak jej potrzebować
tylko po to, żeby otworzyć folder
albo pokazać menu.

<!-- S58 -->
Pytaj chmurę, jak najbardziej.
Ale na nią nie czekaj.
Pokaż to, co już wiesz,
a resztę uzupełnij,
kiedy przyjdzie odpowiedź.

<!-- S59 -->
Jeśli sieć jest wolna,
ikonka chmurki może pojawić się
chwilę później.
Okno nie powinno.

<!-- S60 -->
Prawdziwym problemem nie było więc to,
że Microsoft
nie wiedział, jak sprawić,
żeby Eksplorator plików był szybki.

<!-- S61 -->
Microsoft robi Windows,
narzędzia, w których ludzie
tworzą aplikacje dla Windows,
i dokumentację,
która mówi im,
żeby nie blokowali wątku UI.

<!-- S62 -->
Problem polegał na tym,
że podstawowej zasady inżynierskiej
nie pilnowano konsekwentnie,
w miarę jak oprogramowanie się rozwijało.

<!-- S63 -->
Interfejs, który szybko reaguje,
nie powinien być czymś, co się ogłasza
jako poprawę wydajności.
Powinien być wymaganiem,
które musi spełnić każda nowa funkcja.

<!-- S64 -->
Czasem najlepsze ulepszenie
to nie kolejna funkcja.
Nie kolejny asystent,
kolejny panel z rekomendacjami
ani kolejne przeprojektowane menu.

<!-- S65 -->
Czasem chodzi po prostu o to,
żeby aplikacja, kiedy ktoś kliknie folder,
nie spędzała
kolejnych trzech sekund
na czekaniu na sieć.

<!-- S66 -->
Microsoft twierdzi,
że w Eksploratorze w dużej mierze już to zrobił.
Jeśli to się sprawdzi, to dobra wiadomość.
Zobaczymy, jakie to zrobi wrażenie,
kiedy dotrze do wszystkich.

<!-- S67 -->
Ale ta lekcja wykracza
poza jeden menedżer plików.
Oprogramowanie nie zachowuje jakości
tylko dlatego, że każda funkcja działa.
Zachowuje ją, kiedy zasady
dotyczą setnej funkcji
tak samo jak pierwszej.

<!-- S68 -->
Mam więc dla ciebie pytanie.
Który program na twoim komputerze
wciąż się zawiesza, choć nie powinien,
i jak myślisz,
na co czeka?
Napisz mi w komentarzach.
