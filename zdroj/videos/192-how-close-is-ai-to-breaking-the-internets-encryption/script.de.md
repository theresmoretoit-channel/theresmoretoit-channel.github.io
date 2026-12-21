<!-- S01 -->
Im November 2026 verbreitete sich online ein Gerücht.
Eines der großen KI-Labore, hieß es,
habe heimlich RSA geknackt,
eines der ältesten Schlösser,
die das Internet noch benutzt.

<!-- S02 -->
Elon Musk antwortete:
„Das habe ich von einigen Leuten gehört.“
Ein bekannter Informatiker schrieb,
er sei sich „praktisch sicher“,
dass die Labore auf brisanten Entdeckungen
für die Kryptografie säßen.

<!-- S03 -->
Dann, am 2. Dezember,
gaben das Weiße Haus, die NSA und die CISA
eine gemeinsame Erklärung ab.
Amerikanische KI-Firmen, hieß es,
hätten Entdeckungen gemeldet,
die sich auf einen Teil der Kryptografie auswirken,
die derzeit im Einsatz ist.

<!-- S04 -->
Welche Kryptografie?
Das sagten sie nicht.

<!-- S05 -->
Wie nah ist KI also daran,
die Verschlüsselung des Internets zu knacken?
Fangen wir mit dem Teil an,
den man tatsächlich messen kann.

<!-- S06 -->
Im September 2026
fiel ein öffentlicher Rekord.
Ein Forscher knackte mithilfe von Claude,
dem KI-Modell von Anthropic,
auf Anthropics Rechnern
die größte RSA-Zahl,
die je öffentlich geknackt wurde.

<!-- S08 -->
Um zu verstehen, was dieser Rekord bedeutet,
müssen wir sehen, was RSA eigentlich ist.

<!-- S09 -->
Nimm zwei Primzahlen
und multipliziere sie miteinander.
Das ist leicht.
Ein Handy schafft das auch bei riesigen Zahlen
in einem Bruchteil einer Sekunde.

<!-- S10 -->
Jetzt mach es rückwärts.
Hier ist das Produkt.
Finde die beiden Primzahlen.

<!-- S11 -->
Bei 15 ist es 3 mal 5.
Bei einer Zahl mit 617 Stellen
kennt niemand einen schnellen Weg.

<!-- S11b -->
Warum müssen es Primzahlen sein?
Eine Primzahl lässt sich nicht zerlegen
in ein Produkt kleinerer Zahlen.
Das Produkt zweier großer Primzahlen
lässt sich also nur auf eine Weise aufteilen:
wieder in genau diese beiden Primzahlen.
Es gibt keinen kleinen Teiler, den man zuerst findet.

<!-- S11c -->
Und man kann sie nicht einfach alle durchprobieren.
Die Anzahl der Primzahlen dieser Größe
ist ungefähr eine 1 mit 305 Nullen.
Das sind weit mehr, als es Atome
im ganzen Universum gibt.

<!-- S12 -->
Das ist der ganze Trick.
Die große Zahl ist öffentlich.
Die beiden Primzahlen bleiben geheim.
Wer sie kennt, kann in deinem Namen signieren
und lesen, was an dich geschickt wurde.

<!-- S13 -->
Eine solche 617-stellige Zahl
heißt RSA-2048.
Schlüssel dieser Größe sind noch täglich im Einsatz,
zum Beispiel in vielen der Zertifikate,
mit denen Websites beweisen, wer sie sind.

<!-- S14 -->
Der direkteste Weg, RSA zu knacken,
ist also, diese öffentliche Zahl
wieder in ihre zwei Primzahlen zu zerlegen.
Darum geht es bei den Rekorden.

<!-- S15 -->
Seit fast fünfzig Jahren
versuchen Leute das.
Und es gibt eine laufende Rangliste:
eine öffentliche Liste von Zahlen zum Knacken,
jede größer als die vorige.

<!-- S16 -->
Im Februar 2020
zerlegte ein Team aus sechs Forschern
eine Zahl mit 829 Bit.
Das entsprach der Arbeit
eines einzigen Prozessorkerns
über 2.700 Jahre,
verteilt auf viele Maschinen.

<!-- S17 -->
Dann nichts.
Sechs Jahre lang
hielt dieser Rekord.

<!-- S18 -->
Am 3. September 2026
fiel er.
Eric Lu
zerlegte mit einem KI-Agenten namens Devin
eine Zahl mit 862 Bit.

<!-- S19 -->
Sechzehn Tage später
fiel er erneut.
Steve Weis zerlegte mit Claude
eine Zahl mit 896 Bit.

<!-- S20 -->
Sechs Jahre nichts,
dann zwei Rekorde in sechzehn Tagen,
beide mit KI.

<!-- S21 -->
Wenn du nur darauf schaust,
scheint klar, wohin das führt.

<!-- S22 -->
Aber schau dir an, was die KI tatsächlich gemacht hat.

<!-- S23 -->
Bei beiden Rekorden kam dieselbe Methode zum Einsatz:
das allgemeine Zahlkörpersieb.
Es ist der beste bekannte Weg,
eine große Zahl zu zerlegen,
und das schon seit den 1990er-Jahren.

<!-- S24 -->
Keine der beiden KIs fand eine neue.
Lu schrieb, es habe
im Grunde keine algorithmischen Fortschritte gegeben.
Weis schrieb, die Arbeit habe
die Methode selbst nicht nennenswert verbessert.

<!-- S25 -->
Was die KI machte, war Ingenieursarbeit.
Sie schrieb die Software so um,
dass sie auf Grafikchips lief
statt auf gewöhnlichen Prozessoren.

<!-- S26 -->
Dann ließ sie die Berechnung
in den Pausen zwischen anderen Aufgaben laufen,
auf Maschinen, die sonst
ungenutzt geblieben wären.

<!-- S27 -->
Weis nutzte bis zu 2.048 Chips,
etwa zehn Tage lang.
Lus Durchlauf hätte zu Marktpreisen
rund 400.000 Dollar gekostet.

<!-- S28 -->
Das ist echter Fortschritt.
In beiden Fällen haben ein Forscher und eine KI
Spezialsoftware
an neue Hardware angepasst
und einen sechs Jahre alten Rekord gebrochen.

<!-- S29 -->
Aber es ist dieselbe alte Methode,
nur schneller.
Und auch „schneller“ stößt an Grenzen.

<!-- S30 -->
Mit jedem zusätzlichen Bit
kommt nicht einfach gleich viel Arbeit dazu.
Die Arbeit wächst viel schneller
als die Zahl selbst.

<!-- S31 -->
Der Schritt von 896 auf 1.024 Bit
macht die Aufgabe etwa 30-mal schwerer.
Lu schätzte, dass das Zerlegen
einer 1.024-Bit-Zahl heute
rund 30 Millionen Dollar kosten würde.

<!-- S32 -->
Und der Schritt von 1.024 auf 2.048,
die Größe, die das Web tatsächlich schützt,
macht sie noch einmal
etwa eine Milliarde Mal schwerer.

<!-- S33 -->
Eine Milliarde mal 30 Millionen Dollar.
Das ist mehrere hundert Mal so viel
wie die gesamte Wirtschaftsleistung der Welt.

<!-- S34 -->
Beide Forscher sagten es klar.
Ihre Rekorde gefährden
die heutigen Standardschlüssel mit 2.048 Bit nicht.

<!-- S35 -->
Nach diesem Maßstab
ist KI also überhaupt nicht nah dran.

<!-- S36 -->
Aber es gibt zwei Haken.

<!-- S37 -->
Der erste sind die alten Schlüssel.
Weis schrieb, sein Durchlauf zeige,
dass 1.024-Bit-Schlüssel jetzt für viele
Organisationen knackbar sind,
die so viele Grafikchips haben
wie ein ganzes Rechenzentrum.

<!-- S38 -->
Diese Schlüssel wurden vor Jahren ausgemustert.
Aber ausgemustert heißt nicht verschwunden.
Manche alten Geräte und Systeme
nutzen sie noch
und lassen sich nicht immer aktualisieren.

<!-- S38b -->
Wenn du selbst noch einen 1.024-Bit-Schlüssel nutzt,
etwa einen alten SSH-Schlüssel zum Anmelden,
ist jetzt ein guter Moment, ihn zu ersetzen.

<!-- S39 -->
Im November 2026
berichtete Google DeepMind,
dass KI-Agenten neue Wege gefunden hatten,
genau diese Schlüssel anzugreifen.

<!-- S40 -->
Einer setzte beim Signieren mit RSA an,
ganz ohne die Zahl zu zerlegen.
Auf dem Papier machte er das Fälschen einer Signatur
etwa 1.600-mal billiger,
in einem bestimmten Szenario.
In der Praxis, an einer bekannten Testaufgabe,
sank der Aufwand
etwa um den Faktor 3,5.

<!-- S41 -->
Der andere setzte wirklich bei den Zahlen an.
Wenn man schon
viele Schlüssel dieser Größe zerlegt,
wäre das bei jedem weiteren
etwa 30-mal billiger.
Wieder nur auf dem Papier.

<!-- S42 -->
Keiner von beiden betrifft 2.048-Bit-Schlüssel.
Aber achte darauf, was sich geändert hat.
Diesmal hat die KI nicht nur
eine alte Methode schneller laufen lassen.
Sie hat einen besseren mathematischen Ansatz gefunden.
Zumindest auf dem Papier.

<!-- S43 -->
Und das ist der zweite Haken.

<!-- S44 -->
Alles, was wir bisher gemessen haben,
setzt voraus, dass die Methode gleich bleibt.
Nur die Hardware wird besser.

<!-- S45 -->
Niemand hat je bewiesen,
dass es schwer ist, große Zahlen zu zerlegen.
Wir wissen nur, dass bisher niemand
einen schnellen Weg gefunden hat.

<!-- S46 -->
Und wir wurden schon einmal überrascht.

<!-- S47 -->
1977 stellten die drei Erfinder von RSA
im Scientific American eine Aufgabe:
eine Nachricht, verschlossen mit einer Zahl
mit 129 Stellen.

<!-- S48 -->
Einer von ihnen, Ron Rivest,
schätzte, dass das Zerlegen
einer Zahl etwa dieser Größe
40 Billiarden Jahre dauern würde.

<!-- S49 -->
Siebzehn Jahre später
war es geschafft.

<!-- S50 -->
1994
arbeiteten rund 600 Freiwillige zusammen.
Die Berechnung selbst dauerte acht Monate.
Die versteckte Nachricht lautete:
„Die Zauberworte sind squeamish ossifrage.“

<!-- S51 -->
Computer waren schneller geworden, ja.
Aber vor allem hatte sich die Methode geändert.
Die Schätzung lag nicht um ein paar Bits daneben.
Sie lag daneben,
weil jemand eine bessere Idee hatte.

<!-- S52 -->
„Wie nah“ lässt sich also
nicht wirklich in Bits messen.
Eine bessere Methode
ist kein Bit näher und kein Bit weiter weg.
Entweder es gibt sie,
oder nicht.

<!-- S53 -->
Und hier kommt das Gerücht zurück.

<!-- S54 -->
Der Wissenschaftler, der
„praktisch sicher“ gesagt hatte,
ergänzte später, dass das, was er sicher wusste,
noch weit entfernt war von einem schnellen Weg,
große Zahlen zu faktorisieren.
Ein Gerücht, schrieb er,
ist ein Gerücht ist ein Gerücht.

<!-- S55 -->
Doch am 5. Dezember
gaben Anthropic und OpenAI
eine gemeinsame Erklärung ab.

<!-- S56 -->
Forscher beider Unternehmen
hatten unabhängig voneinander
Schwächen gefunden
„in einem Teil der Kryptografie,
die das Internet schützt“,
und zwar beim Testen von Modellen,
die noch nicht öffentlich sind.

<!-- S56b -->
Sie hatten sie
der US-Regierung gemeldet.
Das waren die Entdeckungen
hinter der Erklärung vom 2. Dezember.

<!-- S57 -->
Die Schwächen, schrieben sie,
„liegen in der zugrunde liegenden Mathematik
und haben schon immer existiert“.

<!-- S58 -->
Sie sagten, die Ergebnisse
seien keine unmittelbare Gefahr für die Öffentlichkeit
und beträfen nicht
die neuen Post-Quanten-Standards,
die „auf anderen mathematischen Prinzipien beruhen,
die diese Schwächen nicht teilen“.

<!-- S58b -->
Sie sagten nicht,
welche Kryptografie betroffen ist.
Und wie sie es gemacht haben, veröffentlichen sie nicht.

<!-- S59 -->
Eines sagten sie noch.
Beide Firmen ziehen
die Umstellung ihrer eigenen Systeme
auf Post-Quanten-Kryptografie,
die künftigen Quantencomputern standhalten soll,
von einem Termin in mehreren Jahren
auf das erste Halbjahr 2027 vor.

<!-- S59b -->
Was haben Quantencomputer damit zu tun?
1994 fand der Mathematiker Peter Shor
einen schnellen Weg, große Zahlen zu zerlegen.
Dafür braucht es aber einen großen Quantencomputer,
und einen so großen hat noch niemand gebaut.

<!-- S59c -->
Post-Quanten-Kryptografie heißt: neue Schlösser,
gebaut auf anderer Mathematik.
Keine bekannte Methode knackt sie schnell,
egal auf welcher Art von Computer.

<!-- S60 -->
Nichts davon sagt, dass RSA geknackt ist.
Es sagt uns nur, was die beiden Firmen
mit ihren eigenen Systemen machen.

<!-- S63 -->
Wie nah ist KI also daran,
die Verschlüsselung des Internets zu knacken?

<!-- S64 -->
Mit roher Gewalt:
unvorstellbar weit weg.
Mit einer neuen Idee:
Außerhalb der Labore weiß das niemand.

<!-- S65 -->
Die eigentliche Frage ist also nicht,
wie schwer das Schloss heute zu knacken ist.
Sondern wie schnell wir die Schlösser austauschen können,
sobald jemand die Idee hat.

<!-- S66 -->
Deshalb hier eine Frage an dich.
Wenn ein Labor einen Weg fände,
die Verschlüsselung zu knacken, die alle nutzen,
sollte es die Methode veröffentlichen
oder geheim halten?
Schreib es mir in die Kommentare.
