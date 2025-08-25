# Konfiguration - Version >= 2.3.0

Es zwei Möglichkeiten, die Daten von der Maxxi-CCU zu erhalten.

- Abfangen der Daten, die an die Maxxi-Cloud gehen
- Verwendung des Webhooks

## Vor- und Nachteile der jeweiligen Konfigurationen

### 1. Abfangen der Daten, die an die Maxxi-Cloud gehen
Vorteile:
- Eventuelle Fehler schickt die CCU nur an die Cloud - diese werden hier auch abgefangen und visualisiert.
- Alle Daten die an die Cloud geschickt werden, können verwendet werden.

Nachteile
- Hoher Konfigurationsaufwand, da eigener DNS Server nötig.
- Wenn Weiterleitung an die Cloud gewünscht ist muss es möglich sein einen externen Server 8.8.8.8 zu erreichen.
 
### 2. Verwendung des Webhooks (empfohlen)
Vorteile:
- Geringerer Konfigurationsaufwand (da dies der Weg ist, den Maxxisun vorsieht).
- Kein eigener DNS Server nötig (bzw. keine besondere Konfiguration).

Nachteile
- Evtuelle Fehler schickt die CCU nur an die Cloud - diese können nicht abgefangen werden.
- Wenn Weiterleitung an die Cloud gewünscht ist muss es möglich sein einen externen Server 8.8.8.8 zu erreichen.

---
# Konfigurationen

## 1. Abfangen der Daten, die an die Maxxi-Cloud gehen
Das bedeutet, dass die Maxxi-CCU denkt, sie sendet die Daten noch immer an die Cloud, doch tatsächlich werden diese zunächst an den sog. "Reverse-Proxy" der Integration MaxxiChargeConnect auf dem Homeassistand Server gesendet. Alle Messdaten werden hieraus genommen und in HA visualisiert, danach werden diese Daten an die echte Maxxisun-Cloud weitergeleitet, sofern dies gewünscht ist.

Diese Art des Abfangens ist schwieriger einzurichten, da sie einen lokalen DNS Server benötigt, der die Adressel "http://maxxisun.app" lokal an den Homeassistant-Rechner weiterleitet, statt zur echten Cloud.

Diese Variant ist eher was für den Anwender, der sich gut mit Netzwerk und DNS auskennt.

Weiteres zur Konfiguration siehe:

-
-

## 2. Verwendung des Webhooks (empfohlen)
Die Verwendung des Webhooks ist die einfachere Variante, Daten von der CCU zu erhalten. Ach hier ist es aber möglich, die Messdaten an die Cloud weiterzuleiten, sofern die eingestellt ist.

Ich empfehle für den normalen Anwender diese Variante.


