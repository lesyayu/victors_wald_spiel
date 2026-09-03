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

## Aktueller Stand (Stand 2026-09-01, kurz gefasst)

**Wichtig für neue Session** (bevor irgendwas an Gegnern angefasst wird):
- **Gegner-Spawn-Code** in `index.html:13586` ist EXAKT der Post-Skinwalker-
  Stand: `spawnTimer = rand(1.4, 2.8)`, `enemies.length<10`, Skinwalker-Rudel
  1–3, Verteilungen wie in Session-Historie 2026-09-01 dokumentiert. **Nicht
  ohne konkrete User-Anweisung ändern** — mehrere Änderungsversuche wurden
  vom User zurückgerollt.
- **Kein Revolver** mehr im Code (siehe verworfene Änderungen unten).

---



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

### 2026-09-01
Sehr lange Session mit vielen Struktur- und Balance-Änderungen. Zusammenfassung
in Bereichen — nur die **aktiv im Code verbliebenen** Sachen, entfernte
Zwischenversuche unten in „Verworfen".

**Karte / Welt-Strukturen**
- **Verlassener Bauernhof** als neue Area-2-Truhen-Struktur:
  Funktion `verlassenerBauernhof(x, y)` (`index.html:~3256`). Bild
  `Fertige Bilder/Verlassener_Bauernhof_nobg.png` (878×402, weißer Hintergrund
  entfernt via globalem PowerShell-Skript). Enthält Scheune (goldene Truhe
  davor mit `baseY = py(395)+1` → rendert vor der Scheune), Acker mit 8
  Karotten/Zwiebeln (50/50), Zaun (Hitbox-Wand) und kleine Ellipse mit
  zufälligem `makeOreDrop`-Item.
- **Insel-See** (`pushIslandLake` in `index.html:~1399`) — See mit Insel in
  der Mitte und Holzbrücke vom Nordufer, goldene Truhe auf der Insel.
  `customWaterSolids`-Ring lässt die Insel + den Brücken-Korridor frei
  (`r=35` alle Kreise = 70 Durchmesser).
- **Area-2-Chest-Verteilung**: 10–12 Truhen-Strukturen pro Welt (zufällig
  50/50 zwischen Zantling-Lager und Insel-See; Bauernhof kam später als 3.
  Typ mit Drittel-Wahrscheinlichkeit — verifizieren dass diese Split-Variable
  noch stimmt: `a2IslandTarget`, `a2ZantlingTarget`, `a2BauernhofTarget` in
  `index.html:~1440`).
- **Manticor-Steinstatue** als neue Area-2-Item-Struktur:
  `manticorStructure(x, y, s)` (`index.html:~2293`). Grauer Stein-Manticor
  mit Löwenkörper, Skorpion-Schwanz, menschlichem Gesicht, kein Schatten,
  Moosflecken. 2 Loot-Kreise wie Steinstatue. Auch in SHOWCASE-Item-Reihe
  als `chestAt(14)` bzw. `chestAt(7)`.
- **Wohnwagen-Spawn** mit **dreistufigem Fallback**
  (`index.html:5064`-Bereich) — muss immer greifen, notfalls fest bei
  `(AREA1_MAX_X/2, WORLD.h*0.25)`.

**Gegner-Spawn (WICHTIG — zurück auf den Skinwalker-Stand!)**
- Aktueller Code in `index.html:13586`. **Cap 10** gleichzeitig lebend,
  `spawnTimer = rand(1.4, 2.8)` s, kein Nacht-Ziel-Cap.
- **Verteilung** (unverändert seit Skinwalker):
  - Friedhof: 50 % Untote · 15 % Stahlbetrachter · 17 % Zantling · 12 %
    Zombie · 6 % Tintengeist.
  - **Area 2**: 15 % Skinwalker (Rudel 1–3) · 15 % Zantling · 20 %
    Zantling Lv.2 · 20 % Tintengeist · 30 % Zombie.
  - Area 1 (kein Friedhof): 49 % Zantling · 34 % Zombie · 17 %
    Tintengeist (Nacht 1: Tintengeist → Zombie).
- **Nicht mehr anfassen ohne konkrete User-Anweisung.** Mehrere Zwischen-
  Versuche mit `nightSpawnTarget` / `wasNight` / Cap-Bump haben den Spawn
  kaputt gemacht — auf User-Feedback wieder auf diesen Stand zurückgesetzt.

**Karten-Marker**
- **Wohnung** wird jetzt schon angezeigt, sobald der Spieler die zugehörige
  Karten-Zelle entdeckt hat (nicht nur bei `visitedWohnung/knowsWohnung/
  wohnungUnlocked`). Siehe `index.html:~11601`.
- **Todesstellen-Marker**: `deathMark = { x, y, time }` wird in `die()`
  gesetzt, 4 min (`DEATH_MARK_DURATION = 240`) lang auf der Karte als roter
  Totenkopf gezeichnet (`index.html:~6833`, `renderMapUI` `~11619`).

**UI**
- **Inventar-Fenster** (schwarze Truhe → E) scrollbar bei vielen Items
  (`#inventoryUI .ibox { max-height:82vh; }`, innerer `.iscroll` mit
  Custom-Scrollbar, `index.html:154`+).

**Weltinit**
- **Ausleitungen des Bauernhofs** — Hitboxen für Scheune und Zaun mit
  Grünem-Auge-Tool feinjustiert (aktueller Stand: Scheune 30 niedriger + 17
  dünner mit zusätzlichem `-5 x, -15 y`; Zaun `+15 x, w -= 10`).

**Regen**
- Intervall auf **3–6 Tage** angepasst (vorher 3–8), `index.html:~13120`.

**Verworfene / zurückgerollte Änderungen (nicht mehr im Code)**
- **Revolver-Waffe** — komplett wieder entfernt. Auf User-Anweisung
  („Mache den Code so wie vor der einführung der Revolver"). Weder Player-
  State, noch Slot-Icon, noch Shop-Angebot, noch HUD, noch R-Taste, noch
  golden-chest 50/50 — alles zurück. Search-Verifikation: `grep -i
  "revolver"` in `index.html` = 0 Treffer.
- Diverse Spawn-Zahl-Experimente (30–40 hard-cap pro Nacht, 50–70 pro
  Nacht, `wasNight`-Reset, dayIdx-abhängige Caps). **Alle rausgenommen** —
  Spawn-Code steht wie oben beschrieben.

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
