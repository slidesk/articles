# Ein Talk, viele Sprachen, eine einzige Quelle

*SliDesk-Serie, Teil 3 von 6. Zurück: [dein erster Talk](02-erster-talk.md). Weiter: [Git und CI](04-git-und-ci.md).*

Wer einen Talk in zwei Sprachen hält, kopiert meistens den Ordner: `talk-de/` und `talk-en/`. Von da an musst du jeden Tippfehler, jeden Screenshot und jede geänderte Reihenfolge doppelt pflegen. In der Praxis laufen die beiden Versionen irgendwann auseinander.

SliDesk trennt das, was sich von Sprache zu Sprache ändert, nämlich die Wörter, von dem, was gleich bleibt: Reihenfolge, Layout, Bilder und Code.

## Das Prinzip

In den Folien werden Texte zu Schlüsseln, die von `$$` umgeben sind:

```markdown
## $$intro_title$$

$$intro_text$$

/*
$$intro_note$$
*/
```

Jede Sprache hat ihre eigene Datei neben `main.md`.

`de.lang.json`:

```json
{
  "default": true,
  "translations": {
    "intro_title": "Warum migrieren?",
    "intro_text": "**Eine Minute** genügt mit `brew`",
    "intro_note": "Vom Ausfall im März erzählen"
  }
}
```

`en.lang.json`:

```json
{
  "translations": {
    "intro_title": "Why migrate?",
    "intro_text": "It takes **one minute** with `brew`",
    "intro_note": "Tell the story of the March outage"
  }
}
```

Danach:

```sh
slidesk mein-talk          # auf Deutsch, der Standardsprache
slidesk -l en mein-talk    # auf Englisch
```

## Sätze übersetzen, nicht Wörter

Im Beispiel steht der fette Text nicht in beiden Sprachen an derselben Stelle. Das ist Absicht: Die Formatierung gehört zur Übersetzung. Fett, kursiv, Code und Links schreibst du als Markdown in den Wert.

Gib also einem ganzen Satz einen Schlüssel, statt Bruchstücke zusammenzusetzen, deren Reihenfolge sich mit der nächsten Sprache ändert.

## Auch die Notizen ziehen mit

Sprechernotizen werden wie alles andere übersetzt. Das hilft sehr, wenn du in einer Sprache präsentierst, die nicht deine eigene ist: Die heiklen Überleitungen stehen schon in der richtigen Sprache da.

Auch den Titel des Browser-Tabs kannst du in `slidesk.toml` übersetzen:

```toml
[slidesk]
TITLE="$$title$$"
```

## Was besser unübersetzt bleibt

Du musst nicht alles in Schlüssel verwandeln. Lass Codebeispiele, Produktnamen und reine Bildfolien, wie sie sind. Je weniger Schlüssel, desto lesbarer die Folien.

Das ist der eigentliche Preis dieses Ansatzes: Eine Folie voller `$$Schlüssel$$` liest sich schlechter als eine Folie voller Text. Wenn du sicher bist, dass du den Talk nur in einer Sprache hältst, schreib ihn direkt. Die Texte kannst du an dem Tag herausziehen, an dem dich eine Konferenz im Ausland einlädt.

## Ein PDF pro Sprache

Die Option `-l` funktioniert auch beim Export:

```sh
slidesk export -l de mein-talk -o talk-de.pdf
slidesk export -l en mein-talk -o talk-en.pdf
```

Eine Layoutkorrektur landet in beiden Dateien, denn sie stammen aus denselben Folien.

Nächster Schritt: diese Arbeit einer Maschine überlassen, mit [Git und CI](04-git-und-ci.md).

---

Zum Weiterlesen: die [Referenz zur Internationalisierung](https://slidesk.github.io/slidesk/reference/syntax/internationalisation/), einschließlich übersetzter Themes.
