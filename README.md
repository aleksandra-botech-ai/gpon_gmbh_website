# GPON Glasfaser GmbH — Website

Statische Single-Page-Website (HTML/CSS, keine Build-Tools).

## Struktur

```
.
├── index.html                  # Die komplette Seite (HTML + CSS inline)
├── assets/
│   ├── favicon.svg             # Browser-Tab-Icon
│   ├── project-drone-web.jpg   # Drohnenfoto (Hero)
│   └── fiber-cable-navy.png    # Glasfaserkabel-Bild (Über uns)
├── vercel.json                 # Vercel-Konfiguration
└── .gitignore
```

## Lokal ansehen

Einfach `index.html` im Browser öffnen — keine Installation nötig.

Optional mit kleinem Server:

```bash
npx serve .
```

## Auf GitHub hochladen

1. Neues Repository auf GitHub anlegen (z. B. `gpon-website`).
2. Diese Dateien hochladen — entweder per Drag & Drop im Browser
   ("Add file" → "Upload files") oder per Git:

```bash
git init
git add .
git commit -m "Initial website"
git branch -M main
git remote add origin https://github.com/<dein-konto>/gpon-website.git
git push -u origin main
```

## Auf Vercel deployen

1. Auf [vercel.com](https://vercel.com) einloggen.
2. "Add New… → Project" → das GitHub-Repository auswählen.
3. Framework Preset: **Other** (es ist eine statische Seite, kein Build nötig).
   - Build Command: leer lassen
   - Output Directory: leer lassen (Root)
4. "Deploy" klicken. Fertig.

Jeder spätere `git push` aktualisiert die Live-Seite automatisch.

## Inhalte ändern

Texte, Telefonnummer und E-Mail stehen direkt in `index.html`.
Bilder liegen im Ordner `assets/` und können dort ausgetauscht werden
(gleiche Dateinamen verwenden, dann muss nichts angepasst werden).

## Noch offen vor dem endgültigen Live-Gang

- **Impressum & Datenschutz**: rechtlich erforderlich (Anbieterkennzeichnung,
  Datenschutzerklärung). Die Footer-Links sind als Platzhalter vorhanden.
