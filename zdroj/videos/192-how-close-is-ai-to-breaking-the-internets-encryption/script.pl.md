<!-- S01 -->
W listopadzie 2026 w sieci rozeszła się plotka.
Jedno z dużych laboratoriów AI, jak głosiła,
po cichu złamało RSA,
jeden z najstarszych zamków,
których internet wciąż używa.

<!-- S02 -->
Elon Musk odpisał:
„Słyszałem to od kilku osób”.
Pewien znany informatyk napisał,
że jest „praktycznie pewien”,
że laboratoria trzymają w zanadrzu sensacje
dotyczące kryptografii.

<!-- S03 -->
Potem, 2 grudnia,
Biały Dom, NSA i CISA
wydały wspólne oświadczenie.
Amerykańskie firmy AI, jak czytamy,
zgłosiły odkrycia,
które mają wpływ na część kryptografii
używanej obecnie.

<!-- S04 -->
Której kryptografii?
Tego nie ujawniono.

<!-- S05 -->
Więc jak blisko złamania szyfrowania
internetu jest AI?
Zacznijmy od tej części,
którą naprawdę da się zmierzyć.

<!-- S06 -->
We wrześniu 2026
padł publiczny rekord.
Badacz korzystający z Claude'a,
modelu AI firmy Anthropic,
na komputerach Anthropic,
rozłożył na czynniki największą liczbę RSA,
jaką kiedykolwiek publicznie rozłożono.

<!-- S08 -->
Żeby zrozumieć, co oznacza ten rekord,
musimy zobaczyć, czym właściwie jest RSA.

<!-- S09 -->
Weź dwie liczby pierwsze
i pomnóż je przez siebie.
To proste.
Telefon zrobi to nawet z ogromnymi liczbami
w ułamku sekundy.

<!-- S10 -->
A teraz zrób to od tyłu.
Oto iloczyn.
Znajdź te dwie liczby pierwsze.

<!-- S11 -->
Dla 15 to 3 razy 5.
Dla liczby, która ma 617 cyfr,
nikt nie zna szybkiego sposobu.

<!-- S11b -->
Dlaczego to muszą być liczby pierwsze?
Liczby pierwszej nie da się rozłożyć
na iloczyn mniejszych liczb.
Więc iloczyn dwóch dużych liczb pierwszych
rozkłada się tylko na jeden sposób:
z powrotem na te same dwie.
Nie ma żadnego małego dzielnika, który dałoby się znaleźć najpierw.

<!-- S11c -->
I nie da się po prostu wypróbować wszystkich.
Ile jest liczb pierwszych tej wielkości?
Mniej więcej jedynka i 305 zer.
To o wiele więcej, niż jest atomów
w całym wszechświecie.

<!-- S12 -->
Na tym polega cały trik.
Duża liczba jest publiczna.
Dwie liczby pierwsze pozostają tajne.
Kto je zna, może podpisywać się za ciebie
i czytać to, co ktoś ci wysłał.

<!-- S13 -->
Taka 617-cyfrowa liczba
nazywa się RSA-2048.
Klucze tej wielkości wciąż są w codziennym użyciu,
na przykład w wielu certyfikatach,
którymi strony internetowe dowodzą, kim są.

<!-- S14 -->
Więc najbardziej bezpośredni sposób na złamanie RSA
to rozłożyć tę publiczną liczbę
z powrotem na dwie liczby pierwsze.
Tego właśnie dotyczą te rekordy.

<!-- S15 -->
Ludzie próbują tego
od prawie pięćdziesięciu lat.
I istnieje bieżąca tabela wyników:
lista publicznych liczb konkursowych,
każda większa od poprzedniej.

<!-- S16 -->
W lutym 2020
zespół sześciu badaczy
rozłożył liczbę o długości 829 bitów.
Jednemu rdzeniowi procesora
zajęłoby to 2700 lat,
ale pracę rozdzielono
między wiele maszyn.

<!-- S17 -->
Potem nic.
Przez sześć lat
ten rekord się trzymał.

<!-- S18 -->
3 września 2026
padł.
Eric Lu,
pracując z agentem AI o nazwie Devin,
rozłożył liczbę o długości 862 bitów.

<!-- S19 -->
Szesnaście dni później
padł znowu.
Steve Weis, pracując z Claude'em,
rozłożył liczbę o długości 896 bitów.

<!-- S20 -->
Przez sześć lat nic,
a potem dwa rekordy w szesnaście dni,
oba z AI.

<!-- S21 -->
Jeśli spojrzysz tylko na to,
wydaje się oczywiste, dokąd to zmierza.

<!-- S22 -->
Ale zobacz, co AI tak naprawdę zrobiła.

<!-- S23 -->
W obu rekordach użyto tej samej metody:
ogólnego sita ciała liczbowego.
To najlepszy znany sposób
na rozłożenie dużej liczby,
i to od lat 90.

<!-- S24 -->
Żadna z tych AI nie znalazła nowej.
Lu napisał, że nie było
w zasadzie żadnych postępów algorytmicznych.
Weis napisał, że ta praca nie poprawiła
w istotny sposób samej metody.

<!-- S25 -->
To, co zrobiła AI, to była inżynieria.
Przepisała oprogramowanie tak,
żeby działało na układach graficznych
zamiast na zwykłych procesorach.

<!-- S26 -->
Potem puszczała obliczenia
w przerwach między innymi zadaniami,
na maszynach, które inaczej
stałyby bezczynnie.

<!-- S27 -->
Weis użył do 2048 układów,
przez mniej więcej dziesięć dni.
Obliczenia Lu kosztowałyby
po cenach rynkowych około 400 tys. dolarów.

<!-- S28 -->
To prawdziwy postęp.
W obu przypadkach badacz i AI
dostosowali specjalistyczne oprogramowanie
do nowego sprzętu
i pobili rekord sprzed sześciu lat.

<!-- S29 -->
Ale to ta sama stara metoda,
tylko że działa szybciej.
A „szybciej” w końcu dochodzi do ściany.

<!-- S30 -->
To nie tak, że każdy kolejny bit
dokłada tyle samo pracy.
Nakład pracy rośnie o wiele szybciej
niż sama liczba.

<!-- S31 -->
Przejście z 896 bitów na 1024
sprawia, że zadanie jest mniej więcej 30 razy trudniejsze.
Lu oszacował, że rozłożenie
1024-bitowej liczby dziś
kosztowałoby około 30 milionów dolarów.

<!-- S32 -->
A przejście z 1024 na 2048,
czyli rozmiar, który naprawdę chroni sieć,
sprawia, że zadanie jest jeszcze
mniej więcej miliard razy trudniejsze.

<!-- S33 -->
Miliard razy 30 milionów dolarów.
To setki razy więcej
niż cała światowa gospodarka.

<!-- S34 -->
Obaj badacze powiedzieli to wprost.
Ich rekordy nie zagrażają
dzisiejszym standardowym kluczom 2048-bitowym.

<!-- S35 -->
Więc według tej miary
AI wcale nie jest blisko.

<!-- S36 -->
Ale są dwa haczyki.

<!-- S37 -->
Pierwszy to stare klucze.
Weis napisał, że jego obliczenia pokazują,
że klucze 1024-bitowe są teraz w zasięgu
wielu organizacji,
które mają tyle układów graficznych
co całe centrum danych.

<!-- S38 -->
Te klucze wycofano lata temu.
Ale to, że je wycofano, nie znaczy, że zniknęły.
Niektóre stare urządzenia i systemy
wciąż ich używają
i nie zawsze da się je zaktualizować.

<!-- S38b -->
Jeśli ty też wciąż używasz klucza 1024-bitowego,
na przykład starego klucza do logowania przez SSH,
to dobry moment, żeby go wymienić.

<!-- S39 -->
W listopadzie 2026
Google DeepMind poinformowało,
że agenci AI znaleźli nowe sposoby,
żeby zaatakować właśnie takie klucze.

<!-- S40 -->
Jeden atakował sposób, w jaki RSA składa podpisy,
w ogóle bez rozkładania liczby.
Na papierze sfałszowanie podpisu stało się
mniej więcej 1600 razy tańsze,
w jednym konkretnym scenariuszu.
W praktyce, na znanym teście,
zmniejszył ilość pracy
mniej więcej trzy i pół raza.

<!-- S41 -->
Drugi rzeczywiście brał się za liczby.
Jeśli już rozkładasz
wiele kluczy tej wielkości,
rozłożenie każdego kolejnego kosztowałoby
mniej więcej 30 razy mniej.
Znowu tylko na papierze.

<!-- S42 -->
Żaden z nich nie dotyczy kluczy 2048-bitowych.
Ale zauważ, co się zmieniło.
Tym razem AI nie tylko
przyspieszyła starą metodę.
Wymyśliła lepsze podejście matematyczne.
Przynajmniej na papierze.

<!-- S43 -->
I to jest ten drugi haczyk.

<!-- S44 -->
We wszystkich dotychczasowych pomiarach
zakładaliśmy, że metoda się nie zmienia.
Lepszy staje się tylko sprzęt.

<!-- S45 -->
Nikt nigdy nie udowodnił,
że rozkładanie dużych liczb jest trudne.
Wiemy tylko, że nikt
nie znalazł jeszcze szybkiego sposobu.

<!-- S46 -->
A już kiedyś nas to zaskoczyło.

<!-- S47 -->
W 1977 trzej twórcy RSA
rzucili wyzwanie w Scientific American:
wiadomość zaszyfrowaną za pomocą liczby
o 129 cyfrach.

<!-- S48 -->
Jeden z nich, Ron Rivest,
oszacował, że rozłożenie
liczby mniej więcej tej wielkości zajęłoby
40 biliardów lat.

<!-- S49 -->
Siedemnaście lat później
było po wszystkim.

<!-- S50 -->
W 1994
około 600 ochotników połączyło siły.
Same obliczenia trwały osiem miesięcy.
Ukryta wiadomość brzmiała:
„Magiczne słowa to squeamish ossifrage”.

<!-- S51 -->
Komputery przyspieszyły, owszem.
Ale przede wszystkim zmieniła się metoda.
Oszacowanie nie chybiło o kilka bitów.
Chybiło,
bo ktoś miał lepszy pomysł.

<!-- S52 -->
Więc „jak blisko”
nie da się tak naprawdę zmierzyć w bitach.
Lepsza metoda
nie jest ani o bit bliżej, ani o bit dalej.
Albo istnieje,
albo nie.

<!-- S53 -->
I tu wraca plotka.

<!-- S54 -->
Naukowiec, który powiedział
„praktycznie pewien”,
dodał później, że to, czego był pewien,
było dalekie od szybkiego sposobu
na rozkład dużych liczb na czynniki.
Plotka, napisał,
to plotka to plotka.

<!-- S55 -->
Ale 5 grudnia
Anthropic i OpenAI
wydały wspólne oświadczenie.

<!-- S56 -->
Badacze z obu firm,
pracując niezależnie,
znaleźli słabości
„w części kryptografii,
która chroni internet”,
testując modele,
które nie są jeszcze publiczne.

<!-- S56b -->
Zgłosili je
rządowi USA.
To właśnie były te odkrycia
stojące za oświadczeniem z 2 grudnia.

<!-- S57 -->
Te słabości, napisali,
„tkwią w matematyce, na której to wszystko stoi,
i istniały zawsze”.

<!-- S58 -->
Napisali, że te odkrycia
nie są bezpośrednim zagrożeniem dla ludzi
i że nie dotyczą
nowych standardów postkwantowych,
które „opierają się na innych zasadach matematycznych,
niemających tych samych słabości”.

<!-- S58b -->
Nie powiedzieli,
której kryptografii to dotyczy.
I nie ujawnią, jak to zrobili.

<!-- S59 -->
Powiedzieli jeszcze jedno.
Obie firmy przyspieszają
przejście własnych systemów
na kryptografię postkwantową,
która ma się oprzeć przyszłym komputerom kwantowym.
Przejście miało nastąpić za kilka lat,
teraz ma nastąpić w pierwszej połowie 2027.

<!-- S59b -->
Skąd tu komputery kwantowe?
W 1994 matematyk Peter Shor
znalazł szybki sposób na rozkład dużych liczb.
Ale potrzebny jest do tego duży komputer kwantowy,
a dostatecznie dużego nikt jeszcze nie zbudował.

<!-- S59c -->
Kryptografia postkwantowa to nowe zamki,
zbudowane na innej matematyce,
których żadna znana metoda szybko nie sforsuje,
na żadnym rodzaju komputera.

<!-- S60 -->
Z tego wszystkiego nie wynika, że RSA złamano.
Wiemy tylko, co te dwie firmy
robią z własnymi systemami.

<!-- S63 -->
Więc jak blisko złamania szyfrowania
internetu jest AI?

<!-- S64 -->
Metodą siłową:
niewyobrażalnie daleko.
Dzięki nowemu pomysłowi:
poza laboratoriami nikt tego nie wie.

<!-- S65 -->
Więc prawdziwe pytanie nie brzmi,
jak trudno jest dziś sforsować zamek.
Tylko jak szybko zdążymy wymienić zamki,
kiedy ktoś już wpadnie na ten pomysł.

<!-- S66 -->
Więc mam do ciebie pytanie.
Gdyby jakieś laboratorium znalazło sposób,
żeby złamać szyfrowanie, którego używają wszyscy,
czy powinno opublikować metodę,
czy zachować ją w tajemnicy?
Napisz w komentarzach.
