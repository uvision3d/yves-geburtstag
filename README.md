# Yves wird 40 – Geburtstags-Webapp

Eine einzelne, eigenständige Webseite (`index.html`) zu Yves’ 40. Geburtstag (geboren am Dienstag, 16.12.1986). Kein Build-Schritt, keine Abhängigkeiten außer Google Fonts (Playfair Display, Manrope). Gleicher Aufbau wie [bjoern-geburtstag](https://github.com/uvision3d/bjoern-geburtstag) und [gent-geburtstag](https://github.com/uvision3d/gent-geburtstag), aber im Chefetage-Look.

## Starten

Einfach `index.html` im Browser öffnen. Für Neigungssensoren und Mikrofon am Handy muss die Seite über `https://` laufen, z. B. per GitHub Pages (Settings → Pages → Branch `main`, Ordner `/`).

## Funktionen

- **Startbildschirm** im Wecker-Stil („04:00“) mit Knopf „Snooze ist keine Option 💪“: Das eine Tippen gibt am Handy den Ton frei, das Ständchen startet sofort.
- **High-Protein-Torte (zero carb) mit 40 Kerzen**: Schoko-Etage mit weißer Glasur, Vanille-Etage mit Schoko-Glasur, Sahnetupfer, Beeren, Goldperlen, goldener Tortenständer und Nährwert-Etikett. Auspusten: Knopf 3 Sekunden halten oder nach „Mikrofon einschalten“ 1 Sekunde echt pusten. Zu früh losgelassen: Trickkerzen. Danach Jubel und Konfetti.
- **Neigung**: Flammen zeigen nach oben (`deviceorientation`) und wackeln beim Schütteln (`devicemotion`).
- **Ständchen**: „Happy Birthday“ (gemeinfreie Melodie) per Web Audio mit deutschem Mitsingtext („lieber Yves“).
- **Sticker** mit Yves als Karikatur (`yves-karikatur.webp`, von Gemini erzeugt, freigestellt), Kopf ragt über den Kreis.
- **Kennzahlen** (live): Tage, 4-Uhr-Trainings und Protein-Shakes (geschätzt), Löwenherz-Schläge.
- **Countdown zum nächsten Training** um 04:00 (live) mit Trainings und Shakes bis zum 50.
- **Mini-Game „Vom Lager in die Chefetage“** (Canvas, Hochspringen): von Palette zu Palette über Lager, Schichtleitung, Niederlassungsleitung, Regionalleitung, Geschäftsführung und Vorstand bis ins CEO-Büro. Steuerung: linke/rechte Hälfte gedrückt halten oder ←/→ (A/D). Förderbänder bewegen sich, Kartons geben nach. Gegner: „Allen antworten“-Mail, 7:30-Meeting, Excel-Monster, der Montag – von oben draufspringen erledigt sie. Protein-Shake = 6 s Buff-Modus (größer, höher springen, Gegner wegbuffen), Löwenherz = Extra-Leben. Rekord in `localStorage`.
- **1986-Zeitleiste** und **Rundmail-Glückwünsche** (35 Sprüche, einige zum baldigen Papa-Werden) mit Kopieren-Knopf.

## Gestaltung

Chefetage-Look, kein Pastell: Dunkelblau `#0b1426`/`#0f1b33`/`#16243f` (wie sein Hemd) mit Nadelstreifen, Gold `#d4af37`/`#f0d27a`, Creme `#f4f1ea`. Überschriften Playfair Display, Text Manrope. Geprüft auf 360, 420 und 1440 px.
