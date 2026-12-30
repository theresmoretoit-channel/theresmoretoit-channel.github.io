<!-- S01 -->
V listopadu 2026
měl Microsoft dobrou zprávu
pro uživatele Windows 11.
Průzkumník souborů je prý
podstatně rychlejší.

<!-- S02 -->
Firma konečně zjistila,
proč pořád zamrzal,
zasekával se a ukazoval
nekonečné načítání.

<!-- S03 -->
A ta oprava?
Spoustu práce, při které může být potřeba
síť nebo disk,
přesunuli pryč z vlákna,
které obsluhuje uživatelské rozhraní.

<!-- S04 -->
Počkat.
Oni tohle dělali
ve vlákně uživatelského rozhraní?

<!-- S05 -->
Zřejmě ano.
Kontrola, jestli je soubor dostupný
na OneDrivu, mohla zdržet
právě to vlákno, které kreslí okno
a reaguje na tvoje kliknutí.

<!-- S06 -->
Pro většinu programátorů, kteří píšou
grafické aplikace,
je tohle jedno z prvních pravidel,
která se vůbec naučí.

<!-- S07 -->
Jak se tedy stane, že jedna z největších
softwarových firem na světě
to opravuje v roce 2026,
v jednom ze svých nejpoužívanějších programů?
A proč oprava není tak jednoduchá
jako „prostě použij další vlákno“?

<!-- S08 -->
Začněme od základů.
Většina grafických aplikací
má jedno hlavní vlákno
pro uživatelské rozhraní.

<!-- S09 -->
Zpracovává kliknutí myší,
vstup z klávesnice a události okna
a průběžně aktualizuje to,
co vidíš na obrazovce.

<!-- S10 -->
Klikneš na složku.
Aplikace si musí kliknutí všimnout,
otevřít složku, ukázat její obsah
a být připravená na cokoli, co uděláš dál.

<!-- S11 -->
To všechno jde přes UI vlákno.
A vlákno dokáže dělat
jen jednu věc najednou.

<!-- S12 -->
Když začne čekat na něco pomalého,
nemůže reagovat na myš,
dokud čeká.
Okno tam pořád je,
ale přestane reagovat.

<!-- S13 -->
Klikneš.

<!-- S13b -->
Nic se nestane.

<!-- S13c -->
Klikneš znovu.

<!-- S13d -->
Pořád nic.

<!-- S14 -->
Asi po pěti sekundách
Windows usoudí,
že okno nereaguje,
a napíše to do jeho záhlaví.

<!-- S15 -->
Procesor může skoro zahálet.
SSD může být úplně v pořádku.
Na tom nezáleží.
Jediné vlákno, které s tebou mluví,
je zaměstnané čekáním.

<!-- S16 -->
Proto jedno z prvních pravidel
návrhu grafického rozhraní zní:
nikdy nenech UI vlákno čekat
na nic, co může být pomalé.

<!-- S17 -->
Pomalý disk. Síťová jednotka.
Vzdálený server. Velký výpočet.
Taková práce patří jinam,
do vlákna na pozadí
nebo do asynchronního volání.

<!-- S18 -->
Ať jsi začínal s C++ Builderem,
s Qt, nebo s aplikací pro Android,
na tohle pravidlo jsi narazil brzy.

<!-- S19 -->
Android ho dokonce hlídá.
Když hlavní vlákno aplikace nereaguje
na vstup zhruba pět sekund,
systém nabídne, že aplikaci zavře.

<!-- S20 -->
Protože uživatele nezajímá,
jak důležitá ta práce je.
Když kliknutí nic neudělá,
aplikace působí rozbitě.

<!-- S21 -->
Tak proč prostě nepřesunout
všechny zdlouhavé operace do jiného vlákna
a mít hotovo?

<!-- S22 -->
Protože vlákno na pozadí
odpověď sice může najít,
ale nemůže jen tak sáhnout do okna
a změnit ho.
Výsledek musí předat zpátky
UI vláknu.

<!-- S23 -->
A než odpověď dorazí,
už nemusí být potřeba.
Ty už můžeš být
v jiné složce.
Program si toho musí všimnout
a starou odpověď zahodit.

<!-- S24 -->
Mezitím musí rozhraní
něco ukazovat.
Zástupný prvek. Kolečko načítání.
Položku menu s nápisem „načítání“.

<!-- S25 -->
Přesunout práci do jiného vlákna
je ta snadná část.
Těžké je navrhnout,
co dělat ve chvíli,
kdy odpověď ještě neznáš.

<!-- S26 -->
Pamatuj si to,
protože přesně tady
měl Průzkumník potíže.

<!-- S27 -->
Vysvětlení přišlo od Iana LeGrowa,
viceprezidenta Microsoftu
pro jádro Windows,
když odpovídal na otázky na Microsoft Ignite.

<!-- S28 -->
Jedním příkladem byla otázka,
kterou si Průzkumník pořád kladl.
LeGrowovými slovy:
„Je ten soubor na OneDrivu
dostupný, nebo ne?
Zkontroluju to přes síť.“

<!-- S29 -->
Představ si, co to znamená.
Otevřeš složku.
Některé soubory v ní
můžou existovat jen v cloudu.

<!-- S30 -->
K tomu může být potřeba síť.
A pokud ta kontrola běží v UI vlákně,
celé okno čeká na odpověď.

<!-- S31 -->
LeGrow zmínil i kontroly disku
a další operace,
které můžou vyžadovat přístup
k úložišti nebo k síti.

<!-- S32 -->
Totéž se dělo
v kontextovém menu.
Některé položky
ukazovaly „načítání, načítání,
načítání, načítání“,
protože si něco stahovaly
ze sítě.

<!-- S33 -->
Jak to popsal
technologický web Windows Latest,
menu se zvětšovalo
a posouvalo se pod kurzorem,
jak se položky doplňovaly,
takže lidé klikali na špatnou položku.

<!-- S34 -->
To je ta těžká část, o které byla řeč.
Menu se ukázalo
dřív, než vědělo, co v něm bude,
a pak se ti přeskládalo
pod rukou.

<!-- S35 -->
Není to jen pomalé.
Je to nepříjemné na používání.

<!-- S36 -->
LeGrow tu opravu popsal
jako velký úklid.
Spousta věcí, ke kterým může být potřeba
síť nebo kontrola disku,
se přesunula do samostatných vláken.

<!-- S37 -->
Microsoft říká, že se tím zbavil
asi 80 %
věcí, kvůli kterým Průzkumník zamrzal.

<!-- S38 -->
Všimni si, co to číslo znamená.
Neznamená, že je Průzkumník
o 80 % rychlejší.
Znamená, že 80 %
příčin zamrzání
zmizelo.

<!-- S39 -->
Některá zamrzání tedy zůstávají.
A zatím nikdo mimo Microsoft
nezměřil,
jak moc to doopravdy pomáhá.

<!-- S40 -->
Přesto se podívej, v čem ta oprava spočívá.
Žádný nový vykreslovací engine.
Žádný nový souborový systém.
Jen přesunutí zdlouhavých operací z vlákna,
které drží okno při životě.

<!-- S41 -->
Jak se tedy ta práce
vůbec dostala tam, kde byla?
Hádat nemusíme.
LeGrow to řekl přímo:

<!-- S42 -->
„Postupem času se stalo to,
že se do UI vlákna přidaly věci,
které tam neměly být.“

<!-- S43 -->
Postupem času.
Nikdo si nesedl a nerozhodl,
že rozhraní bude
čekat na síť.

<!-- S43b -->
Firma s takovými penězi
a zkušenostmi
jen tak nezapomněla pravidlo,
které se začátečníci učí hned zkraje.
Vzdalovala se od něj
s každým malým přídavkem.

<!-- S44 -->
Průzkumník má za sebou desítky let historie.
Není to jen okno,
které ukazuje soubory na tvém SSD.

<!-- S45 -->
Pracuje se síťovými umístěními,
cloudovým úložištěm, náhledy,
podrobnostmi souborů a kontextovými menu
a s mnoha dalšími částmi Windows.

<!-- S46 -->
Každou z nich někdo
v nějaké chvíli přidal
a každý ten přírůstek
nejspíš sám o sobě vypadal neškodně.

<!-- S47 -->
Někdo si zkrátí cestu.
Závislost se stane trvalou.
Původně jednoduchá komponenta
nakonec odpovídá
za deset nesouvisejících věcí.

<!-- S48 -->
Jedna komponenta volá druhou.
Ta se ptá zase něčeho dalšího.
A někde dole v tom řetězu
nevinně vypadající volání
čeká na síť.

<!-- S49 -->
Všechno pořád funguje,
aspoň většinou,
takže nikdo nechce riskovat,
že na to sáhne.

<!-- S50 -->
A lidé si toho všimli.
V roce 2021, ještě před vydáním Windows 11,
jeden z testerů na fóru samotného Microsoftu
psal, že složky OneDrivu v Průzkumníku
se otevírají celou věčnost
a někdy zamrznou.

<!-- S51 -->
Microsoft se opravdu snažil,
aby Průzkumník působil rychleji.
V roce 2025 začal zkoušet
načítat Průzkumník na pozadí,
ještě než ho vůbec otevřeš.
A v červnu 2026
aktualizace zrychlila jeho spuštění.

<!-- S52 -->
Díky tomu se okno objeví dřív.
Jenže to nepomůže,
když klikneš pravým tlačítkem na soubor
a položka menu se jde
na něco ptát do sítě.

<!-- S53 -->
Je rozdíl mezi tím,
když aplikace jen
vypadá rychlejší,
a tím, když odstraníš příčinu,
proč se pořád zasekává.

<!-- S54 -->
A tady to začíná být
zajímavější než vlákna.
Na tom, že Průzkumník ví o OneDrivu,
není nic špatného.

<!-- S55 -->
Ukázat u souboru malou ikonku mráčku
je integrace.
Přesně to bys čekal
od moderního správce souborů.

<!-- S56 -->
Problém začíná,
když o tom, jestli Průzkumník
dokáže odpovědět tobě,
rozhoduje, jestli odpoví OneDrive.
To už není integrace.
To je závislost.

<!-- S57 -->
Správce souborů může pracovat
s cloudovou službou.
Neměl by ji ale potřebovat
jen k tomu, aby otevřel složku
nebo ukázal menu.

<!-- S58 -->
Klidně se cloudu zeptej.
Ale nečekej na něj.
Ukaž, co už víš,
a zbytek doplň,
až odpověď dorazí.

<!-- S59 -->
Když je síť pomalá,
ikonka mráčku se může objevit
o chvilku později.
Okno by nemělo.

<!-- S60 -->
Skutečný problém tedy nebyl v tom,
že by Microsoft
nevěděl, jak
Průzkumník zrychlit.

<!-- S61 -->
Dělá Windows,
nástroje, kterými lidé
píšou aplikace pro Windows,
i dokumentaci,
která jim říká,
ať neblokují UI vlákno.

<!-- S62 -->
Problém byl v tom,
že se základní inženýrské pravidlo
s dalším vývojem softwaru
důsledně nehlídalo.

<!-- S63 -->
Rozhraní, které rychle reaguje,
by nemělo být něco, co oznamuješ
jako zlepšení výkonu.
Měl by to být požadavek,
který musí splnit každá nová funkce.

<!-- S64 -->
Někdy to nejlepší zlepšení
není další funkce.
Ne další asistent,
další panel s doporučeními
ani další přepracované menu.

<!-- S65 -->
Někdy jde prostě o to,
aby aplikace, když někdo klikne na složku,
nestrávila
další tři vteřiny
čekáním na síť.

<!-- S66 -->
Microsoft tvrdí,
že to u Průzkumníku už z velké části udělal.
Jestli se to potvrdí, je to dobrá zpráva.
Uvidíme, jak to bude působit,
až se to dostane ke všem.

<!-- S67 -->
Jenže to poučení přesahuje
jeden správce souborů.
Software nezůstane dobrý
jen proto, že každá funkce funguje.
Zůstane dobrý, když pravidla
platí pro stou funkci
stejně jako pro první.

<!-- S68 -->
Tak tady je otázka pro tebe.
Který program na tvém počítači
pořád zamrzá, i když by neměl,
a na co si myslíš,
že čeká?
Napiš mi to do komentářů.
