<!-- S01 -->
Det här stycket handlar om kyrktorn.
Vem som byggde dem i det medeltida England,
och hur.

<!-- S02 -->
Forskare gav en sådan text
till en liten AI-modell
och bad den fortsätta skriva.

<!-- S03 -->
Sedan tränade de en ny modell
på det som den första hade skrivit.
Sedan ännu en,
på det som den andra skrev.

<!-- S04 -->
Nio generationer senare,
med samma stycke som start,
skrev modellen det här.

<!-- S05 -->
Svartsvansade harar.
Vitsvansade harar.
Blåsvansade harar.
Rödsvansade harar.
Gul...
och där slutar utdraget, mitt i ett ord.

<!-- S06 -->
Ärligt talat var den första modellen
inte heller särskilt bra.
Den är pytteliten,
och den hade fel om kyrkorna
redan från början.

<!-- S07 -->
Men misstagen är inte poängen.
Poängen är glidningen.
Varje generation lärde sig
av den föregående,
och varje gång
försvann något.

<!-- S08 -->
Så varför glömmer en modell
det den en gång kunde?
Och vad glömmer den först?

<!-- S09 -->
Den blir inte galen över en natt.
Först glömmer den i tysthet
det sällsynta.

<!-- S10 -->
Statistiker kallar sällsynta värden
i kanterna av en fördelning
för ”svansarna”.
Efter alla de där hararna
är det en slump.
Men en lycklig slump.

<!-- S11 -->
För att se hur snabbt det går
körde vi en enkel simulering
av samma mekanism.
Det är inte experimentet från artikeln.
Bara idén bakom det.

<!-- S12 -->
Ta 10 000 ord.
Några är vanliga,
de flesta är sällsynta.
Skriv en text på 100 000 ord
och använd varje ord lika ofta
som det faktiskt förekommer.

<!-- S13 -->
Bygg sedan en ny ordlista
enbart utifrån den texten,
och skriv nästa text med hjälp av den.

<!-- S14 -->
Efter en enda generation
var 14 % av ordförrådet
borta.
Varje ord som försvann
var ett sällsynt ord.

<!-- S15 -->
Och varför skulle ingen märka något?
I vanlig text utgör de förlorade orden
sammanlagt bara omkring 2 %
av alla ord som används.

<!-- S16 -->
I den här simuleringen
gäller att när ett ord väl har fallit bort ur datan,
kan det inte föras vidare.
Nästa generation ser det aldrig,
så den lär sig det aldrig.

<!-- S17 -->
Det är hela problemet
i en mening.
En modell ser alltid bara ett urval,
och ett urval visar aldrig hela bilden.

<!-- S18 -->
Så här syns det tydligast.
Statistikens mest berömda form,
klockkurvan.
De flesta värden ligger i mitten,
allt färre ut mot kanterna.

<!-- S19 -->
Dra 100 punkter ur den.
Räkna ut vilken kurva punkterna tyder på.
Dra 100 nya punkter
ur den kurvan.
Och igen.

<!-- S20 -->
Varje gång
blir den nya kurvan
lite för bred
eller lite för smal.
Ren slump.
Det borde jämna ut sig.

<!-- S21 -->
Det gör det inte.
Efter 50 generationer,
i en typisk körning,
hade värden långt från mitten
blivit mer än 20 gånger ovanligare
än när vi började.

<!-- S22 -->
Efter 100 generationer
hade kurvans varians
sjunkit till lite drygt en tredjedel
av vad den var från början.

<!-- S23 -->
Och nu kommer det konstiga.

<!-- S24 -->
Vi körde alltihop
10 000 gånger.
Och om du tar medelvärdet av variansen
över alla de körningarna,
ligger det kvar precis där det började.

<!-- S25 -->
Det är ingen egenhet i vår simulering.
För den här sortens upprepade urval
är det matematiskt garanterat.
Och ändå håller nästan varenda körning
på att kollapsa.

<!-- S26 -->
Körning för körning
blir kurvorna smalare.
Och var och en driver iväg åt sitt eget håll.
En hamnar här borta.
En annan där borta.

<!-- S27 -->
Medelvärdet håller sig stabilt
eftersom kurvorna i en handfull körningar
blir enormt breda,
och de väger upp
alla som krymper.

<!-- S28 -->
Efter 1 000 generationer
hade variansen i 96 körningar av 100
krympt till under en tiondel
av vad den var från början.

<!-- S29 -->
För den här enkla modellen
har forskare bevisat
var det slutar.
Med sannolikhet ett
går variansen mot noll.
I varje körning blir kurvan en enda smal topp.
Bara en annan topp varje gång.

<!-- S30 -->
Så medelvärdet ljuger inte, egentligen.
Det beskriver en värld
som ingen av körningarna hamnar i.

<!-- S31 -->
Och därför är det så svårt att upptäcka.
Varje generation ser ut
nästan exakt som den förra.
Varje steg är pyttelitet
och kan gå åt ena eller andra hållet.

<!-- S32 -->
Men stegen tar inte ut varandra.
De läggs ihop.
Och kanterna försvinner först.

<!-- S33 -->
Så det är mekanismen.
Den verkliga frågan är
om den här loopen faktiskt pågår.

<!-- S34 -->
AI-företag tränar sina modeller
på enorma ögonblicksbilder av webben.
Och webben fylls
av text skriven av AI.

<!-- S35 -->
En analys gick igenom 55 000
engelska artiklar
från ett av de där offentliga webbarkiven.
År 2025 var ungefär hälften av alla nya artiklar
till största delen skrivna av AI.

<!-- S36 -->
Men andelen stiger inte längre.
I ungefär ett år
har den legat kring hälften.
Och AI-detektorer flaggar ibland
även text skriven av människor,
så ta den exakta siffran med en nypa salt.

<!-- S37 -->
Du har kanske hört en större siffra.
Upp till 90 % av allt på nätet
skulle kunna vara AI-genererat år 2026.

<!-- S38 -->
Den kom från en rapport från 2022
av Europol, EU:s polismyndighet.
Källan till siffran var en fotnot
som hänvisade till en bok.

<!-- S39 -->
I en reviderad version från 2024
är meningen borta.
Rapporten säger bara
att kapitlet har uppdaterats.
Och nu är det 2026.

<!-- S40 -->
Här är en sak till som är värd att veta.
Vi kunde inte hitta ett enda dokumenterat fall
där en kommersiell AI-modell
har blivit sämre på grund av AI-text
på webben.

<!-- S41 -->
Och experimentet från början
av den här videon var litet.
En pytteliten modell, omtränad nio gånger.
Den fullständiga kollapsen till en enda topp
visades i enklare matematiska modeller.

<!-- S42 -->
Så modellkollaps finns på riktigt
som mekanism.
Om det händer
med den AI du använder i dag
är fortfarande en öppen fråga.

<!-- S43 -->
Så den självklara regeln vore:
håll AI-skriven text borta från träningen.
Fast vissa AI-företag
gör precis tvärtom.

<!-- S44 -->
I december 2024
släppte Microsoft en modell som heter Phi-4.
40 % av texten
som den tränades på
hade skrivits av andra AI-modeller.

<!-- S45 -->
Med flit.
Och det fungerade.
I Microsofts tester gav extra genomgångar
av den AI-skrivna texten
bättre resultat än att lägga till färsk text
från webben.

<!-- S46 -->
Så AI kan lära sig av AI.
Det är inte problemet.

<!-- S47 -->
Det betyder inte att 40 %
är en säker siffra för alla.
Det fungerade tack vare hur
den texten togs fram.

<!-- S48 -->
Den skrevs av en starkare modell
än den som tränades.
Den filtrerades och kontrollerades.
Den utgick från text skriven av människor.
Och datan från människor
fanns kvar i träningen hela tiden.

<!-- S49 -->
Jämför det med loopen
i Nature-artikeln.
Där lärde sig varje generation
av den föregående.
Ingenting kontrollerades,
och i den hårdaste versionen
kastades originalet bort.

<!-- S50 -->
Och just den sista delen
visar sig vara viktigast.

<!-- S51 -->
År 2024 körde ett annat team
loopen igen med en enda ändring.
I stället för att ersätta den gamla datan
med den nya
behöll de allt
och fortsatte att fylla på.

<!-- S52 -->
När datan ersattes
fortsatte felen att växa,
generation efter generation.
När den samlades på hög
planade felen ut.
Enligt deras beräkningar
kunde felet aldrig ens fördubblas.

<!-- S53 -->
Vår lilla simulering ger samma resultat.
Behåll bara 10 färska värden
på varje 100,
så har kurvan fortfarande inte kollapsat
efter 1 000 generationer.

<!-- S54 -->
Hur mycket AI-skriven data som är säkert
är man fortfarande oense om.
Vissa forskare säger att det mesta kan vara säkert,
om datan filtreras.
En teoretisk artikel hävdar
att i vissa lägen
kan redan 1 % skada.

<!-- S55 -->
Men en sak är de överens om.
Kasta bort den ursprungliga mänskliga datan,
så försvinner kanterna.

<!-- S56 -->
Och kanterna är inte bara siffror.
Författarna till Nature-artikeln påpekar
att sällsynta händelser ofta är just de
som spelar roll för marginaliserade grupper.

<!-- S57 -->
AI-skriven text försvinner inte
av sig själv.
Om texterna från människor ska bestå
måste någon bevara dem
och hålla reda på var de kom ifrån.

<!-- S58 -->
Så om AI kan lära sig
av sina egna skapelser,
hur ser vi till
att den inte till slut glömmer
världen som skapade den?

<!-- S59 -->
Så här kommer en fråga till dig.
Borde AI-genererad data
någonsin ersätta data skapad av människor
i träningen?
Och i så fall, var skulle du dra gränsen?
Skriv vad du tycker i kommentarerna.
