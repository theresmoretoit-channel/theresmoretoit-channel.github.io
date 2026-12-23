<!-- S01 -->
Schau dir auf fast jedem Windows-PC
die Laufwerke an.
Es gibt kein Laufwerk A.
Es gibt kein Laufwerk B.
Die Liste fängt einfach bei C an.

<!-- S02 -->
So ist es auf einem nagelneuen Laptop.
So ist es auf einem Server
in einem Rechenzentrum.
Wahrscheinlich ist es auch so
auf dem Computer, der gerade auf deinem Schreibtisch steht.
Wo sind also A und B geblieben?

<!-- S03 -->
Die kurze Antwort: Disketten.
Als IBM seinen Personal Computer
1981 vorstellte, gab es gar keine Festplatte.
Programme und Dateien lagen auf Disketten.

<!-- S04 -->
In den Rechner passten zwei Diskettenlaufwerke.
Das erste war A.
Das zweite war B.
Eins für dein Programm, eins für deine Daten,
und du konntest von einem aufs andere kopieren.

<!-- S05 -->
Dann kam 1983 der IBM PC XT
mit einer eingebauten Festplatte von zehn Megabyte.

<!-- S05a -->
Und hier ist ein Detail, das die meisten übersehen.
In der Grundausstattung hatte der XT nur ein Diskettenlaufwerk.
Aber DOS tat so, als gäbe es zwei.
A und B zeigten auf genau dasselbe Laufwerk,
und um zwischen zwei Disketten zu kopieren,
bat DOS dich einfach, sie zu tauschen.

<!-- S05b -->
Also bekam die Festplatte den nächsten Buchstaben.
C.

<!-- S06 -->
Das ist die Geschichte, die die meisten kennen.
Und die Lage von 1983 erklärt sie perfekt.

<!-- S07 -->
Was sie nicht erklärt,
ist, warum ein Laptop, der dieses Jahr gekauft wurde,
der nie eine Diskette gesehen hat
und nie eine sehen wird,
immer noch bei C anfängt.

<!-- S08 -->
Schon 2003
begannen Diskettenlaufwerke,
aus neuen PCs zu verschwinden.
Warum sind die Buchstaben dann nicht nachgerückt?
Warum gibt es überhaupt Buchstaben?

<!-- S09 -->
Und jetzt kommt das Seltsame.
Windows selbst
glaubt eigentlich gar nicht an sie.

<!-- S10 -->
Um zu sehen, woher die Buchstaben kommen,
müssen wir zurückgehen,
noch vor den IBM PC, ins Jahr 1974.

<!-- S11 -->
In diesem Jahr schrieb ein Programmierer
namens Gary Kildall
ein Betriebssystem
für kleine Computer
mit Intels 8080-Chip.
Er nannte es CP/M.

<!-- S12 -->
CP/M benannte seine Laufwerke mit Buchstaben.
Das erste Laufwerk war A, das zweite B,
und so weiter.
Tippte man A:, arbeitete man
auf dem ersten Laufwerk.

<!-- S13 -->
Ende der 1970er-Jahre
war CP/M das Standardsystem
für Mikrocomputer in Firmen,
und dafür entstand
eine Fülle von Programmen.

<!-- S14 -->
1980 brauchte Tim Paterson
bei Seattle Computer Products
ein Betriebssystem für den 8086.
CP/M für diesen Chip verspätete sich.

<!-- S15 -->
Also schrieb er sein eigenes
und sorgte bewusst dafür, dass es wie CP/M funktionierte,
damit sich CP/M-Programme
mit wenig Aufwand portieren ließen.

<!-- S16 -->
Er nannte es QDOS:
das „Quick and Dirty Operating System“.

<!-- S17 -->
Microsoft kaufte es
und machte daraus MS-DOS.
IBM bot es 1981 mit seinem neuen PC an,
als PC DOS.
Die Laufwerksbuchstaben kamen
mit allem anderen mit.

<!-- S18 -->
Das Erste, was man über DOS wissen muss:
Es wurde gebaut, um kompatibel zu sein
mit etwas Älterem.
Kompatibilität war keine Last,
die es sich erst später aufgeladen hat.
Sie war vom ersten Tag an da.

<!-- S19 -->
Unterdessen gab es schon seit Jahren
eine ganz andere Idee.
Unix, entstanden in den Bell Labs
im Jahr 1969,
hatte überhaupt keine Laufwerksbuchstaben.

<!-- S20 -->
Alles lag in einem einzigen Baum
mit einer einzigen Wurzel.
Eine zweite Platte bekam keinen neuen Namen.
Sie wurde einfach
irgendwo in den Baum eingehängt,
als wäre sie nur ein weiterer Ordner.

<!-- S21 -->
Linux und macOS arbeiten bis heute so.
Zwei verschiedene Antworten
auf dieselbe Frage,
und beide gibt es noch immer.

<!-- S22 -->
1983 war die Festplatte also C.
Aber das war nur eine Konvention.
Nichts in der Hardware schrieb vor,
dass die Festplatte C sein musste.

<!-- S23 -->
In Japan sieht man den Beweis.
Die PC-98-Computer von NEC
beherrschten den japanischen Markt
von den 1980ern bis Mitte der 1990er.
Sie liefen mit einer eigenen MS-DOS-Version
und später auch mit einer eigenen Windows-Version.

<!-- S24 -->
Auf einem PC-98 war A nicht für Disketten reserviert.
Startete man den Rechner von Diskette,
war die Diskette A.
Startete man ihn von der Festplatte,
war die Festplatte A.
Die Disketten kamen danach.

<!-- S25 -->
Am Ende stellte auch Japan um.
Als der PC-98 Platz machte
für IBM-kompatible PCs,
Ende der 1990er-Jahre,
wurde die Festplatte auch dort zu C.

<!-- S25b -->
C war also nie ein Naturgesetz.
Es war einfach der nächste freie Buchstabe
auf einem amerikanischen Computer.
Die eigentliche Frage ist, warum es dort geblieben ist.

<!-- S26 -->
Und die Antwort ist alles,
was danach geschrieben wurde.

<!-- S27 -->
In den 1980er- und 1990er-Jahren
wurden unzählige Programme, Installer
und Skripte geschrieben,
von Leuten, die wussten,
dass die Festplatte C war.
Also schrieben sie C: direkt in den Code.

<!-- S28 -->
Installiere dich hier.
Speichere deine Einstellungen dort.
Such diese Datei
im Windows-Ordner auf C.

<!-- S29 -->
Windows bietet tatsächlich eine Möglichkeit,
abzufragen, wo das System liegt.
In Windows NT gibt es eine Einstellung
namens SystemDrive,
und zwar seit Anfang der 1990er.

<!-- S30 -->
Aber ein Programm, das nie fragt,
funktioniert trotzdem einwandfrei,
solange die Antwort C ist.
Und bei fast allen war sie das.

<!-- S31 -->
So wird aus einer Gewohnheit eine Abhängigkeit.
Jedes Programm, das C voraussetzte,
machte es ein bisschen teurer,
dem Systemlaufwerk einen anderen Buchstaben als C zu geben.

<!-- S32 -->
Und wenn es nicht C war, ging etwas kaputt.
Zu Zeiten von Windows XP
landete Windows bei Leuten, die es
auf einer zweiten Partition installierten,
oft auf D oder E.

<!-- S33 -->
Windows selbst kam damit klar.
Viele andere Programme nicht.
Programme installierten sich
am falschen Ort
oder fanden ihre eigenen Dateien nicht.

<!-- S34 -->
Seit Windows Vista gilt:
Wenn du von DVD oder USB-Stick installierst,
umgeht der Installer das alles stillschweigend.
Egal, auf welche Partition Windows kommt,
Windows sieht diese Partition als C.

<!-- S35 -->
Mit anderen Worten: Microsoft hörte auf,
gegen die Konvention zu kämpfen,
und fing an, sie durchzusetzen.

<!-- S36 -->
Und die Buchstaben A und B?
Sie sind nicht verboten.
Windows lässt dich
fast jedem beliebigen Laufwerk einen davon geben.
Manche nutzen still und leise B:
für ihr Backup-Laufwerk.

<!-- S37 -->
Aber von sich aus hält Windows sie
immer noch für Diskettenlaufwerke frei,
falls doch noch eins auftaucht,
und gibt jedem anderen Laufwerk
einen Buchstaben ab C.

<!-- S38 -->
Jetzt zum Seltsamen.
1993 brachte Microsoft
ein neues Betriebssystem heraus,
von Grund auf neu entworfen.
Windows NT.

<!-- S39 -->
Jede Windows-Version seit XP,
auch die, die du heute benutzt,
baut darauf auf.
Und tief im Inneren von NT
haben Laufwerke überhaupt keine Buchstaben.

<!-- S40 -->
Für das System selbst
ist deine Platte ein Gerät
mit einem langen, langweiligen Namen,
etwa so:
\Device\HarddiskVolume3.

<!-- S41 -->
Und C:?
C: ist nur eine Abkürzung.
Eine symbolische Verknüpfung,
in einer internen Namensliste abgelegt,
die auf dieses Gerät zeigt.

<!-- S42 -->
Sie ist da, damit Programme,
die Pfade im DOS-Stil erwarten,
immer noch finden, was sie suchen.
Der Buchstabe ist nicht die Platte.
Er ist ein Etikett, das außen draufklebt.

<!-- S43 -->
In gewissem Sinn ist C: ein Kostüm.
Windows trägt es
für Programme aus den 1980ern
und für alles, was sie nachgeahmt hat.

<!-- S44 -->
Und weil es nur ein Etikett ist,
kommt Windows auch ohne aus.
Seit Windows 2000
kannst du eine Platte in einen Ordner einhängen,
genau wie bei Unix.
Unter anderem, weil sechsundzwanzig Buchstaben
für manche Rechner
einfach nicht reichten.

<!-- S45 -->
Es funktioniert.
Aber so richtig ins System passt es nie.
Manche Software geht immer noch davon aus,
dass jedes Laufwerk einen Buchstaben hat.

<!-- S46 -->
Frag so ein Programm, wie viel Platz noch frei ist
in diesem Ordner,
und es schaut auf den Anfang des Pfads.
Es sieht C.
Also meldet es den freien Platz auf C,
nicht auf der Platte, auf die es tatsächlich schreibt.

<!-- S47 -->
Warum heißt deine Festplatte also immer noch C?
Nicht wegen der Disketten.
Die erklären nur,
woher der Buchstabe kam.

<!-- S48 -->
Sie heißt immer noch C, weil vierzig Jahre lang
Software von Leuten geschrieben wurde,
die davon ausgingen.
Dieses Versprechen zu halten,
kostet Microsoft fast nichts.
Es zu brechen, würde alle etwas kosten.

<!-- S49 -->
So überleben alte Dinge
in der Informatik.
Nicht, weil niemand etwas Besseres
bauen könnte,
sondern weil so viel darauf gebaut wurde,
dass das Alte still und leise
Teil des Fundaments wurde.

<!-- S50 -->
Diskettenlaufwerke sind längst verschwunden.
Aber ihre Plätze, A und B,
werden immer noch freigehalten,
wie reservierte Stühle für Gäste,
die schon seit einer Generation
nicht mehr kommen.

<!-- S51 -->
Also, hier ist eine Frage an dich.
Nutzt eines deiner Laufwerke A: oder B:?
Und hattest du Windows schon mal
auf einem anderen Laufwerk als C:?
Schreib es mir in die Kommentare.
