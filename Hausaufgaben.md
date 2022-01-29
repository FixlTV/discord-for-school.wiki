# Hausaufgaben anzeigen
`/hausaufgaben-liste`  
Gibt eine Tabelle mit allen Hausaufgaben (sortiert nach Fälligkeitsdatum) zurück.  
Formatierung:  Fach | Datum | ID
 --- | --- | ---

> ![Mögliche Hausaufgabenliste](https://cdn.discordapp.com/attachments/807219797267841044/930422385922953256/unknown.png)

`/hausaufgaben get <id>`  
Gibt Informationen zu einer bestimmten Hausaufgabe zurück und zeigt die Arbeitsaufträge an.

Optionen:
- id: ID der gewählten Hausaufgabe. Zahl

> ![Mögliche Hausaufgabe (enthält zusätzliche Informationen)](https://cdn.discordapp.com/attachments/807219797267841044/930425065269493790/unknown.png)

# Hausaufgaben hinzufügen
`/hausaufgaben add <fach> <tag> <monat> <todo> <?notizen>`  
Fügt eine Hausaufgabe für ein bestimmtes Fach/Datum hinzu.

Optionen: 
- fach: Fach, für das die Hausaufgabe zu erledigen ist. Auswahl
- tag: Tag, bis wann die Hausaufgabe zu erledigen ist (Beispiel: HA bis 13.1. -> 13). Zahl
- monat: Monat, in dem die Hausaufgabe fällig ist (Beispiel: HA bis 13.1. -> 1). Zahl
- todo: Kurze Beschreibung der Hausaufgabe, wird in der täglichen Übersicht angezeigt. Text
- notizen: Weitere Informationen zur Hausaufgabe, wird **nicht** in der Übersicht angezeigt. Text, optional

`/hausaufgaben next <fach> <todo> <?notizen>`  
Fügt eine Hausaufgabe für ein bestimmtes Fach hinzu. Das Fälligkeitsdatum wird automatisch auf die nächste Unterrichtsstunde des Fachs gesetzt.

Optionen: 
- fach: Fach, für das die Hausaufgabe zu erledigen ist. Auswahl
- todo: Kurze Beschreibung der Hausaufgabe, wird in der täglichen Übersicht angezeigt. Text
- notizen: Weitere Informationen zur Hausaufgabe, wird **nicht** in der Übersicht angezeigt. Text, optional

# Hausaufgaben bearbeiten
`/hausaufgaben edit <id> <?tag> <?monat> <?todo> <?notizen>`  
Bearbeitet eine bereits bestehende Hausaufgabe anhand ihrer ID. Das Fach kann nicht geändert werden.

Optionen:
- id: ID der gewählten Hausaufgabe. Zahl
- tag: Tag, bis wann die Hausaufgabe zu erledigen ist (Beispiel: HA bis 13.1. -> 13). Zahl, optional
- monat: Monat, in dem die Hausaufgabe fällig ist (Beispiel: HA bis 13.1. -> 1). Zahl, optional
- todo: Kurze Beschreibung der Hausaufgabe, wird in der täglichen Übersicht angezeigt. Text, optional
- notizen: Weitere Informationen zur Hausaufgabe, wird **nicht** in der Übersicht angezeigt. Text, optional

# Hausaufgaben entfernen
`/hausaufgaben remove <id>`  
Entfernt eine Hausaufgabe anhand ihrer ID.

Optionen: 
- id: ID der gewählten Hausaufgabe. Zahl