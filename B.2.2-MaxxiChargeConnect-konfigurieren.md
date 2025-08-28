# Grundkonfiguration von MaxxiChargeConnect
Nachdem in Homeassistant auf "Gerät hinzufügen" oder "Neu konfigurieren" geklickt wurde erscheint folgender Dialog:

![Konfiguration Schritt 1](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/config1.png)

Die sind die Grunddaten für das Gerät. Es sind **muss-Daten**, d.h. dies müssen vergeben werden.

## Name des Gerätes
Ich ein frei wählbarer Text. Diese Name wird als Titel in Homeassistant für das konfigurierte Gerät angezeigt.

## Geräte-ID (z.B. Maxxi-xxxxxx-xxx)
Hier wird die eindeutige Maxxisun Geräte ID hinterleg, z.B. Maxxi-3D6835-279. Wichtig, dies muss die echte ID des Gerätes sein. Diese steht i.d.R. auf der CCU (Aufkleber). Dies ist vor allem wichtig, wenn Daten an die Cloud gesendet werden, da hierüber die Identifikation abläuft.

**WICHTIG:** Auf die Groß- und Kleinschreibung achten. **Nicht "MAXXI-xxxxxx-xxx" schreiben** Die ID muss exakt die den Gerätes sein. Sonst ist z.B. die Weiterleitung an die Cloud nicht möglich.

## Webhook-ID
Ist ein freiwählbarer Text (ohne Leerzeichen) - dies ist die ID, ich die in der IP-Route auf **maxxi.local** eingestellt wird. Diese ID ist auch zu vergeben, wenn die variante **"Abfangen der Daten, die an die Maxxi-Cloud gehen"** verwendet wird. Obwohl, keine API-Route hinterlegt wird unter **maxxi.local**.

---
# Netzwerk & Funktionen

![Konfiguration Schritt 2](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/config2.png)

## IP-Adresse der MaxxiCharge CCU
Es ist ein optionales Feld, welches auch leer bleiben kann. Allerdings sind dann nur die Felder in der Integration aktiv, die per Webhook mit Daten versorgt werden. **(Empfehlung, bei dier Migration zunächst leer lassen und nach der Migration erst setzen)**.

Für alle weiter führenden Sensoren ist die IP-Adresse notwendig. Und auch, wenn der Zugriff auf den bei Home Assistant für diese Integration eingerichtete Webook auf eine IP-Adresse beschränkt werden soll.

## Zugriff nur von dieser IP erlauben?
Default ist: **Nein**

- Nein == Es findet keine Einschränkung des Zugriffs auf den Webhook statt. Hier gelten ausschließlich die Einschränkungen, die Home Assistant vorgibt. 
- Ja == Zusätzlich zu den Einschränkungen des Webhooks durch Home Assistant wird zusätzlich noch auf die IP-Adresse gefiltert. D.h. nur das Gerät mit der IP-Adresse (die unter IP-Adresse der MaxxiCharge angegeben wurde) kann auf diesen Webhook dieser Integration zugreifen. 

**Wichtig:** Ist "Ja" gewählt, so muss eine IP-Adresse angeben werden.

## Migrations-Sensoren erkennen?
Default ist: **Nein**

- Nein == Es wird nicht versucht, "alte" Sensoren der Yaml-Integration zu erkennen.
- Ja == Es wird versucht, die "alten" Sensoren der Yaml-Integration zu erkennen (siehe [Migration])(https://github.com/mephdrac/MaxxiChargeConnect/wiki/A.-Migration-von-Sensoren)

## Home Assistant übernimmt die Cloud-Funktion?

Default ist: **Nein**

- Nein == Es wird kein sog. Reverse-Proxy gestartet. 
- Ja == Es wird ein sog. Reverse-Proxy auf dem Rechner, wo Homeassitant läuft gestartet, der auf dem **Port 3001** lauscht.

Der Reverse-Proxy horcht auf dem Port 3001. Es ist wichtig, dass dieser bei Homeassistant noch verfügbar ist. Ein ändern des Ports ist leider nicht möglich, da die Maxxi-CCU die Daten an den Port senden möchte.

**WICHTIG** Es muss die **richtige** Gerätenummer (z.B. **Maxxi-xxxxxxx-xxx**) hinterlegt sein, sonst können die Daten, die empfangen werden, nicht zugeordnet werden.

---
# Daten teilen & abrufen
Steuert, welche Daten zur Cloud gehen oder von dort abgerufen werden.

![Konfiguration Schritt 3](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/config3.png)

## Messdaten and die Maxxisun-Cloud senden?
Default ist **Nein**

- Nein == MaxxiChargeConnect sendet keinerlei Daten an die Cloud.
- Ja == MaxxiChargeConnect leitet entweder die Messdaten an die Cloud weiter. Dies sind entweder die abgefangenen Messdaten (**Messdaten abfangen statt an die Cloud zu senden?**) oder die Daten, die über den Webhook kommen.

## Messdaten abfangen statt an die Cloud zu senden?
Default ist **Nein**

- Nein == Die Daten für die Cloud nicht abgefangen, um diese zu visualisieren. Es wird die Webhook-Einstellung verwendet.
- Ja == Die Daten die von der CCU an die Cloud gehen, werden abgefangen. Die Webhook-Einstellung wird nicht verwendet.

## Konfiguration einmalig aus der Cloud holen?
Default ist **Nein**

Wenn die Cloud-Funktionalität von MaxxiChargeConnect (Messdaten abfangen statt an die Cloud zu senden?) verwendet wird, so denkt die CCU sieh redet mit "http://maxxisun.app". Damit die CCU richtig arbeitet, benötigt sie eine Antwort der Cloud. Eine Konfiguration, diese wird hierüber einmalig von der Cloud geholt und dann gespeichert. D.h. danach wird immer diese gespeicherte Konfiguration der CCU geschickt.

- Nein == Es wird kein Konfiguration aus der Cloud geladen und gecached.
- Ja == Es wird einmalig die Konfiguration für die CCU aus der Cloud geladen und dann im Cache von MaxxiChargeConnect gespeichert. Dieser schalter wird dann auf "Nein" gesetzt.