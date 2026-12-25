# Ein SliDesk-Plugin in drei Dateien schreiben

*Zum Vertiefen. Du brauchst: [deinen ersten Talk](02-erster-talk.md) und etwas JavaScript.*

„Wie viele Folien kommen noch?“ Bauen wir einen Zähler am unteren Bildschirmrand ein. Daran lässt sich gut zeigen, wie man SliDesk erweitert, ohne Build-Schritt und ohne Abhängigkeiten.

## Erst suchen, dann schreiben

Vielleicht hat es schon jemand gebaut:

```sh
slidesk plugin search progress
```

Der Hub [slidesk.link](https://slidesk.link) bietet unter anderem schrittweise eingeblendete Listen, Mermaid-Diagramme und einen Fortschrittsbalken. Wenn nichts passt, lies weiter.

## Plugin oder Component?

SliDesk kennt zwei Mechanismen, die du nicht verwechseln solltest:

- Eine **Component** verändert das Markdown **vor** der Anzeige. Damit erfindest du eine eigene Syntax.
- Ein **Plugin** wirkt **während** der Präsentation. Damit fügst du Verhalten hinzu.

Unser Zähler ändert sich bei jeder Folie: Er ist ein Plugin.

## Das Plugin

```
mein-talk/
└── plugins/
    └── counter/
        ├── plugin.json
        ├── counter.js
        └── counter.css
```

`plugin.json` sagt SliDesk, was es wann laden soll:

```json
{
  "addHTML": "<div id=\"sd-counter\" aria-hidden=\"true\"></div>",
  "addStyles": ["./plugins/counter/counter.css"],
  "addScripts": ["./plugins/counter/counter.js"],
  "onSlideChange": "window.slidesk.updateCounter();",
  "tags": ["counter", "presentation"]
}
```

Die Pfade beginnen im Wurzelverzeichnis des Talks, nicht im Ordner des Plugins. Das ist der klassische Fehler, wenn „nichts passiert“.

`counter.js` definiert die Funktion, die bei jedem Folienwechsel aufgerufen wird:

```js
window.slidesk.updateCounter = () => {
  const { currentSlide, slides } = window.slidesk;
  document.querySelector("#sd-counter").textContent =
    `${currentSlide + 1} / ${slides.length}`;
};
```

`currentSlide` beginnt bei null, daher das `+ 1`. Die Titelfolie zählt mit.

Und `counter.css` platziert das Ganze:

```css
#sd-counter {
  position: fixed;
  right: 2vw;
  bottom: 2vh;
  z-index: 10;
  color: var(--sd-text-color);
  font-size: 1.2vw;
}
```

Weil er `--sd-text-color` wiederverwendet, folgt der Zähler dem Theme des Talks. Starte `slidesk`: Da ist er, und auch im Export ist er zu sehen.

## Was `window.slidesk` dir gibt

Das Objekt `window.slidesk` ist dein Einstieg. Das Nützlichste daraus:

| | |
| --- | --- |
| `next()`, `previous()`, `goto(n)` | navigieren |
| `slides`, `currentSlide` | wissen, wo du bist |
| `env` | die Werte aus `slidesk.toml` lesen |
| `lang` | die Sprache des Talks kennen |

Mit `env` wird ein Plugin konfigurierbar: Ergänze `COUNTER_LABEL="Folie"` unter `[slidesk]` und lies dann `window.slidesk.env.COUNTER_LABEL`. Lege dort keine Geheimnisse ab: Diese Werte landen im Browser und damit beim Publikum.

## Und eine Component

Zum Vergleich hier `components/kbd.mjs`, die eine Taste auszeichnet:

```js
export default (data) =>
  data.replace(/!kbd\(([^)]*)\)/g, (_, key) => `<kbd>${key}</kbd>`);
```

In einer Folie:

```markdown
Beenden mit !kbd(Strg) + !kbd(C).
```

Eine Funktion bekommt das Markdown des ganzen Talks und gibt es verändert zurück. Des ganzen Talks, also auch der Codeblöcke: Wähle einen Namen, der dort nicht vorkommt.

## Auf dem Server

Ein Plugin kann auch HTTP-Routen hinzufügen (`addRoutes`) und auf WebSocket-Nachrichten antworten (`addWS`), zum Beispiel um mitten in einer Demo einen Befehl auszuführen. Zwei Dinge sind zu beachten:

- Dieser Teil braucht den SliDesk-Server und funktioniert deshalb nicht auf einer exportierten Website.
- Alle im Publikum können eine WebSocket-Nachricht schicken. Prüfe vor jeder heiklen Aktion `canSend`, denn daran erkennst du, ob die Nachricht von der vortragenden Person kommt:

```js
export default async (message, server, { canSend }) => {
  if (!canSend) return { error: "nur für die vortragende Person" };
  // …
};
```

Aus demselben Grund solltest du den Code eines Plugins lesen, bevor du es installierst: Sein Serverteil läuft auf deinem Rechner.

## Teilen

Ergänze eine `README.md` mit einem Beispiel und veröffentliche das Plugin:

```sh
slidesk link login
cd plugins
slidesk plugin push counter
```

Du kannst es auch in einem Git-Repository lassen, mit `plugin.json` im Wurzelverzeichnis: `slidesk plugin install` akzeptiert die URL.

---

Zum Weiterlesen: [alle Hooks](https://slidesk.github.io/slidesk/reference/plugin-hooks/), [die API `window.slidesk`](https://slidesk.github.io/slidesk/reference/slidesk-api/) und die [vorhandenen Plugins](https://github.com/slidesk/extras), die gute Vorbilder sind.
