
# Elemente und Aufbau des Gerätes
Elbanquos Kitchentimer besteht aus folgenden Elementen:
* 8 stellige LED Ziffenanzeige
* Je Timer eine Status LED
* Je Timer ein dedizierter Taster
* Zentraler Drehknopf

# Schnellstart
Um einen Timer zu aktivieren ist folgendes zu tun
* Taster eines inaktiven Timers (LED des Timers ist dauerhaft aus und es leuchtet nur der Dezimalpunkt für den Timer) drücken -> Es wird eine vorprogrammierte Laufzeit vorgeschlagen. Die Led des Timers blinkt.
* Mit dem zentralen Drechknopf die gewünschte Zeit einstellen
* Zeit mit einem Druck auf den zentralen Drehknopf eingeben - der Timer startet (LED leuchtet jetzt dauerhaft, im Display wird die Restzeit auf der Position des Timers angezeigt. Der Dezimalpunkt zu dem Timer blinkt in langen Abständen)
Erreicht der Timer 0 Sekunden ertönt ein Alarmsignal und die Ziffern des Timers blinken in einem Alarmmuster.
Der Alarm kann mit einem Druck auf den Taster des Timers bestätigt (und damit abgeschaltet) werden. Nach 15 Sekunden schaltet sich der Alarm von alleine ab. 
Der Timer befindet sich jetzt im Nachlaufmodus. Die Led des Timers ist wieder aus und auf dem Display werden  zwei Unterstrichen und ein Dezimalpunkt angezeigt. Mittels des Tasters zum Timer kann die seit dem Alarm verstrichende Zeit angezeigt werden. Um den Timer komplett zu deaktivieren ist folgendes zu tun:
* Taster des Timers drücken um die Nachlaufzeit anzuzeigen
* Taster des Timers drücken und 5 Sekunden halten -> Für den Timer wird kurz "OF angezeigt und der Timer ist danach wieder im Ruhezustand

# Die Zeitanzeige im Detail
Die Zeiten der Timer werden auf dem Display in zwei verschiedene Weisen angezeigt.
## Kompakte Darstellung
In der kompakten Darstellung werden die Zeiten von allen Timern nebeneinander angezeigt. Für jeden Timer sind zwei Ziffern der Anzeige passend zur Position des Tasters und der LED vorgesehen. Die Darstellung ist wie folgt:
* nur ein "." = Der Timer ist deaktiviert
* "_._" = Der Timer ist im Nachlaufmodus
* "zz" (Zwei Ziffern, ohne Punkt, abwärtslaufend) - Verbleibende Sekunden zz bis zum Alarm
* "y.z" (Zwei Ziffern, mit einem Punkte getrennt) - ab 60 Sekunden: Vor dem Punkt : Verbleibende Minuten y, Nach dem Punk verbeibende 10 Sekundenschritte
* "yy." (Zwei Ziffern, gefolgt von einem Punkt) - ab 10 Minuten: Verbleibende Minuten
* "xh" - (eine Ziffer gefolgt von einem kleinen h) - ab 1 Stunde: Verbleibende Stunden
* "Hx" - (Ein großes H gefolgt von einer Ziffer) - ab 10 Stunden: Verbleibende 10 Stundenschritte
* "vd" - (eine Ziffer gefolgt von einem d) - ab 24 Stunden: verbleibende Tage

## Ausführliche Darstellung
In der ausführlichen Darstellung wird ein einzelne Zeit angezeigt. Gehört die Zeit zu einem Timer, wird dies durch die schnellt blinkende LED des jewiligen Timers signalisiert. 
Es gibt zwei Formate der Darstellung:
* xxhyy.zz - Für alle Werte unter 24 Stunden wird die Stunde x, die Minuten yy und die Sekunden zz angezeigt
* vdxxhyy. - Wert größer 24 Studen werden mit der Anzahl Tage v, die Stunden xx und Minuten yy angezeigt.

# Die Funktionen im Einzelnen
Alle Funktionen werden hier ausgehend vom "Ruhemodus" = Anzeige aller Timer parallel beschrieben
## Timer Einstellen und Starten
### Variante 1 
* Taster eines deaktivierten Timers drücken -> für den Timer vorprogrammierte Vorschlagszeit erscheint, Led des Timers blinkts
* Mit dem Drehregler die Zeit anpassen
* Timer starten indem man auf den Drehregler drückt oder erneut die Taste des Timers betätigt
* Option: Drückt man stattdessen die Taste eines anderen inaktiven Timers (LED ist dauerhaft aus), wird dieser als Ziel für die eingestellte Zeit ausgewählt(LED blinkt). Ein erneuter Druck auf dessen Taster oder den Drehknopf startet diesen Timer. Der ursprüngich ausgewählte Timer bleibt dann unberührt.

### Variante 2
* Mit dem Drehregler eine Zeit einstellen
* Taster eines inaktiven Timers(LED dauerhaft aus) drücken -> LED des Timers blinkt
* Mit einerm erneuten Druck auf den Taster des Timers oder den Drehregler wird der Timer gestartet.
* Option: Wird nach der Auswahl des Timers, die Taste eines anderen inaktiven Timers gedrückt, wird dieser als Ziel für die eingestellte Zeit ausgewählt.

## Timer Alarm bestätigen
Wenn ein Timer im Alarmmodus ist, kann dieser deaktiviert werden in dem man
* den Taster des Timers einmal betätigt
Dies funktioniert auch, während man einen anderen Timer gerade anschaut oder einstellt.

(to be continued...)

# Referenz zur Status LED der einzelnen Timer
* LED dauerhaft aus: Der Timer ist bereit eine neue Startzeit entgegenzunehmen (deaktiviert oder im Nachlaufmodus)
* LED dauerhaft an: Der Timer läuft
* LED blinkt schnell mit kurzen Pausen: Der Timer hat einen Alarm
* LED blinkt regelmäßig: Der Timer wird gerade angezeigt / eingestellt
* LED setzt kurz im "Herzryhtmus" aus: Der Timer ist im Pausemodus