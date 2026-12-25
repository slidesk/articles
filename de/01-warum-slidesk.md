# SliDesk: Folien in Markdown schreiben, ohne Frontend-Projekt

*SliDesk-Serie, Teil 1 von 6. Weiter: [dein erster Talk](02-erster-talk.md).*

Du hältst einen Talk in Berlin auf Deutsch und wirst dann eingeladen, ihn in Madrid auf Englisch zu wiederholen. Du duplizierst das Deck. Drei Wochen später korrigierst du einen Screenshot in der einen Version, vergisst die andere und merkst es erst auf der Bühne.

SliDesk erspart dir solche Situationen. Es ist ein Open-Source-Werkzeug, das einen Ordner mit Markdown-Dateien in eine Webpräsentation verwandelt. Es besteht aus einer einzigen Binärdatei: kein `node_modules`, keine Frontend-Anwendung, die du pflegen musst.

## So sieht das aus

```markdown
# Mein Talk

## Hallo

Jedes `##` beginnt eine Folie.

/*
Diese Notizen erscheinen nur in der Sprecheransicht.
*/

!include(slides)
```

```sh
slidesk mein-talk
```

Die Präsentation läuft unter `http://localhost:1337` und lädt bei jedem Speichern neu.

## Was SliDesk dir bringt

**Eine Quelle für mehrere Sprachen.** Die Folien enthalten Variablen, die Texte liegen in `de.lang.json` und `en.lang.json`, und eine Option wählt die Sprache. Das Layout schreibst du nur einmal. ([Teil 3](03-ein-talk-viele-sprachen.md))

**Ein Talk, aufgeteilt in Dateien.** `!include(slides)` fügt einen ganzen Ordner samt Unterordnern in alphabetischer Reihenfolge zusammen. Um ein Kapitel zu verschieben, benennst du eine Datei um. ([Teil 4](04-git-und-ci.md))

**Ein Publikum, das auf dem Handy folgt.** Während du präsentierst, öffnet der Saal die Adresse des Talks und sieht deine Folien wechseln, mit anklickbaren Links und Code zum Kopieren. ([Teil 5](05-auf-der-buehne.md))

**Ein Weg hinein und ein Weg hinaus.** SliDesk importiert PowerPoint, Google Slides, Slidev und reveal.js. Es exportiert als PDF, PPTX, PNG und statische Website. ([Teil 6](06-migrieren-und-im-team-einfuehren.md))

## Und im Vergleich zu Marp oder Slidev?

Beides sind hervorragende Werkzeuge mit deutlich größeren Communitys. Die richtige Wahl hängt davon ab, wie du arbeitest:

| | Marp | Slidev | SliDesk |
| --- | --- | --- | --- |
| Format | Markdown | Markdown + Vue | Markdown |
| Installation | Node / CLI | Node-Projekt | eine Binärdatei |
| Mehrere Sprachen aus einer Quelle | nein | nein | ja |
| Includes | nein, außer per Plugin | Datei für Datei | Datei oder Ordner |
| Publikum folgt auf dem eigenen Gerät | nein | im lokalen Netz | lokales Netz oder gehostet |
| Vorschau im Editor | ja | ja | nein, Live-Reload im Browser |
| Live auf den Folien zeichnen | nein | ja | nein |
| Ökosystem | groß | groß | klein |

- **Nimm Marp** für ein einfaches Deck, das du in VS Code schreibst und ansiehst.
- **Nimm Slidev**, wenn du interaktive Vue-Komponenten oder Live-Zeichnen willst und dich ein Node-Projekt nicht stört.
- **Nimm SliDesk**, wenn du deine Talks mehrmals und in mehreren Sprachen hältst und sie in Git ablegst.

SliDesk ist nicht für alle gemacht: Wenn du deine Folien mit der Maus und pixelgenau gestaltest, sind Keynote oder PowerPoint die bessere Wahl.

## Ausprobieren, ohne etwas zu installieren

Der [Playground](https://slidesk.link/playground) führt SliDesk in deinem Browser aus: Ändere das Markdown und sieh zu, wie sich die Folien ändern. Ein fertiges Ergebnis zeigt die [Demo](https://slidesk.github.io/slidesk/demo/).

Im nächsten Teil installieren wir SliDesk und bauen einen ersten Talk: [dein erster Talk mit SliDesk](02-erster-talk.md).

---

SliDesk ist Open Source unter der MIT-Lizenz: [Code](https://github.com/slidesk/slidesk), [Dokumentation](https://slidesk.github.io/slidesk/).
