## Aufruf
Der Spieler ruft den Adventskalender mit `/adventskalender` auf

## Bedingung
Es wird über die Permission `adventskalender.command` geprüft ob der Spieler die Erlaubnis hat die Befehl auszuführen. Nun wird geprüft ob du dich zwischen dem ersten und dem vierundgzwanzigsten Dezember befindest. Dann wird in der `player.yml` geprüft ob der Spieler die Belohnung für diesen Tag schon abgeholt hat. 

## Aktion
Das Gui öffnet sich. Im Gui befinden sich 24 Türchen die von 1 bis 24 durchnummeriert sind und Platzhalter um ein ansprechendes Layout zu gewährleisten. Das Gui ist eine große Truhe. Der Spieler kann nur auf das Türchen vom heutigen Tag klicken was farbig hervorgehoben ist. Alles andere ist deaktiviert. Wenn der Spieler auf das Türchen vom heutigen Tag klickt bekommt er die vordefinierte Belohnung, die in der `config.yml` hinterlegt sind, in sein Inventar. Das öffnen des Türchens wird für den Spieler in der player.yml dokumentiert 

## Fehlerbehandlung
Wenn der Spieler ein volles Inventar hat bekommt der Spieler eine Fehlermeldung und das Türchen bleibt geschlossen.

