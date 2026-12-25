# Dein erster Talk mit SliDesk

*SliDesk-Serie, Teil 2 von 6. Zurück: [warum SliDesk](01-warum-slidesk.md). Weiter: [ein Talk, viele Sprachen](03-ein-talk-viele-sprachen.md).*

Am Ende dieses Artikels hast du einen Talk, der lokal läuft, mit hervorgehobenem Code, einem Spaltenlayout, einem Theme in deinen Farben und einem PDF zum Verschicken.

## 1. Installieren

Unter macOS oder Linux hast du die Wahl:

```sh
curl -fsSL https://slidesk.link/install.sh | sh
brew install gouz/tools/slidesk
```

Wenn du Bun schon hast, reicht `bunx slidesk`. Für Windows, Debian und Docker hilft die [Installationsanleitung](https://slidesk.github.io/slidesk/tutorials/01-installation/).

## 2. Den Talk anlegen

```sh
slidesk create mein-talk
cd mein-talk
slidesk
```

Öffne `http://localhost:1337`. Der erzeugte Talk enthält schon ein paar Beispielfolien:

```
mein-talk/
├── main.md         # der Einstiegspunkt
├── slides/         # eine Datei pro Abschnitt
├── slidesk.toml    # die Konfiguration
├── plugins/        # Code-Hervorhebung und Formeln
├── templates/      # Layouts
└── themes/
```

Lass den Befehl laufen, ändere eine Datei und speichere: Der Browser aktualisiert sich.

## 3. Schreiben

Fast alles ist gewöhnliches Markdown. Drei Regeln solltest du dir merken:

- `#` legt den Titel des Talks fest, der auf der ersten Folie steht;
- `##` beginnt eine neue Folie;
- Text zwischen `/*` und `*/` ist der Sprecheransicht vorbehalten.

````markdown
## Das Problem

- Builds dauern **12 Minuten**
- Niemand liest die Logs

/*
Den Saal fragen, wer gerade auf seine CI wartet.
*/

## Die Lösung

```js
const cache = new Map();
```
````

Bei einem Bild ist nur der Pfad Pflicht. Danach folgen Alternativtext und Breite:

```markdown
!image(assets/schema.png, Schema der Architektur, 800)
```

## 4. Gestalten

Eine CSS-Klasse fügst du neben dem Titel mit `.[meine-klasse]` hinzu, ein Template mit `.[#name]`. Das Template `split` ist von Anfang an installiert und liefert zwei Spalten:

```markdown
## Vorher / nachher .[#split]

[[left]]

12 Minuten

[[/left]]

[[right]]

90 Sekunden

[[/right]]
```

Lass um die Blockmarken herum jeweils eine Leerzeile.

Um eine Liste Punkt für Punkt einzublenden, installiere ein Plugin:

```sh
slidesk plugin install @gouz/steps
```

```markdown
## Der Plan .[steps]

- Messen
- Cachen
- Noch einmal messen
```

## 5. In deinen Farben

```sh
slidesk design https://deine-firma.com --name marke
slidesk -T marke
```

SliDesk liest die Website und schreibt ein Theme mit ihren Farben, Schriften und ihrem Logo. Sieh es als Ausgangspunkt: Alles steht in `themes/marke/theme.css` und lässt sich dort per CSS anpassen.

## 6. Präsentieren und teilen

Du navigierst mit den Pfeiltasten. `f` schaltet auf Vollbild, `o` zeigt alle Folien, `b` macht den Bildschirm schwarz.

Und wenn jemand fragt: „Kannst du mir die Folien schicken?“

```sh
slidesk export -T marke            # PDF
slidesk export -T marke -t pptx    # PowerPoint, mit Notizen
```

Der Export nutzt einen Chromium-Browser, der schon auf deinem Rechner ist (Chrome, Edge, Brave…).

## Vor der Konferenz

Rechne mit wackeligem WLAN. Das standardmäßig installierte Plugin zur Code-Hervorhebung lädt seine Bibliothek aus dem Web, und ein generiertes Theme macht das womöglich auch mit seinen Schriften. Die Schriften lädt `slidesk design … --local` in das Theme herunter. Probe in jedem Fall einmal mit ausgeschaltetem WLAN und halte ein PDF bereit.

Wie es weitergeht: [denselben Talk in mehreren Sprachen halten](03-ein-talk-viele-sprachen.md), ohne eine einzige Folie zu duplizieren.
