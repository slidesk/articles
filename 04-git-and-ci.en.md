# Treat your slides like code: Git, reviews and publishing

*SliDesk series, part 4 of 6. Previous: [one talk, many languages](03-one-talk-many-languages.en.md). Next: [on stage](05-on-stage.en.md).*

`talk_v3_final_REALLY_final.pptx`: we have all met this file. Yet we know how to manage versions, review as a team and publish automatically. We do it every day with code.

A SliDesk talk is a folder of text, so all of those tools work on it as they are.

## One chapter, one file

One line is enough in `main.md`:

```markdown
# My talk

!include(slides)
```

SliDesk walks the folder and its subfolders in alphabetical order:

```
slides/
├── 01-intro.md
├── 02-demo/
│   ├── 01-installation.md
│   └── 02-first-run.md
└── 99-questions.md
```

This has three practical effects:

- when two people share a talk, each works in their own file and Git conflicts become rare;
- a pull request shows exactly which sentence changed;
- to move a chapter, you rename a file.

Reviewing a talk becomes an ordinary review: line comments, suggestions, history.

## Publish on every push

```sh
cd my-talk
slidesk deploy -t github
```

The command writes `.github/workflows/slidesk.yml`. In the repository settings, choose **GitHub Actions** as the source of **Pages**. From then on, every push to `main` installs the talk's addons, updates the site and publishes the PDF next to it, as `talk.pdf`. For GitLab Pages, use `-t gitlab`.

If the talk has several languages, each one is published with its PDF in its own subfolder, `/en/` and `/fr/`, with the default language at the root.

## Start from a template

Would you rather configure nothing? The [template repository](https://github.com/slidesk/talk-template) is ready to go. Click **Use this template**, enable Pages with GitHub Actions, push your slides. Here is [the result](https://slidesk.github.io/talk-template/).

## Export from your own job

Already have a CI? The export only needs a browser on top:

```yaml
- run: bunx playwright install --with-deps chromium-headless-shell
- run: bunx slidesk export -o talk.pdf
```

Use `-t pptx` instead for a PowerPoint, or `-t png` for one image per slide, handy to illustrate an article.

## Do not commit the dependencies

The plugins and themes of the talk are declared in `slidesk.toml`:

```toml
[addons]
plugins = ["@gouz/steps"]
themes = ["https://github.com/my-team/my-theme.git#v1.2.0"]
```

`slidesk install` installs the missing ones, after a clone or in a job. Presenting or exporting the talk does it too. For a theme taken from a Git repository, `#v1.2.0` pins the version: no surprises the day before the conference.

## Mind your notes

The published site contains the speaker view, and therefore **your notes**. They do not show on the slides, but anyone can read them with a little digging. Put nothing confidential in them if the talk is online, or share the PDF instead, which leaves the notes out by default.

The talk is written, reviewed and published. All that is left is to give it: [on stage with SliDesk](05-on-stage.en.md).
