<!-- S01 -->
I november 2026 spreds ett rykte på nätet.
Ett av de stora AI-labben, sades det,
hade i tysthet knäckt RSA,
ett av de äldsta låsen
som internet fortfarande använder.

<!-- S02 -->
Elon Musk svarade:
”Det har jag hört från några stycken.”
En välkänd datavetare skrev
att han var ”så gott som säker”
på att labben satt på upptäckter som skulle
slå ner som en bomb i kryptografivärlden.

<!-- S03 -->
Sedan, den 2 december,
gick Vita huset, NSA och CISA
ut med ett gemensamt uttalande.
Amerikanska AI-företag, stod det,
hade rapporterat upptäckter
som påverkar en del av den kryptografi
som används i dag.

<!-- S04 -->
Vilken kryptografi?
Det sa de inte.

<!-- S05 -->
Så hur nära är AI
att knäcka internets kryptering?
Vi börjar med den del
som vi faktiskt kan mäta.

<!-- S06 -->
I september 2026
föll ett offentligt rekord.
En forskare som använde Claude,
Anthropics AI-modell,
på Anthropics datorer,
knäckte det största RSA-tal
som någonsin knäckts offentligt.

<!-- S08 -->
För att förstå vad det rekordet betyder
måste vi se vad RSA egentligen är.

<!-- S09 -->
Ta två primtal
och multiplicera dem med varandra.
Det är lätt.
En mobil gör det med jättestora tal
på en bråkdel av en sekund.

<!-- S10 -->
Gör det nu baklänges.
Här är produkten.
Hitta de två primtalen.

<!-- S11 -->
För 15 är det 3 gånger 5.
För ett tal med 617 siffror
känner ingen till något snabbt sätt.

<!-- S11b -->
Varför måste det vara primtal?
Ett primtal kan inte delas upp
i mindre tal som multipliceras med varandra.
Så produkten av två stora primtal
kan bara delas upp på ett sätt:
i just de två primtalen.
Det finns ingen liten faktor att hitta först.

<!-- S11c -->
Och du kan inte bara prova alla.
Antalet primtal av den storleken
är ungefär en etta följd av 305 nollor.
Det är långt fler än det finns atomer
i hela universum.

<!-- S12 -->
Det är hela tricket.
Det stora talet är offentligt.
De två primtalen förblir hemliga.
Den som känner till dem kan signera i ditt namn
och läsa det som skickats till dig.

<!-- S13 -->
Ett sådant tal med 617 siffror
kallas RSA-2048.
Nycklar av den storleken används fortfarande varje dag,
till exempel i många av de certifikat
som webbplatser använder för att visa vilka de är.

<!-- S14 -->
Så det mest direkta sättet att knäcka RSA
är att dela upp det offentliga talet
i dess två primtal igen.
Det är det rekorden handlar om.

<!-- S15 -->
Folk har försökt
i nästan femtio år.
Och det finns en resultattavla som hela tiden uppdateras:
en lista med tal som lagts ut som utmaningar,
vart och ett större än det förra.

<!-- S16 -->
I februari 2020
delade ett team på sex forskare
upp ett tal som var 829 bitar långt.
En enda processorkärna
skulle ha behövt 2700 år,
men arbetet fördelades
på många maskiner.

<!-- S17 -->
Sedan ingenting.
I sex år
stod sig det rekordet.

<!-- S18 -->
Den 3 september 2026
föll det.
Eric Lu,
som arbetade med en AI-agent som heter Devin,
delade upp ett tal som var 862 bitar långt.

<!-- S19 -->
Sexton dagar senare
föll det igen.
Steve Weis, som arbetade med Claude,
delade upp ett som var 896 bitar långt.

<!-- S20 -->
Sex år av ingenting,
sedan två rekord på sexton dagar,
båda med AI.

<!-- S21 -->
Om du bara tittar på det
verkar det självklart vart det här är på väg.

<!-- S22 -->
Men titta på vad AI:n faktiskt gjorde.

<!-- S23 -->
Båda rekorden sattes med samma metod:
det allmänna talkroppssållet.
Det är det bästa sätt som någon känner till
för att dela upp ett stort tal,
och det har det varit sedan 1990-talet.

<!-- S24 -->
Ingen av AI:erna hittade en ny.
Lu skrev att det i stort sett
inte gjordes några algoritmiska framsteg.
Weis skrev att arbetet inte
förbättrade själva metoden nämnvärt.

<!-- S25 -->
Det AI:n gjorde var ingenjörsarbete.
Den skrev om programvaran
så att den kunde köras på grafikkretsar
i stället för på vanliga processorer.

<!-- S26 -->
Sedan körde den jobbet
i luckorna mellan annat arbete,
på maskiner som annars
skulle ha stått oanvända.

<!-- S27 -->
Weis använde upp till 2048 kretsar
i ungefär tio dagar.
Lus körning skulle ha kostat
runt 400 000 dollar till marknadspris.

<!-- S28 -->
Det är verkliga framsteg.
I båda fallen anpassade en forskare och en AI
specialiserad programvara
till ny hårdvara
och slog ett sex år gammalt rekord.

<!-- S29 -->
Men det är samma gamla metod,
som bara går snabbare.
Och snabbare går det bara till en viss gräns.

<!-- S30 -->
Arbetet ökar inte med lika mycket
för varje extra bit.
Det växer mycket snabbare
än talet gör.

<!-- S31 -->
Att gå från 896 bitar till 1024
gör jobbet ungefär 30 gånger svårare.
Lu uppskattade att en uppdelning
av ett 1024-bitarstal i dag
skulle kosta runt 30 miljoner dollar.

<!-- S32 -->
Och att gå från 1024 till 2048,
den storlek som faktiskt skyddar webben,
gör det ytterligare
ungefär en miljard gånger svårare.

<!-- S33 -->
En miljard gånger 30 miljoner dollar.
Det är hundratals gånger
hela världsekonomin.

<!-- S34 -->
Båda forskarna sa det rakt ut.
Deras rekord hotar inte
dagens vanliga 2048-bitarsnycklar.

<!-- S35 -->
Så med det måttet
är AI inte alls nära.

<!-- S36 -->
Men det finns två hakar.

<!-- S37 -->
Den första är de gamla nycklarna.
Weis skrev att hans körning visar
att 1024-bitarsnycklar nu är inom räckhåll
för många organisationer
med lika många grafikkretsar
som ett helt datacenter.

<!-- S38 -->
De nycklarna pensionerades för flera år sedan.
Men pensionerade är inte samma sak som borta.
Vissa gamla enheter och system
använder dem fortfarande,
och de går inte alltid att uppdatera.

<!-- S38b -->
Om du själv fortfarande använder en 1024-bitarsnyckel,
till exempel en gammal SSH-nyckel för inloggning,
är det ett bra tillfälle att byta ut den nu.

<!-- S39 -->
I november 2026
rapporterade Google DeepMind
att AI-agenter hade hittat nya sätt
att angripa just de nycklarna.

<!-- S40 -->
Det ena angrep hur RSA signerar,
utan att dela upp talet alls.
På pappret blev det ungefär 1600 gånger billigare
att förfalska en signatur,
i en viss situation.
När det faktiskt prövades, i ett känt test,
blev arbetet
ungefär tre och en halv gånger mindre.

<!-- S41 -->
Det andra angrep faktiskt talen.
Om du redan delar upp
många nycklar av den storleken,
skulle varje ny nyckel bli
ungefär 30 gånger billigare att dela upp.
Återigen bara på pappret.

<!-- S42 -->
Inget av dem rör 2048-bitarsnycklar.
Men lägg märke till vad som ändrades.
Den här gången fick AI:n inte bara
en gammal metod att gå snabbare.
Den kom på en bättre matematisk metod.
Åtminstone på pappret.

<!-- S43 -->
Och det är den andra haken.

<!-- S44 -->
Allt vi har mätt hittills
förutsätter att metoden förblir densamma.
Bara hårdvaran blir bättre.

<!-- S45 -->
Ingen har någonsin bevisat
att det är svårt att dela upp stora tal.
Vi vet bara att ingen
har hittat ett snabbt sätt än.

<!-- S46 -->
Och vi har blivit överraskade förut.

<!-- S47 -->
1977 publicerade RSA:s tre uppfinnare
en utmaning i Scientific American:
ett meddelande låst med ett tal
som var 129 siffror långt.

<!-- S48 -->
En av dem, Ron Rivest,
uppskattade att uppdelningen
av ett tal av ungefär den storleken skulle ta
40 biljarder år.

<!-- S49 -->
Sjutton år senare
var det gjort.

<!-- S50 -->
1994
samarbetade omkring 600 frivilliga.
Själva beräkningen tog åtta månader.
Det dolda meddelandet löd:
”De magiska orden är squeamish ossifrage.”

<!-- S51 -->
Datorerna hade blivit snabbare, ja.
Men framför allt hade metoden ändrats.
Uppskattningen slog inte fel med några bitar.
Den slog fel
för att någon fick en bättre idé.

<!-- S52 -->
Så ”hur nära”
går egentligen inte att mäta i bitar.
En bättre metod
är varken en bit närmare eller en bit längre bort.
Antingen finns den,
eller så finns den inte.

<!-- S53 -->
Och här kommer ryktet tillbaka.

<!-- S54 -->
Forskaren som sa
”så gott som säker”
lade senare till att det han var säker på
var långt ifrån ett snabbt sätt
att faktorisera stora tal.
Ett rykte, skrev han,
är ett rykte är ett rykte.

<!-- S55 -->
Men den 5 december
gick Anthropic och OpenAI
ut med ett gemensamt uttalande.

<!-- S56 -->
Forskare på båda företagen
hade, var för sig,
hittat svagheter
”i en del av den kryptografi
som skyddar internet”,
när de testade modeller
som inte är offentliga än.

<!-- S56b -->
De hade rapporterat dem
till den amerikanska regeringen.
Det var de upptäckterna
som låg bakom uttalandet den 2 december.

<!-- S57 -->
Svagheterna, skrev de,
”finns i den underliggande matematiken
och har alltid funnits”.

<!-- S58 -->
De sa att fynden
inte är något omedelbart hot mot allmänheten,
och att de inte påverkar
de nya postkvantstandarderna,
som ”bygger på andra matematiska principer
som inte har samma svagheter”.

<!-- S58b -->
De sa inte
vilken kryptografi som är drabbad.
Och hur de gjorde tänker de inte publicera.

<!-- S59 -->
De sa en sak till.
Båda företagen tidigarelägger
flytten av sina egna system
till postkvantkryptografi,
som är byggd för att klara framtida kvantdatorer.
Flytten låg flera år fram i tiden,
nu ska den ske första halvåret 2027.

<!-- S59b -->
Var kommer kvantdatorer in?
1994 hittade matematikern Peter Shor
ett snabbt sätt att dela upp stora tal.
Men det kräver en stor kvantdator,
och ingen har byggt en som är tillräckligt stor än.

<!-- S59c -->
Postkvantkryptografi betyder nya lås,
byggda på annan matematik,
som ingen känd metod kan dyrka upp snabbt,
oavsett vilken sorts dator man har.

<!-- S60 -->
Inget av det säger att RSA är knäckt.
Det säger bara vad de två företagen
gör med sina egna system.

<!-- S63 -->
Så, hur nära är AI
att knäcka internets kryptering?

<!-- S64 -->
Med råstyrka:
omöjligt långt ifrån.
Med en ny idé:
det vet ingen utanför labben.

<!-- S65 -->
Så den verkliga frågan är inte
hur svårt låset är att dyrka upp i dag.
Utan hur snabbt vi kan byta lås
när någon väl kommer på idén.

<!-- S66 -->
Så här kommer en fråga till dig.
Om ett labb hittade ett sätt
att knäcka den kryptering som alla använder,
borde det då publicera metoden
eller hålla den hemlig?
Skriv i kommentarerna.
