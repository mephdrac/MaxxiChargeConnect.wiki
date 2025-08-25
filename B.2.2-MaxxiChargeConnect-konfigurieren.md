# Grundkonfiguration von MaxxiChargeConnect
Nachdem in Homeassistant auf "Gerät hinzufügen" oder "Neu konfigurieren" geklickt wurde erscheint folgender Dialog:

![Konfiguration Schritt 1](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/config1.png)

Die sind die Grunddaten für das Gerät. Es sind **muss-Daten**, d.h. dies müssen vergeben werden.

## Name des Gerätes
Ich ein frei wählbarer Text. Diese Name wird als Titel in Homeassistant für das konfigurierte Gerät angezeigt.

## Geräte-ID (z.B. Maxxi-xxxxxx-xxx)
Hier wird die eindeutige Maxxisun Geräte ID hinterleg, z.B. Maxxi-3D6835-279. Wichtig, dies muss die echte ID des Gerätes sein. Diese steht i.d.R. auf der CCU (Aufkleber). Dies ist vor allem wichtig, wenn Daten an die Cloud gesendet werden, da hierüber die Identifikation abläuft.

## Webhook-ID
Ist ein freiwählbarer Text (ohne Leerzeichen) - dies ist die ID, ich die in der IP-Route auf **maxxi.local** eingestellt wird. Diese ID ist auch zu vergeben, wenn die variante **"Abfangen der Daten, die an die Maxxi-Cloud gehen"** verwendet wird. Obwohl, keine API-Route hinterlegt wird und **maxxi.local**