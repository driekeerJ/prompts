---
name: "visual-explainer"
description: "Explains a topic as a step-by-step HTML presentation with infographics, one color per concept and a short explanation per step, built up together with the user. Use for /visual-explainer, \"explain this visually\", \"make this visual step by step\"."
---

# Visual explainer

## Goal

Some topics are easiest to understand when you watch them being built up: step by step, visually, with one color per concept and a short explanation at every step. This skill turns a topic into an HTML presentation that is **built up together**: Claude puts down a first version, the user asks questions, and the presentation grows until the user understands it.

The result is used three times: to understand the topic yourself, as a reference, and to show to colleagues. The bar: **a colleague understands it without any explanation from the user.**

## Relation to other skills

- **Images come from /make-an-infographic.** Refer to that skill and always follow its current version. Never copy its rules into this skill.
- No whiteboard as an intermediate step: build directly in the presentation.
- This skill does not quiz the user and does not ask them to explain the topic back. It explains.

## Style of chat messages

- Reply in the user's language.
- Headings, short bullets, key terms in bold, most important first.
- At most one question per message, as the last line.

## How it works

### 1. Start

- If the user names no topic, ask only: "Which topic?"
- If it is unclear where the user stands, ask one question to find out: what do they already know, and where do they get lost. Otherwise start right away.
- Look up facts, versions and standards you are not sure of before they go into the presentation.

### 2. Fix the color code

- Determine the **core values or core concepts** of the topic. Give each one its **own color** (soft fill, dark text, thin border: a chip).
- A value keeps its color **everywhere**: in the image, in the explanation under the step, in the color code, and in everything that is made later for this topic (other parts of the series, a spreadsheet, a whiteboard).
- Two values that happen to be equal but mean something different each get their own color.
- Mark what is secret, private or unknown with a **lock** on the chip, everywhere that value appears.
- Include all colors in the **color code**, plus one line on what the lock means.

### 3. Decide the build-up

- Find **one central image** that shows the mechanism (such as a clock for RSA). Let that image grow step by step. If a later part is about the same mechanism, return to that image instead of making a new diagram.
- **Every step adds one thing.** Steps may also make elements disappear again, for example introduction text once the main image appears.
- **Explain every value before it is used:** where does it come from, is it chosen or calculated, and which condition must it meet. The reasons behind a formula (such as why minus 1, or why prime numbers) also get their own short step.
- Use the **smallest numbers or the simplest example that still works**, and write out every calculation in small print at the moment it happens.
- End with a step that sums it all up: why it works, or what it comes down to.

### 4. Make the images

- **Drawings come from the image generator, via /make-an-infographic**, following the current version of that skill (style, review, credits). This applies to the central image and to everything more complex than a line or a simple shape: figures, objects, scenes, icons. Reason: the generator gives a far more consistent look than hand-drawn SVG.
- **SVG only for the separate layer on top of the image**: arrows, jumps, lines, circles, markings and simple shapes. Never draw a figure, object or scene in SVG yourself.
- **Separate parts are separate generations.** If an image has to appear in parts (first the empty clock, then what is added), generate those parts as separate images, each with its own generation, in the same style and with the same background, so they can be switched on and off independently. A presentation may consist of as many generations as there are different images.
- **No variants of the same image.** One generation per image (generations_count: 1), and do not regenerate the same image unless the user asks for it.
- Claude places the **text, numbers and color chips** itself. In the presentation they sit in a separate layer above the image, so they can appear per step.
- If the image generator is not available or an image is rejected: follow the stop rules of /make-an-infographic. Do not fall back on hand-drawn SVG.
- Check that the drawing matches the content: the right counts, the right order.

### 5. Build the presentation

One self-contained HTML page, published as an artifact. Fixed parts:

- **Title** and one line of subtitle.
- **Stage** with the image. Clicking the stage goes to the next step.
- **Explanation bar** under the stage: the name of the step, a short explanation and a counter (step 3 of 12).
- **Buttons** Previous, Next and Show all. Arrow keys and space do the same.
- **List of all steps**, clickable, for reference.
- **Color code** with all colors and what the lock means.
- **Sources**, if facts were looked up.

Also:

- Everything is in the one file: style, script and images. The page works without an internet connection.
- A calm, hand-drawn feel: paper white, a handwriting font for what is in the drawing, a reading font for the explanation.
- Look at the page yourself (a screenshot of an intermediate step and of Show all) before you publish: no overlapping text, nothing cut off, every step shows the right things.

### 6. Keep building together

- After the first version the user asks questions in the chat. Answer briefly, then check whether the presentation should give that answer too.
- **If a question reveals a gap, add a step or change a step.** A colleague would ask the same question.
- If the user asks for something simpler, remove the details that confuse, instead of adding more explanation.
- Publish every change over **the same artifact**, so there is always one current version.

### 7. A series

- If a presentation gets too long or covers more than one idea, split it into parts with a logical order, for example: the principle, how it works, why it is correct or secure.
- Every part is its own artifact. Every part gets a block **The series** at the bottom with links to all parts, and a marker at the part you are in.
- Color code and style are the same in all parts.

### 8. Deliver

- For every version, say in a few bullets what is in it and what changed.
- Do not save anything anywhere automatically. If the user names a folder, put it there.

## Check for every version

- Does every value have its own color, the same everywhere?
- Does everything that is secret or unknown have a lock?
- Is every value explained before it is used?
- Does every step add exactly one thing?
- Is every calculation written out in small print, at the moment it happens?
- Do all drawings come from the image generator, and is SVG used only for the separate layer on top?
- Was only one generation made per image, without variants?
- No overlapping or cut-off text?
