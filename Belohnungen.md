## Aufbau eines Tages 
Ein Tag hat drei Parameter.

### Anzahl
_Mögliche Werte: Ganze Zahl_

Legt die Menge der Items die der Spieler bekommt fest. 

### Material
_Mögliche Werte: Minecraft-Material_

Legt den Gegenstand fest den der Spieler bekommt. Die Liste der möglichen Werte findest Du in der [Spigot API](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

### Name
_Mögliche Werte: String_

Du hast die Möglichkeit dem Item einen individuellen Namen zu geben.

## Aufbau des Kalenders
Der Kalender besteht aus 24 Tagen die einzeln konfiguriert werden können die von `1` bis `24` durchnummeriert sind. Diese findest du unter der Rubrik `rewards`.

### Beispiel
    rewards:
       1:
          Anzahl: 3
          Material: DIAMOND
          Name: Hugo
       2:
          Anzahl: 1
          Material: STONE
          Name: Walter


