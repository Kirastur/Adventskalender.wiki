## Messages
Alle Meldungen, die dem Spieler angezeigt werden, können hier angepaßt werden:

    messages:
       error: "Fehler"
       javaException: "Java Exception"
       playerOnly: "Du kannst nur als Spieler den Adventskalender öffnen"
       reloadOK: "Du hast die Konfiguration aktualisiert"
       missingDefinition: "Für den Tag %s fehlt die Türchen-Definition"
       wrongMaterial: "Für den Tag %s ist die Materialangabe fehlerhaft: %s"
       guiPast: "Der Tag ist vorbei"
       guiTodayClosed: "Lass dich überraschen"
       guiTodayOpen: "Du hast heute schon dein Türchen geöffnet"
       guiFuture: "Freu dich auf morgen"
       guiTitle: "Adventskalender"
       guiLayout: "+-+-+-+-+---------+++-+-++++++-+-+++---------+-+-+-+-+"
       alreadyOpen: "Du hast das Türchen für heute bereits geöffnet"
       inventoryFull: "Du hast keinen Platz in deinem Inventar"
       outOfTimeframe: "Du kannst nur im Advent Dein Türchen öffnen"
       openOK: "Du hast das Türchen für den Tag %d geöffnet"

## Layout
Das _guiLayout_ gibt an, wie die 24 Türchen in der GUI plaziert werden sollen. Da eine normale Chest verwendet wird, muß die Länge des Strings durch 9 teilbar sein. Ein "+" gibt eines der 24 Türchen an, ein "-" einen Filler (oder einen leeren Platz, je nachdem ob ein Filler definiert wurde). Der String ist von links nach rechts von oben nach unten zu lesen.
