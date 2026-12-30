<!-- S01 -->
Im November 2026
hatte Microsoft gute Nachrichten
für Nutzer von Windows 11.
Der Datei-Explorer, hieß es,
sei deutlich schneller geworden.

<!-- S02 -->
Das Unternehmen hatte endlich herausgefunden,
warum er ständig einfror,
hakte und endlose
Ladeanzeigen zeigte.

<!-- S03 -->
Und die Lösung?
Viele Aufgaben, für die womöglich
das Netzwerk oder die Festplatte nötig ist,
wurden aus dem Thread verlagert,
der für die Benutzeroberfläche zuständig ist.

<!-- S04 -->
Moment.
Das lief bei denen
im Thread der Benutzeroberfläche?

<!-- S05 -->
Offenbar ja.
Die Prüfung, ob eine Datei
auf OneDrive verfügbar ist, konnte genau
den Thread aufhalten, der das Fenster zeichnet
und auf deine Klicks reagiert.

<!-- S06 -->
Für die meisten Programmierer, die
grafische Anwendungen bauen,
ist das eine der ersten Regeln,
die sie überhaupt lernen.

<!-- S07 -->
Wie kommt es also, dass eines der größten
Softwareunternehmen der Welt
das im Jahr 2026 behebt,
in einem seiner meistgenutzten Programme?
Und warum ist die Lösung nicht so einfach wie
„nimm einfach einen anderen Thread“?

<!-- S08 -->
Fangen wir mit den Grundlagen an.
Die meisten grafischen Anwendungen
haben einen Hauptthread
für die Benutzeroberfläche.

<!-- S09 -->
Er verarbeitet Mausklicks,
Tastatureingaben und Fensterereignisse
und sorgt dafür, dass aktuell bleibt,
was du auf dem Bildschirm siehst.

<!-- S10 -->
Du klickst auf einen Ordner.
Die Anwendung muss den Klick bemerken,
den Ordner öffnen, seinen Inhalt zeigen
und bereit sein für alles, was du als Nächstes tust.

<!-- S11 -->
All das läuft über den UI-Thread.
Und ein Thread kann
immer nur eine Sache auf einmal tun.

<!-- S12 -->
Wenn er auf etwas Langsames wartet,
kann er nicht auf deine Maus reagieren,
solange er wartet.
Das Fenster ist noch da,
aber es reagiert nicht mehr.

<!-- S13 -->
Du klickst.

<!-- S13b -->
Nichts passiert.

<!-- S13c -->
Du klickst noch mal.

<!-- S13d -->
Immer noch nichts.

<!-- S14 -->
Nach etwa fünf Sekunden
entscheidet Windows,
dass das Fenster nicht reagiert,
und zeigt das in der Titelleiste an.

<!-- S15 -->
Dein Prozessor ist vielleicht fast untätig.
Deine SSD ist vielleicht völlig in Ordnung.
Das spielt keine Rolle.
Der eine Thread, der mit dir kommuniziert,
ist mit Warten beschäftigt.

<!-- S16 -->
Deshalb lautet eine der ersten Regeln
beim Bau einer grafischen Oberfläche:
Lass den UI-Thread nie
auf etwas warten, das langsam sein könnte.

<!-- S17 -->
Eine langsame Festplatte. Ein Netzlaufwerk.
Ein entfernter Server. Eine große Berechnung.
Solche Aufgaben gehören woandershin,
in einen Hintergrund-Thread
oder in einen asynchronen Aufruf.

<!-- S18 -->
Ob du mit C++ Builder angefangen hast,
mit Qt oder mit einer Android-App,
auf diese Regel bist du früh gestoßen.

<!-- S19 -->
Android überwacht das sogar.
Wenn der Hauptthread einer App
etwa fünf Sekunden lang nicht auf Eingaben reagiert,
bietet das System an, die App zu schließen.

<!-- S20 -->
Denn den Nutzern ist es egal,
wie wichtig die Arbeit ist.
Wenn ein Klick nichts bewirkt,
wirkt die Anwendung kaputt.

<!-- S21 -->
Warum also nicht einfach
alles Zeitaufwendige in einen anderen Thread verlagern
und fertig?

<!-- S22 -->
Weil der Hintergrund-Thread
die Antwort zwar finden kann,
aber nicht einfach ins Fenster greifen
und es verändern.
Er muss das Ergebnis
an den UI-Thread zurückgeben.

<!-- S23 -->
Und bis die Antwort ankommt,
wird sie vielleicht gar nicht mehr gebraucht.
Vielleicht bist du schon
in einem anderen Ordner.
Das Programm muss das bemerken
und die alte Antwort verwerfen.

<!-- S24 -->
Währenddessen muss die Oberfläche
irgendetwas anzeigen.
Einen Platzhalter. Ein Ladesymbol.
Einen Menüeintrag mit „Wird geladen“.

<!-- S25 -->
Arbeit in einen anderen Thread zu verlagern,
ist der einfache Teil.
Der schwierige Teil ist, beim Entwurf
an den Moment zu denken,
in dem du die Antwort noch nicht kennst.

<!-- S26 -->
Behalte das im Kopf,
denn genau dort
hatte der Datei-Explorer Probleme.

<!-- S27 -->
Die Erklärung kam von Ian LeGrow,
Microsofts Corporate Vice President
für den Kern von Windows,
als er auf der Microsoft Ignite Fragen beantwortete.

<!-- S28 -->
Ein Beispiel war eine Frage,
die der Explorer immer wieder stellte.
In LeGrows Worten:
„Oh, ist diese OneDrive-Datei
verfügbar oder nicht?
Ich prüfe das mal übers Netzwerk.“

<!-- S29 -->
Überleg mal, was das bedeutet.
Du öffnest einen Ordner.
Manche Dateien darin
gibt es vielleicht nur in der Cloud.

<!-- S30 -->
Um das herauszufinden, braucht es vielleicht das Netzwerk.
Und wenn diese Prüfung im UI-Thread läuft,
wartet das ganze Fenster auf die Antwort.

<!-- S31 -->
LeGrow erwähnte auch Festplattenprüfungen
und andere Vorgänge,
die womöglich auf den Speicher
oder das Netzwerk zugreifen müssen.

<!-- S32 -->
Dasselbe passierte
im Kontextmenü.
Manche Einträge
zeigten „Wird geladen, wird geladen,
wird geladen, wird geladen“,
weil sie Dinge
aus dem Netzwerk holten.

<!-- S33 -->
Wie die Tech-Seite Windows Latest
es beschrieb,
wuchs das Menü
und verschob sich unter dem Mauszeiger,
während diese Einträge nach und nach geladen wurden,
sodass Leute auf den falschen Eintrag klickten.

<!-- S34 -->
Das ist der schwierige Teil von vorhin.
Das Menü erschien,
bevor es wusste, was darin steht,
und ordnete sich dann
direkt unter deinem Mauszeiger neu.

<!-- S35 -->
Das ist nicht nur langsam.
Es ist unangenehm zu benutzen.

<!-- S36 -->
LeGrow beschrieb die Lösung
als großes Aufräumen.
Vieles, wofür womöglich
das Netzwerk oder eine Festplattenprüfung nötig ist,
wurde in separate Threads ausgelagert.

<!-- S37 -->
Microsoft sagt, damit sei man
etwa 80 Prozent
der Dinge losgeworden, durch die der Explorer hängen blieb.

<!-- S38 -->
Achte darauf, was diese Zahl bedeutet.
Sie heißt nicht, dass der Explorer
80 Prozent schneller ist.
Sie heißt, dass 80 Prozent
der Ursachen für Hänger
verschwunden sind.

<!-- S39 -->
Ein paar Hänger bleiben also.
Und bisher hat niemand außerhalb von Microsoft
gemessen,
wie viel es tatsächlich bringt.

<!-- S40 -->
Trotzdem: Schau dir an, was die Lösung ist.
Keine neue Rendering-Engine.
Kein neues Dateisystem.
Nur zeitaufwendige Aufgaben raus aus dem Thread,
der das Fenster am Leben hält.

<!-- S41 -->
Wie ist diese Arbeit also
überhaupt dort gelandet?
Wir müssen nicht raten.
LeGrow hat es direkt gesagt:

<!-- S42 -->
„Mit der Zeit sind Dinge
im UI-Thread gelandet,
die dort nicht hingehörten.“

<!-- S43 -->
Mit der Zeit.
Niemand hat sich hingesetzt und beschlossen,
dass die Oberfläche
auf das Netzwerk warten soll.

<!-- S43b -->
Ein Unternehmen mit so viel Geld
und Erfahrung
hat nicht einfach eine Regel vergessen,
die Anfänger früh lernen.
Es ist nach und nach von dieser Regel abgekommen,
eine kleine Ergänzung nach der anderen.

<!-- S44 -->
Der Datei-Explorer hat eine jahrzehntelange Geschichte.
Er ist nicht nur ein Fenster,
das die Dateien auf deiner SSD zeigt.

<!-- S45 -->
Er hat mit Netzwerkpfaden zu tun,
mit Cloud-Speicher, Vorschauen,
Dateidetails und Kontextmenüs
und vielen anderen Teilen von Windows.

<!-- S46 -->
Jedes davon hat jemand
irgendwann hinzugefügt,
und jede Ergänzung
sah für sich allein wohl harmlos aus.

<!-- S47 -->
Man nimmt eine Abkürzung.
Eine Abhängigkeit wird dauerhaft.
Eine Komponente, die anfangs einfach war,
ist am Ende zuständig
für zehn Dinge, die nichts miteinander zu tun haben.

<!-- S48 -->
Eine Komponente ruft eine andere auf.
Die wendet sich wiederum an die nächste.
Und irgendwo weiter unten in der Kette
wartet ein harmlos aussehender Aufruf
auf das Netzwerk.

<!-- S49 -->
Alles funktioniert ja
meistens noch,
also will niemand riskieren,
es anzufassen.

<!-- S50 -->
Und es ist den Leuten durchaus aufgefallen.
2021, noch bevor Windows 11 überhaupt erschienen war,
schrieb ein Tester in Microsofts eigenen Foren,
OneDrive-Ordner im Explorer
bräuchten ewig zum Öffnen
und würden manchmal einfrieren.

<!-- S51 -->
Microsoft hat durchaus versucht,
den Explorer schneller wirken zu lassen.
2025 testete Microsoft,
den Explorer im Hintergrund vorzuladen,
noch bevor du ihn überhaupt öffnest.
Und im Juni 2026
hat ein Update seinen Start beschleunigt.

<!-- S52 -->
Dadurch erscheint das Fenster früher.
Aber es hilft nicht,
wenn du mit der rechten Maustaste auf eine Datei klickst
und ein Menüeintrag sich
im Netzwerk auf die Suche nach etwas macht.

<!-- S53 -->
Es ist ein Unterschied,
ob man eine Anwendung
schneller wirken lässt
oder die Ursache dafür beseitigt,
dass sie ständig hängen bleibt.

<!-- S54 -->
Und hier wird es spannender
als die Frage nach den Threads.
Es ist nichts falsch daran,
dass der Datei-Explorer OneDrive kennt.

<!-- S55 -->
Ein kleines Wolkensymbol
neben einer Datei ist Integration.
Genau das erwartest du
von einem modernen Dateimanager.

<!-- S56 -->
Das Problem beginnt,
wenn davon, ob OneDrive antwortet,
abhängt, ob der Explorer
dir antworten kann.
Das ist dann keine Integration mehr.
Das ist Abhängigkeit.

<!-- S57 -->
Ein Dateimanager kann
mit einem Cloud-Dienst arbeiten.
Er sollte diesen Dienst aber nicht brauchen,
nur um einen Ordner zu öffnen
oder ein Menü anzuzeigen.

<!-- S58 -->
Frag ruhig die Cloud.
Aber warte nicht auf sie.
Zeig, was du schon weißt,
und ergänz den Rest,
wenn die Antwort kommt.

<!-- S59 -->
Wenn das Netzwerk langsam ist,
kann das Wolkensymbol
einen Moment später erscheinen.
Das Fenster sollte das nicht.

<!-- S60 -->
Das eigentliche Problem war also nicht,
dass Microsoft
nicht wusste, wie man
den Datei-Explorer schnell macht.

<!-- S61 -->
Microsoft entwickelt Windows,
die Werkzeuge, mit denen Leute
Windows-Anwendungen bauen,
und die Dokumentation,
die ihnen sagt,
dass sie den UI-Thread nicht blockieren sollen.

<!-- S62 -->
Das Problem war,
dass eine grundlegende Regel der Softwareentwicklung
nicht konsequent durchgesetzt wurde,
während sich die Software weiterentwickelte.

<!-- S63 -->
Eine reaktionsschnelle Oberfläche
sollte nichts sein, was man
als Leistungsverbesserung ankündigt.
Sie sollte eine Anforderung sein,
die jede neue Funktion erfüllen muss.

<!-- S64 -->
Manchmal ist die beste Verbesserung
keine weitere Funktion.
Kein weiterer Assistent,
kein weiteres Empfehlungsfeld
und kein weiteres neu gestaltetes Menü.

<!-- S65 -->
Manchmal geht es einfach darum,
dass die Anwendung, wenn jemand auf einen Ordner klickt,
nicht die nächsten
drei Sekunden
mit Warten auf das Netzwerk verbringt.

<!-- S66 -->
Microsoft sagt,
es habe das beim Explorer inzwischen weitgehend erledigt.
Wenn sich das bestätigt, ist das eine gute Nachricht.
Mal sehen, wie es sich anfühlt,
wenn es bei allen angekommen ist.

<!-- S67 -->
Aber die Lehre geht
über einen einzelnen Dateimanager hinaus.
Software bleibt nicht gut,
nur weil jede Funktion funktioniert.
Sie bleibt gut, wenn die Regeln
für die hundertste Funktion
genauso gelten wie für die erste.

<!-- S68 -->
Also, hier eine Frage an dich.
Welches Programm auf deinem Computer
friert immer noch ein, wenn es nicht sollte,
und worauf wartet es
deiner Meinung nach?
Schreib es mir in die Kommentare.
