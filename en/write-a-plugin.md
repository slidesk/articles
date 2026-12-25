# Write a SliDesk plugin in three files

*Going further. You will need: [your first talk](02-first-talk.md) and a little JavaScript.*

"How many slides are left?" Let's add a counter at the bottom of the screen. It is a good excuse to see how SliDesk can be extended, with no build step and no dependency.

## Search before you write

Someone may have done it already:

```sh
slidesk plugin search progress
```

The [slidesk.link](https://slidesk.link) hub offers, among others, lists revealed step by step, Mermaid diagrams and a progress bar. If nothing fits, read on.

## Plugin or component?

SliDesk has two mechanisms, not to be confused:

- a **component** transforms the Markdown **before** it is displayed. Use it to invent a syntax;
- a **plugin** acts **during** the presentation. Use it to add behaviour.

Our counter changes on every slide: it is a plugin.

## The plugin

```
my-talk/
└── plugins/
    └── counter/
        ├── plugin.json
        ├── counter.js
        └── counter.css
```

`plugin.json` tells SliDesk what to load, and when:

```json
{
  "addHTML": "<div id=\"sd-counter\" aria-hidden=\"true\"></div>",
  "addStyles": ["./plugins/counter/counter.css"],
  "addScripts": ["./plugins/counter/counter.js"],
  "onSlideChange": "window.slidesk.updateCounter();",
  "tags": ["counter", "presentation"]
}
```

Paths start from the root of the talk, not from the plugin's folder. It is the classic mistake when "nothing happens".

`counter.js` defines the function called on every slide change:

```js
window.slidesk.updateCounter = () => {
  const { currentSlide, slides } = window.slidesk;
  document.querySelector("#sd-counter").textContent =
    `${currentSlide + 1} / ${slides.length}`;
};
```

`currentSlide` starts at zero, hence the `+ 1`. The title slide counts towards the total.

And `counter.css` puts it in place:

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

By reusing `--sd-text-color`, the counter follows the theme of the talk. Run `slidesk`: there it is, and it shows up in exports too.

## What `window.slidesk` gives you

The `window.slidesk` object is your way in. The most useful parts:

| | |
| --- | --- |
| `next()`, `previous()`, `goto(n)` | move around |
| `slides`, `currentSlide` | know where you are |
| `env` | read the values of `slidesk.toml` |
| `lang` | know the language of the talk |

With `env`, a plugin becomes configurable: add `COUNTER_LABEL="Slide"` under `[slidesk]`, then read `window.slidesk.env.COUNTER_LABEL`. Do not put a secret there: these values reach the browser, and so the audience.

## And a component

For comparison, here is `components/kbd.mjs`, which marks up a keyboard key:

```js
export default (data) =>
  data.replace(/!kbd\(([^)]*)\)/g, (_, key) => `<kbd>${key}</kbd>`);
```

In a slide:

```markdown
Quit with !kbd(Ctrl) + !kbd(C).
```

A function receives the Markdown of the whole talk and returns it modified. The whole talk, so code blocks as well: pick a name that does not appear in them.

## On the server

A plugin can also add HTTP routes (`addRoutes`) and answer WebSocket messages (`addWS`), for instance to run a command in the middle of a demo. Two precautions:

- this part needs the SliDesk server, so it will not work on an exported site;
- any viewer can send a WebSocket message. Check `canSend`, which tells the speaker apart, before doing anything sensitive:

```js
export default async (message, server, { canSend }) => {
  if (!canSend) return { error: "speaker only" };
  // …
};
```

For the same reason, read the code of a plugin before you install it: its server part runs on your machine.

## Share it

Add a `README.md` with an example, then publish:

```sh
slidesk link login
cd plugins
slidesk plugin push counter
```

You can also leave it in a Git repository, with `plugin.json` at the root: `slidesk plugin install` accepts its URL.

---

To go further: [every hook](https://slidesk.github.io/slidesk/reference/plugin-hooks/), [the `window.slidesk` API](https://slidesk.github.io/slidesk/reference/slidesk-api/) and the [existing plugins](https://github.com/slidesk/extras), which make good models.
