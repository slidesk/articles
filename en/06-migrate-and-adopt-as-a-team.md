# Moving to SliDesk: bring your decks, and your team

*SliDesk series, part 6 of 6. Previous: [on stage](05-on-stage.md).*

Changing presentation tools is rarely about features. It is about the thirty decks you already have, the brand guidelines, and the colleagues who never asked for any of this. Let's take these obstacles one at a time.

## "All my talks are already somewhere else"

```sh
slidesk import deck.pptx -o my-talk
slidesk import "https://docs.google.com/presentation/d/…/edit" -o my-talk
slidesk import ./my-slidev-talk -o my-talk
slidesk import talk/index.html -o my-talk     # reveal.js
```

You get an ordinary talk, with one file per slide. For Google Slides, the deck must be shared with anyone who has the link. If it is private, download it as `.pptx` and import that file.

To be clear about what the import does:

| Kept | Lost |
| --- | --- |
| titles, lists, tables, links | layout and colours |
| images | shapes, charts, SmartArt |
| speaker notes | animations and transitions |

Images are extracted from a PowerPoint. For Slidev and reveal.js, the paths are kept: copy your image folder too. The Vue components of a Slidev deck will need replacing.

A deck made mostly of text comes over well. A deck made mostly of diagrams drawn in PowerPoint will take work. Don't try to migrate everything: convert a talk the day you have to give it again.

## "We need the company branding"

Generate a base from your website, then adjust the CSS with whoever looks after the brand:

```sh
slidesk design https://your-company.com --name brand --local
```

Then put the theme in its own Git repository, with a `theme.json` containing `{}` at the root. Each talk declares it:

```toml
[addons]
themes = ["git@github.com:your-company/brand-theme.git#v1"]
```

SliDesk clones it with your own `git`, so a private repository works. When the branding changes, you release a new version and each talk picks it up when it is ready.

## "Not everyone writes Markdown"

True, and SliDesk will not suit your whole company. It is aimed first at people who are comfortable in a text editor.

For everyone else, the PowerPoint export is a bridge, with one limit to know about: each slide in it is an image. You can change the order and the notes, not the text.

## "It's one more syntax to learn"

There isn't much of it: `##` for a slide, `/* */` for notes, `!include()` to split. If you use Claude Code, a plugin teaches your assistant the rest:

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

You can then ask: "Write a 20-minute talk on our migration to Kubernetes, one file per chapter, with speaker notes and a French version." You will get a first draft to rework, not a finished talk: your stories and opinions are still yours to write.

Other assistants can read [llms.txt](https://slidesk.github.io/slidesk/llms.txt).

## "What if the project stops?"

Fair question: the community is small. But your talks are Markdown files, readable anywhere. A static site or PDF you have already exported no longer needs SliDesk, and the code is under the MIT licence. The risk is limited.

## A sensible adoption plan

1. **Try** an idea in the [playground](https://slidesk.link/playground), with nothing to install.
2. **Give one talk**, short and low-stakes, such as an internal meetup.
3. **Build the shared theme**, if the trial goes well.
4. **Prepare a template repository** for the team, based on [talk-template](https://github.com/slidesk/talk-template).
5. **Migrate as you go**, one talk at a time.

## Over to you

Is something blocking you, or missing? Open an [issue](https://github.com/slidesk/slidesk/issues): on a project this size, feedback really counts. And if you make a useful theme or plugin, share it on [slidesk.link](https://slidesk.link).

---

The whole series: [1. Why SliDesk](01-why-slidesk.md) · [2. First talk](02-first-talk.md) · [3. Many languages](03-one-talk-many-languages.md) · [4. Git and CI](04-git-and-ci.md) · [5. On stage](05-on-stage.md) · 6. Migrate and adopt as a team

Going further: [create a theme](create-a-theme.md) · [write a plugin](write-a-plugin.md) · [prepare a talk with an AI assistant](write-with-ai.md)
