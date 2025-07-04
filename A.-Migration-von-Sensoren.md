## Hintergrund

Vor der Entwicklung der MaxxiChargeConnect HACS Homeassistant (HA) Integration gab es bereits eine Möglichkeit (a) das lokale Maxxicharge CCU V1 API an HA anzubinden sowie (b) die Maxxicharge Konfiguration in HA auszulesen und (c) auch Konfigurationsdaten zu verändert (z.B. in Automatisierungen). 

Ersteres (a) nutzt das offizielle Maxxicharge API über Webhook (POST). Die anderen beiden Funktionen (b) und (c) nutzen das "maxxi.local" HTML UI, um Daten auszulesen und zu verändern (inoffizielle Funktionalität, kein API).

Die Details und Konfiguration dieser "alten Integration" ist auf folgenden Seiten beschrieben (sollte aber nicht mehr verwendet werden):

https://github.com/Joern-R/maxxicharge-local-ha

https://github.com/Joern-R/maxxicharge-local-ha-quickstart

Mit der neu entwickelten Integration über HACS (Home Assistant Community Store) gibt es eine wesentlich einfachere Möglichkeit, die Maxxicharge CCU V1 Daten in HA Sensoren zu verarbeiten (a), ebenso bietet die Integration Sensoren für die Funktionalitäten (b) und (c). Damit ist die ursprüngliche Lösung über .yaml Konfigurationsdateien obsolet und sollte - insbesondere bei neuen HA Installationen - nicht mehr verwendet werden.

Für bereits bestehende HA Installation bietet MaxxiChargeConnect Unterstützung, um die historischen Daten der über die .yaml Konfiguration bereitgestellten Sensoren auf die neuen MaxxiChargeConnect Sensoren zu migrieren. Die Migration orientiert sich dabei an der "unique_id" der Sensoren in der .yaml Konfiguration und versucht für diese ein passendes Mapping auf die neuen Sensoren bereitzustellen. Das Mapping kann manuell angepasst werden, so daß auch bei Änderungen gegenüber der .yaml Konfiguration in dem o.g. Repository Migrationsunterstützung existiert. 

**Hinweis:** Die Migration erfolgt nicht "automatisch", sondern anhand einer vom Migrationstool erzeugten Mapping Liste ("Alter Sensor" -> "Neuer Sensor"). Diese Liste kann vor der Migration von Datenbankeinträgen entsprechend der eigenen alten/zu migrierenden Sensoren angepasst und auch um weitere Sensoren (die nicht gefunden wurden) ergänzt werden. Durch diese Flexibilität kann die Migrationsfunktion auch bei HA Systemen eingesetzt werden, die nicht 1:1 die Sensoren der .yaml Lösung enthalten/verwenden.

**Wie für MaxxiChargeConnect selbst, gilt auch für die Migration der Haftungsausschluss:**

## 🚫 Haftungsausschluss
Diese Software wird ohne jegliche Gewährleistung bereitgestellt.
Die Nutzung erfolgt auf eigene Gefahr. Ich übernehme keine Haftung für:

Schäden an Hardware oder Software

Datenverluste

fehlerhafte oder veraltete Messwerte

Kompatibilitätsprobleme mit zukünftigen Home Assistant-Versionen  

## Limitationen

Die Migration verwendet SQLite Funktionalität, um historische Daten von den "alten" Sensoren zu den neuen MaxxiChargeConnect Sensoren zu kopieren. SQLite ist die Default Datenbank von Homeassistant, sollte daher auch in den meisten HA Installationen genutzt werden. Wenn jemand, wie in der Dokumentation 

https://www.home-assistant.io/docs/backend/database/

beschrieben, eine andere Datenbank für HA verwendet, kann die Migrationsfunktionalität leider nicht verwendet werden. 

## Voraussetzungen

### HACS

Auf dem HA System muss HACS (Home Assistant Community Store) installiert sein. Informationen dazu findet man hier:

https://www.hacs.xyz/

sowie in diversen YT Videos, die die Installation und die Benutzung von HACS erklären.

### MaxxiChargeConnect Release >= 1.2.2

Mittels HACS wird MaxxiChargeConnect installiert. Dabei bitte **nur den ersten Schritt der Anleitung - Abschnitt "Installation"** ausführen. Die anderen Schritte werden im Rahmen der Migration erklärt und durchgeführt. Es lohnt sich natürlich immer, schon mal weiter zu lesen, um besser zu verstehen, was noch kommt.

https://github.com/Joern-R/MaxxiChargeConnect/blob/main/documentation/doc.md#%EF%B8%8F-installation

### Empfehlung: Spook 👻 Your homie.

Spook ist eine Toolbox für HA, die ich gerade in Hinblick auf eine geplante Migration nur wärmsten empfehlen kann. Es werden fehlerhafte, verwaiste Entitäten angezeigt, ebenso wie Dashboards, bei denen Entitäten nicht mehr existieren und noch vieles mehr. Insbesondere wenn die "alten" Entitäten an vielen Stellen im HA System benutzt wurde, hilft das Tool, die Stellen zu identifizieren und man kann einfacher alles wieder zum Laufen bringen.

Alle Infos und Installationsguides findet Ihr hier:

https://spook.boo/

## WICHTIG - Bevor es losgeht unbedingt Lesen und BEACHTEN

**ACHTUNG:** 

Die Migration der Sensoren wurde soweit inhaltlich und zeitlich möglich getestet, trotzdem kann es aufgrund spezifischer Systemeigenschaften (Konfiguration, Technologie, andere Gründe, ...) Probleme/Fehler bei der Migration selbst geben. Oder das Ergebnis der Migration (Daten) entspricht einfach nicht Euren Erwartungen. Daher in jedem Fall vor der Migration ein "Backup" des kompletten HA Systems machen, dieses vom HA Rechner runterladen und an sicherer Stelle speichern. Wer sich nicht sicher ist, ob das Backup funktioniert hat und auch verwendbar ist,... sollte ich jedem Fall auch die Wiederherstellung aus einem Backup "üben". Das beste Backup nützt nichts, wenn die Wiederherstellung nicht klappt.

**HINWEIS:** 

BACKUP - VERSCHLUESSELUNG: Seit einigen Releases werden Backups von HA standardmässig verschlüsselt. Wenn Ihr mit einem verschlüsselten Backup arbeitet, bitte nicht vergessen auch den Verschlüsselungscode - HA nennt das "Notfallset" - herunterzuladen. Sonst nützt das beste Backup nichts !

## Migrationsvarianten

Abhängig davon welche Teile von 

https://github.com/Joern-R/maxxicharge-local-ha

Um die Varianten in den nachfolgenden Schritten zu berücksichtigen, werden nachfolgend die zwei häufigsten Szenarien für das Quellsystem definiert:

### Quellszenario A

In diesem Szenario wird ausschließlich das offizielle Maxxicharge API als Sensoren in HA abgebildet. Beschreibung dazu hier:

https://github.com/Joern-R/maxxicharge-local-ha?tab=readme-ov-file#1-lokale-integration-der-maxxicharge-betriebsdaten-offiziell

Dieses Szenario entspricht bzgl. der Integration zwischen Maxxicharge und HA auch dem, was im HA Quickstart Szenario bereitgestellt wurde:

https://github.com/Joern-R/maxxicharge-local-ha-quickstart

### Quellszenario B

In diesem Szenario sind alle Abschnitte der HA Integration umgesetzt - Details hier: 

https://github.com/Joern-R/maxxicharge-local-ha

D.h. es werden die Maxxicharge API Daten in HA empfangen, die Konfigurationwerte werden aus "maxxi.local" ausgelesen und es gibt Aktionen, um einige
steuerungsrelevante Werte über auch von "maxxi.local" genutzte Schnittstelle zu ändern.

### Quellszenarien und MaxxiChargeConnect

Der von MaxxiChargeConnect bereitgestellte Funktionsumfang entspricht dem **Quellszenario B**. Bei der Migration liegt der Schwerpunkt allerdings auf 
der Historie von Verbrauchswerten. Es werden z.B. werden keine Automatisierungensaktionen zum Setzen von Konfigurationswerten angepasst.

**Hinweis:** Sofern es bei der Migration für eines der Szenarien Besonderheiten zu beachten gibt, werden diese explizit genannt. Ansonsten funktioniert die Migration für beide Szenarien identisch.

## Los geht's

[A.1 Migrationsschritte](https://github.com/mephdrac/MaxxiChargeConnect/wiki/A.1-Migrationsschritte)












