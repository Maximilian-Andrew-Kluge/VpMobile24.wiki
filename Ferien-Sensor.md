
Der Ferien-Sensor erkennt automatisch ob gerade Schulferien sind und zeigt die nächsten Ferien an.

---

## ⚙️ Einrichten

Das Bundesland wird beim Setup in **Schritt 4** ausgewählt.

Nachträglich ändern:
**Einstellungen → Geräte & Dienste → VpMobile24 → Konfigurieren → Ferien / Bundesland ändern**

---

## 🗺️ Unterstützte Bundesländer

| Code | Bundesland |
|------|-----------|
| `BW` | Baden-Württemberg |
| `BY` | Bayern |
| `BE` | Berlin |
| `BB` | Brandenburg |
| `HB` | Bremen |
| `HH` | Hamburg |
| `HE` | Hessen |
| `MV` | Mecklenburg-Vorpommern |
| `NI` | Niedersachsen |
| `NW` | Nordrhein-Westfalen |
| `RP` | Rheinland-Pfalz |
| `SL` | Saarland |
| `SN` | Sachsen |
| `ST` | Sachsen-Anhalt |
| `SH` | Schleswig-Holstein |
| `TH` | Thüringen |

---

## 📊 Sensor-Attribute

**Entity ID:** `sensor.vpmobile24_holiday`

**Zustand:** `Schulferien` wenn Ferien, sonst `Kein Ferien`

| Attribut | Beschreibung | Beispiel |
|----------|-------------|---------|
| `ist_ferien` | `true` wenn gerade Ferien | `true` |
| `name` | Name der aktuellen Ferien | `Sommerferien Sachsen` |
| `start` | Startdatum | `2026-07-04` |
| `end` | Enddatum | `2026-08-14` |
| `naechste_ferien_name` | Name der nächsten Ferien | `Herbstferien Sachsen` |
| `naechste_ferien_start` | Startdatum nächste Ferien | `2026-10-12` |
| `naechste_ferien_end` | Enddatum nächste Ferien | `2026-10-24` |
| `bundesland` | Bundesland-Code | `SN` |
| `manuell` | Immer `false` (automatisch) | `false` |

---

## 🔄 Datenquellen

Der Sensor verwendet zwei Quellen — automatisch mit Fallback:

1. **ferien-api.de** — wird einmal täglich abgerufen (aktuellste Daten)
2. **Eingebaute KMK-Daten** — Fallback wenn die API nicht erreichbar ist

> Die eingebauten Daten sind für alle 16 Bundesländer für 2026/2027 hinterlegt und funktionieren auch offline.

---

## 💡 Beispiel: Automation bei Ferienstart

```yaml
automation:
  trigger:
    platform: state
    entity_id: sensor.vpmobile24_holiday
    to: "Schulferien"
  action:
    service: notify.notify
    data:
      message: "🏖️ Schulferien haben begonnen!"
```

---

## ❓ Ferien werden nicht angezeigt?

- Bundesland in den Einstellungen prüfen: **Konfigurieren → Ferien / Bundesland ändern**
- HA neu starten nach dem Ändern des Bundeslands
- Sensor im Developer Tools prüfen: `sensor.vpmobile24_holiday`

---

→ Weiter zur [[Downloadserver]]
