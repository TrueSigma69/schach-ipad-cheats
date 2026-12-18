[README.md](https://github.com/user-attachments/files/36554202/README.md)
# Chess Analyzer für iPad (Safari)

Eine einzige Datei: `index.html` enthält die App, die Schachregeln und Stockfish 19 (WASM). Die Analyse läuft lokal auf dem
iPad, es werden keine Daten an Server gesendet. Du brauchst weder Mac noch Xcode.

> Für beendete Partien, eigene Stellungen und Training. Nicht während einer laufenden Wettkampfpartie verwenden
> (das verstößt gegen die Fair-Play-Regeln von Chess.com und Lichess).

## Auf dem iPad einrichten (einmalig, ca. 5 Minuten)

Safari kann die Datei nicht direkt aus „Dateien“ ausführen. Sie muss einmal im Internet liegen. Das geht kostenlos mit GitHub Pages:

1. In Safari auf github.com ein kostenloses Konto anlegen.
2. Oben rechts **+ → New repository**, Name z. B. `chess`, **Public**, **Create repository**.
3. **uploading an existing file** antippen, `index.html` aus „Dateien“ auswählen, **Commit changes**.
4. **Settings → Pages**, unter „Branch“ `main` und `/ (root)` wählen, **Save**.
5. Nach ca. 1 Minute erscheint oben die Adresse `https://DEINNAME.github.io/chess/`. Öffne sie in Safari.
6. **Teilen-Symbol → Zum Home-Bildschirm.** Die App startet danach im Vollbild wie eine normale App.

Alternative: Netlify Drop (app.netlify.com/drop) oder Cloudflare Pages. Beide nehmen die Datei bzw. den Ordner direkt an.
Die Seite braucht eine Internetverbindung zum Laden; die Analyse selbst läuft danach lokal.

## Bedienung

- **Partie laden:** PGN (z. B. aus Chess.com: Partie öffnen → Teilen → PGN kopieren) oder FEN ins Feld einfügen → **Laden**.
- **Durch die Partie gehen:** ⏮ ◀ ▶ ⏭, Antippen eines Zugs in der Liste, oder Pfeiltasten (Tastatur).
- **Eigene Stellung spielen:** Figur antippen, Zielfeld antippen. Wer am Zug ist, steht unter dem Brett.
  Wenn du ab einem früheren Zug anders weiterspielst, wird die alte Fortsetzung ersetzt.
- **Analyse:** Bewertungsbalken, Bewertung (Centipawns oder Matt), Tiefe, besten Zug mit Begründung, zwei Alternativen und
  Pfeile auf dem Brett (grün = bester Zug, blau/orange = Alternativen). Tiefe 8–24 einstellbar.
- **Brett drehen**, **FEN kopieren**, **Grundstellung**.

## Fehlersuche

| Problem | Lösung |
|---|---|
| „Stockfish konnte nicht gestartet werden“ | iPadOS/Safari 16 oder neuer nötig. Seite neu laden. Nicht im privaten Modus mit blockierenden Inhaltsblockern testen. |
| Analyse langsam | Analysetiefe senken (z. B. 12–14). |
| „Aus Zwischenablage“ geht nicht | Safari fragt nach Erlaubnis; alternativ ins Feld lange tippen → Einsetzen. |
| Figuren sehen wie Emojis aus | Seite neu laden; die App erzwingt Text-Darstellung der Schachfiguren. |

## Selbst bauen (optional)

```
npm install
node build.mjs        # erzeugt dist/index.html
node test-dom.mjs     # Integrationstest mit echtem Stockfish (Node 18+)
```

Lizenzen: Stockfish GPLv3 (Quellen: github.com/official-stockfish/Stockfish, github.com/nmrugg/stockfish.js), chess.js BSD-2-Clause.
Da Stockfish unter der GPLv3 steht, steht auch diese App unter der GPLv3, wenn du sie weitergibst.
