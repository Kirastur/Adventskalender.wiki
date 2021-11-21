## Aufruf
Der Spieler ruft den Adventskalender mit `/adventskalender` auf

## Bedingung
Es wird über die Permission `adventskalender.command` geprüft ob der Spieler die Erlaubniss hat die Befehl auszuführen. Nun wird geprüft ob du dich zwischen dem ersten und dem vierundgzwanzigsten Dezember befindest. Dann wird in der `player.yml` geprüft ob der Spieler die Belohnung für diesen Tag schon abgeholt hat. 

## Aktion
Das Gui öffnet sich. Im Gui befinden sich 24 Türchen die von 1 bis 24 durchnummeriert sind und Platzhalter um ein ansprechendes Layout zu gewährleisten. Der Spieler kann nur auf das Türchen vom heutigen Tag klicken was farbig hervorgehoben ist. Alles andere ist deaktiviert. Wenn der Spieler auf das Türchen vom heutigen Tag klickt bekommt er die vordefinierte Belohnung in sein Inventar.

## Fehlerbehandelung
Wenn der Spieler ein volles Inventar hat bekommt der Spieler eine Fehlermeldung und das Türchen bleibt geschlossen.

* Gui ist eine Chest
* Truhe blockiert
* Konfiguration liegt in config.yml
* Spielerhistorie in player.yml
