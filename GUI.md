## icons

Für jedes GUI-Element kann das Material festgelegt werden. 

### past
Tage in der Vergangenheit. Diese Tür kann nicht mehr geöffnet werden.

### closed
Ein Türchen für den heutigen Tag, das geschlossen ist und geöffnet werden kann, um die Belohnung zu bekommen.

### open
Ein Türchen für den heutigen Tag, das vom Spieler bereits geöffnet wurde.

### future
Tage in der Zukunft. Dieses Türchen kann noch nicht geöffnet werden.

### filler
Platzhalter für nicht belegte GUI-Felder. Der Filler ist optional. Wird er weggelassen, wird stattdessen ein leeres Feld gezeichnet.

## Beispiel

    icons:
       past: GRAY_STAINED_GLASS_PANE
       closed: PINK_STAINED_GLASS_PANE
       open: GREEN_STAINED_GLASS_PANE
       future: RED_STAINED_GLASS_PANE
    #  filler: LIGHT_GRAY_STAINED_GLASS_PANE

Die Liste der möglichen Werte findest Du in der [Spigot API](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).



