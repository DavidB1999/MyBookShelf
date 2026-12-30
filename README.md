# MyBookShelf

Yeah i know this is public. Not that anyone would care about my top secret books.

Mein Bücherregal als eine Seite auf GitHub Pages: Wunschliste, Regal und gelesene Bücher mit Bewertungen.

## Dateien

- `index.html`: die Seite (Code, ändert sich selten)
- `data/buecher.json`: alle Bücher, Reihen, Infos und Kategorien
- `data/bewertungen.json`: Lesedurchgänge und Bewertungen von D
- `data/bewertungen-L.json`: dasselbe für L (entsteht beim ersten Speichern)

## Bearbeiten

Unten auf der Seite „Anmelden (nur für uns)“ klicken, „Ich bin D“ oder „Ich bin L“ wählen und den GitHub-Token eintragen. Beide können denselben Token nutzen. Danach gibt es „+ Buch“, Bewerten und „Buch bearbeiten“. Änderungen werden im Browser gemerkt und gebündelt ins Repo geschrieben: per Knopf „Hochladen“, nach 5 Minuten ohne neue Änderung, beim Verlassen der Seite oder beim nächsten Öffnen. Ein Hochladen von Hand auf GitHub ist nicht nötig.

Bewertet wird nach Kriterien von 1 bis 10 (Handlung, Spannung, Figuren, Dialoge, Sprache, Welt und Atmosphäre, Humor, Originalität, Tiefgang). „Wichtig“ zählt doppelt, „spielt keine Rolle“ gar nicht. Die Qualität ist der gewichtete Durchschnitt. Bauchgefühl ist eine eigene Note 1 bis 10. Gesamt ist der Mittelwert aus Qualität und Bauchgefühl.

Token anlegen: GitHub → Settings → Developer settings → Fine-grained tokens → Generate new token. Repository access: nur `MyBookShelf`. Permissions: Contents „Read and write“. Der Token liegt nur im Browser, in dem er eingetragen wurde, und lässt sich auf GitHub jederzeit löschen.

## Zwei Personen

Die Bücher gehören uns beiden. Gelesen, Bewertungen und Wünsche hat jede Person für sich. Die eigenen Einträge lassen sich direkt ändern, die der anderen Person erst nach einem bewussten Klick („für L eintragen“, „auch für D festlegen“). Gemeinsam ist der Mittelwert der beiden Gesamtnoten. Wünsche von D stehen wie bisher am Buch (`prio`, 0 = kein Wunsch), Wünsche von L in `buecher.json` unter `wuenscheL`.

Lieblingsautoren: Jede Person markiert im Regal bis zu 3 mit dem Stern (gespeichert unter `lieblinge`). Angemeldet zeigt das Regal nur die eigenen Lieblingsautoren und die eigenen Noten, als Gast die von beiden und die gemeinsame Note.

## Mehrere Bücher per Claude

Im Dialog „+ Buch“ unter „Mehrere Bücher auf einmal“ eine JSON-Liste einfügen, „Prüfen“, dann „Übernehmen“. Text für Claude:

> Erstelle aus diesen Büchern eine JSON-Liste für mein Bücherregal. Ein Objekt pro Buch, nur diese Felder:
> `titel` (deutscher Titel, Pflicht), `autor` (Pflicht bei neuen Büchern), `reihe` (leer lassen bei Einzelband), `band` (Zahl), `imRegal` (true = habe ich, false = Wunsch), `prio` (nur bei Wünschen, gilt für die angemeldete Person: 1 Ganz oben, 2 Gern, 3 Irgendwann, 4 Optional), `kategorien` (Liste aus: Historischer Roman, Krimi, Thriller, Fantasy, Dystopie und Sci-Fi, Familiensaga, Klassiker, Abenteuer, Jugendbuch, Gegenwartsroman), `original` (Originaltitel), `jahr` (Erscheinungsjahr des Originals), `inhalt` (ein Satz Inhalt).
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
