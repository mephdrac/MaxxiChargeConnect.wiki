# Konfiguration von MaxxiChargeConnect

Ab der **Version 2.0.0**:

Hier werden alle Parameter für MaxxiChargeConnect beschrieben.

## Muss-Parameter

- Name des Gerätes
- Geräte-Nummer
- Webhook-ID

### Name des Gerätes
Dies ist ein freiwählbarer Text. Dieser wird in der Homeassistant - GUI als Gerätename angezeigt.
Der Name sollte eindeutig sein, ist aber nicht zwingend notwendig.

### Geräte-Nummer
Dies ist die Nummer von Maxxisun für die CCU (z.B. Maxxi-xxxxxxx-xxx). Die Nummer ist vor allem wichtig,
wenn ein Reverse-Proxy zur Cloud-Simulation verwendet werden soll. Da hierüber die Datensätze zugeordnet werden.

### Webhook-ID
Die webhook_id ist frei vergebbar und ein muss Feld.

Nachdem die Integration über HACS installiert ist. Kann ein Gerät eingerichtet werden. Für die Einrichtung ist es notwendig eine webhook_id anzugeben. Diese webhook_id ist die zuvor in der Api-Route verwendete webhook_id. Danach ist die Integration eingerichtet.


## Optionale Parameter

- IP-Adresse der MaxxiCharge CCU?
- Migrations-Sensoren erkennen?
- Webhook-Zugriff einschränken?
- Reverse-Proxy starten?
- Weiterleiten an Maxxi-Cloud?

## IP-Adresse der MaxxiCharge CCU

Es ist ein optionales Feld, welches auch leer bleiben kann. Allerdings sind dann nur die Felder in der Integration aktiv, die per Webhook mit Daten versorgt werden

Für alle weiter führenden Sensoren ist die IP-Adresse notwendig. Und auch, wenn der Zugriff auf den bei Home Assistant für diese Integration eingerichtete Webook auf eine IP-Adresse beschränkt werden soll.

## Webhook-Zugriff einschränken
**Default ist: Nein**

Nein == Es findet keine Einschränkung des Zugriffs auf den Webhook statt. Hier gelten ausschließlich die Einschränkungen, die Home Assistant vorgibt.
Ja == Zusätzlich zu den Einschränkungen des Webhooks durch Home Assistant wird zusätzlich noch auf die IP-Adresse gefiltert. D.h. nur das Gerät mit der IP-Adresse (die unter IP-Adresse der MaxxiCharge angegeben wurde) kann auf diesen Webhook dieser Integration zugreifen.
Wichtig: Ist "Ja" gewählt, so muss eine IP-Adresse angeben werden.

## Reverse-Proxy starten?
**Default ist: Nein**

Nein == Es wird kein Reverse-Proxy gestartet.
Ja == Es wird ein Reverse-Proxy auf dem Rechner, wo Homeassitant läuft gestartet, der auf dem Port 3001 lauscht.

Der Reverse-Proxy horcht auf dem Port 3001. Es ist wichtig, dass dieser bei Homeassistant noch verfügbar ist. Ein ändern des Ports ist leider nicht möglich, da die Maxxi-CCU die Daten an den Port senden möchte.

**WICHTIG**
**Reverse-Proxy - funktioniert zur Zeit nur bei einem Gerät!!!**
Es muss die richtige Gerätenummer (z.B. Maxxi-xxxxxxx-xxx) hinterlegt sein, sonst können die Daten, die empfangen werden, nicht zugeordnet werden.

Damit das Empfangen von Daten auch funktioniert muss beim internen DNS (Fritzbox - wo auch immer ihr das bei Euch einstellen müsst) für maxxisun.app (geht nur http) die IP Eures Homeassistant-Rechners angeben. Denkt an evtl. Firewall regeln. Leider kann man dem Maxxigerät nicht sagen, wohin es seine Daten schicken soll.

## Weiterleiten an Maxxi-Cloud?
**Default ist: Nein**

Nein == Der Reverse-Proxy sendet keine Daten an die originale Maxxisun-Cloud (maxxisun.app).
Ja == Der Reverse-Proxy sendet alle Daten auch an die originale Maxxisun-Cloud (maxxisun.app) weiter.

**WICHTIG**
Die Funktionalität bezieht sich auf den Reverse-Proxy. Ist dieser auf **Nein**, also nicht gestartet, so wird dieser Parameter nicht ausgewertet.
