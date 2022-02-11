# Setup
Der Setup Assistant wird beim ersten Start automatisch ausgeführt. Die meisten benötigten Dateien werden automatisch angelegt, bei einigen ist Input erforderlich. 
> Fragen, die auf [y/n] enden, müssen mit y (Ja) oder n (Nein) beantwortet werden.

## Config
Im folgenden Abschnitt wird genau auf die Bedeutung der Fragen und deren Abfolge beim Erstellen der `config.json` eingegangen.

### Token
Als erstes muss der Token des verwendeten Discord Bots eingegeben werden. Ist der angegebene Token gültig, wird der Name des Bots angezeigt, um ihn zu überprüfen.
> ![](https://cdn.discordapp.com/attachments/807219797267841044/937023885507965050/unknown.png)

### Sendezeit
Die Sendezeit entspricht der Uhrzeit (nur Stunden), ab der das Dashboard automatisch Informationen für den nächsten Tag anzeigt.  
Das Dashboard wird dann täglich gegen _Input_:00 Uhr aktualisiert.
> ![](https://cdn.discordapp.com/attachments/807219797267841044/937025004468596786/unknown.png)

### Channel ID
In den Kanal mit der angegebenen ID wird das Dashboard gesendet. Es empfiehlt sich, die _Nachrichten schreiben_ Berechtigung im ausgewählten Kanal nur dem Bot zu geben.  
Auch hier wird der Name zur Überprüfung angegeben.
> ![](https://cdn.discordapp.com/attachments/807219797267841044/937026290681262130/unknown.png)

### Moderatoren
Moderatoren können aktuell nichts, aber es gibt trotzdem die Möglichkeit festzulegen. Es empfiehlt sich für zukünftige Versionen, eigene Discord Accounts zu Moderatoren zu machen.  
Es wird zwar überprüft, ob der zur ID gehörende Nutzer existiert, aber der Name wird (noch) nicht angezeigt ;)
> ![](https://cdn.discordapp.com/attachments/807219797267841044/937027138572386374/unknown.png)

### Bundesland
Zweistellige Kennung des (deutschen) Bundeslands, in dem der Bot verwendet wird. Diese Information dient der Erkennung von Ferien und Feiertagen, wodurch die Funktion von `/hausaufgaben next` verbessert wird. Man kann auch _?_ eingeben, um alle Möglichkeiten zu bekommen. Und das Ding ignoriert Groß-und Kleinschreibung.
> ![](https://cdn.discordapp.com/attachments/807219797267841044/937027717835161680/unknown.png)

### Vertretungsplan
Einfache Ja/Nein Frage, ob die Vertretungsplan-Funktion verwendet werden soll.  
**ACHTUNG**: Für dieses Feature muss man Node.JS/JavaScript beherrschen, da keine Funktion zum Laden des Vertretungsplans mitgeliefert wird. [Mehr Informationen hier](#vertretungsplan-1)

## Stundenplan
Der Stundenplan nimmt unterschiedliche Fächer als Eingabewerte, jedoch immer nur eins gleichzeitig und nur jedes **einmal pro Tag**. Somit gleicht er eher einer Fächerliste, als einem tatsächlichen Stundenplan.  
Es werden nacheinander alle Fächer für einen Tag eingegeben, wenn dieser fertig ist, kann man ihn mit der `Eingabe` Taste speichern und zum nächsten springen.  
Im wöchentlichen Wechsel vorkommende Fächer können (müssen) in einer Zeile angegeben werden. Hierbei ist es notwendig, sie mit einem '$'-Zeichen zu trennen. Das erste genannte Fach kommt in geraden KWs vor, das zweite in ungeraden.
> ![](https://cdn.discordapp.com/attachments/807219797267841044/937038571632746518/unknown.png)

## Leistungserhebungen
Um Prüfungen zu speichern, müssen während des Setups (alle) unterschiedlichen Arten von Leistungserhebungen angegeben werden.
> ![](https://cdn.discordapp.com/attachments/807219797267841044/937039739012407316/unknown.png)  

# Vertretungsplan
Durch Aktivierung im Setup Assistant wird `vertretungsplan.js` erstellt. Die sieht am Anfang ziemlich genau so aus:
```js
module.exports = async () => { return null }
```
Um den zu verwenden, muss man ein bisschen Code schreiben, dass die gewünschten Vertretungen in einem **String** ausgibt. Bei anderen Typen, die zu `true` übersetzen, kommt es zu nem Error.  
Wenn keine Vertretungen vorhanden sind, oder man das Feld einfach nicht anzeigen möchte, kann man einen Wert, der zu `false` übersetzt, zurückgeben.  
Für den Vertretungsplan verwendete Dateien können problemlos im `vertretungsplan` Ordner gespeichert werden, ohne, dass es zu Komplikationen mit dem restlichen System oder Git gibt.  
Es ist nicht ratsam, weitere Packages zu installieren, weil es ansonsten bei zukünftigen Update Funktionen zu Fehlern (Lokale Änderungen bei Git) kommen kann. 

# Update
Einfach `git pull` ins Terminal eingeben oder neu clonen. Danach ist es sinnvoll, den Bot manuell durch `node .` (o.ä.) zu starten, um einfach an die Console zu kommen. Sollten neue Dateien/Informationen benötigt werden, wird nach dem Update danach durch den Setup Assistant gefragt. Bis zur Eingabe der erforderlichen Informationen startet der Bot nicht.  
> Aber es gibt doch eine Update Funktion in den Einstellungen, warum soll ich das dann über die Console machen?

An sich keine schlechte Frage, aber der Setup Assistant nimmt Eingaben nur über die Console, nicht über Discord. Wenn man also ein Update über die Einstellungen durchführt und dabei neue Optionen verfügbar (benötigt) werden, startet der Bot nicht neu sondern wartet brav auf eine Eingabe. Um dadurch entstehende Verwirrung zu vermeiden, einfach lieber übers Terminal pullen. Außerdem trau ich meinen Git und child process Fähigkeiten nicht so unbedingt, deshalb kann des manchmal auch einfach nicht funktionieren :)
