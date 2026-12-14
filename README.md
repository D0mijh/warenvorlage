[README.md](https://github.com/user-attachments/files/36318972/README.md)
# Warenhaus Magnus – Die Warenvorlage

Ein kleines Lernspiel im Pixel-Stil für den Unterricht im Fach **Kundenorientiertes Verkaufen (KOV)**, Einzelhandel, 10. Klasse (Lernfeld 2).

Die Schülerinnen und Schüler steuern eine Auszubildende bzw. einen Auszubildenden durch die Taschenabteilung des Warenhauses Magnus. An 8 Stationen lernen sie die **Grundsätze der Warenvorlage** kennen und füllen dabei ihren Notizzettel aus. Am Ende sprechen sie den Kunden Herrn Yilmaz an und bereiten sich auf das Verkaufsgespräch vor.

## Die 8 Stationen

| Nr. | Grundsatz | Station im Spiel |
|---|---|---|
| 1 | Zeitpunkt | Wanduhr |
| 2 | Welcher Artikel? | Taschenregal |
| 3 | Menge | Verkaufstisch |
| 4 | Preisklasse | Preisständer |
| 5 | Zustand und Umgang mit der Ware | Warenkiste |
| 6 | Einbeziehen der Sinne des Kunden | Spiegel |
| 7 | Ergänzungsprodukte | Pflegeregal |
| 8 | Serviceleistungen | Kasse |

## Bedienung

- **Handy / Tablet:** Steuerkreuz unten links (bzw. links im Querformat), Knopf **Ansehen** unten rechts
- **PC:** Pfeiltasten oder WASD, Enter/Leertaste zum Ansehen
- **📝 Notizen** oben rechts zeigt alle bereits gesammelten Grundsätze
- Der Fortschritt wird im Browser gespeichert. Über **Nochmal spielen** am Ende wird er zurückgesetzt.

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Aufbau und Gestaltung der Seite |
| `game.js` | Spiellogik, Texte der Stationen und eingebettete Bilder |
| `README.md` | diese Beschreibung |

Das Spiel braucht keine Internetverbindung, keine Installation und keine Anmeldung.

## Veröffentlichen mit GitHub Pages

1. Auf [github.com](https://github.com) ein neues Repository anlegen, z. B. `warenvorlage`, Sichtbarkeit **Public**.
2. **Add file → Upload files** wählen und `index.html`, `game.js` und `README.md` hochladen. Auf **Commit changes** klicken.
3. Im Repository **Settings → Pages** öffnen.
4. Bei **Source** „Deploy from a branch“ wählen, Branch **main** und Ordner **/(root)** einstellen, dann **Save**.
5. Nach 1–2 Minuten erscheint oben der Link, z. B. `https://BENUTZERNAME.github.io/warenvorlage/`.

## QR-Code erstellen

Den Link aus Schritt 5 in einen QR-Code-Generator eingeben (z. B. den in Chrome eingebauten: Seite öffnen → Teilen → QR-Code erstellen). Den QR-Code auf eine Folie oder das Arbeitsblatt setzen.

## Texte anpassen

Alle Inhalte stehen am Anfang von `game.js`:

- `KUNDE` – Name und Wünsche von Herrn Yilmaz
- `GRUNDSAETZE` – No-Go, Regel, Begründung, Beispiele und Bilder je Station

Nach dem Ändern die Datei auf GitHub erneut hochladen. Die Seite aktualisiert sich nach kurzer Zeit.

## Hinweise

- Die Produktbilder wurden mit KI (Canva) erzeugt und zeigen keine echten Marken.
- Die Kaufmotive richten sich nach der Unterrichtsstunde „Kaufmotive“ (Kopf/Herz).
