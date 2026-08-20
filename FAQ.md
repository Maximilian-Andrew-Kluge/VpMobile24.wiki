
---

## 🔧 Installation & Einrichtung

**Wo finde ich meine Schulnummer?**
Die 8-stellige Schulnummer steht im Elternbrief der Schule oder in der offiziellen VpMobil24-App unter den Einstellungen.

**Wo finde ich meinen Downloadserver?**
Im Elternbrief der Schule. Meist steht dort z.B. „Downloadserver: zusatz1". Wenn kein Server angegeben ist, probiere zuerst `www`.

**Die Integration lässt sich nicht einrichten – „Verbindung fehlgeschlagen"**
- Schulnummer, Benutzername und Passwort prüfen
- Den richtigen Downloadserver wählen (siehe [[Downloadserver]])
- Prüfen ob die Zugangsdaten noch aktuell sind (Passwort ändert sich manchmal jährlich)

**Welchen Benutzernamen muss ich eingeben?**
- Für Schüler: `schueler` → einfach „Schüler" auswählen
- Für Lehrer: `lehrer` → einfach „Lehrer" auswählen
- Sonderfall: „Benutzerdefiniert" wählen und manuell eingeben

---

## 📊 Sensoren & Daten

**Die Sensoren zeigen keine Daten an**
- HA neu starten
- Prüfen ob der richtige Downloadserver eingestellt ist
- Im Developer Tools → `sensor.vpmobile24_week_table` prüfen

**Es werden falsche oder alte Klassen angezeigt**
Wahrscheinlich ist ein Zusatzserver nötig. Unter **Konfigurieren → Zugangsdaten / Server ändern** den Server wechseln.

**Klassenleiterstunde wird als Ausfall angezeigt**
Seit **v2.5.6** behoben. `api_new.py` auf die aktuelle Version aktualisieren.

**Der Ferien-Sensor zeigt keine Ferien an obwohl welche sind**
- Bundesland prüfen: **Konfigurieren → Ferien / Bundesland ändern**
- HA nach der Änderung neu starten
- Sensor im Developer Tools prüfen: `sensor.vpmobile24_holiday`

**Änderungen werden nicht aktualisiert**
- Auf den Reload-Button in der Card klicken
- Oder: `button.vpmobile24_reload` in den Developer Tools drücken
- Der Standardintervall für Updates ist 15 Minuten

---

## 🃏 Lovelace Card

**Die Card wird nicht angezeigt / „Custom element doesn't exist"**
Die Card-Ressource wurde nicht registriert. Manuell hinzufügen:
**Einstellungen → Dashboards → Ressourcen → Hinzufügen**
- URL: `/local/vpmobile24/vpmobile24-card.js?v=2.5.6`
- Typ: JavaScript-Modul

Danach HA neu starten.

**Das Layout der Card ist kaputt (5 Tage passen nicht rein)**
Seit **v2.5.6.1** behoben. `vpmobile24-card.js` auf die aktuelle Version aktualisieren.

**Das Popup zeigt fälschlicherweise „AUSFALL"**
Seit **v2.5.6.1** behoben. `vpmobile24-card.js` auf die aktuelle Version aktualisieren.

**Ich sehe nur 3–4 Tage statt 5**
Das ist die mobile Ansicht — dort werden Tage als Tabs angezeigt. Auf Desktop erscheint die volle Wochentabelle.

---

## 🔄 Updates

**Wie aktualisiere ich die Integration?**
- Über HACS: bei einem neuen **getaggten Release** erscheint das Update automatisch in HACS
- Manuell: Dateien aus dem neuesten Release herunterladen und in `config/custom_components/vpmobile24/` ersetzen

**Wie aktualisiere ich nur die Card?**
`vpmobile24-card.js` herunterladen und nach `config/www/vpmobile24/vpmobile24-card.js` kopieren. Dann Browser-Cache leeren (Strg+Shift+R).

**Was ist der Unterschied zwischen Stable und Beta?**
- **Stable** — getestet, empfohlen für alle
- **Beta** — neue Features, kann noch Bugs enthalten, für Tester geeignet

---

## 💬 Hilfe & Support

Hilfe bekommst du im Discord oder als GitHub Issue:

- 💬 [Discord Community](https://discord.gg/57uvCeRw43)
- 🐛 [GitHub Issues](https://github.com/Maximilian-Andrew-Kluge/VpMobile24/issues)

Bitte beim Melden eines Bugs immer die **HA-Version**, **VpMobile24-Version** und wenn möglich die **XML-Datei** mitschicken (siehe [[XML Tutorial]]).
