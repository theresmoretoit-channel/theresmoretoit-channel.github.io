<!-- S01 -->
V listopadu 2026 se internetem šířila fáma.
Jedna z velkých AI laboratoří prý
potichu prolomila RSA,
jeden z nejstarších zámků,
které internet dodnes používá.

<!-- S02 -->
Elon Musk odpověděl:
„Slyšel jsem to od několika lidí.“
Jeden známý informatik napsal,
že si je „prakticky jistý“,
že laboratoře sedí na objevech,
které budou pro kryptografii bombou.

<!-- S03 -->
Pak, 2. prosince,
vydaly Bílý dům, NSA a CISA
společné prohlášení.
Americké AI firmy podle něj
nahlásily objevy,
které mají dopad na část kryptografie,
jež se dnes používá.

<!-- S04 -->
Které kryptografie?
To neřekli.

<!-- S05 -->
Jak blízko je tedy AI
k prolomení šifrování internetu?
Začněme tou částí,
která se dá skutečně změřit.

<!-- S06 -->
V září 2026
padl veřejný rekord.
Výzkumník s pomocí Clauda,
modelu AI od Anthropicu,
na počítačích Anthropicu
rozlouskl největší číslo RSA,
jaké kdy kdo veřejně rozlouskl.

<!-- S08 -->
Abychom pochopili, co ten rekord znamená,
musíme vědět, co RSA vlastně je.

<!-- S09 -->
Vezmi dvě prvočísla
a vynásob je.
To je snadné.
Telefon to zvládne i s obřími čísly
za zlomek sekundy.

<!-- S10 -->
Teď to udělej pozpátku.
Tady je součin.
Najdi ta dvě prvočísla.

<!-- S11 -->
U 15 je to 3 krát 5.
U čísla, které má 617 číslic,
nikdo nezná rychlý způsob.

<!-- S11b -->
Proč zrovna prvočísla?
Prvočíslo se nedá rozložit
na součin menších čísel.
Součin dvou velkých prvočísel
se tak dá rozložit jediným způsobem:
zpátky na ta dvě.
Nemá žádného malého dělitele, který by šel najít dřív.

<!-- S11c -->
A všechna se vyzkoušet nedají.
Počet takhle velkých prvočísel
je zhruba jednička a za ní 305 nul.
To je mnohem víc, než kolik je atomů
v celém vesmíru.

<!-- S12 -->
V tom je celý trik.
Velké číslo je veřejné.
Ta dvě prvočísla zůstávají tajná.
Kdo je zná, může se podepisovat jako ty
a číst, co ti kdo poslal.

<!-- S13 -->
Takovému 617místnému číslu
se říká RSA-2048.
Klíče téhle velikosti se pořád běžně používají,
třeba v mnoha certifikátech,
kterými weby dokazují, kdo jsou.

<!-- S14 -->
Nejpřímější cesta, jak prolomit RSA,
je tedy rozložit to veřejné číslo
zpátky na jeho dvě prvočísla.
O tom jsou ty rekordy.

<!-- S15 -->
Lidé se o to pokoušejí
skoro padesát let.
A existuje průběžná tabulka:
seznam čísel z veřejné soutěže,
každé větší než to předchozí.

<!-- S16 -->
V únoru 2020
šestice výzkumníků
rozložila číslo dlouhé 829 bitů.
Odpovídalo to práci
jednoho jádra procesoru
po dobu 2700 let,
rozdělené mezi mnoho strojů.

<!-- S17 -->
Pak nic.
Šest let
ten rekord vydržel.

<!-- S18 -->
3. září 2026
padl.
Eric Lu
s AI agentem jménem Devin
rozložil číslo dlouhé 862 bitů.

<!-- S19 -->
O šestnáct dní později
padl znovu.
Steve Weis s Claudem
rozložil číslo dlouhé 896 bitů.

<!-- S20 -->
Šest let nic
a pak dva rekordy za šestnáct dní,
oba s AI.

<!-- S21 -->
Když se podíváš jen na tohle,
zdá se jasné, kam to směřuje.

<!-- S22 -->
Jenže se podívej, co AI doopravdy udělala.

<!-- S23 -->
Oba rekordy padly stejnou metodou:
obecné síto číselného tělesa.
Je to nejlepší známý způsob,
jak rozložit velké číslo,
a je jím už od 90. let.

<!-- S24 -->
Žádná z AI nepřišla s novou.
Lu napsal, že tam
v podstatě nebyl žádný algoritmický pokrok.
Weis napsal, že práce
samotnou metodu nijak podstatně nezlepšila.

<!-- S25 -->
AI odvedla inženýrskou práci.
Přepsala software tak,
aby běžel na grafických čipech
místo na běžných procesorech.

<!-- S26 -->
Pak výpočet pouštěla
ve chvílích mezi jinou prací,
na strojích, které by jinak
stály nečinně.

<!-- S27 -->
Weis použil až 2048 čipů,
zhruba na deset dní.
Luův výpočet by v tržních cenách
vyšel zhruba na 400 tisíc dolarů.

<!-- S28 -->
To je skutečný pokrok.
V obou případech výzkumník s AI
přizpůsobil specializovaný software
novému hardwaru
a překonal šest let starý rekord.

<!-- S29 -->
Jenže je to pořád stará metoda,
jen běží rychleji.
A zrychlování jednou narazí na zeď.

<!-- S30 -->
Práce nepřibývá
s každým bitem stejně.
Roste mnohem rychleji
než samotné číslo.

<!-- S31 -->
Při skoku z 896 bitů na 1024
je úloha zhruba 30krát těžší.
Lu odhadl, že rozložit
1024bitové číslo by dnes
stálo kolem 30 milionů dolarů.

<!-- S32 -->
A při skoku z 1024 na 2048,
tedy na velikost, která web skutečně chrání,
je zhruba
ještě miliardkrát těžší.

<!-- S33 -->
Miliardkrát 30 milionů dolarů.
To je několiksetnásobek
celé světové ekonomiky.

<!-- S34 -->
Oba výzkumníci to řekli na rovinu.
Jejich rekordy
dnešní standardní 2048bitové klíče neohrožují.

<!-- S35 -->
Podle tohohle měřítka
tedy AI není vůbec blízko.

<!-- S36 -->
Má to ale dva háčky.

<!-- S37 -->
První jsou staré klíče.
Weis napsal, že jeho výpočet ukazuje,
že 1024bitové klíče jsou teď na dosah
mnoha organizací,
které mají grafických čipů
na celé datové centrum.

<!-- S38 -->
Tyhle klíče byly vyřazeny už před lety.
Jenže vyřazené ještě neznamená pryč.
Některá stará zařízení a systémy
je pořád používají
a ne vždy se dají aktualizovat.

<!-- S38b -->
Jestli i ty ještě používáš 1024bitový klíč,
třeba starý SSH klíč k přihlašování,
teď je dobrá chvíle ho vyměnit.

<!-- S39 -->
V listopadu 2026
Google DeepMind oznámil,
že AI agenti našli nové způsoby,
jak zaútočit právě na tyhle klíče.

<!-- S40 -->
Jeden mířil na to, jak RSA podepisuje,
aniž by číslo vůbec rozkládal.
Na papíře zlevnil padělání podpisu
zhruba 1600krát,
v jednom konkrétním nastavení.
Když ho opravdu vyzkoušeli na známém testu,
vyšla práce
asi třiapůlkrát menší.

<!-- S41 -->
Druhý šel opravdu po číslech.
Když už se rozkládá
mnoho klíčů téhle velikosti,
každý další by vyšel
asi 30krát levněji.
Zase jen na papíře.

<!-- S42 -->
Ani jeden se nedotýká 2048bitových klíčů.
Ale všimni si, co se změnilo.
Tentokrát AI jen
nezrychlila starou metodu.
Přišla s lepší matematikou.
Aspoň na papíře.

<!-- S43 -->
A to je ten druhý háček.

<!-- S44 -->
Ve všem, co jsme zatím měřili,
počítáme s tím, že metoda zůstane stejná.
Zlepšuje se jen hardware.

<!-- S45 -->
Nikdo nikdy nedokázal,
že rozkládat velká čísla je těžké.
Víme jen, že nikdo
zatím nenašel rychlý způsob.

<!-- S46 -->
A překvapilo nás to už dřív.

<!-- S47 -->
V roce 1977 vyhlásili tři vynálezci RSA
v časopise Scientific American výzvu:
zprávu zamčenou číslem
o 129 číslicích.

<!-- S48 -->
Jeden z nich, Ron Rivest,
odhadl, že rozložit
číslo zhruba téhle velikosti by trvalo
40 biliard let.

<!-- S49 -->
O sedmnáct let později
se to povedlo.

<!-- S50 -->
V roce 1994
spolupracovalo asi 600 dobrovolníků.
Samotný výpočet trval osm měsíců.
Skrytá zpráva zněla:
„Kouzelná slova jsou squeamish ossifrage.“

<!-- S51 -->
Počítače zrychlily, to ano.
Hlavně se ale změnila metoda.
Odhad se nespletl o pár bitů.
Spletl se,
protože někdo přišel na něco lepšího.

<!-- S52 -->
„Jak blízko“ se tedy
v bitech pořádně měřit nedá.
Lepší metoda
není ani o bit blíž, ani o bit dál.
Buď existuje,
nebo ne.

<!-- S53 -->
A tady se vrací ta fáma.

<!-- S54 -->
Vědec, který řekl
„prakticky jistý“,
později dodal, že to, čím si byl jistý,
mělo k rychlému způsobu
rozkladu velkých čísel hodně daleko.
Fáma, napsal,
je fáma je fáma.

<!-- S55 -->
Jenže 5. prosince
Anthropic a OpenAI
vydaly společné prohlášení.

<!-- S56 -->
Výzkumníci obou firem
nezávisle na sobě
našli slabiny
„v části kryptografie,
která chrání internet“,
při testování modelů,
které ještě nejsou veřejné.

<!-- S56b -->
Nahlásili je
americké vládě.
Právě tyhle objevy stály
za prohlášením z 2. prosince.

<!-- S57 -->
Ty slabiny podle nich
„jsou v samotné matematice
a existovaly odjakživa“.

<!-- S58 -->
Napsali, že zjištění
nepředstavují pro veřejnost bezprostřední hrozbu
a netýkají se
nových postkvantových standardů,
které „stojí na jiných matematických principech,
jež tytéž slabiny nemají“.

<!-- S58b -->
Neřekli,
které kryptografie se to týká.
A jak to udělali, nezveřejní.

<!-- S59 -->
Řekli ještě jednu věc.
Obě firmy uspíší
přechod vlastních systémů
na postkvantovou kryptografii,
která má odolat budoucím kvantovým počítačům:
místo za několik let
už v první polovině roku 2027.

<!-- S59b -->
Co s tím mají společného kvantové počítače?
V roce 1994 matematik Peter Shor
přišel na rychlý způsob, jak rozkládat velká čísla.
Je k tomu ale potřeba velký kvantový počítač
a dost velký zatím nikdo nepostavil.

<!-- S59c -->
Postkvantová kryptografie znamená nové zámky
postavené na jiné matematice,
které žádnou známou metodou rychle nevypáčíš,
ať máš jakýkoli počítač.

<!-- S60 -->
Nic z toho neříká, že je RSA prolomené.
Říká to jen, co obě firmy
dělají se svými vlastními systémy.

<!-- S63 -->
Jak blízko je tedy AI
k prolomení šifrování internetu?

<!-- S64 -->
Hrubou silou
nepředstavitelně daleko.
S novým nápadem
to mimo laboratoře nikdo neví.

<!-- S65 -->
Skutečná otázka tedy není,
jak těžké je ten zámek dnes vypáčit.
Ale jak rychle dokážeme zámky vyměnit,
až na ten nápad někdo přijde.

<!-- S66 -->
Takže tady je otázka pro tebe.
Kdyby laboratoř našla způsob,
jak prolomit šifrování, které používají všichni,
měla by ten postup zveřejnit,
nebo ho držet v tajnosti?
Napiš mi to do komentářů.
