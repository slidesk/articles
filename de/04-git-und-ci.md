# Folien wie Code behandeln: Git, Reviews und Veröffentlichung

*SliDesk-Serie, Teil 4 von 6. Zurück: [ein Talk, viele Sprachen](03-ein-talk-viele-sprachen.md). Weiter: [auf der Bühne](05-auf-der-buehne.md).*

`talk_v3_final_WIRKLICH_final.pptx`: Diese Datei ist uns allen schon begegnet. Dabei wissen wir, wie man Versionen verwaltet, gemeinsam gegenliest und automatisch veröffentlicht. Mit Code tun wir das jeden Tag.

Ein SliDesk-Talk ist ein Ordner voller Text. All diese Werkzeuge funktionieren also unverändert.

## Ein Kapitel, eine Datei

Eine Zeile in `main.md` genügt:

```markdown
# Mein Talk

!include(slides)
```

SliDesk durchläuft den Ordner und seine Unterordner in alphabetischer Reihenfolge:

```
slides/
├── 01-intro.md
├── 02-demo/
│   ├── 01-installation.md
│   └── 02-erster-start.md
└── 99-fragen.md
```

Das hat drei praktische Folgen:

- Wenn ihr zu zweit an einem Talk arbeitet, hat jede Person ihre eigene Datei, und Git-Konflikte werden selten.
- Ein Pull Request zeigt genau, welcher Satz sich geändert hat.
- Um ein Kapitel zu verschieben, benennst du eine Datei um.

Einen Talk gegenzulesen wird zu einem normalen Review: Kommentare pro Zeile, Vorschläge, Verlauf.

## Bei jedem Push veröffentlichen

```sh
cd mein-talk
slidesk deploy -t github
```

Der Befehl schreibt `.github/workflows/slidesk.yml`. Wähle in den Einstellungen des Repositorys **GitHub Actions** als Quelle für **Pages**. Danach installiert jeder Push auf `main` die Addons des Talks, aktualisiert die Website und veröffentlicht daneben das PDF als `talk.pdf`. Für GitLab Pages nimmst du `-t gitlab`.

Hat der Talk mehrere Sprachen, wird jede mit ihrem PDF in einem eigenen Unterordner veröffentlicht, `/de/` und `/en/`, und die Standardsprache liegt im Wurzelverzeichnis.

## Mit einer Vorlage starten

Du möchtest lieber nichts konfigurieren? Das [Vorlagen-Repository](https://github.com/slidesk/talk-template) ist startklar. Klicke auf **Use this template**, aktiviere Pages mit GitHub Actions und pushe deine Folien. Hier ist [das Ergebnis](https://slidesk.github.io/talk-template/).

## Aus dem eigenen Job exportieren

Du hast schon eine CI? Der Export braucht nur zusätzlich einen Browser:

```yaml
- run: bunx playwright install --with-deps chromium-headless-shell
- run: bunx slidesk export -o talk.pdf
```

Mit `-t pptx` bekommst du stattdessen ein PowerPoint, mit `-t png` ein Bild pro Folie, praktisch zum Bebildern eines Artikels.

## Abhängigkeiten nicht committen

Die Plugins und Themes des Talks stehen in `slidesk.toml`:

```toml
[addons]
plugins = ["@gouz/steps"]
themes = ["https://github.com/mein-team/mein-theme.git#v1.2.0"]
```

`slidesk install` installiert die fehlenden, nach einem Clone oder in einem Job. Beim Präsentieren oder Exportieren geschieht das ebenfalls. Bei einem Theme aus einem Git-Repository legt `#v1.2.0` die Version fest: keine Überraschungen am Tag vor der Konferenz.

## Vorsicht mit deinen Notizen

Die veröffentlichte Website enthält die Sprecheransicht und damit **deine Notizen**. Auf den Folien sind sie nicht zu sehen, aber mit etwas Suchen kann sie jeder lesen. Schreib nichts Vertrauliches hinein, wenn der Talk online steht, oder gib lieber das PDF weiter, das die Notizen standardmäßig weglässt.

Der Talk ist geschrieben, gegengelesen und veröffentlicht. Jetzt musst du ihn nur noch halten: [auf der Bühne mit SliDesk](05-auf-der-buehne.md).
