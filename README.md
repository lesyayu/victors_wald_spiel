# Wald-Spiel

Ein SVG-basiertes 2D-Arcade-Spiel (Wald-Setting) in einer einzigen `index.html`.

## Starten

Am einfachsten mit der VS-Code-Erweiterung **Live Server**:

1. Workspace `wald-spiel.code-workspace` in VS Code öffnen.
2. Empfohlene Erweiterung *Live Server* installieren (wird oben rechts vorgeschlagen).
3. Rechtsklick auf `index.html` → **Open with Live Server**.

Alternativ `index.html` direkt im Browser öffnen.

## Dateien

- `index.html` — das komplette Spiel (SVG-Grafik + JavaScript-Logik).
- `index_backup_2026-07-04.html` — Backup-Stand.

## Spielmechanik (Auszug)

- **Rote Bäume** haben ein anklickbares Erz im Wurzelkreis.
  - 90 % **Silber-Erz** → +5 E
  - 10 % **Gold-Erz** → +10 E
