# Urlaubsideen 🌍

Visuelle Übersicht deiner Urlaubsideen: Foto-Kacheln in drei Kategorien – **Aktuell in Planung**, **Aus der Vergangenheit** und **Eines Tages**. 3 Kacheln pro Zeile am Desktop, 2 am Handy.

**Live**: GitHub Pages aktivieren (Repo → Settings → Pages → Branch `main`, Ordner `/ (root)`) → App läuft unter `https://back4you.github.io/urlaubsideen/`.

## Setup (einmalig)

1. **Baserow-Tabelle** anlegen, z. B. „Urlaubsideen", mit diesen Feldern:
   - `Name` (Text)
   - `Bild-URL` (Text)
   - `Fotograf` (Text)
   - `Notizen` (Mehrzeilig)
   - `Status` (Einfachauswahl) mit genau diesen Optionen: `Aktuell in Planung`, `Vergangenheit`, `Eines Tages`
2. **Baserow API-Token** erstellen (Lesen + Schreiben) und die Tabellen-ID notieren (steht in der URL der Tabelle).
3. Optional: **Unsplash Access Key** auf [unsplash.com/developers](https://unsplash.com/developers) anlegen – für die integrierte Bildersuche beim Anlegen einer Idee. Ohne Key können Bild-URLs manuell eingefügt werden.
4. App öffnen, ⚙️ Einstellungen: Token, Tabellen-ID und Unsplash-Key eintragen. **Die Keys bleiben nur lokal im Browser, sie werden nie gespeichert oder übertragen.**

## Bedienung

- **➕ Idee anlegen**: Location eintippen, Kategorie wählen, „🔍 Bilder suchen" → Unsplash-Bild antippen → Speichern.
- **Kachel antippen**: Name, Notizen, Kategorie ändern oder Idee löschen.
- Die Bild-URL wird in Baserow gespeichert – das spätere Ansehen der Kacheln verbraucht keine Unsplash-Anfragen (Demo-Limit: 50 Suchanfragen/h, völlig ausreichend).
- Foto-Credits (Fotograf + Unsplash) werden auf den Kacheln angezeigt, gemäß den Unsplash-API-Richtlinien.
