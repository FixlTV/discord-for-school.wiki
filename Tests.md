## Tests anzeigen
`/tests`  
Zeigt eine Tabelle mit Informationen zu allen Tests (nach Datum sortiert) an.
Fach | Datum | Testart
--- | --- | ---

> ![](https://cdn.discordapp.com/attachments/807219797267841044/930428805506539520/unknown.png)

## Tests hinzufügen
`/test add <fach> <testart> <tag> <monat>`  

Optionen: 
- fach: Fach, in dem die Prüfung geschrieben wird. Auswahl
- testart: Art des Tests. Auswahl
- tag: Prüfungsdatum (Beispiel: Test am 22.2. -> 22). Zahl
- monat: Prüfungsmonat (Beispiel: Test am 22.2. -> 2). Zahl

⚠️ Pro Datum kann in jedem Fach nur **ein** Test existieren (mehrere Fächer an einem Tag möglich)

## Tests entfernen
`/test remove <fach> <tag> <monat>`

Optionen: 
- fach: Fach, in dem die Prüfung (nicht mehr) geschrieben wird. Auswahl
- tag: tag: Prüfungsdatum (Beispiel: Test am 22.2. -> 22). Zahl
- monat: Prüfungsmonat (Beispiel: Test am 22.2. -> 2). Zahl