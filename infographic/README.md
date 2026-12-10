# Visual explainer: a topic in pictures, step by step

Two skills for Claude that work together. `/visual-explainer` explains a topic as a clickable presentation: one central image that grows step by step, one color per concept and a short explanation at every step. You build the presentation together with Claude until you understand the topic. `/make-an-infographic` supplies the drawings, and can also be used on its own for one finished infographic.

## What you get

- **One HTML page** that Claude publishes as an artifact and that works without an internet connection.
- **A stage** with a drawing that adds one thing per step.
- **An explanation bar** with the name of the step, a short explanation and the buttons Previous, Next and Show all.
- **A color code:** every concept has the same color everywhere. Anything secret or unknown gets a lock.
- **A list of all steps**, to look something up later.

The result is meant for three moments: understanding it yourself, looking it up later, and showing it to a colleague. The bar in the skill is that a colleague understands it without any explanation.

## How it works

1. You type `/visual-explainer` and name a topic, for example: `/visual-explainer how does RSA work`.
2. Claude fixes the color code, picks one central image and decides the steps.
3. Claude builds a first version and publishes it.
4. You ask questions. If a question reveals a gap, Claude adds a step or changes one, in the same page.
5. If it gets too long, Claude splits it into a series with a fixed color code.

## The ideas behind the skill

- **Every step adds exactly one thing.**
- **Every value is explained before it is used:** where does it come from, is it chosen or calculated.
- **The smallest example that still works**, with every calculation written out at the moment it happens.
- **One color per concept, the same everywhere:** in the image, in the explanation and in the color code.
- **A question from you is a gap in the explanation.** The answer goes into the presentation, not just into the chat.
- **Simpler means removing**, not adding more explanation.

## Contents of this folder

| File | What it is |
|---|---|
| `visual-explainer/SKILL.md` | The skill that builds the presentation |
| `make-an-infographic/SKILL.md` | The skill that makes the drawings. Can be used on its own for one infographic as a PNG |
| `README.md` | This file |

## Installing

A skill is a folder with a file called `SKILL.md`. Install both folders: `visual-explainer` and `make-an-infographic`.

- **Claude Code:** put both folders in `~/.claude/skills/`, so the files are at `~/.claude/skills/visual-explainer/SKILL.md` and `~/.claude/skills/make-an-infographic/SKILL.md`.
- **Claude in the browser or the app:** add both folders as custom skills. Where exactly that is done differs per plan and version; see Anthropic's documentation on skills.

After that you invoke the skill with `/visual-explainer`, or with a sentence like "explain this visually".

## What you need

- **Claude with skills and artifacts.** The presentation is published as an artifact.
- **The ElevenLabs connector**, for generating the drawings. `/make-an-infographic` uses it and stops with a message if it is missing. Generating costs credits at ElevenLabs.
- **A working environment in which Claude can run code.** `/make-an-infographic` places the text on the image with code, because image generators place text unreliably.

### How the two skills work together

- `/visual-explainer` decides the story: color code, central image, steps, and builds the presentation.
- `/make-an-infographic` decides how a drawing is made: house style, one generation per image, never text from the generator, and reviewing the image itself before it is used.
- `/visual-explainer` does not copy those rules but refers to them. If you change the house style, do it in `/make-an-infographic`.

### With a different image generator, or without one

- **A different generator:** change step 2 of `/make-an-infographic` ("Generate one image via ElevenLabs") and the stop rule about the connector.
- **No generator:** change chapter 4 of `/visual-explainer` ("Make the images") and allow SVG for the whole image. Expect a less consistent result; that is why the rule is there. Also change the matching line in the checklist at the bottom.

## Making it your own

- **Style of chat messages.** Headings, short bullets, one question per message. Put your own preference there.
- **The house style of the drawings.** Sketchnote, light background, black line work with warm orange as the accent, 16:9. It lives in `/make-an-infographic` and can be changed there.
- **The language.** Both skills follow the language of your request.

## About this version

- `make-an-infographic` is a translation of the skill as it is in use.
- `visual-explainer` is a translated reconstruction of an earlier version of the skill, the one that publishes every presentation as a standalone HTML page. Chapters 1 to 4 and the checklist follow the original closely. Chapters 5 to 8 (build, keep building, series, deliver) were written out again; they describe how the skill worked, but the wording may differ from the original.
