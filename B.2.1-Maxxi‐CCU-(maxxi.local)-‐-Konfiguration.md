# Grundsätzlich

Es zwei Möglichkeiten, die Daten von der Maxxi-CCU zu erhalten.

- Abfangen der Daten, die an die Maxxi-Cloud gehen
- Verwendung des sog. Webhooks

## Abfangen der Daten, die an die Maxxi-Cloud gehen

Auf der Seite **maxxi.local** des Maxxisun Gerätes (**CCU**) könne folgende Optionen ausgewählt werden:

![maxxi.local](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/maxxi_config_cloud.png)

### Cloudservice == "Nein"
Cloudservice auf **"Ja"** bedeutet, dass die CCU direkt ihre Daten an "http://maxxisun.app:3001" schickt (siehe auch [maxxisun](https://maxxisun.app/cloud)) bei **"Nein"** schickt die Maxxisun-CCU keine Daten an "http://maxxisun.app:3001".


## Verwendung des Webhooks

Auf der Seite **maxxi.local** des Maxxisun Gerätes (**CCU**) könne folgende Optionen ausgewählt werden:

![maxxi.local](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/maxxi_config.png)

### Cloudservice == "Ja"
Cloudservice auf **"Ja"** bedeutet, dass die CCU direkt ihre Daten an "http://maxxisun.app:3001" schickt (siehe auch [maxxisun](https://maxxisun.app/cloud)) bei **"Nein"** schickt die Maxxisun-CCU keine Daten an "http://maxxisun.app:3001".

### Lokalen Server nutzen? == "Nein"
Siehe [maxxisun](https://maxxisun.app/cloud)
Um Daten für MaxxiChargeConnect zu erhalten, muss diese Option auf "Ja" stehen, sobald der Coudservice auf "Nein" steht. Sonst kann MaxxiChargeConect keine Daten bekommen.

### Api-Route == "http://DEIN_HOMEASSISTANT:PORT/api/webhook/WEBHOOK_ID"
Siehe [maxxisun](https://maxxisun.app/cloud)
Hier muss, wenn "Cloudservce" auf "Nein" und "Lokalen Server nutzen?" auf "Ja" steht der Link es Webhooks eingerichtet werden.

Dort steht dann folgenden:

`http://DEIN_HOMEASSISTANT:PORT/api/webhook/WEBHOOK_ID`

- **DEIN_HOMEASSISTANT:** Ist die IP oder der Name des Rechners auf dem Homeassistant installiert ist.
- **PORT:** der Standardport von Homeassistant lautet **8123**
- **WEBHOOK_ID:** Freier Text ohne Leerzeichen. Dieser sollten aber kurz und vor allem eindeutig sein, d.h. wenn mehrere CCUs existieren muss jeder eine ander Webhook_id bekommen.



# 
