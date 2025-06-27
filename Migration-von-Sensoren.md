## Hintergrund

Vor der Entwicklung der MaxxiChargeConnect HACS Integration gab es bereits eine Möglichkeit (a) das lokale Maxxicharge CCU V1 API an HA anzubinden sowie (b) die Maxxicharge Konfiguration in HA auszulesen und (c) auch Konfigurationsdaten zu verändert (z.B. in Automatisierungen). 

Ersteres (a) nutzt das offizielle Maxxicharge API über Webhook (POST). Die anderen beiden Funktionen (b) und (c) nutzen das "maxxi.local" HTML UI, um Daten auszulesen und zu verändern (inoffizielle Funktionalität, kein API).

Die Einrichtung dieser "Integration" ist auf folgenden Seiten beschrieben:

https://github.com/Joern-R/maxxicharge-local-ha

https://github.com/Joern-R/maxxicharge-local-ha-quickstart

Mit der neu entwickelten Integration über HACS (Home Assistant Community Store) gibt es eine wesentlich einfachere Möglichkeit die Maxxicharge CCU V1 Daten in HA Sensoren zu verarbeiten (a), ebenso bietet die Integration Sensoren für die Funktionalitäten (b) und (c). Damit ist die ursprüngliche Lösung über .yaml Konfigurationsdateien obsolet geworden und sollte - insbesondere bei neuen HA Installationen - nicht mehr verwendet werden.

Für bereits bestehenden HA Installation bietet MaxxiChargeConnect Unterstützung, um die historischen Daten der über die .yaml Konfiguration bereitgestellten Sensoren auf die neuen MaxxiChargeConnect Sensoren zu migrieren. Die Migration orientiert sich dabei an der Namensgebung der Sensoren in der .yaml Konfiguration und versucht für diese ein passendes Mapping auf die neuen Sensoren bereitzustellen. Das Mapping kann manuell angepasst werden, so daß auch bei Änderungen gegenüber der .yaml Konfiguration in dem o.g. Repository Migrationsunterstützung existiert. 

Wie für MaxxiChargeConnect selbst, gilt auch für die Migration der Haftungsausschluss:

## 🚫 Haftungsausschluss
Diese Software wird ohne jegliche Gewährleistung bereitgestellt.
Die Nutzung erfolgt auf eigene Gefahr. Ich übernehme keine Haftung für:

Schäden an Hardware oder Software

Datenverluste

fehlerhafte oder veraltete Messwerte

Kompatibilitätsprobleme mit zukünftigen Home Assistant-Versionen  

## Limitationen

Die Migration verwendet SQLite Funktionalität, um historischen Daten von den "alten" Sensoren zu den neuen MaxxiChargeConnect Sensoren zu übertragen. SQLite ist die Default Datenbank von Homeassistant, sollte daher auch in den meisten HA Installationen genutzt werden. Wenn jemand, wie in der Dokumentation 

https://www.home-assistant.io/docs/backend/database/

beschrieben, eine andere Datenbank für HA verwendet, kann die Migrationsfunktionalität leider nicht verwenden und muss selbst schauen, ob und wie historische Daten der vorhandenen Sensoren auf die neuen MaxxiChargeConnect Sensoren migriert werden können.

## Voraussetzungen

## WICHTIG - Bevor es losgeht







