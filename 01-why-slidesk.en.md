# SliDesk: write your slides in Markdown, without a front-end project

*SliDesk series, part 1 of 6. Next: [your first talk](02-first-talk.en.md).*

You give a talk in Lille, in French, then you are invited to give it again in Berlin, in English. You duplicate the deck. Three weeks later you fix a screenshot in one version, forget the other, and find out on stage.

SliDesk avoids that kind of situation. It is an open-source tool that turns a folder of Markdown files into a web presentation. It ships as a single binary: no `node_modules`, no front-end app to maintain.

## What it looks like

```markdown
# My talk

## Hello

Each `##` starts a slide.

/*
These notes only show up in the speaker view.
*/

!include(slides)
```

```sh
slidesk my-talk
```

The presentation is served at `http://localhost:1337` and reloads every time you save.

## What SliDesk gives you

**One source for several languages.** Slides hold variables, the words live in `en.lang.json` and `fr.lang.json`, and an option picks the language. You write the layout once. ([Part 3](03-one-talk-many-languages.en.md))

**A talk split into files.** `!include(slides)` assembles a whole folder, subfolders included, in alphabetical order. To move a chapter, rename a file. ([Part 4](04-git-and-ci.en.md))

**An audience that follows on their phones.** While you present, the room opens the address of the talk and sees your slides change, with links to click and code to copy. ([Part 5](05-on-stage.en.md))

**A way in and a way out.** SliDesk imports PowerPoint, Google Slides, Slidev and reveal.js. It exports to PDF, PPTX, PNG and a static site. ([Part 6](06-migrate-and-adopt-as-a-team.en.md))

## What about Marp or Slidev?

Both are excellent tools, with much larger communities. The right choice depends on how you work:

| | Marp | Slidev | SliDesk |
| --- | --- | --- | --- |
| Format | Markdown | Markdown + Vue | Markdown |
| Install | Node / CLI | Node project | one binary |
| Several languages from one source | no | no | yes |
| Includes | no, except with a plugin | file by file | file or folder |
| Audience follows on their own device | no | on the local network | local network or hosted |
| Preview in the editor | yes | yes | no, live reload in the browser |
| Drawing on slides live | no | yes | no |
| Ecosystem | large | large | small |

- **Pick Marp** for a simple deck, written and previewed in VS Code.
- **Pick Slidev** if you want interactive Vue components or live drawing, and a Node project does not bother you.
- **Pick SliDesk** if you give your talks more than once, in several languages, and keep them in Git.

SliDesk is not for everyone: if you compose slides with a mouse, down to the pixel, Keynote or PowerPoint will suit you better.

## Try it without installing anything

The [playground](https://slidesk.link/playground) runs SliDesk in your browser: edit the Markdown, watch the slides change. To see a finished result, open the [demo](https://slidesk.github.io/slidesk/demo/).

In the next part, we install SliDesk and build a first talk: [your first talk with SliDesk](02-first-talk.en.md).

---

SliDesk is open source, under the MIT licence: [code](https://github.com/slidesk/slidesk), [documentation](https://slidesk.github.io/slidesk/).
