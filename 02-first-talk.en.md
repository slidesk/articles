# Your first talk with SliDesk

*SliDesk series, part 2 of 6. Previous: [why SliDesk](01-why-slidesk.en.md). Next: [one talk, many languages](03-one-talk-many-languages.en.md).*

By the end of this article, you will have a talk running locally, with highlighted code, a column layout, a theme in your colours and a PDF to send around.

## 1. Install

On macOS or Linux, pick one:

```sh
curl -fsSL https://slidesk.link/install.sh | sh
brew install gouz/tools/slidesk
```

If you already have Bun, `bunx slidesk` is enough. For Windows, Debian and Docker, see the [installation guide](https://slidesk.github.io/slidesk/tutorials/01-installation/).

## 2. Create the talk

```sh
slidesk create my-talk
cd my-talk
slidesk
```

Open `http://localhost:1337`. The generated talk already has a few example slides:

```
my-talk/
├── main.md         # the entry point
├── slides/         # one file per part
├── slidesk.toml    # the configuration
├── plugins/        # code highlighting and formulas
├── templates/      # layouts
└── themes/
```

Leave the command running, edit a file and save: the browser updates.

## 3. Write

Almost everything is ordinary Markdown. Three rules to remember:

- `#` sets the title of the talk, without creating a slide;
- `##` starts a new slide;
- text between `/*` and `*/` is kept for the speaker view.

````markdown
## The problem

- Builds take **12 minutes**
- Nobody reads the logs

/*
Ask the room who is waiting for their CI right now.
*/

## The solution

```js
const cache = new Map();
```
````

For an image, only the path is required. Alt text and width come next:

```markdown
!image(assets/diagram.png, Architecture diagram, 800)
```

## 4. Lay it out

Add a CSS class next to the title with `.[my-class]`, or a template with `.[#name]`. The `split` template, installed by default, gives you two columns:

```markdown
## Before / after .[#split]

[[left]]

12 minutes

[[/left]]

[[right]]

90 seconds

[[/right]]
```

Keep a blank line around the block markers.

To reveal a list one item at a time, install a plugin:

```sh
slidesk plugin install @gouz/steps
```

```markdown
## The plan .[steps]

- Measure
- Cache
- Measure again
```

## 5. Make it yours

```sh
slidesk design https://your-company.com --name brand
slidesk -T brand
```

SliDesk reads the website, then writes a theme with its colours, fonts and logo. Treat it as a starting point: everything is in `themes/brand/theme.css`, ready to adjust in CSS.

## 6. Present and share

Move around with the arrow keys. `f` goes fullscreen, `o` shows every slide, `b` blacks out the screen.

And when someone asks "can you send me the slides?":

```sh
slidesk export -T brand            # PDF
slidesk export -T brand -t pptx    # PowerPoint, notes included
```

The export uses a Chromium browser already on your machine (Chrome, Edge, Brave…).

## Before the conference

Plan for flaky Wi-Fi. The highlighting plugin installed by default loads its library from the web, and a generated theme may do the same with its fonts. For the fonts, `slidesk design … --local` downloads them into the theme. Either way, rehearse once with the Wi-Fi off and keep a PDF at hand.

Next: [giving the same talk in several languages](03-one-talk-many-languages.en.md), without duplicating a single slide.
