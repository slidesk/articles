# Umstieg auf SliDesk: Bestehendes übernehmen und das Team mitnehmen

*SliDesk-Serie, Teil 6 von 6. Zurück: [auf der Bühne](05-auf-der-buehne.md).*

Beim Wechsel des Präsentationswerkzeugs geht es selten um Funktionen. Es geht um die dreißig Decks, die es schon gibt, um das Corporate Design und um das Team, das nie danach gefragt hat. Nehmen wir uns diese Hürden nacheinander vor.

## „Meine Talks liegen alle schon woanders“

```sh
slidesk import deck.pptx -o mein-talk
slidesk import "https://docs.google.com/presentation/d/…/edit" -o mein-talk
slidesk import ./mein-slidev-talk -o mein-talk
slidesk import talk/index.html -o mein-talk     # reveal.js
```

Du bekommst einen ganz normalen Talk mit einer Datei pro Folie. Bei Google Slides muss das Deck für alle freigegeben sein, die den Link haben. Ist es privat, lade es als `.pptx` herunter und importiere diese Datei.

Damit klar ist, was der Import leistet:

| Bleibt erhalten | Geht verloren |
| --- | --- |
| Titel, Listen, Tabellen, Links | Layout und Farben |
| Bilder | Formen, Diagramme, SmartArt |
| Sprechernotizen | Animationen und Übergänge |

Bilder aus einem PowerPoint werden extrahiert. Bei Slidev und reveal.js bleiben die Pfade erhalten: Kopiere deinen Bilderordner mit. Die Vue-Komponenten eines Slidev-Decks musst du ersetzen.

Ein Deck, das vor allem aus Text besteht, lässt sich gut übernehmen. Eines, das vor allem aus in PowerPoint gezeichneten Schaubildern besteht, macht Arbeit. Versuche nicht, alles zu migrieren: Konvertiere einen Talk dann, wenn du ihn wieder halten musst.

## „Wir brauchen das Corporate Design“

Erzeuge eine Grundlage aus eurer Website und passe das CSS dann gemeinsam mit der Person an, die sich um die Marke kümmert:

```sh
slidesk design https://deine-firma.com --name marke --local
```

Lege das Theme anschließend in ein eigenes Git-Repository, mit einer `theme.json` im Wurzelverzeichnis, die `{}` enthält. Jeder Talk gibt es an:

```toml
[addons]
themes = ["git@github.com:deine-firma/marken-theme.git#v1"]
```

SliDesk klont es mit deinem eigenen `git`, ein privates Repository funktioniert also. Ändert sich das Design, veröffentlichst du eine neue Version, und jeder Talk übernimmt sie, wenn er so weit ist.

## „Nicht alle schreiben Markdown“

Stimmt, und SliDesk wird nicht zur ganzen Firma passen. Es richtet sich in erster Linie an Menschen, die sich in einem Texteditor wohlfühlen.

Für alle anderen ist der PowerPoint-Export eine Brücke, mit einer Einschränkung, die du kennen solltest: Jede Folie darin ist ein Bild. Reihenfolge und Notizen lassen sich ändern, der Text nicht.

## „Noch eine Syntax zum Lernen“

Viel ist es nicht: `##` für eine Folie, `/* */` für Notizen, `!include()` zum Aufteilen. Wenn du Claude Code nutzt, bringt ein Plugin deinem Assistenten den Rest bei:

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

Dann kannst du ihn bitten: „Schreib einen 20-minütigen Talk über unsere Migration zu Kubernetes, eine Datei pro Kapitel, mit Notizen und einer englischen Version.“ Du bekommst einen ersten Entwurf zum Überarbeiten, keinen fertigen Talk: Deine Geschichten und Meinungen musst du selbst schreiben.

Andere Assistenten können die Datei [llms.txt](https://slidesk.github.io/slidesk/llms.txt) lesen.

## „Und wenn das Projekt eingestellt wird?“

Eine berechtigte Frage: Die Community ist klein. Aber deine Talks sind Markdown-Dateien, die sich überall lesen lassen. Eine bereits exportierte Website oder ein PDF braucht SliDesk nicht mehr, und der Code steht unter der MIT-Lizenz. Das Risiko ist überschaubar.

## Ein vernünftiger Einführungsplan

1. **Probiere** eine Idee im [Playground](https://slidesk.link/playground) aus, ganz ohne Installation.
2. **Halte einen Talk**, kurz und ohne großen Druck, etwa bei einem internen Meetup.
3. **Baue das gemeinsame Theme**, wenn der Versuch überzeugt.
4. **Bereite ein Vorlagen-Repository** für das Team vor, auf Basis von [talk-template](https://github.com/slidesk/talk-template).
5. **Migriere nach und nach**, einen Talk nach dem anderen.

## Jetzt bist du dran

Hängst du irgendwo fest oder fehlt dir etwas? Eröffne ein [Issue](https://github.com/slidesk/slidesk/issues): Bei einem Projekt dieser Größe zählt jede Rückmeldung wirklich. Und wenn du ein nützliches Theme oder Plugin baust, teile es auf [slidesk.link](https://slidesk.link).

---

Die ganze Serie: [1. Warum SliDesk](01-warum-slidesk.md) · [2. Erster Talk](02-erster-talk.md) · [3. Viele Sprachen](03-ein-talk-viele-sprachen.md) · [4. Git und CI](04-git-und-ci.md) · [5. Auf der Bühne](05-auf-der-buehne.md) · 6. Migrieren und im Team einführen

Zum Vertiefen: [ein Theme erstellen](theme-erstellen.md) · [ein Plugin schreiben](plugin-schreiben.md) · [einen Talk mit einem KI-Assistenten vorbereiten](mit-ki-schreiben.md)
