
VpMobile24 erstellt nach der Einrichtung automatisch folgende Sensoren und Entitäten.

---

## 📋 Übersicht

| Sensor | Entity ID | Beschreibung |
|--------|-----------|-------------|
| Nächste Stunde | `sensor.vpmobile24_next_lesson` | Die nächste anstehende Unterrichtsstunde heute |
| Wochentabelle | `sensor.vpmobile24_week_table` | Vollständige Wochentabelle (für die Card) |
| Wochenstundenplan | `sensor.vpmobile24_week_schedule` | Alle Stunden der aktuellen Woche |
| Zusatzinfos | `sensor.vpmobile24_additional_info` | Allgemeine Infos und Stundeninfos der Woche |
| Änderungen | `sensor.vpmobile24_changes` | Vertretungen und Änderungen heute |
| Nächste freie Stunde | `sensor.vpmobile24_next_free_period` | Wann ist die nächste Freistunde |
| Aktueller Unterricht | `sensor.vpmobile24_current_lesson` | Läuft gerade eine Stunde? |
| Ferien | `sensor.vpmobile24_holiday` | Ferienerkennung für das gewählte Bundesland |
| Reload Button | `button.vpmobile24_reload` | Manuell aktualisieren |

---

## 🕐 sensor.vpmobile24_next_lesson – Nächste Stunde

**Zustand:** Name des nächsten Fachs (z.B. `Mathematik`)

| Attribut | Beschreibung |
|----------|-------------|
| `fach` | Fachname |
| `zeit` | Uhrzeit (z.B. `07:45-08:30`) |
| `datum` | Datum der Stunde |
| `tag` | Wochentag |
| `lehrer` | Lehrerkürzel |
| `raum` | Raum |
| `stunde` | Stundennummer |
| `zusatzinfo` | Info-Text aus dem Vertretungsplan |
| `ist_vertretung` | `true` wenn Vertretungsstunde |
| `countdown_minuten` | Minuten bis zur Stunde |
| `countdown_text` | z.B. `in 12 Min.` oder `in 1h 5min` |

---

## 📊 sensor.vpmobile24_week_table – Wochentabelle

Wird von der **Lovelace Card** verwendet.

**Zustand:** Anzahl Stunden diese Woche

| Attribut | Beschreibung |
|----------|-------------|
| `week_table` | Tabelle der aktuellen Woche (Mo–Fr, Stunden 1–10) |
| `next_week_table` | Tabelle der nächsten Woche |
| `next_next_week_table` | Tabelle der übernächsten Woche |
| `class` | Klassenname |
| `total_lessons` | Gesamtanzahl Stunden |
| `letzte_aktualisierung` | Zeitstempel der letzten Aktualisierung |

Jede Stunde in der Tabelle enthält:

| Feld | Beschreibung |
|------|-------------|
| `fach` | Fachname |
| `lehrer` | Lehrerkürzel |
| `raum` | Raum |
| `zeit` | Uhrzeit |
| `datum` | Datum |
| `ist_vertretung` | `true` bei Vertretung |
| `zusatzinfo` | Info-Text |

---

## ℹ️ sensor.vpmobile24_additional_info – Zusatzinfos

**Zustand:** Anzahl der Zusatzinfos (z.B. `3 Zusatzinformationen`)

| Attribut | Beschreibung |
|----------|-------------|
| `allgemeine_infos` | Liste allgemeiner Infos für heute |
| `stunden_infos` | Liste stundenbezogener Infos für heute |
| `week_infos` | Infos für die gesamte Woche (nach Wochentag) |
| `gesamt_infos` | Gesamtanzahl aller Infos der Woche |
| `datum` | Heutiges Datum |
| `letzte_aktualisierung` | Zeitstempel |

---

## 🔄 sensor.vpmobile24_changes – Änderungen

**Zustand:** Anzahl der Änderungen (z.B. `2 Änderungen`)

| Attribut | Beschreibung |
|----------|-------------|
| `alle_aenderungen` | Liste aller Änderungen und Vertretungen |
| `anzahl_aenderungen` | Anzahl Änderungen |
| `anzahl_vertretungen` | Anzahl Vertretungen |
| `gesamt_aenderungen` | Summe beider |
| `datum` | Datum |
| `letzte_aktualisierung` | Zeitstempel |

Jeder Eintrag enthält: `typ`, `zeit`, `fach`, `lehrer`, `raum`, `stunde`, `datum`, `tag`

---

## 🏫 sensor.vpmobile24_current_lesson – Aktueller Unterricht

**Zustand:** Fachname wenn gerade Unterricht läuft, sonst `Kein laufender Unterricht`

| Attribut | Beschreibung |
|----------|-------------|
| `fach` | Fachname |
| `zeit` | Uhrzeit |
| `zeit_start` | Startzeit |
| `zeit_ende` | Endzeit |
| `lehrer` | Lehrerkürzel |
| `raum` | Raum |
| `stunde` | Stundennummer |
| `ist_ausfall` | `true` wenn Ausfall |
| `ist_vertretung` | `true` wenn Vertretung |
| `zusatzinfo` | Info-Text |
| `datum` | Datum |

---

## 🏖️ sensor.vpmobile24_holiday – Ferien

**Zustand:** `Schulferien` wenn gerade Ferien, sonst `Kein Ferien`

| Attribut | Beschreibung |
|----------|-------------|
| `ist_ferien` | `true` / `false` |
| `name` | Name der aktuellen Ferien (z.B. `Sommerferien Sachsen`) |
| `start` | Startdatum |
| `end` | Enddatum |
| `naechste_ferien_name` | Name der nächsten Ferien |
| `naechste_ferien_start` | Startdatum der nächsten Ferien |
| `naechste_ferien_end` | Enddatum der nächsten Ferien |
| `bundesland` | Bundesland-Code (z.B. `SN`) |
| `manuell` | `false` (automatisch erkannt) |

> 💡 Bundesland wird bei der Einrichtung oder nachträglich unter Konfigurieren → Ferien eingestellt.

---

## 🔘 button.vpmobile24_reload – Reload Button

Drücken löst eine sofortige Aktualisierung aller Sensoren aus.  
Kann auch in der Lovelace Card als Reload-Button eingebunden werden.
