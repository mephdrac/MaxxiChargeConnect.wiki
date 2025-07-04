Wer hier angekommen ist, hat die Wiki-Seite

[A.1-Migrationsschritte](https://github.com/mephdrac/MaxxiChargeConnect/wiki/A.1-Migrationsschritte)

gelesen, die Schritte abgearbeitet, es gab keine Fehler im Log und die gewünschten Sensoren wurden migriert.

## Ziel
Diese Seite beschreibt, welche Schritte (sinnvollerweise) nach der Datenbankmigration der .yaml Template Sensoren auf die MaxxiChargeConnect Sensoren noch durchgeführt werden sollten, um die "alten" Sensoren endgültig zu de-aktivieren, das Energie Dashboard auf die neuen Sensoren umzustellen und die Aktualisierung der neuen Sensoren (per Webhook) zu aktivieren.

## Schritt 1 - HA Runterfahren und Neu Starten
Da die Konfiguration der alten .yaml Sensoren bereits vor der Migration aus der Konfiguration entfernt worden sein sollte (ohne Neustart von HA), kann jetzt der Neustart erfolgen. Empfehlung - HA komplett runterfahren und neu starten. Dann wird auch die Datenbank einmal runtergefahren und es kann nicht zu irgendwelchen "Cache"-Problemen kommen.

**Hinweis:** Nach dem Neustart erscheint evtl. eine Nachricht, in der die "Riemann-Sensoren" zur Migration angeboten werden. Diese Nachricht einfach ignorieren und bei Schritt 2 weitermachen.

## Schritt 2 - Alte Riemann Sensoren manuell löschen.
Die alten Riemann Sensoren mussten in der .yaml Lösung manuell angelegt und konfiguriert werden. Nach der Migration werden diese nicht mehr gebraucht. MaxxiChargeConnect bringt neue Riemann Sensoren mit und die Daten wurden bei der Migration bereits auf die neuen Sensoren kopiert.

```Einstellungen -> Geräte & Dienste -> "Tab" Helfer```

Dort finden sich die fünf Riemannsensoren - Sensortyp "Integralsensor" mit den Namen:
- sensor.maxxicharge1_batterie_entladen_kwh
- sensor.maxxicharge1_batterie_laden_kwh
- sensor.maxxicharge1_e_zaehler_netzbezug_kwh
- sensor.maxxicharge1_e_zaehler_netzeinspeisung_kwh
- sensor.maxxicharge1_pv_leistung_kwh

Diese jeweils auswählen und löschen.

**Hinweis:** Es gibt noch weitere Helfersensoren, die für die Trennung von Batterie Laden/Entladen und Netzbezug/Netzeinspeisung über die .yaml Konfiguration "z_conf_sensor.yaml" angelegt werden konnten. Der .yaml Code für diese Sensoren in der Datei wurde bei der Migration automatisch an die neuen Quellsensoren angepasst. Am Ende wird noch beschrieben, wie man auch diese Sensoren löschen kann - notwendig ist es aber nicht.

## Schritt 3 - HA nochmal neu starten
Es ist kein komplettes Herunterfahren notwendig. Aber eine Neustart, nicht nur das Neueinlesen der .yaml Dateien.

## Schritt 4 - Daten der gelöschten Sensoren bereinigen (sofern vorhanden)
In den HA Statistiken existieren in manchen Fällen noch Rest-Artefakte der ursprünglichen Daten. Diese sollten sinnvollerweise auch entfernt werden. Dazu

```Entwicklerwerkzeuge -> Tab "Statistik" ``` aufrufen.

In der Liste werden die betroffenen Sensoren angezeigt, wobei auch neue angelegte Sensoren in der Liste auftauchen, da die Datenversorgung noch nicht wieder eingeschaltet worden sind. 

**ACHTUNG:** Nicht "Fehler" bei den neuen Sensoren "Beheben" und die Daten löschen. Diese sind in der Liste, da sich keinen gültigen Status haben. Deshalb beim Anlegen der Integration der Tipp einen anderen Gerätenamem als "Maxxicharge1" zu wählen, um alte und neue Sensoren leicht unterscheiden zu können.

## Schritt 5 - Reparaturen ausführen 

Zwei der der neuen Sensoren (minimale Akkuladung) und (maximale Akkuladung) sind bei MaxxiChargeConnect anders definiert, als in der .yaml 
Integration - daher taucht eine Meldung über zwei notwendige Reparaturen auf. Diese einfach ausführen. Damit werden die wohl nur selten benötigten Langzeitstatistiken für die Sensoren, die ja nur zur Einstellung von Konfigurationswerten dienen, gelöscht. Und die Problemmeldung ist behoben.

![Reparatur](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_6.png)

## Schritt 6 - Energie Dashboard Konfiguration anpassen.

Ruft man die Energie Dashboard Konfiguration auf, so erscheinen entsprechende Fehlermeldungen zu den nicht mehr vorhandenen Riemann Integral Sensoren:

![Dashboard-Alt](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_7.png)

Hier die Sensoren durch die neuen Integralsensoren aus der MaxxiChargeConnect Integration ersetzen:

![Dashboard-Neu](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_8.png)

## Schritt 7 - HA nochmal neu starten
Es ist kein komplettes Herunterfahren notwendig. Aber eine Neustart, nicht nur das Neueinlesen der .yaml Dateien.

## Schritt 8 - Datenversorgung durch die CCU wieder aktivieren
Die Migration und Nacharbeiten sind jetzt soweit abgeschlossen. Die Datenversorgung durch das Maxxicharge API kann wieder
aktiviert werden. 

Dazu auf "maxxi.local" - Lokalen Server auf "Ja" stellen. 

**Tipps:** Wenn es nicht funktioniert (es kommen keine neuen Daten an):

- Diee Log Datei in HA auf Fehler prüfen.
- Sicherstellen, dass die in MaxxiChargeConnect eingestellte WebhookID identisch mit der WebhookID in der API-Route ist, die auf "maxxi.local" eingestellt ist.

## Schritt 9 (optional) - Doppelte Sensoren (aus der .yaml) Integration entfernen

Die MaxxiChargeConnect Integration stellt automatisch getrennte Sensoren für das Laden/Entladen der Batterie, sowie für Netzeinspeisung/Bezug zur Verfügung. Die entsprechenden Maxxicharge1_* Sensoren der .yaml Lösung sind damit obsolet und können (sofern sie nicht noch irgendwo anders verwendet werden) durch Anpassung der "configuration.yaml" und nach einem erfolgten Neustart manuell gelöscht werden.
	
Besonderheit: Der "Code" der "z_conf_sensor.yaml" wurde bei der Migration automatisch an die neuen Quellsensoren angepasst. D.h. die Sensoren funktionieren korrekt weiter. 

Das .yaml File ist (wenn der Namensvorschlag aus dem Wiki benutzt wurde) ```z_conf_sensor.yaml```

In der "configuration.yaml" entsprechend:
```	
################################################################################################
# Systemweite Sensoren

sensor: !include z_conf_sensor.yaml
````






