# Rollos verwalten

## Neues Rollo hinzufügen

1. **Gateway stoppen.** Das Gateway überschreibt `somfy.yaml` nach jedem Befehl,
   Änderungen bei laufendem Gateway gehen sonst verloren.
2. **Eintrag in `somfy.yaml` ergänzen** (Pfad aus `DEVICES_CONFIG`):
   ```yaml
   - id: wohnzimmer        # eindeutig, wird in der URL verwendet
     name: Wohnzimmer
     position: 100         # 100 = offen, 0 = zu
     address: 23           # eindeutig! bestimmt auch die HomeKit-ID (100 + address)
     rollingcode: 1
     encryptionkey: 160    # 160–175
     closingduration: 20   # Sekunden für komplett auf → zu
   ```
3. **Gateway starten.**
4. **Anlernen** – siehe unten.
5. Das Rollo erscheint danach automatisch in HomeKit.

## Motor getauscht (bestehendes Rollo)

Gilt, wenn der neue Motor bereits mit der Original-Fernbedienung angelernt ist.

1. Konfiguration **unverändert** lassen (`address` und `rollingcode` beibehalten).
2. **Anlernen** – siehe unten.
3. Ggf. `closingduration` neu messen und eintragen (Gateway dafür stoppen).

HomeKit bleibt unverändert (gleiche Adresse → gleiche Accessory-ID).

## Anlernen

1. An der **Original-Fernbedienung** PROG 2–3 Sekunden drücken, bis das Rollo
   kurz auf und ab fährt.
2. Direkt danach vom Gateway `prog` senden:
   - Web-UI: `http://<host>:<port>/somfy/web` → **prog**
   - oder: `curl -X POST http://<host>:<port>/somfy/<id>/prog`
3. Das Rollo fährt erneut kurz auf und ab → angelernt.
4. Einmal `up` oder `down` senden, damit die gespeicherte Position stimmt
   (`prog` setzt sie auf 50).

**Klappt nicht?** Schritte 1–2 zügiger wiederholen. Als letzte Möglichkeit eine neue
`address` mit `rollingcode: 1` vergeben (das Rollo wird dann in HomeKit zum neuen Gerät).
