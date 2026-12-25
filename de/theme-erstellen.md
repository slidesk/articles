# Ein SliDesk-Theme erstellen, von den Farben bis zum Layout

*Zum Vertiefen. Du brauchst: [deinen ersten Talk](02-erster-talk.md) und CSS-Grundlagen.*

`slidesk design` erzeugt ein Theme aus einer Website. Das ist ein guter Anfang, aber früher oder später willst du eine Kapitelfolie, ein Layout für Zitate oder einfach verstehen, was in diesem Ordner liegt. Bauen wir ein Theme von Hand: Drei Dateien genügen.

```
mein-talk/
└── themes/
    └── marke/
        ├── theme.json
        ├── theme.css
        └── templates/
            └── quote.sdt
```

Ein Theme in `themes/` wird automatisch geladen, du musst nichts angeben. `theme.json` enthält nur `{}`: Die Datei wird nützlich, sobald du das Theme über Git teilst.

## 1. Farben und Größen

SliDesk stellt seine Einstellungen als CSS-Variablen bereit. Überschreibe in `theme.css` die, die dich interessieren:

```css
:root {
  --sd-background-color: #ffffff;
  --sd-heading-color: #14213d;
  --sd-text-color: #22223b;
  --sd-primary-color: #b5179e;
  --sd-heading2-size: 4vw;
  --sd-text-size: 2vw;
}
```

`--sd-primary-color` färbt Links und fetten Text. Die Größen sind in `vw` angegeben, also proportional zur Bildschirmbreite: Bleib bei dieser Einheit, dann haben deine Folien auf dem Laptop und auf dem Beamer dieselben Proportionen.

Starte `slidesk` und lass den Browser neben dem Editor offen: Jedes Speichern ist sofort zu sehen.

## 2. Eine Kapitelfolie

Eine Klasse am Titel landet auf der Folie:

```markdown
## Erster Teil .[chapter]
```

Jetzt musst du sie nur noch gestalten:

```css
.sd-slide.chapter {
  background: var(--sd-primary-color);
}

.sd-slide.chapter h2 {
  color: #ffffff;
  font-size: 7vw;
}
```

Meistens reicht das schon. Solange es nur um das Aussehen geht, genügt eine Klasse.

## 3. Ein Layout für Zitate

Wenn sich der Aufbau der Folie ändern soll und nicht nur ihre Farben, nimmst du ein Template. Das ist eine HTML-Datei mit Platzhaltern. Hier ist `templates/quote.sdt`:

```html
<div class="quote">
  <sd-title />
  <div class="quote-text"><sd-content /></div>
  <div class="quote-author"><sd-author /></div>
</div>
```

`<sd-title />` nimmt den Titel auf, `<sd-content />` den Text. `<sd-author />` ist ein Platzhalter, den wir gerade erfunden haben: Er nimmt den gleichnamigen Block auf.

```markdown
## Was andere sagen .[#quote]

Wir haben den Ausfall in fünf Minuten gefunden.

[[author]]

Jemand aus der Rufbereitschaft

[[/author]]
```

Das `#` macht den Unterschied: `.[chapter]` fügt eine Klasse hinzu, `.[#quote]` wendet ein Template an. Denk an die Leerzeilen um die Blockmarken.

Und das passende CSS:

```css
.quote {
  max-width: 70vw;
  margin: 0 auto;
}

.quote-text {
  font-size: 3.5vw;
  font-style: italic;
}

.quote-author {
  color: var(--sd-primary-color);
}
```

## 4. Prüfen, bevor es der Saal tut

Ein Theme, das auf deinem Bildschirm gut aussieht, kann auf dem Beamer enttäuschen. Drei nützliche Prüfungen:

- **Kontrast.** Beamer lassen Farben verblassen. Hellgrau auf Weiß verschwindet.
- **Offline.** Eine Schrift aus dem Web erscheint ohne WLAN nicht. Lege sie in das Theme und binde sie mit `@font-face` ein.
- **Das Gesamtbild.** `slidesk export -t png -o bilder` liefert ein Bild pro Folie. Eine Folie, die überläuft, fällt dort schnell auf.

## 5. Ein helles und ein dunkles Theme

Liegen in `themes/` mehrere Themes, werden **alle** geladen und ihre Stile vermischen sich. Wähle beim Start eines aus:

```sh
slidesk -T dunkel mein-talk
slidesk export -T hell mein-talk
```

So präsentierst du dunkel und verschickst ein helles PDF, das sich angenehmer drucken lässt.

## 6. Wiederverwenden

Lege den Inhalt von `themes/marke/` in das Wurzelverzeichnis eines Git-Repositorys, setze einen Tag und trage das Theme in der `slidesk.toml` jedes Talks ein:

```toml
[addons]
themes = ["https://github.com/mein-team/marke.git#v1.0.0"]
```

Damit alle etwas davon haben, veröffentliche es auf [slidesk.link](https://slidesk.link):

```sh
slidesk link login
cd themes
slidesk theme push marke
```

Ein Theme kleidet die Folien ein. Soll neues Verhalten dazukommen, musst du [ein Plugin schreiben](plugin-schreiben.md).

---

Alle Variablen und Klassen stehen in der [Theme-Dokumentation](https://slidesk.github.io/slidesk/how-to/create-themes/).
