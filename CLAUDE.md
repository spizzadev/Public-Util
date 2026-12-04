# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Public-Util** ist die persönliche statische Website (spizza.dev) – Portfolio plus
öffentlich gehostete Utility-Skripte. Kein Build-Prozess, kein Package-Manager –
reines HTML/CSS/JS, deployed via GitHub Pages (`.github/workflows/static.yml`, Push auf `main`).

## Architecture

### Website (index.html / scripts.js / styles.css)

Klassischer Dokumentenfluss: Hero + echte Sektionen (About, Skills, Projects,
Contact, Utilities), Footer. Hintergrund sind **statische** Layered Radial-Gradients
(kein animiertes `filter:blur()`, keine `backdrop-filter`), Sektionen erscheinen per
IntersectionObserver (nur `transform`/`opacity`). Bewusst **nur Google Fonts** als
externe Abhängigkeit; keine Frameworks (kein Bootstrap/AOS/Font Awesome/Prism –
2026-10-30 entfernt). Icons sind als Inline-SVG-Sprite (`<symbol>`-Defs) in `index.html`.

- Deep-Links: Sektionen sind echte Anker `#about`, `#skills`, `#projects`, `#contact`,
  `#utilities`; native Browser-Anchor-Navigation, kein JS-Routing nötig.
- **Lighthouse-Leitplanken (wegen Lag-Beschwerde 2026-10-30):** keine Scroll-Listener
  mit Layout-Reads, keine Dauer-rAF-Loops, keine animierten Blur-/Glass-Flächen.
  Reveal und Scroll-Spy laufen über IntersectionObserver, Nav-Shrink über Sentinel-IO.
- `prefers-reduced-motion`: alle Animationen aus, Inhalte sofort sichtbar.
- `scripts.js` lädt den `ssh`-File vom eigenen Origin in die Utilities-Zeile;
  Copy-Buttons schreiben den vollständigen Inhalt in die Clipboard-API.

### Branding / Icons

`favicon.svg` = „MS“-Monogramm der Marke „Paper & Glut“ (Gradient `#f97316 → #c2410c`,
helle Schrift `#fff1e6`; Grundflächen warmes Nacht-Schwarz `#1c1b18`). SVG ist Master; alle PNG-Derivate (favicon.ico 16–48,
apple-touch-icon 180, icon-192/512 fürs Manifest) werden erzeugt mit:

```
python3 tools/gen-icons.py   # nur Pillow nötig; Geometrie = Polygone wie im SVG
```

Beim Ändern des Logos: zuerst `favicon.svg`, dann Polygone in `tools/gen-icons.py`
nachziehen und PNGs neu generieren; beides committen.

### Hosted Utility Scripts

Plain-Text-Skripte im Repo-Root, direkt unter `spizza.dev/<filename>` abrufbar zum
Pipen in Shells. Jedes Skript ist unabhängig vom Rest des Repos:

| File | Type | Purpose |
|------|------|---------|
| `ssh` | plain text | SSH public key |
| `windows-repair` | PowerShell | Windows-Diagnose (DISM, SFC, chkdsk) mit ntfy-Notifications |
| `clean.bat` | Batch | Löscht Temp-Dateien (User-Temp und `C:\Windows\Temp`) |
| `autoKeyInstallation.bat` | Batch | Windows-Aktivierung per KMS (`slmgr`) |
| `send` | Bash | File-Uploader zu Jirafeau mit Gotify-Push |
| `rotation` | PowerShell | Auto-Rotation aktivieren (HKLM-Reg) |
| `upside-down` | PowerShell | 180°-Display-Toggle (DEVMODE, Admin-Relaunch) |
| `u` | PowerShell | Orientierungs-Toggle via ChangeDisplaySettingsEx (User-Ebene) |
| `launch-rs` | PowerShell | Roblox-Studio-Project-Launcher |
| `brainrot` / `brainrot.vbs` / `ps` | PowerShell/VBS | PRANK-Skripte |

## Notes

- HTTP→HTTPS: GitHub Pages erzwingt HTTPS auf der Custom-Domain nicht zuverlässig;
  der Inline-Redirect in `index.html` bleibt deshalb drin (Pages-Einstellung
  „Enforce HTTPS“ separat prüfen, wenn geändert).
- Deployment: Push auf `main` reicht; Pages-Workflow baut das komplette Repo als Artefakt.

## Hosting (Ist-Stand 2026-12-04)

Die Seite läuft auf **GitHub Pages** unter der Apex-Domain **spizza.dev**
(Repo-Einstellung `cname=spizza.dev`, DNS bei Cloudflare/Terraform: 4×A + 4×AAAA
auf die GitHub-Pages-IPs, `www` als CNAME auf `spizzadev.github.io`, alles DNS-only).
Deployment bleibt `.github/workflows/static.yml` (actions/deploy-pages). Die frühere
Planung „Wegzug von GitHub zu OneDev/selbst gehostet“ ist verworfen.
