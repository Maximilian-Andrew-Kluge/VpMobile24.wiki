# Installation

## ✅ Voraussetzungen

- Home Assistant ab Version 2023.x
- [HACS](https://hacs.xyz) installiert (empfohlen)
- Zugangsdaten von stundenplan24.de (Schulnummer, Benutzername, Passwort)
- Den richtigen Downloadserver (steht im Elternbrief der Schule)

---

## 🏪 Installation via HACS (empfohlen)

[![In HACS öffnen](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Maximilian-Andrew-Kluge&repository=VpMobile24&category=integration)

Oder manuell in HACS:

1. HACS öffnen → **Integrationen**
2. Oben rechts auf die **3 Punkte** → „Benutzerdefinierte Repositories"
3. URL eintragen:
   ```
   https://github.com/Maximilian-Andrew-Kluge/VpMobile24
   ```
   Kategorie: **Integration**
4. **Hinzufügen** klicken
5. In HACS nach **VpMobile24** suchen → **Installieren**
6. Home Assistant neu starten

---

## 🔧 Manuelle Installation

1. Geh zu den [Releases](https://github.com/Maximilian-Andrew-Kluge/VpMobile24/releases)
2. Den neuesten Release herunterladen
3. Den Ordner `custom_components/vpmobile24` in dein HA-Verzeichnis kopieren:
   ```
   config/custom_components/vpmobile24/
   ```
4. Home Assistant neu starten

---

## ▶️ Nach der Installation

→ Weiter zur [[Einrichtung]]
