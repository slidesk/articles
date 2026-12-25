# Prepare a talk with an AI assistant, and still sound like yourself

*Going further. You will need: [your first talk](02-first-talk.md).*

A coding assistant works well on text files, and a SliDesk talk is nothing else. It can create the files, split the chapters and translate. What it does not know is what you lived through, or what you make of it. Here is how to share the work.

## Teach it SliDesk

With Claude Code, install the plugin:

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

It brings the syntax and commands of SliDesk, plus access to the hub to find plugins and themes. To enable it in one project only, run `slidesk skills` in its folder instead.

Using another assistant? Give it [llms.txt](https://slidesk.github.io/slidesk/llms.txt). If it supports MCP servers, add `https://slidesk.link/mcp` as well.

## Start with the outline, not the slides

"Make me a talk about Kubernetes" will give you a talk everyone has already seen. Provide the material:

> I am preparing a 20-minute talk on our migration to Kubernetes, for developers who have never used it.
> Main message: we should have started with monitoring.
> Stories to tell: the outage on the first weekend, the rollback, what we changed afterwards.
> Suggest an outline in five parts, with a duration for each. Do not write the slides yet.

Fix the outline at this stage. Moving a line costs less than rewriting ten slides.

## Write one chapter at a time

Once you are happy with the outline:

> Write the first part in `slides/01-context.md`. One idea per slide, ten words per bullet at most. Details go in the notes. Do not make up figures or stories: write `TO COMPLETE` when you are missing information.

That last sentence matters most. Without it, you may discover a percentage that came out of nowhere, possibly on stage.

Leave `slidesk` running on the side: slides appear as they are written. Before you finish, look for what is left:

```sh
grep -rn "TO COMPLETE" .
```

## Tasks it is good at

- **Translating.** "Extract the text into `en.lang.json` and create `fr.lang.json`." It is slow by hand, and easy to review. ([How it works](03-one-talk-many-languages.md))
- **Timing.** "Add checkpoints so that I fit in 20 minutes." Adjust them after a real rehearsal.
- **Criticising.** "Play a sceptical member of the audience: what are your five questions?" Often more useful than having it write slides.
- **Shortening.** "I have been given 10 minutes instead of 20. What should I cut?"
- **Tinkering.** A theme, a template, a [small plugin](write-a-plugin.md).

## Get the draft reviewed

With the plugin or the MCP server, ask for a **preview link**. It opens the talk in the [playground](https://slidesk.link/playground), with nothing to install. The files travel in the link itself and are not stored on slidesk.link. The consequence: anyone who has the link has the content, notes included.

## Stay careful

- **Check** every figure, quote and command. You are the one who will answer the questions.
- **Review with Git.** One commit before each request, one `git diff` after: you see what changed and can go back.
- **Choose what you share.** An internal post-mortem or a client's name does not necessarily belong with your AI provider. Follow your company's rules.

## The final test

Read your notes out loud. Whenever a sentence sounds like a brochure, replace it with what you would say to a colleague. The audience did not come to hear a summary, they came to hear someone.

---

To go further: [write a talk with Claude](https://slidesk.github.io/slidesk/how-to/write-with-claude/), in the documentation.
