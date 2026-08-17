# Projekt-Details: Wald-Spiel

> Übergabe-Dokument. Beim Start einer neuen Session zuerst lesen.

## Überblick
Ein SVG-basiertes 2D-Arcade-Spiel (Wald-Setting), komplett in einer einzigen
`index.html` umgesetzt (SVG-Grafik + Vanilla-JavaScript, kein Build-Schritt).

- **Einstiegsdatei:** `index.html`
- **Starten:** VS-Code-Erweiterung *Live Server* (Rechtsklick auf `index.html`
  → *Open with Live Server*) oder `index.html` direkt im Browser öffnen.
- **Kein Git** initialisiert.

## Wichtige Dateien
- `index.html` — das komplette Spiel (Grafik + Logik), inzwischen > 2000 Zeilen.
- `index_backup_2026-07-04.html` — alter Backup-Stand.
- `wald-spiel.code-workspace` — VS-Code-Workspace.
- `README.md` — Kurzanleitung.
- `Bilder Wald-Game/lilanes Feuer.png` — Referenzbild (aktuell **nicht** in
  Verwendung, zugehöriger Code entfernt).
- `project_details.md` — dieses Übergabe-Dokument.

## Aktueller Stand

### Karte & Welt
- `WORLD = { w: 3200, h: 2400 }`, `BORDER = 80` (Bergmauer rundum).
- Dekorative **Bergmauer** an allen 4 Kartenrändern mit zufälligen Steinspitzen
  + Schneekappen (`drawMountainWall`, ca. Zeile 381). Blockiert den Spieler via
  `resolve()`-Clamp (`BORDER+rad`).
- Spawn-Bereiche pro Struktur BORDER-aware und mit Dorf-Puffer
  (`inVillageArea(x,y,pad)` — größere Strukturen bekommen größeren Padding-Wert,
  z.B. Wohnwagen 90, Garten 100, Statue/Rotbaum/Beere 55, Stumpf 40).

### Spieler / HUD
- `player.hp`, `player.maxHp` beide dynamisch im HUD (Element `#maxHp`).
- Vier Waffen-Slots (1..4) im HUD unten-rechts, Wechsel mit Ziffern 1-4.
  `slotContents = ["sword", null, null, null]`, `equippedSlot`, `hasWeapon()`.
- Tages-HUD oben-rechts (`#dayHud`) zeigt „📅 Tag N" (erscheint mit der Uhr).
- Start-Ressourcen: `money: 50`, `arrows: 0`, kein Bogen.

### Waffen
- **Schwert** in Slot 1 (default). Klick = Slash (25 DMG), Doppelklick = Stich
  (40 DMG).
- **Bogen** (Slot 2) NICHT vorhanden zu Spielbeginn — nur über Kristall-Quest.
  - Halten zum Zielen (`bowCharge`), Loslassen schießt Pfeil.
  - Bogen-Visual mit sich spannender Sehne (`bowVisual`, `bowString`,
    `nockedArrow`, `bowFlash`), Sichtbarkeit über `visibility`-Attribut.
  - Schaden-Tiers: **< 0.5s** = kein Schuss, **0.5s = 10**, **1s = 20**,
    **1.5s = 30**, **2s+ = 50 DMG** (Cap).
  - Phasen-Feedback: aufsteigender Ton (Web Audio, A4→D5→F#5→B5) + gelber
    Puls-Ring (orange bei Max-Phase), Ring wird beim Schuss explizit versteckt.
  - Pfeil-Grafik `shootArrow` — brauner Schaft mit Highlight, breite Metall­spitze,
    rote Fletching. Reichweite ~465 px (`life:0.75`, `spd:620`).
  - Pfeile werden im HUD Slot 2 als gelbe Badge gezählt (`arrowCountEl`).
- **Bogen-Munition**: Shop-Item „5 Pfeile / 5 E" (`#buyArrowsBtn`).

### Erz-Drops (redTree, statue)
- Zentraler Helfer `makeOreDrop(g, offX, offY, s)` (ca. Zeile 349).
- Verteilung: **30% Pfeile-Bundle (+5 Pfeile)**, **10% Gold (+10 E)**, **60% Silber (+5 E)**.

### Strukturen
- **Dorf** mit Shop, Quests-Haus, drittem Haus; Bergmauer, Tore, Schild.
- **Rote Bäume / Statue / Beerenbusch** (Loop 14 Versuche): 50 % roter Baum,
  30 % Statue (`statue()` mit 2 Erz-Kreisen L/R + Steinkriegers-Silhouette,
  Moos), 20 % Beerenbusch (+35 HP heilen).
- **Wohnwagen** (`caravan`) mit Kristall-Tierchen (3 Stk., mittleres größer,
  Interaktion), nachts gehen sie rein, Wohnwagen-Fenster leuchten.
- **Garten(en)** (`garden`) — **2-3 pro Karte**, Halbkreis aus **10 kleinen
  grünen Bäumen** mit **individuellen HSL-Grüntönen** (`randomGreen()` in
  `garden()`), Stein hinter Truhe. Truhe öffnet sich beim 5-fachen E-Druck
  progressiv (`-20° pro Klick`, dann `display:none`), Keks erscheint bei
  vollständiger Öffnung.
- **Keks in Slot 4** — Klick isst = **+20 HP**, Slot wird leer.

### Shop (im Dorf, weißes linkes Haus)
- 3 Angebote nebeneinander: Simpler Helm (35 E, +10 max HP), Waldkristallhelm
  (50 E, Talk-Fähigkeit), 5 Pfeile (5 E).
- Helm-Buttons dynamisch: „Kaufen" → „Ablegen"/„Anlegen" (Besitz vs. Getragen
  getrennt: `ownsHelm` / `hasHelm`, gleiche Trennung für Wald-Helm).

### Waldkristallhelme
- **Waldkristallhelm 1** (Shop, 50 E) — Talk mit Waldtierchen.
- **Waldkristallhelm 2** (nur Quest-Belohnung) — Talk **UND** +15 max HP.
- Max. ein Helm gleichzeitig getragen. Beim Tod fällt der aktuell getragene
  Helm zu Boden (aufsammelbar).

### Kristall-Quests (Waldtierchen)
- Interaktion mit E beim größten Tierchen nur mit Wald-Helm 1 oder 2
  (`canTalkToCrystal()`).
- **Wahl-Dialog** `#crystalOfferUI` mit Buttons für **beide** Quests:
  - **🏹 Bogen-Quest** — 5 Zantlinge + 5 Zombies + 5 Tintengeister → Bogen.
  - **💎 Helm-Quest** — 20 Zombies → Waldkristallhelm 2.
- Buttons wechseln Beschriftung mit Status: **Annehmen** / **Pausieren** /
  **Fortsetzen** (via `questAction()`).
- **Nur eine Quest aktiv gleichzeitig**: Annehmen/Fortsetzen einer Quest
  pausiert die andere automatisch.
- Belohnungen werden beim nächsten Talk ausgezahlt (`awardBow()` /
  `awardWaldHelm2()`).

### Sound
- Web Audio API (`playBeep(freq, dur, vol, type)`), Kontext wird beim ersten
  Klick/Keydown freigeschaltet (`unlockAudio` mit `{once:true}`).
- Verwendet aktuell nur für Bogen-Phasen und Heilklang gab es nicht mehr
  (mangels Heiler).

## Offene Punkte / Nächste Schritte
- [x] Git-Versionskontrolle einrichten — **erledigt 2026-07-19**. Repo:
  https://github.com/lesyayu/victors_wald_spiel , live via GitHub Pages:
  https://lesyayu.github.io/victors_wald_spiel/ (Commit-E-Mail = noreply,
  echte Adresse geschützt).
- [ ] **Touch-Steuerung für iPad/Android-Browser** (Voraussetzung für alle
  mobilen Geräte). Aktuell ist die Steuerung reine Tastatur+Maus → auf
  Tablets/Handys **nicht spielbar**. Zu bauen (alles in derselben `index.html`,
  keine eigene Version nötig):
  - Virtueller Joystick unten links → schreibt in dasselbe `keys{}`-Objekt
    (`up/down/left/right`, `index.html:4707`).
  - On-Screen-Buttons unten rechts: Angriff, Interagieren (E), Slots 1–4.
  - Zielen per Finger → Touch-Position in `lastMouse` statt Maus (`index.html:4771`).
  - Angriff/Bogen: Touch-Events zusätzlich zu `mousedown/mouseup`
    (`index.html:4786`, `:4843`).
- [ ] **Android-App (optional, später).** Nicht schwer — Webseite mit
  Capacitor/Cordova oder als PWA/TWA verpacken. Spielcode bleibt unverändert.
  Setzt die Touch-Steuerung oben voraus. Android-Browser läuft schon, sobald
  Touch-Steuerung da ist (dann keine separate App nötig).
- [ ] Ggf. weitere Sounds (Treffer, Kauf, Erz-Pickup, Tag/Nacht).
- [ ] Weitere Waffen für Slot 3/4 (der Cookie-Slot ist single-use).
- [ ] Ggf. mehr Ambient-Objekte auf der größeren Karte.

## Session-Historie

### 2026-07-07
Riesen-Session mit vielen Features. Grobe Chronologie:

**Karte & Grenze**
- WORLD von 2400×1800 → **3200×2400** (+78 % Fläche), `BORDER = 80`.
- Dekorative **Bergmauer** an allen 4 Rändern (dunkelgrauer Sockel +
  Steinspitzen + Schneekappen), Spieler-Clamp BORDER-aware.
- Alle Spawn-Bereiche BORDER-aware angepasst; `inVillageArea(x, y, pad)` mit
  optionalem Puffer, größere Strukturen bekommen individuellen Pad-Wert.
- Baumzahl 80 → 130, Rotbaum/Statue-Loop 8 → 14.

**Bogen**
- `player.arrows` neu; Munition-Badge (`.wcount`) an Slot 2.
- Loot-Refaktor `makeOreDrop` mit Pfeile-Bundle als möglicher Drop.
  Endgültige Verteilung: **60 % Silber, 30 % Pfeile, 10 % Gold**.
- Bogen im Shop kaufbar (5 Pfeile / 5 E).
- Charge-Mechanik: Mousedown lädt, Mouseup schießt (window-level Handler).
- Bogen-Grafik am Spieler (`bowVisual`), Sehne wölbt sich beim Aufziehen,
  Pfeil-Nock wandert zurück.
- Schaden-Kurven mehrfach angepasst; **finaler Stand**: 0.5s=10, 1s=20,
  1.5s=30, 2s+=50 (Cap), <0.5s kein Schuss.
- Reichweite auf `life:0.75` limitiert (~465 px).
- Phasen-Feedback: Ton (Web Audio, aufsteigende Tonleiter) + wachsender
  Ring-Puls; Fix: Ring wird beim Schuss explizit ausgeblendet.
- **Bug-Fix**: Spieler-Pfeile wurden von `clearEnemies()` am Tag mit
  entfernt — jetzt filtert die Funktion `isArrow`-Projektile aus.
- Auto-Bogen zu Spielstart wieder **entfernt** — Bogen kommt nur über Quest.

**Kristall-Quests**
- Zweite Quest hinzugefügt: **Waldkristallhelm 2 Quest** (20 Zombies →
  Helm 2 mit +15 HP, kann auch reden).
- Wahl-Dialog `#crystalOfferUI` erlaubt Auswahl statt sequenziellem Flow.
- **Pause/Fortsetzen** für Quests; nur eine aktiv gleichzeitig, andere wird
  automatisch pausiert.
- Wald-Helm 2 Visual am Spieler (5 Zacken + goldenes Band), plus Drop-Icon.
- Talk-Bedingung: `hasWaldHelm || hasWaldHelm2`.

**Garten (neue Struktur)**
- `garden(x, y)`: Halbkreis aus 10 kleinen grünen Bäumen (Öffnung Süden),
  Truhe in der Mitte, Stein dahinter.
- Truhe wird durch 5-fachen E-Druck geöffnet, **Deckel dreht sich pro
  Klick um -20°**, Keks erst bei vollständiger Öffnung sichtbar.
- Keks → Slot 4, Klick isst = +20 HP.
- Baumkreis-Bäume bekommen **individuelle HSL-Grüntöne** via
  `randomGreen()` in `garden()`.
- **2-3 Gärten** pro Karte (Zufall), mit Mindestabstand 260 px zueinander.

**Sonstiges**
- `tree()` akzeptiert nun optionalen `forceColor`.
- `updateHealth()` schreibt Max-HP in `#maxHp` — jetzt korrekt „110/110"
  mit Helm etc.
- Startgeld auf **50 E** gesetzt (`player.money = 50`).
- Beeren-Heilung von +10 auf **+35 HP** erhöht.
- Spawn-Verteilung Rot/Statue/Beere: 50 %/30 %/20 %.
- Neue Statue mit 2 Erz-Kreisen L/R.

**Verworfene Änderungen**
- **Lilanes Feuer** (NPC-Heiler, sollte PNG-Sprite aus
  `Bilder Wald-Game/lilanes Feuer.png` sein) — komplett wieder **entfernt**
  auf User-Wunsch. Keine Reste im Code.

### 2026-07-05
- Gold-Erz-Feature an roten Bäumen hinzugefügt: 10 % Chance auf Gold-Erz
  (+10 E) statt Silber-Erz (+5 E). (Diese Werte gelten heute nicht mehr —
  Ore-Drop wurde in dieser Session in einem zentralen Helfer refaktoriert
  mit 60/30/10 Silber/Pfeile/Gold.)
- VS-Code-Setup erstellt: `wald-spiel.code-workspace`, `README.md`.
- User-Skill `/session-end` angelegt und dieses Übergabe-Dokument erstellt.
