## Voraussetzungen

Wer hier startet, hat die Wiki-Seite 

[A. Migration von Sensoren](https://github.com/mephdrac/MaxxiChargeConnect/wiki/A.-Migration-von-Sensoren)

gelesen, verstanden, akzeptiert den Haftungsauschluss und hat ein funktionsfähiges Backup seiner HA Installation erstellt, heruntergeladen und getestet.


## Schritt 1 - Lokales API de-aktivieren

Als erster Schritt der Migration **MUSS** das lokale API über die Seite "http://maxxi.local" abgeschaltet werden. Während der Migration dürfen keine neuen Daten von der CCU an HA gesendet werden.

http://maxxi.local -> "Lokalen Server nutzen" auf "Nein" stellen.

## Schritt 2 - MaxxiChargeConnect Integration hinzufügen

In HA muss die MaxxiChargeConnect Integration hinzugefügt werden. Dazu im Menü

```Einstellungen -> Geräte & Dienste -> "Tab" Integration"``` aufrufen. 

Dann unten rechts blauer Button "+ INTEGRATION HINZUFUEGEN" drücken und in der Liste nach "MaxxiChargeConnect" suchen.

Es erscheint folgende Eingabefeld:

![Integration](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_1.png)

### Wichtig:

Dort dann die Felder entsprechend der Dokumentation ausfüllen. Um die Migration durchführen zu können, muss das Feld "Migrationssensoren erkennen" aktiviert sein !

**HINWEIS:** Der von Euch eingegebene "Name des Gerätes", wird allen neuen Sensornamen als Präfix vorangestellt. Damit es später einfacher ist, die "alten" Sensoren von durch MaxxiChargeConnect erzeugten neuen Sensoren zu unterscheiden, wird empfohlen, hier **NICHT** Maxxicharge1 o.ä. zu verwenden (da dies ja das Präfix der .yaml basierten Sensoren ist.
 
![Integration](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_2.png)

### Ergebnis:

Das Gerät wurde mit ALLEN in der Integration verfügbaren Sensoren angelegt. Unabhängig von Quell Scenario A oder B werden auch die Sensoren zum Auslesen der Konfigurationswerte sowie zum Ändern von Konfigurationswerten erzeugt. Wird keine oder eine falsche IP Adresse für die CCU angegeben, dann werden diese Sensoren NICHT gefüllt (Auslesen) oder funktionieren nicht (Ändern).

Zusätzlich wird die Liste der migrierbaren Sensoren erzeugt und in den Benachrichtigungen angezeigt. Daher bitte unbedingt warten, bis diese Liste auftaucht, bevor der nächste Schritt ausgeführt werden kann.

### Bei Problemen in Schritt 2:

#### Problem - Keine Liste der zu migrierenden Sensoren, obwohl die "unique_id"s mit mit denen der .yaml Integration übereinstimmen. 

Es wurde festgestellt, dass in einigen Fällen das Auslesen der Sensoren von "maxxi.local" über die angegebene IP-Adresse bei der Konfiguration der Integration nicht funktioniert. Das liegt anscheinend "irgendwie" an der Firmware/CCU, die auf die Aufrufe zum Auslesen der Daten in manchen, nicht reproduzierbaren Fällen, nicht reagiert. (Da die Technik keine offizielles Maxxicharge API verwendet, gibt's da auch keinen Grund zur Beschwerde.)

**Lösungsansätze die funktioniert haben:**
1. Das Ganze zu einem anderen Zeitpunkt (1-2 Stunden später) nochmal versuchen. Nicht korrekt erzeugte Integrationen von MaxxiChargeConnect vorher löschen.
2. Die Integration erstmal ohne Angabe der CCU IP-Adresse erzeugen. Dann wird nicht versucht, die "maxxi.local" Daten zu lesen. Die IP-Adresse kann nach erfolgreicher Migration der Daten auch nachträglich noch hinzugefügt werden. 


## Schritt 3 - "Sensoren aus Configuration.yaml" entfernen

Damit die .yaml basierten Sensoren bei einem Neustart von HA nicht gleich wieder angelegt werden, müssen die entsprechenden .yaml Dateien VOR dem nächsten Neustart und am besten auch vor der Migration der Daten aus der "configuration.yaml" entfernt werden.

Es ist dies folgender Abschnitt:

```
################################################################################################
# 1. Konfiguration der lokalen Integration der Maxxicharge Betriebsdaten (Offiziell)

template: !include z_conf_template.yaml

################################################################################################
# 2. Konfiguration für das Auslesen der Maxxicharge Konfiguration aus dem lokalen UI (Inoffiziell)

scrape: !include z_conf_scrape.yaml

################################################################################################
# 3. Konfiguration für das Ändern Maxxicharge Konfiguration mittels des lokalen UI (Inoffiziell)

rest_command: !include z_conf_rest_command.yaml
```

Am einfachsten ist es den kompletten Abschnitt aus der "configuration.yaml" zu löschen. Die "z_conf.....-yaml" Dateien selbst müssen nicht gelöscht werden, da sie aber nicht mehr verwendet werden. Um keine unnötigen und unverwendeten .yaml Datein im Konfigurationsverzeichnis von HA zu haben, ist es aber sinnvoll diese ebenfalls zu löschen. 

**Wichtig:** KEIN Neustart des HA Systems nach dieser Änderung an der "configuration.yaml" Datei.

## Schritt 4 - Sensoren migrieren

Wenn alles geklappt hat, findet sich in den Benachrichtigungen eine zweiteilige Liste von Sensoren (jeweils Paar "old_sensor" und "new_sensor"). Im ersten Teil der Liste finden sich die "Riemann Summensensoren" für die Migration, im zweiten Teil der Liste die übrigen Sensore. Wenn ein Sensor nicht erkannt wurde, kann da auch als Text stehen, dass Quell- oder Zielsensor noch selbst einzutragen ist. Dann wurde bei dem .yaml Template Sensoren entweder die Unique_Ids geändert, oder es sind weitere Sensoren gefunden worden, die bisher nicht bekannt waren. Dann bitte selbst durchschauen, und entsprechenden Sensorpaare für die Migration raussuchen.

In Installationen mit unveränderten .yaml Templates wurden in den Tests immer alle relevanten Sensoren gefunden. Ist dies der Fall, kann direkt mit den gefundenen Sensoren weitergemacht werden.

**Hinweis:** Es wird hier bewusst keine Liste der Sensoren eingefügt. Nur die automatischen gefundenen und ggf. manuell angepassten Sensoren aus Eurer konkreten Installation dürfen dem Migrationsservice übergeben werden. 

### Schritt 4a - Riemann Sensoren migrieren

Die Migration erfolgt mittels Service/Aktion "maxxi_charge_connect.migration_von_yaml_konfiguration". Dazu im Menü:

``` Entwicklungswerkzeuge -> "Tab" Aktionen" ``` wählen und den o.g. Service im Feld "Aktion" eintragen und bestätigen.

Danach sieht es wie folgt aus:

![Migration Vorbereitung](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_3.png)

Jetzt das Feld "Sensor-Mapping" "ankreuzen" und den Abschnitt der Riemann Sensoren aus der Benachrichtigung kopieren.

![Migration Vorbereitung](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_4.png)

Am Ende "AKTION AUSFÜHREN" drücken und WARTEN !

**WICHTIG:** Die Migration kann ein paar Sekunden oder auch ein paar Minuten dauern. Es findet während der Migration keine Information über den Fortschritt statt. Bitte keine weiteren Aktionen starten, sondern warten, bis in den Benachrichtigungen eine neue Nachricht auftaucht. Die Nachricht informiert darüber, dass die Migration abgschlossen ist und wie viele Sensoren migriert wurden:

![Migration Schritt 1 fertig](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/MC_HA_MIG_5.png)

### Schritt 4b - Die anderen Sensoren migrieren 

Das gleiche Verfahren, wie bei Schritt 4a jetzt für den 2. Block der in der Migrationsbenachrichtigung aufgeführten Sensoren ausführen. 

**WICHTIG:** Die Migration kann ein paar Sekunden oder auch ein paar Minuten dauern. Es findet während der Migration keine Information über den Fortschritt statt. Bitte keine weiteren Aktionen starten, sondern warten, bis in den Benachrichtigungen eine weitere neue Nachricht auftaucht. Die Nachricht informiert darüber, dass die Migration abgschlossen ist und wie viele Sensoren migriert wurden.

## Datenbankmigration abgeschlossen

Wenn es keine Probleme gibt, weitermachen. Wer technisch etwas affiner ist, auch noch ins Log schauen, ob dort für die Integration irgendwelche Fehler dokumentiert sind:

```Einstellungen -> System -> Protokolle``` 

Wenn dort keine Fehler zur Integration gelistet sind, ist der erste Abschnitt erledigt. Die Datenbankmigration der alten Sensoren auf die neuen Sensoren ist jetzt abgeschlossen. Im System sind allerdings noch beide Gruppen von Sensoren aktiv und einige andere Umstellungen, die nur manuell erfolgen können, fehlen noch. Diese finden auf der Wiki Seite:

[A.2 Migrationsnacharbeiten](https://github.com/mephdrac/MaxxiChargeConnect/wiki/A.2-Migrationsnacharbeiten)

## Problembehandlung

Wenn die Anzahl der migrierten Sensoren in den Meldungen nicht mit der Anzahl zu migrierender Sensoren übereinstimmt, oder die Migration auch nach längerem Warten nicht abgeschlossen ist und die o.g. Erfolgsmeldung(en) nicht in den Benachrichtigungen auftaucht, bitte die Logs checken:

```Einstellungen -> System -> Protokolle```

Der Migrationsservice dokumentiert dort im Detail welche Sensoren, welche Datenbankeinträge migriert worden sind und es sollte feststellbar sein, bei welchem Sensor die Migration nicht funktioniert hat, oder sogar komplett abgebrochen ist.

**Wichtig:** Wenn Problem im Log auftauchen, bitte aufgrund der Infos im Log versuchen, die Problemauslöser zu verstehen und herauszufinden, wie diese beseitigt werden können. Da nicht klar ist, ob die Migration nach Beseitigung des Auslösern ohne Datenverlust und weitere Probleme neu gestartet werden kann, ist die empfohlene Vorgehensweise wie folgt:

1. Verstehen was der Problemauslöser ist - Beseitigung ausprobieren.
2. Das vor der Migration erstellte Backup wieder einspielen
3. Den unter 1. gefundenen Problemgrund beseitigen
4. Neues Backup (nach dem Lösung der Probleme) erstellen und herunterladen
5. Migration von vorne durchführen
6. Wenn alles ok ist, mit den Nacharbeiten (separate Wiki-Seite) weitermachen
7. Wenn es wieder nicht geklappt hat, wieder bei 1. dieser Liste starten










