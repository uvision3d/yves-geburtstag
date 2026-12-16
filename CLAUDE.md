# Hinweise für Claude Code

Projekt: Geburtstags-Webapp für Yves (40, geb. 16.12.1986). Alles steckt in `index.html` (HTML, CSS, ein `<script>`-Block in `{ … }`). Siehe README.md für die Funktionen. Schwesterprojekte: uvision3d/bjoern-geburtstag, uvision3d/gent-geburtstag.

## Arbeitsweise des Nutzers

- Auf Deutsch antworten, kurz und direkt.
- Wenn etwas entfernt oder gelöscht werden soll: wirklich aus dem Code löschen, nicht nur ausblenden.
- Vor jedem Push testen: Handy (360–420 px) und Desktop, keine Konsolenfehler, kein seitliches Scrollen, keine unschönen Zeilenumbrüche.
- Neue Ideen erst vorschlagen, nicht ungefragt einbauen.

## Vorgaben

- Name auf der Seite: **Yves** (das Repo hieß früher rico-geburtstag).
- Chefetage-Look: Dunkelblau und Gold. **Kein Pastell**, nicht der Renn-Look von Gent.
- Kein Firmenname und kein Logo, nur „Niederlassungsleiter in der Logistik“ (Seite ist öffentlich).
- Yves: Niederlassungsleiter, geht frühmorgens zum Sport (Wecker 04:00), große Disziplin, Löwenherz. Wird bald Papa (im Einleitungstext und in Rundmail-Sprüchen erwähnt).
- Spiel „Vom Lager in die Chefetage“ – bewusst **ohne** „Team einsammeln“. Hindernisse sind Büro-Gegner, keine Mitarbeiter.
- Ständchen nur über Startbildschirm/Knopf; nach dem Auspusten Jubel (ohne Rausch-Schicht), kein zweites Ständchen.
- Auspusten: Knopf 3 s, Mikrofon 1 s.

## Technik

- Torte: SVG + Canvas `#candles` (400×370), 40 Kerzen. Glasur-Tropfen sind feste Pfade (einmal per Skript erzeugt).
- Spiel: Canvas `#game`, logische Breite 360, Höhe folgt dem Seitenverhältnis; Welt-y wächst nach unten, Ziel bei `GOAL = 6 × FLOOR`. Pausiert außerhalb des Sichtfelds.
- Playfair Display hat Mediävalziffern: für Zahlen `font-variant-numeric: lining-nums` setzen.
- `localStorage` nur in try/catch (Rekord `yvesBest`).
