#[[https://github.com/raeTen/otfbot-misc/blob/master/images/nip1.png|alt=NIP]]

##NoHead is perfect. Konventionelles IRC-Quizzing war gestern …

Das Spiel **NIP** ist ein neuartiges Quiz der Extraklasse und wird im IRC gespielt. Es geht bei diesem Quiz weniger um das Wissen einer richtigen Antwort, sondern darum, mit einer selbst erstellten "falschen" Antwort auf eine gegebene **NIP-Frage**, die anderen Mitspieler von der Richtigkeit der *eigenen* Antwort zu überzeugen um genau damit die meisten Punkte zu erzielen. Diese "falsche" Antwort muss nicht zwingend wirklich falsch sein, es gibt Fälle, da ist mit einem anderen Wort das gleiche wie in der "echten" Antwort gemeint.
Also, die **falschen** Antworten sollten für die anderen Mitspieler richtig "aussehen" und dürfen auch völlig falsch im Sinne der Frage sein.

Das Wählen (quizzen) von richtigen (originären) Antworten resultiert in einem "Trostpunkt" für den Antwort-wählenden Spieler. Dagegen führt das Wählen einer "falschen" Antwort dazu, dass der Spieler, der diese "falsche Antwort" gegeben hat, mit 3 Punkten belohnt wird, und zwar pro Spieler die diese Antwort wählten. Wählten also 2 Spieler diese "falsche" Antwort eines Spielers, gibt es 2*3 Punkte für diesen Spieler. Sind es gar drei oder mehr kommt noch ein Bonus von 2 Punkten hinzu. Es ist daher sehr lohnenswert beim Erstellen von "falschen" Antworten kreativ zu sein, und zwar so, dass eben möglichst viele Spieler auf die eigene Antwort "hereinfallen".
Das ist quasi der Sinn des Spiels, der eine Menge Spaß bringt.

_Mehr Details braucht man eigentlich gar nicht wissen um mitzuspielen._ Das Spiel erklärt sich quasi beim Zuschauen selbst.

[NIP im IRC für nativen Client](irc://irc.iz-smart.net/#nip)

[NIP via iz-smart webchat im Browser](https://webirc2.iz-smart.net/?encoding=utf&nick=Nippie?#nip)

[NIP via mibbit webchat im Browser](http://widget01.mibbit.com/?server=irc.iz-smart.net&channel=%23nip&noServerNotices=true&noServerMotd=true&forcePrompt=true)
***



Wer vorher mehr wissen möchte, lese weiter ;-)


Hauptsächlich wird also nicht das Antworten selbst bepunktet, sondern derjenige der bei einer "falschen" Antwort der Kreativste war.
Daraus ergibt sich auch, dass die eigentliche Haupt-Frage samt Antwort (NIP-Frage) im Idealfall schwer bis gar nicht, bzw. aus einem Allgemeinwissen heraus beantwortbar ist. Es bringt in dem Spiel wenig Vorteile viel zu wissen, oder gar während des Spieles im Internet nach Antworten zu suchen, man bekommt mit der "richtigen" Antwort nur einen Punkt. Darum geht es also nicht.

###===== Grundsätzliches =====
Es gibt einen wechselnden **"Quiz-Meister"** und einen **"Spiel-Admin"**.
Derjenige, der das Spiel mit **!startgame** startet, wird automatisch der **"Spiel-Admin"**. Dieser hat im Verlaufe des Spieles erweiterte Möglichkeiten den NIP-Bot zu steuern.
Der **"Quiz-Meister"** wird in einer chaotischen generierten Reihenfolge aus allen teilnehmenden Mitspielern vom Bot gewählt und hat in der entsprechenden Runde 'nur' die Aufgabe die **NIP-Frage** zu stellen und die richtige Antwort abzuliefern.
Es gibt in der neusten Version sogar die Möglichkeit, das Erstellen der **NIP-Frage** dem Bot zu überlassen,
allerdings bekommt man dann keinen Gefälligkeits-Punkt für das Erstellen der Frage samt Antwort.
Der reihum gewählte **Quiz-Meister** nimmt ohnehin an der Runde selbst nicht teil, sondern erstellt, bzw. lässt die **NIP-Frage** vom Bot erstellen.Ob Letzteres überhaupt möglich ist, kann vom **Spiel-Admin** aktiviert/deaktiviert werden. 
Der "Wert" für das Einstellen von NIP-Fragen kann nun auch mit !nipval (nur in der Startphase) vom Spiel-Admin geändert werden, hier gibt es die Möglichkeit zwischen 0-5 Punkten zu wählen, das sollte von allen vereinbart werden.
Defacto ist das generieren von NIP-Fragen eine Herausforderung und ggf. "nervig". So ist das honorieren davon nur selbstverständlich. Wenn man 5 Punkte dafür bekommt, wird man es lieber tun als wenn es 0 wären.

Zum Mitspielen braucht man eigentlich nur noch wissen, wie so eine **NIP-Frage** idealerweise aussieht und wie man diese generiert. Mit etwas Kreativität und 1-2 Runden im IRC-Kanal zuschauen hat man schnell heraus, wie das Spiel funktioniert und wie sehr es dann Spaß macht.

###===== Kriterien für NIP-Fragen =====
Es gibt für die **NIP-Fragen** kein Rezept, hier wird versucht zu erklären, wie so eine Frage auszusehen hat.
Entscheidend ist schon, dass diese Hauptfrage zwar nicht adhoc nachvollziehbar beantwortbar sein sollte, aber die
Antwort sollte schon zwingend wirklich richtig bzw. korrekt sein.

Eine **NIP-Frage** ist…
  * … von den Anderen bestenfalls nicht richtig zu beantworten 
  * … exotischer Natur, keine reine Wissensfrage im Sinne von Allgemeinwissen
  * … so gestellt, dass eine Schnell-Recherche unmöglich ist, 
  * … beispielsweise ein Link auf ein Bild und eine Frage dazu 
  * … eine Scherzfrage oder "offene" Fragen (auch oft gut geeignet)
  * … eine nachvollziehbare Assoziationsfage
  * … bitte vervollständigen

Diese Liste bitte vervollständigen und ggf. konkrete Beispiele geben.
Es gibt jedenfalls nur Kriterien und kein Patentrezept.
Und es ist durchaus sinnvoll, wenn jeder Mitspieler im Vorfeld bereits 3-4 **NIP-Fragen** parat hat.
Eine sehr gute Quelle für das Generieren von NIP-Fragen und Antworten ist

[[https://de.wikipedia.org/wiki/Spezial:Zuf%C3%A4llige_Seite]]


###==== Bewertung ====
  * Die Wahl der richtigen Antwort wird mit 1 Punkt belohnt.
  * Die Wahl einer falschen Antwort wird mit 0 Punkten belohnt.
  * Mit **drei** Punkten **pro Antwort** wird derjenige belohnt, dessen Antwort von anderen gewählt wurde.
  * Bonus von 2 Punkten gibt es wenn 3 oder mehr eine "eigene" Antwort wählten
  * Das Selbst-Erstellen der NIP-Frage + Antwort gibt 1 Punkt (konfigurierbar [0-5])


_Kleiner Hinweis zur Bewertung/Punkteverteilung:_

a) Die Auswertung ist ausführlich getestet und funktioniert prima. Es kommt manchmal zu Irritationen, wenn z.B. der **Quiz-Meister** oder ein anwesender Nicht-Mitspieler eine Antwort abgibt und sich der entsprechende Mitspieler entrüstet dafür keine Punkte bekommen zu haben. Das ist alles genauso wie es sein soll ;-). Defacto ist entscheidend dafür, wer alles in der Spieler-Liste präsent ist (!players  [exklusiv dem "Gamemaster"]).

b) Solche Irritationen können auch auftreten, wenn es mehrere gleiche Antworten gibt, was im Spielverlaulf keineswegs ausgeschlossen ist. Der Bot zeigt am Ende der Runde die Zuordnung Frage->Mitspieler, damit die Bewertung maximal transparent und für jeden nachvollziehbar ist.

c) Wenn man selbst keine "falsche" also eigene Antwort abgeliefert hatte, bekommt man auch keine Punkte beim eigentlichen Quizzing, der Bot weist dann aber mit einem Konjunktiv darauf hin. Das betrifft dann aber auch nur immer den einen Trost-Punkt für die originäre Antwort.



###==== NIP Befehle Übersicht ====

* **ich|huhu**      `Nur in der 1. Runde - Die Bekundung zur Teilnahme am Spiel`
* **`!startgame`**    `Nur vor und in 1. Runde|Startet das Spiel ansich`
* **`!restartgame`**  `Ab der 2. Runde immer am Runden-Ende |Startet eine weitere Runde`
* **`!autorestart`**   `Der Game-Admin kann damit ein automatisches !restartgame aktivieren.`
* **`!abortgame`**     `Ab der 2. Runde jederzeit|Beendet das Spiel am Ende der laufenden Runde`
* **`!joingame`**      `Ins laufende Spiel einsteigen`
* **`!partgame`**      `Aus dem Spiel aussteigen. Punkte bleiben erhalten und wandern in die Hall-of-fame`
* **`!vote ende`**     `Startet ein Voting für das Spielende`
* **`!status`**        `Zeigt den aktuellen Status des Spieles an.`
* **`!players`**       `Zeigt die Mitspieler an [Nick1 Nick2 **Quiz-Meister** __**NIP-Admin**__]`
* **`!hof [n Seite]`** `Zeigt die Rangliste über alle Spiele (Seite ist begrenzt auf 8 Einträge)`
* **`!hof=!halloffame`** 
* **`!place`**         `Zeigt eigenen Platz [oder von angegebenen Mitspieler] in der "HallofFame"`
* **`!favorits`**      `Zeigt die Statistik wer wie oft die Antworten von wem gewählt hat`
* **`!groupies`** =    `!favorits`
* **`!scores`**        `Liefert die aktuelle Punkteverteilung des laufenden oder beendeten Spiels.`
* **`!niphelp`**       `Ausgabe einiger wichtiger Befehle`
* **`!rules`**         `Gibt den Link auf das Wiki aus|  `
* **`!resetgame`**     `Nach Übermittlung der **NIP-Frage** kann man die Frage ausbessern indem man sie neu sendet`
* **`!kill`**          `Der **NIP-Admin** entzieht sich seiner "Pflichten" (kann weiter mitspielen)`

* **`!autoremove`**    `Hiermit wird  "autoremove" ein/ausgeschaltet (nur Spiel-Admin)`
* **`!splitpoints`**   `Hiermit wird das Anzeigen der Punkt-Aufschlüsselung ein/ausgeschaltet (nur Spiel-Admin)`
* **`!gamespeed`**     `Wechselt zwischen schnell/normal. Schnell=Der Bot reduziert die Zeit für Fragen und Antworten.`
* **`!nipvalue [0-5]`** `Der Spiel-Admin kann hiermit den Punktwert für das Erstellen der **NIP-Frage** festlegen, Standard ist 1 Punkt`

* **`!nohead`**        `Ist nohead "aktiviert" (nur durch Spiel-Admin) kann man folgende Befehle verwenden`
* **`!nipme`**         `Erzeugt die **NIP-Frage aus der (eventuell) vorhandenen Datenbank`
* **`!skip_question`** `kann der Spiel-Admin ausführen um eine weitere Frage aus der DB zu generieren`
* **`!vote skip`**     `Können alle Mitspieler anwenden um jede NIP-Frage "abzulehnen"`

Das Spiel beinhaltet noch weitere Befehle und Gimmicks, die hier nicht erklärt sind.
Einfach mal testen oder zusehen und dann mitmachen und Spaß haben!