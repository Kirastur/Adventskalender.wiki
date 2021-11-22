Bevor du die AdventskalenderAPI benutzen kannst, mußt Du zuerst das AdventskalenderAPI-Objekt holen.

    AdventskalenderAPI adventskalenderAPI = AdventskalenderProvider.getAPI();

Dann stehen Dir folgende Funktionen zur Verfügung:

### openGui
`public Inventory openGui(Player player)`

Die Funktion öffnet den Adventskalender für den angegebenen Spieler.

### reload
`public void reload() throws AdventskalenderException`

Die Funktion lädt die Konfiguration neu.


