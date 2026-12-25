# One talk, many languages, a single source

*SliDesk series, part 3 of 6. Previous: [your first talk](02-first-talk.en.md). Next: [Git and CI](04-git-and-ci.en.md).*

To give a talk in two languages, the usual answer is to copy the folder: `talk-fr/` and `talk-en/`. From then on, every typo, every screenshot and every change of order has to be applied twice. In practice, the two versions end up drifting apart.

SliDesk separates what changes from one language to another, the words, from what does not: the order, the layout, the images, the code.

## The idea

In the slides, text becomes keys wrapped in `$$`:

```markdown
## $$intro_title$$

$$intro_text$$

/*
$$intro_note$$
*/
```

Each language has its own file, next to `main.md`.

`en.lang.json`:

```json
{
  "default": true,
  "translations": {
    "intro_title": "Why migrate?",
    "intro_text": "It takes **one minute** with `brew`",
    "intro_note": "Tell the story of the March outage"
  }
}
```

`fr.lang.json`:

```json
{
  "translations": {
    "intro_title": "Pourquoi migrer ?",
    "intro_text": "Une **minute** suffit avec `brew`",
    "intro_note": "Raconter la panne de mars"
  }
}
```

Then:

```sh
slidesk my-talk          # in English, the default language
slidesk -l fr my-talk    # in French
```

## Translate sentences, not words

In the example, the bold text is not in the same place in both languages. That is on purpose: formatting is part of the translation. Bold, italic, code and links are written in Markdown inside the value.

So give a key to a whole sentence, rather than assembling fragments whose order will change with the next language.

## The notes follow too

Speaker notes are translated like everything else. That is a real help when you present in a language that is not your own: the tricky transitions are already written in the right one.

The tab title can be translated as well, in `slidesk.toml`:

```toml
[slidesk]
TITLE="$$title$$"
```

## What is better left untranslated

There is no need to turn everything into keys. Leave code samples, product names and image-only slides as they are. The fewer keys you have, the more readable the slides.

That is the real cost of this approach: a slide full of `$$keys$$` is harder to read than a slide full of text. If you are sure you will only give the talk in one language, write it directly. You can extract the text the day a conference abroad invites you.

## One PDF per language

The `-l` option works for exports too:

```sh
slidesk export -l en my-talk -o talk-en.pdf
slidesk export -l fr my-talk -o talk-fr.pdf
```

A layout fix ends up in both files, since they come from the same slides.

Next step: handing this work to a machine, with [Git and CI](04-git-and-ci.en.md).

---

To go further: the [internationalisation reference](https://slidesk.github.io/slidesk/reference/syntax/internationalisation/), including translated themes.
