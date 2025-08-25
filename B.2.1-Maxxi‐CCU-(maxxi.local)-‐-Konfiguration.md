# Grundsätzlich

Es zwei Möglichkeiten, die Daten von der Maxxi-CCU zu erhalten.

- Abfangen der Daten, die an die Maxxi-Cloud gehen
- Verwendung des sog. Webhooks

## Screenshot von "maxxi.local"

Auf der Seite "maxxi.local" des Maxxisun Gerätes (CCU) könne folgende Optionen ausgewählt werden:

![maxxi.local](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/maxxi_config.png)

## Cloudservice
Cloudservice auf **"Ja"** bedeutet, dass die CCU direkt ihre Daten an "http://maxxisun.app:3001" schickt (siehe auch [maxxisun](https://maxxisun.app/cloud)) bei **"Nein"** schickt die Maxxisun-CCU keine Daten an "http://maxxisun.app:3001".

## Lokalen Server nutzen?
siehe [maxxisun](https://maxxisun.app/cloud)
Um Daten für MaxxiChargeConnect zu erhalten, muss diese Option auf "Ja" stehen, sobald der Coudservice auf "Nein" steht. Sonst kann MaxxiChargeConect keine Daten bekommen.

## Api-Route
siehe [maxxisun](https://maxxisun.app/cloud)
Hier muss, wenn "Cloudservce" auf "Nein" und "Lokalen Server nutzen?" auf "Ja" steht der Link es Webhooks eingerichtet werden.

Dort steht dann folgenden:

`http://**dein_homeassistant**:8123/api/webhook/**webhook_id**`



# 
