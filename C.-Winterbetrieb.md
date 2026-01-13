# Winterbetrieb

Mit der Version 2.7.0 ist die Winterbetriebfunktionalität verfügbar.

Hierzu gibt es folgende Neue Schieberegler:

![alt](https://github.com/mephdrac/MaxxiChargeConnect/blob/main/wiki/Winterbetrieb.png)


| Name  | Funktion   | Default   |
|---|---|---|
| Winterbetrieb | Schaltet den Winterbetrieb aus oder ein  | Aus  |
| S.-betr: Min. Ladung  | Dieser Wert wird für die minimale Batterieentladung gesetzt, wenn der Winterbetriebschalter auf Aus gesetzt wird  |   0 %|
| W.-betr: Max. Ladung | Bis zu dieser Grenze soll im Winterbetrieb die Batterie mind. geladen werden, bevor eine Entladung stattfindet  | 60 % |
| W.-betr: Min. Ladung | Bis zu dieser Grenze darf die Batterie entladen werden, bis wieder in aufgeladen wird  | 20 %  |



In Abhängigkeit des "Batterie Ladestands" kurz SOC der Wert der "minimalen Batterieentladung" des MaxxiCharge folgendermaßen gesetzt:

* Ist der SOC <= "W.-betr: Min. Ladung" so wird die "minimalen Batterieentladung" auf "W.-betr: Max. Ladung" gesetzt. Das hat zur Folge, dass die Batterie bis zur "W.-betr: Max. Ladung" geladen wird.

* Ist der SOC >= "W.-betr: Max. Ladung" so wird die "minimalen Batterieentladung" auf "W.-betr: Min. Ladung" gesetzt. Das hat zur Folge, dass die Batterie bis zur "W.-betr: Min. Ladung" entladen wird (allerdings kann, wenn ein Überschuss besteht auch die Batterie geladen - dies wird im Winter nicht so oft geschehen).

* Wird der Winterbetrieb deaktiviert, so gilt wieder die normale Einstellung es wird nicht mehr automatisch umgeschaltet.
