# MyBookShelf

Yeah i know this is public. Not that anyone would care about my top secret books.

Mein Bücherregal als eine Seite auf GitHub Pages: Wunschliste, Regal und gelesene Bücher mit Bewertungen.

## Dateien

- `index.html`: die Seite (Code, ändert sich selten)
- `data/buecher.json`: alle Bücher, Reihen, Infos und Kategorien
- `data/bewertungen.json`: Lesedurchgänge und Bewertungen

## Bearbeiten

Unten auf der Seite „Anmelden (nur für mich)“ klicken und den GitHub-Token eintragen. Danach gibt es „+ Buch“, Bewerten und „Buch bearbeiten“. Jede Änderung wird sofort als Commit ins Repo geschrieben, ein Hochladen von Hand ist nicht nötig.

Token anlegen: GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token. Repository access: nur `MyBookShelf`. Permissions: Contents „Read and write“. Der Token liegt nur im Browser, in dem er eingetragen wurde, und lässt sich auf GitHub jederzeit löschen.

## Mehrere Bücher per Claude

Im Dialog „+ Buch“ unter „Mehrere Bücher auf einmal“ eine JSON-Liste einfügen, „Prüfen“, dann „Übernehmen“. Text für Claude:

> Erstelle aus diesen Büchern eine JSON-Liste für mein Bücherregal. Ein Objekt pro Buch, nur diese Felder:
> `titel` (deutscher Titel, Pflicht), `autor` (Pflicht bei neuen Büchern), `reihe` (leer lassen bei Einzelband), `band` (Zahl), `imRegal` (true = habe ich, false = Wunsch), `prio` (nur bei Wünschen: 1 Ganz oben, 2 Gern, 3 Irgendwann, 4 Optional), `kategorien` (Liste aus: Historischer Roman, Krimi, Thriller, Fantasy, Dystopie und Sci-Fi, Familiensaga, Klassiker, Abenteuer, Jugendbuch, Gegenwartsroman), `original` (Originaltitel), `jahr` (Erscheinungsjahr des Originals), `inhalt` (ein Satz Inhalt).
> Sachbücher bekommen zusätzlich `bereich`: `sach-fussball`, `sach-gesellschaft`, `sach-wissenschaft` oder `sach-kochen`.
> Gib nur das JSON aus.

Beispiel:

```json
[
  {"titel": "Die Erbin", "imRegal": true},
  {"titel": "Der Medicus", "autor": "Noah Gordon", "reihe": "Medicus-Trilogie", "band": 1, "imRegal": false, "prio": 2, "kategorien": ["Historischer Roman"], "original": "The Physician", "jahr": 1986, "inhalt": "Ein englischer Junge wird im 11. Jahrhundert Arzt in Persien."}
]
```

Gibt es ein Buch mit dem Titel schon, werden nur die angegebenen Felder geändert (im Beispiel: „Die Erbin“ steht jetzt im Regal). `"loeschen": true` entfernt ein Buch. Neue Autoren ohne Reihe landen unter „Weitere Bücher im Regal“.

Größere Umbauten (z. B. Reihenbeschreibungen, Ideenlisten) direkt in `data/buecher.json` ändern.
