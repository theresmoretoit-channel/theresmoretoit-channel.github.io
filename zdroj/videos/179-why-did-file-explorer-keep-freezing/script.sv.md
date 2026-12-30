<!-- S01 -->
I november 2026
hade Microsoft goda nyheter
för den som använder Windows 11.
Utforskaren, sa företaget,
hade blivit betydligt snabbare.

<!-- S02 -->
Företaget hade äntligen kommit fram till
varför den hela tiden frös,
hackade och visade
ändlösa laddningsindikatorer.

<!-- S03 -->
Och lösningen?
Mycket av arbetet som kan behöva
nätverket eller disken
flyttades bort från tråden
som kör användargränssnittet.

<!-- S04 -->
Vänta.
Körde de sånt
på gränssnittets tråd?

<!-- S05 -->
Tydligen, ja.
Att kolla om en fil fanns tillgänglig
på OneDrive kunde blockera
just den tråd som ritar fönstret
och svarar på dina klick.

<!-- S06 -->
För de flesta programmerare som bygger
grafiska program
är det här en av de första regler
de någonsin lär sig.

<!-- S07 -->
Så hur kommer det sig att ett av världens
största mjukvaruföretag
fixar det här 2026,
i ett av sina mest använda program?
Och varför är lösningen inte så enkel som
”använd bara en annan tråd”?

<!-- S08 -->
Vi börjar med grunderna.
De flesta grafiska program
har en huvudtråd
för användargränssnittet.

<!-- S09 -->
Den hanterar musklick,
tangenttryckningar och fönsterhändelser,
och den håller det du ser
på skärmen uppdaterat.

<!-- S10 -->
Du klickar på en mapp.
Programmet måste märka klicket,
öppna mappen, visa innehållet
och vara redo för vad du än gör sen.

<!-- S11 -->
Allt det går genom UI-tråden.
Och en tråd kan bara göra
en sak i taget.

<!-- S12 -->
Om den börjar vänta på något långsamt
kan den inte reagera på musen
medan den väntar.
Fönstret finns kvar,
men det slutar reagera.

<!-- S13 -->
Du klickar.

<!-- S13b -->
Ingenting händer.

<!-- S13c -->
Du klickar igen.

<!-- S13d -->
Fortfarande ingenting.

<!-- S14 -->
Efter ungefär fem sekunder
bestämmer Windows
att fönstret inte svarar,
och skriver det i namnlisten.

<!-- S15 -->
Din processor kanske nästan står still.
Din SSD kanske mår alldeles utmärkt.
Det spelar ingen roll.
Den enda tråd som pratar med dig
är upptagen med att vänta.

<!-- S16 -->
Därför är en av de första reglerna
när man bygger ett grafiskt gränssnitt:
låt aldrig UI-tråden vänta
på något som kan vara långsamt.

<!-- S17 -->
En långsam disk. En nätverksenhet.
En fjärrserver. En stor beräkning.
Sånt arbete hör hemma någon annanstans,
i en bakgrundstråd
eller i ett asynkront anrop.

<!-- S18 -->
Oavsett om du började med C++ Builder,
Qt eller en Android-app,
stötte du på den här regeln tidigt.

<!-- S19 -->
Android håller till och med koll på det.
Om en apps huvudtråd inte svarar
på inmatning inom ungefär fem sekunder
erbjuder systemet att stänga appen.

<!-- S20 -->
För användarna bryr sig inte om
hur viktigt arbetet är.
Om ett klick inte gör något
känns programmet trasigt.

<!-- S21 -->
Så varför inte bara flytta
allt tidskrävande arbete till en annan tråd
och vara klar med det?

<!-- S22 -->
För att bakgrundstråden
kan hitta svaret,
men den kan inte bara sträcka sig in i fönstret
och ändra det.
Den måste lämna tillbaka resultatet
till UI-tråden.

<!-- S23 -->
Och när svaret väl kommer
kanske det inte behövs längre.
Du kanske redan är
i en annan mapp.
Programmet måste märka det
och slänga det gamla svaret.

<!-- S24 -->
Under tiden måste gränssnittet
visa något.
En platshållare. En snurra.
Ett menyalternativ där det står ”laddar”.

<!-- S25 -->
Att flytta arbete till en annan tråd
är den enkla delen.
Det svåra är att bestämma
vad som ska hända
medan du ännu inte vet svaret.

<!-- S26 -->
Kom ihåg det,
för det var precis där
som Utforskaren hade problem.

<!-- S27 -->
Förklaringen kom från Ian LeGrow,
Microsofts Corporate Vice President
för Windows centrala delar,
när han svarade på frågor på Microsoft Ignite.

<!-- S28 -->
Ett exempel var en fråga
som Utforskaren ställde hela tiden.
Med LeGrows ord:
”Åh, är den där OneDrive-filen
tillgänglig eller inte?
Jag kollar det via nätverket.”

<!-- S29 -->
Tänk på vad det betyder.
Du öppnar en mapp.
Vissa av filerna i den
kanske bara finns i molnet.

<!-- S30 -->
För att ta reda på det kan nätverket behövas.
Och om den kontrollen körs på UI-tråden
väntar hela fönstret på svaret.

<!-- S31 -->
LeGrow nämnde också diskkontroller
och andra operationer
som kan behöva komma åt
lagring eller nätverket.

<!-- S32 -->
Samma sak hände
i högerklicksmenyn.
En del av alternativen
visade ”laddar, laddar,
laddar, laddar”,
eftersom de hämtade saker
från nätverket.

<!-- S33 -->
Som techsajten Windows Latest
beskrev det
växte menyn
och flyttade sig under markören
allteftersom alternativen laddades in,
så folk klickade på fel alternativ.

<!-- S34 -->
Det är den svåra delen vi pratade om.
Menyn dök upp
innan den visste vad den innehöll,
och sen ordnade den om sig
mitt under markören.

<!-- S35 -->
Det är inte bara långsamt.
Det är obehagligt att använda.

<!-- S36 -->
LeGrow beskrev lösningen
som en rejäl upprensning.
Mycket av det som kan behöva
nätverket eller en diskkontroll
flyttades över till separata trådar.

<!-- S37 -->
Microsoft säger att det tog bort
ungefär 80 procent
av det som fick Utforskaren att hänga sig.

<!-- S38 -->
Lägg märke till vad den siffran betyder.
Den betyder inte att Utforskaren
är 80 procent snabbare.
Den betyder att 80 procent
av orsakerna till att den hänger sig
är borta.

<!-- S39 -->
Så en del låsningar finns kvar.
Och hittills har ingen utanför Microsoft
mätt
hur mycket det faktiskt hjälper.

<!-- S40 -->
Men titta ändå på vad lösningen är.
Ingen ny renderingsmotor.
Inget nytt filsystem.
Bara att flytta tidskrävande arbete bort från tråden
som håller fönstret vid liv.

<!-- S41 -->
Så hur hamnade det arbetet
där från början?
Vi behöver inte gissa.
LeGrow sa det rakt ut:

<!-- S42 -->
”Det som hände med tiden
var att saker lades till på UI-tråden
som inte borde ha funnits där.”

<!-- S43 -->
Med tiden.
Ingen satte sig ner och bestämde
att gränssnittet
skulle vänta på nätverket.

<!-- S43b -->
Ett företag med så mycket pengar
och erfarenhet
glömde inte bara en regel
som nybörjare lär sig tidigt.
Det gled bort från regeln,
ett litet tillägg i taget.

<!-- S44 -->
Utforskaren har decennier av historia.
Den är inte bara ett fönster
som visar filerna på din SSD.

<!-- S45 -->
Den hanterar nätverksplatser,
molnlagring, förhandsvisningar,
filinformation och högerklicksmenyer,
och många andra delar av Windows.

<!-- S46 -->
Var och en av dem lades till
av någon, vid något tillfälle,
och varje tillägg
såg nog ofarligt ut i sig.

<!-- S47 -->
Någon tar en genväg.
Ett beroende blir permanent.
En komponent som från början var enkel
blir till slut ansvarig
för tio saker som inte hör ihop.

<!-- S48 -->
En komponent anropar en annan.
Den frågar i sin tur en tredje.
Och någonstans längre ner i kedjan
väntar ett till synes oskyldigt anrop
på nätverket.

<!-- S49 -->
Allt fungerar ju fortfarande
för det mesta,
så ingen vill ta risken
att röra det.

<!-- S50 -->
Och folk märkte det.
2021, innan Windows 11 ens hade släppts,
skrev en testare på Microsofts egna forum
att OneDrive-mappar i Utforskaren
tog en evighet att öppna
och ibland frös.

<!-- S51 -->
Microsoft försökte faktiskt
få Utforskaren att kännas snabbare.
2025 började man testa
att förladda Utforskaren i bakgrunden,
innan du ens öppnar den.
Och i juni 2026
gjorde en uppdatering att den startade snabbare.

<!-- S52 -->
Det gör att fönstret dyker upp tidigare.
Men det hjälper inte
när du högerklickar på en fil
och ett menyalternativ ger sig ut
på nätverket och letar efter något.

<!-- S53 -->
Det är skillnad
på att få ett program
att se snabbare ut
och att åtgärda orsaken
till att det hela tiden fastnar.

<!-- S54 -->
Och det är här det blir
intressantare än trådar.
Det är inget fel med
att Utforskaren känner till OneDrive.

<!-- S55 -->
Att visa en liten molnikon
bredvid en fil är integration.
Det är vad du kan förvänta dig
av en modern filhanterare.

<!-- S56 -->
Problemet börjar
när Utforskaren bara
kan svara dig
om OneDrive svarar.
Då är det inte integration längre.
Då är det beroende.

<!-- S57 -->
En filhanterare kan jobba
med en molntjänst.
Den ska inte behöva den tjänsten
bara för att öppna en mapp
eller visa en meny.

<!-- S58 -->
Fråga molnet, för all del.
Men vänta inte på det.
Visa det du redan vet,
och fyll i resten
när svaret kommer.

<!-- S59 -->
Om nätverket är långsamt
kan molnikonen dyka upp
en stund senare.
Fönstret ska inte göra det.

<!-- S60 -->
Så det verkliga problemet
var inte att Microsoft
inte visste hur man gör
Utforskaren snabb.

<!-- S61 -->
Microsoft gör Windows,
verktygen som folk använder
för att bygga Windows-program,
och dokumentationen
som säger åt dem
att inte blockera UI-tråden.

<!-- S62 -->
Problemet var
att en grundläggande ingenjörsregel
inte upprätthölls konsekvent
när programvaran utvecklades.

<!-- S63 -->
Ett gränssnitt som svarar snabbt
borde inte vara något man tillkännager
som en prestandaförbättring.
Det borde vara ett krav
som varje ny funktion måste uppfylla.

<!-- S64 -->
Ibland är den bästa förbättringen
inte ännu en funktion.
Inte ännu en assistent,
ännu en panel med rekommendationer
eller ännu en omgjord meny.

<!-- S65 -->
Ibland handlar det helt enkelt om att se till
att programmet, när någon klickar på en mapp,
inte ägnar
de följande tre sekunderna
åt att vänta på nätverket.

<!-- S66 -->
Microsoft säger
att man nu har gjort mycket av det i Utforskaren.
Om det stämmer är det goda nyheter.
Vi får se hur det känns
när det har nått alla.

<!-- S67 -->
Men lärdomen gäller mer
än en enda filhanterare.
Programvara förblir inte bra
bara för att varje funktion fungerar.
Den förblir bra när reglerna
gäller den hundrade funktionen
lika mycket som den första.

<!-- S68 -->
Så här kommer en fråga till dig.
Vilket program på din dator
fryser fortfarande fast det inte borde,
och vad tror du
att det väntar på?
Skriv det i kommentarerna.
