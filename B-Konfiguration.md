# Konfiguration von MaxxiChargeConnect

Ab der **Version 2.0.0**:

Hier werden alle Parameter für MaxxiChargeConnect beschrieben.

## Muss-Parameter

- Name des Gerätes
- Geräte-Nummmer
- Webhook-ID

### Name des Gerätes
Dies ist ein freiwählbarer Text. Dieser wird in der Homeassistant - GUI als Gerätename angezeigt.
Der Name sollte eindeutig sein, ist aber nicht zwingend notwendig.

### Geräte-Nummer
Dies ist die Nummer von Maxxisun für die CCU (z.B. Maxxi-xxxxxxx-xxx). Die Nummer ist vor allem wichtig,
wenn ein Reverse-Proxy zur Cloud-Simulation verwendet werden soll. Da hierüber die Datensätze zugeordnet werden.

### Webhook-ID


## Optionale Parameter

- IP-Adresse der MaxxiCharge CCU?
- Migrations-Sensoren erkennen?
- Reverse-Proxy starten?
- Weiterleiten an Maxxi-Cloud?

