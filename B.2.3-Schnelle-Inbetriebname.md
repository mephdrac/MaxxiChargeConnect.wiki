# Schnelle inbetriebnahme

## 1. Maxxicharge in Netzwerk
Du hast Dein Maxxi-Gerät (im folgenden CCU) erfolgreich in Dein Netzwerk integriert. D.h. Du hast auch die IP Adresse Deines Gerätes (sollte eine fixe Adresse sein), z.B. 192.168.178.45

---
## 2. Maxxicharge in Netzwerk
Zu öffnest in Deinem Brower die URL: "http://maxxi.local" oder "http://deine-ip", z.B. "http://192.168.178.45". Dann öffnet sich folgende Seite.

![Konfigurationsseite](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/maxxi_config1.png)

## Jetzt scrollst Du auf der Seite nach unten und stellst folgendes ein:

![Cloud deaktivieren](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/documentation/maxxi_config.png)

Api-Route == "http://DEIN_HOMEASSISTANT:PORT/api/webhook/WEBHOOK_ID"
Siehe [maxxisun](https://maxxisun.app/cloud) Hier muss, wenn "Cloudservce" auf "Nein" und "Lokalen Server nutzen?" auf "Ja" steht der Link es Webhooks eingerichtet werden.

Dort steht dann folgenden:

http://DEIN_HOMEASSISTANT:PORT/api/webhook/WEBHOOK_ID

- **DEIN_HOMEASSISTANT**: Ist die IP (z.B. 192.168.178.45) oder der Name des Rechners auf dem Homeassistant installiert ist.
- **PORT**: der Standardport von Homeassistant lautet 8123
- **WEBHOOK_ID**: Freier Text ohne Leerzeichen (z.B. "MeineHookId"). Dieser sollten aber kurz und vor allem eindeutig sein, d.h. wenn mehrere CCUs existieren muss jeder eine ander Webhook_id bekommen.



weitere [Infos](https://github.com/mephdrac/MaxxiChargeConnect/wiki/B.2.1-Maxxi%E2%80%90CCU-(maxxi.local)-%E2%80%90-Konfiguration)

---
# 3. Du gehst in MaxxiChargeConnect und Klickst auf "Gerät hinzufügen"
Dann hier weiter https://github.com/mephdrac/MaxxiChargeConnect/wiki/B.2.2-MaxxiChargeConnect-konfigurieren

