
Die VpMobile24 Card zeigt den Stundenplan als übersichtliche Wochentabelle direkt im Home Assistant Dashboard.

---

## ✅ Voraussetzungen

Die Card wird bei der Installation automatisch registriert. Falls das nicht funktioniert hat, manuell hinzufügen:

**Einstellungen → Dashboards → Ressourcen → Hinzufügen**

| Feld | Wert |
|------|------|
| URL | `/local/vpmobile24/vpmobile24-card.js?v=2.5.6` |
| Ressourcentyp | JavaScript-Modul |

---

## ➕ Card hinzufügen

1. Dashboard öffnen → **Card hinzufügen**
2. Unten nach **„Benutzerdefinierte Karten"** scrollen
3. **VpMobile24 Card** auswählen

Oder manuell per YAML:

```yaml
type: custom:vpmobile24-card
entity: sensor.vpmobile24_week_table
```

---

## ⚙️ Konfigurationsoptionen

### Pflichtfeld

| Option | Beschreibung |
|--------|-------------|
| `entity` | `sensor.vpmobile24_week_table` **(erforderlich)** |

### Optionale Sensoren

| Option | Beschreibung |
|--------|-------------|
| `additional_info_entity` | Zusatzinfo-Sensor für den ℹ️-Button |
| `reload_entity` | `button.vpmobile24_reload` für den Reload-Button |

### Header & Anzeige

| Option | Standard | Beschreibung |
|--------|---------|-------------|
| `show_header` | `true` | Header anzeigen |
| `title` | `Stundenplan` | Kartentitel |
| `class_name` | automatisch | Klassenname im Header |
| `highlight_today` | `true` | Heutigen Tag blau hervorheben |
| `show_time` | `true` | Uhrzeiten unter der Stundennummer anzeigen |

### Eigene Uhrzeiten

| Option | Standard | Beschreibung |
|--------|---------|-------------|
| `use_custom_times` | `false` | Eigene Uhrzeiten aktivieren |
| `lesson_count` | `8` | Anzahl der Stunden (1–10) |
| `pause_count` | `2` | Anzahl der Pausen (0–5) |
| `time_1` bis `time_10` | `07:45-08:30` etc. | Uhrzeiten pro Stunde |
| `pause_1` bis `pause_5` | `10:10-10:30` etc. | Pausenzeiten |
| `pause_1_after` bis `pause_5_after` | `3` etc. | Nach welcher Stunde die Pause kommt |

---

## 📝 Beispiel – Minimal

```yaml
type: custom:vpmobile24-card
entity: sensor.vpmobile24_week_table
```

---

## 📝 Beispiel – Vollständig

```yaml
type: custom:vpmobile24-card
entity: sensor.vpmobile24_week_table
additional_info_entity: sensor.vpmobile24_additional_info
reload_entity: button.vpmobile24_reload
show_header: true
highlight_today: true
show_time: true
title: Stundenplan
class_name: 10b
```

---

## 📝 Beispiel – Mit eigenen Uhrzeiten

```yaml
type: custom:vpmobile24-card
entity: sensor.vpmobile24_week_table
use_custom_times: true
lesson_count: 8
pause_count: 2
time_1: "07:45-08:30"
time_2: "08:40-09:25"
time_3: "09:25-10:10"
time_4: "10:35-11:20"
time_5: "11:30-12:15"
time_6: "12:45-13:30"
time_7: "13:40-14:25"
time_8: "14:35-15:20"
pause_1: "10:10-10:30"
pause_1_after: 3
pause_2: "12:15-12:45"
pause_2_after: 5
```

---

## 🎨 Ansichten

Die Card passt sich automatisch an:
- **Desktop** → 5-Spalten Wochentabelle
- **Mobil** → Tagesansicht mit Wischer/Tabs

---

## ➡️ Weiter

→ [[Ferien-Sensor]]
→ [[Downloadserver]]
→ [[FAQ]]
