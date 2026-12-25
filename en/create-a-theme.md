# Create a SliDesk theme, from colours to layouts

*Going further. You will need: [your first talk](02-first-talk.md) and some basic CSS.*

`slidesk design` generates a theme from a website. It is a good start, but sooner or later you will want a chapter slide, a layout for quotes, or simply to understand what is in that folder. Let's build a theme by hand: three files are enough.

```
my-talk/
└── themes/
    └── brand/
        ├── theme.json
        ├── theme.css
        └── templates/
            └── quote.sdt
```

A theme placed in `themes/` is loaded automatically, with nothing to declare. `theme.json` only contains `{}`: it will be useful the day you share the theme through Git.

## 1. Colours and sizes

SliDesk exposes its settings as CSS variables. In `theme.css`, override the ones you care about:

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

`--sd-primary-color` colours links and bold text. Sizes are in `vw`, so they follow the width of the screen: keep that unit, and your slides will have the same proportions on your laptop and on the projector.

Run `slidesk` and keep the browser next to your editor: every save shows up straight away.

## 2. A chapter slide

A class added to the heading ends up on the slide:

```markdown
## Part one .[chapter]
```

All that is left is to style it:

```css
.sd-slide.chapter {
  background: var(--sd-primary-color);
}

.sd-slide.chapter h2 {
  color: #ffffff;
  font-size: 7vw;
}
```

Most needs stop here. As long as it is about looks, a class will do.

## 3. A layout for quotes

When you need to change the structure of the slide, and not only its colours, use a template. It is an HTML file with slots to fill. Here is `templates/quote.sdt`:

```html
<div class="quote">
  <sd-title />
  <div class="quote-text"><sd-content /></div>
  <div class="quote-author"><sd-author /></div>
</div>
```

`<sd-title />` receives the heading and `<sd-content />` the text. `<sd-author />` is a slot we have just made up: it receives the block of the same name.

```markdown
## What people say .[#quote]

We found the outage in five minutes.

[[author]]

An on-call engineer

[[/author]]
```

The `#` makes the difference: `.[chapter]` adds a class, `.[#quote]` applies a template. Remember the blank lines around the block markers.

And the CSS to go with it:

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

## 4. Check it before the room does

A theme that looks good on your screen can disappoint on a projector. Three useful checks:

- **Contrast.** Projectors wash colours out. Light grey on white disappears.
- **Offline.** A font loaded from the web will not show without Wi-Fi. Put it in the theme and declare it with `@font-face`.
- **The whole deck.** `slidesk export -t png -o shots` gives you one image per slide. The one that overflows is quick to spot.

## 5. One light theme, one dark theme

If `themes/` holds several themes, **all** of them are loaded and their styles mix. Pick one when you start:

```sh
slidesk -T dark my-talk
slidesk export -T light my-talk
```

That lets you present in dark and send a light PDF, which is nicer to print.

## 6. Use it again

Put the contents of `themes/brand/` at the root of a Git repository, add a tag, then declare it in the `slidesk.toml` of each talk:

```toml
[addons]
themes = ["https://github.com/my-team/brand.git#v1.0.0"]
```

To share it with everyone, publish it on [slidesk.link](https://slidesk.link):

```sh
slidesk link login
cd themes
slidesk theme push brand
```

A theme can dress your slides. To give them new behaviour, you need to [write a plugin](write-a-plugin.md).

---

Every variable and class is listed in the [theme documentation](https://slidesk.github.io/slidesk/how-to/create-themes/).
