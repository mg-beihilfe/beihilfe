# Beihilfe & Krankenkasse – App

Installierbare Web-App (PWA) zum Überwachen von Arztrechnungen, Beihilfe- und PKV-Erstattungen.
Rechnungsfotos werden direkt auf dem Gerät per Texterkennung (Tesseract.js) ausgelesen und die Felder vorausgefüllt.
Die Daten liegen ausschließlich in der eigenen Dropbox (App-Ordner `Apps/<App-Name>/Beihilfe-Krankenkasse`):

- `daten.json` – alle Rechnungen und Einstellungen
- `Belege/` – Fotos und PDFs der Rechnungen und Bescheide
- `Backups/` – tägliche Sicherung von `daten.json`

Dieses Repository enthält nur den Programmcode, keine Daten.

## Einrichtung (einmalig)

1. **GitHub Pages:** Repository → Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
   Die App ist danach unter `https://<benutzername>.github.io/<repository>/` erreichbar.
2. **Dropbox-App anlegen:** https://www.dropbox.com/developers/apps/create
   - Scoped access → **App folder** → Name z. B. `MG-Beihilfe-App`
   - Permissions: `files.metadata.read`, `files.content.read`, `files.content.write` → Submit
   - Settings → OAuth 2 → Redirect URIs: die GitHub-Pages-Adresse von oben (mit `/` am Ende) → Add
3. App öffnen → Einstellungen → **App key** einfügen → **Mit Dropbox verbinden**.
4. Installieren: Android/Chrome → Menü ⋮ → *App installieren* bzw. *Zum Startbildschirm hinzufügen*.
   PC/Edge oder Chrome → Symbol „App installieren“ in der Adressleiste.
