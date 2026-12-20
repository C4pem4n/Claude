# §14a Steuerbox – Notizen (Stand 2026-12-20)

## Ziel
Die Signale der syna-Steuerbox an den GoodWe in Home Assistant mitlesen.

## Nutzer
Elektrofachkraft (Hinweis: Arbeiten an der Klemmleiste sind fachlich möglich; Netzbetreiber-Vorgaben beachten).

## Aufbau (aus Foto, nicht elektrisch geprüft)
- DIN-Schiene, Klemmleiste beschriftet "§14a EnWG".
- Oben Richtung GoodWe, unten Richtung Steuerbox.
- Beschriftung der Spalten: UNSM | 60 % | 30 % | 0 % | USteve | Steve.
- Unten (Steuerbox-Seite) Adern: braun, grün, rosa, weiß, grau, gelb (Beschriftung der gelben Ader teilweise lesbar, "…STEUE…").
- Oben (GoodWe-Seite): braun, grün, gelb, weiß, grün, braun (Zuordnung zu den Spalten nicht gesichert).
- Vermutung: Spalten sind oben/unten durchverbunden (Durchgang noch nicht geprüft).

## Offene Punkte
1. Durchgangsprüfung: Welche obere Klemme gehört zu welcher unteren Spalte?
2. Potenzialfreie Kontakte oder Spannung führend? Datenblatt Steuerbox prüfen.
3. Klemmenbelegung GoodWe (Foto) und ob der GoodWe Steuersignale über diese Klemmen annimmt.
4. Passender Messeingang für Home Assistant (z. B. Shelly-Eingang, Modbus-I/O), ggf. potenzialgetrennt.

## Hinweise
- Keine Änderung an der Verdrahtung ohne Rücksprache mit dem Netzbetreiber (Plombe/Zulassung).
- Messeingang darf den Kontakt nicht belasten oder beeinflussen.
