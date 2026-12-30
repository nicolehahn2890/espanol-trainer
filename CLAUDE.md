# Español Trainer C1

Single-File-Web-App zum Üben spanischer Konjugationen (C1): alles lebt in `index.html` (HTML, CSS, JS). Läuft als Home-Bildschirm-App auf dem iPhone via GitHub Pages: https://nicolehahn2890.github.io/espanol-trainer/

## Git-Regeln (WICHTIG)

- **Immer direkt auf `main` arbeiten, committen und pushen.**
- **Niemals neue Branches anlegen** — keine Feature-Branches, keine `claude/*`-Branches, keine Pull Requests, außer es wird ausdrücklich verlangt.

## Architektur

- `index.html` — die komplette App:
  - `VERBS`: ~294 Verben. Regelmäßige haben nur `ar_group` ('ar'/'er'/'ir'), unregelmäßige explizite Formen-Arrays (immer 6 Einträge: yo, tú, él/ella, nosotros, vosotros, ellos/ellas). Explizite Arrays haben Vorrang vor dem Generator — so werden auch Einzelformen regelmäßiger Verben überschrieben (z.B. `leer`, `enviar`).
  - `conjugateRegular()`: Generator für regelmäßige Verben, inkl. Orthografie-Regeln (-car/-gar/-zar vor e/é → qu/gu/c) und Perfecto (haber + Partizip, Vokalstamm → -ído).
  - Statistik/Filter/XP/Lernfortschritt werden in `localStorage` persistiert (`espanolTrainerC1`, Format `v:2`; ältere Stände werden migriert — Zeitformen-Auswahl wird dabei auf den Standard „alle 9" zurückgesetzt).
  - Adaptiver Modus (`state.mode = 'smart'`, Standard): `itemStats` zählt richtig/falsch pro Verb×Zeitform; 40 % der Fragen kommen gezielt aus offenen Schwächen, der Rest gewichtet (Gemeistertes seltener). Dazu XP/Level (250 XP pro Level), Tages-Streak, Konfetti/Toast bei Meilensteinen.
  - Hell/Dunkel: Knopf **◐** oben rechts im Logo-Bereich (`#themeQuick`, schaltet Auto → Hell → Dunkel durch) und zusätzlich die drei Knöpfe **Auto / Hell / Dunkel** im Statistik-Bereich. Das Skript im `<head>` setzt `data-theme` am `<html>` (Auto = `prefers-color-scheme`); die Wahl liegt in `localStorage` unter `espanol_theme`. Die Español Akademie nutzt denselben Schlüssel: Im selben Browser gilt die Wahl für beide Apps; Home-Bildschirm-Apps auf dem iPhone speichern getrennt und werden einzeln eingestellt. Dark-Styles hängen an `[data-theme="dark"]`, nicht an Media Queries. Logo (`.logo-icon` in der Sidebar) ist das Pixel-Regenbogen-Bild `logo-rainbow-tile.png` (gleiche Datei wie das Home-Icon → konsistent).
  - **Design: „Pixel, aber lesbar" (Design-System v2, gemeinsam mit der Español Akademie — Referenz: `css/akademie.css` im Repo `espanol-writing-grammar`).** Der Pixel-Look kommt von der Form: Pastell-Regenbogen-Flächen, tiefes Trauben-„Ink" (`--ink` zeichnet Text UND Outlines), eckige Ecken (radius 0), 3px-Outlines, harte Offset-Schatten (kein Blur), gestufte Motion (`steps()`). **Drei Schriften mit festen Rollen**, alle selbst gehostet in `fonts/` (keine Google-Fonts-Anfrage mehr): `--font-body` **Atkinson Hyperlegible** für alles, was man liest oder tippt (Verben, Formen, Eingaben, Statistik); `--font-display` **Jersey 20** für Überschriften und Knöpfe (nur Gewicht 400); `--font-pixel` **Press Start 2P** nur für Mini-Akzente (Badges, Zahlen, Labels). **Kontrast-Regeln:** Text mindestens 4.5:1. Pastellfarben sind Flächen, nie Textfarbe — für farbigen Text `--rose-ink`, `--ok-ink`, `--err-ink` nehmen; Text auf Pastellflächen ist `--on-accent` (in beiden Modi dunkel, weil `--ink` im Dark Mode hell wird). Hintergrund: Konfetti-Kachel über Pastell-Verlauf plus Candy-Regenbogen-Band (`body::before`). Zeitform-Akzentfarben in CSS (`.badge.tense-*`, `.tense-check[data-tense]`) **und** JS (`TENSE_COLORS`) müssen synchron bleiben.
- `bg-tile.png` — nahtlose 160×160 Pixel-Konfetti-Kachel für den Seitenhintergrund (per `url('bg-tile.png')` in `body`). `bg-tile-dark.png` ist dieselbe Kachel mit kräftigerer Deckkraft für den Dark Mode (dort wäre die helle Kachel kaum sichtbar).
- `fonts/` — die vier Schriftdateien (woff2, SIL Open Font License).
- `logo-rainbow-tile.png` (384×384) — **Pixel-Regenbogen** (6 Pastell-Bänder + weiße Wolken, Trauben-Rahmen + Sparkles auf Pink-Lavendel-Verlauf). Wird als **Sidebar-Logo** genutzt (`.logo-icon`); das Home-Icon `apple-touch-icon.png` ist die rahmenlose Beschnitt-Variante davon. `logo-rainbow.png` (320×320, transparent) ist die rahmenlose Quell-Variante ohne Verlauf. Beide kamen als fertige Assets vom Nutzer (Claude Design).
- `apple-touch-icon.png` — App-Icon = `logo-rainbow-tile.png` **ohne den Trauben-Rahmen** (16px ringsum weggeschnitten, 350×350); nur heller Lavendel-Verlauf + Regenbogen + Sparkles. iOS cached das Icon — zum Aktualisieren App vom Home-Bildschirm löschen und neu hinzufügen.

## Sprachliche Korrektheit

Konjugationsformen müssen exakt stimmen (inkl. Akzente) — das ist eine Lern-App. Bei Änderungen an `VERBS` oder am Generator immer per Node gegenprüfen: Script aus `index.html` extrahieren und alle Verben × Zeitformen durchrechnen (keine `null`s, 6 Formen, Stichproben bekannter Fallen: pagué, busqué, alcancé, leyó, envío, he hablado).

## Testen

Kein Build, keine Dependencies, kein Linter. Funktionstests mit Playwright (`/opt/node22/lib/node_modules/playwright`) gegen `file://…/index.html`: hell/dunkel/mobil (390×844), Antwort-Flow, Persistenz nach Reload. Die Schriften liegen lokal in `fonts/`; es gibt keine externen Anfragen mehr.

- **Smoke-Test:** `node tests/smoke.mjs` — deckt Render, Antwort-Flow, Tabelle, Statistik, Persistenz und Dark Mode ab (Exit ≠ 0 bei Fehler).
- **Web-Sessions:** `.claude/hooks/session-start.sh` (SessionStart-Hook, registriert in `.claude/settings.json`) stellt für Claude Code on the web die vorinstallierte Toolchain (Node 22 + Playwright + Chromium unter `/opt/pw-browsers`) sicher. Da die App abhängigkeitsfrei ist, wird nichts installiert — der Hook garantiert nur die Test-Umgebung.
