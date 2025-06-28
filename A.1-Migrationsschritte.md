## Voraussetzungen

Wer hier startet, hat die Wiki-Seite 

https://github.com/mephdrac/MaxxiChargeConnect/wiki/A.-Migration-von-Sensoren

gelesen, verstanden, akzeptiert den Haftungsauschluss und hat ein funktionsfähiges Backup seiner HA Installation erstellt, heruntergeladen und getestet.


## Schritt 1 - Lokales API de-aktivieren

Als erster Schritt der Migration **MUSS** das lokale API über die Seite "http://maxxi.local" abgeschaltet werden. Während der Migration dürfen keine neuen Daten von der CCU an HA gesendet werden.

http://maxxi.local -> "Lokalen Server nutzen" auf "Nein" stellen.

## Schritt 2 - MaxxiChargeConnect Integration hinzufügen

