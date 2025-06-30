## Voraussetzungen

Wer hier startet, hat die Wiki-Seite 

https://github.com/mephdrac/MaxxiChargeConnect/wiki/A.-Migration-von-Sensoren

gelesen, verstanden, akzeptiert den Haftungsauschluss und hat ein funktionsfähiges Backup seiner HA Installation erstellt, heruntergeladen und getestet.


## Schritt 1 - Lokales API de-aktivieren

Als erster Schritt der Migration **MUSS** das lokale API über die Seite "http://maxxi.local" abgeschaltet werden. Während der Migration dürfen keine neuen Daten von der CCU an HA gesendet werden.

http://maxxi.local -> "Lokalen Server nutzen" auf "Nein" stellen.

## Schritt 2 - MaxxiChargeConnect Integration hinzufügen

In HA muss die MaxxiChargeConnect Integration hinzugefügt werden. Dazu im Menü

```Einstellungen -> Geräte & Dienste -> "Tab" Integration"``` aufrufen. Dann unten rechts blauer Button "+ INTEGRATION HINZUFUEGEN" drücken und in der Liste nach "MaxxiChargeConnect" suchen.

Es erscheint folgende Eingabefeld:

![Integration](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_1.png)

### Wichtig:

Dort dann die Felder entsprechend der Dokumentation ausfüllen. Um die Migration durchführen zu können, muss das Feld "Migrationssensoren erkennen" aktiviert sein !
 
![Integration](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_2.png)

### Ergebnis:

Das Gerät wurde mit ALLEN in der Integration verfügbaren Sensoren angelegt. Unabhängig von Quell Scenario A oder B werden auch die Sensoren zum Auslesen der Konfigurationswerte sowie zum Ändern von Konfigurationswerten erzeugt. Wird keine oder eine falsche IP Adresse für die CCU angegeben, dann werden diese Sensoren NICHT gefüllt (Auslesen) oder funktionieren nicht (Ändern).

###
