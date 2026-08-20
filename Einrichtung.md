# Einrichtung

Nach der Installation kannst du VpMobile24 direkt in Home Assistant einrichten.

---

## ▶️ Integration hinzufügen

**Einstellungen → Geräte & Dienste → Integration hinzufügen → VpMobile24**

---

## Schritt 1 – Zugangsdaten & Server

| Feld | Beschreibung |
|------|-------------|
| **Schulnummer** | Die 8-stellige Schulnummer (z.B. `10213745`) |
| **Benutzertyp** | `Schüler`, `Lehrer` oder `Benutzerdefiniert` |
| **Passwort** | Das Passwort aus dem Elternbrief |
| **Downloadserver** | `www` (Standard) oder `zusatz1–10` (steht im Elternbrief) |

> 💡 Wenn du nicht weißt welcher Server richtig ist, probiere zuerst `www`. Falls Klassen fehlen, versuche `zusatz1`.

---

## Schritt 2 – Klasse auswählen

Wähle deine Klasse aus der Dropdown-Liste (z.B. `10b`).  
Falls keine Liste erscheint, kannst du die Klasse manuell eingeben.

---

## Schritt 3 – Fächer auswählen

Hier kannst du Fächer **deaktivieren** die du nicht in deinem Stundenplan sehen möchtest (z.B. Parallelkurse anderer Gruppen).

Alle Fächer sind standardmäßig aktiviert — einfach die Haken bei unerwünschten Fächern entfernen.

---

## Schritt 4 – Bundesland (optional)

Wähle dein Bundesland für die automatische **Ferienerkennung**.  
Der Ferien-Sensor zeigt dann automatisch an ob gerade Schulferien sind.

> Kann auch später unter Einstellungen → VpMobile24 → Konfigurieren geändert werden.

---

## ✅ Fertig!

Nach der Einrichtung werden folgende Sensoren erstellt:

- `sensor.vpmobile24_week_table` – Wochentabelle
- `sensor.vpmobile24_next_lesson` – Nächste Stunde
- `sensor.vpmobile24_changes` – Änderungen heute
- `sensor.vpmobile24_holiday` – Ferien-Sensor
- `button.vpmobile24_reload` – Manuell aktualisieren

→ Weiter zur [[Lovelace Card]]

---

## 🔄 Zugangsdaten nachträglich ändern

**Einstellungen → Geräte & Dienste → VpMobile24 → Konfigurieren → Zugangsdaten / Server ändern**

Nützlich wenn du in eine neue Klasse kommst oder sich das Passwort geändert hat.
