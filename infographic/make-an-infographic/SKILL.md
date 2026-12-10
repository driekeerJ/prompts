---
name: "make-an-infographic"
description: "Makes one finished infographic following a fixed way of working. Use as soon as the word \"infographic\" comes up (\"/infographic\", \"make an infographic of...\", \"put this in an infographic\"). Not for picture, illustration, sketchnote, diagram, chart or \"visualize this\"."
---

# Make an infographic

## Goal

The user provides a topic or material and gets exactly one finished infographic back. They do not have to choose between anything.

Why this skill exists: asking an image generator for an infographic tends to produce several variants with text inside the image, which the user then has to pick from. Image generators place text unreliably (spelling mistakes, fake letters). So the generator only produces the image, and Claude places the text itself.

## When to use it and when not

- Use it: the word "infographic" is in the request.
- Do not use it: "picture", "illustration", "sketchnote", "diagram", "chart", "visualize this". This way of working does not apply there.

## Fixed rules

- No decisions for the user. Do not ask questions about text or style up front, unless the topic itself is unclear.
- Never let the image generator place text.
- **No variants of the same image.** Variants differ too little to be valuable and they cost credits. So one generation per image, and do not regenerate the same image unless the user asks for it.
- **Several different images are fine.** If the work consists of separate parts (for example an image that appears step by step in a presentation, as in /visual-explainer), every part is its own image with its own generation. The number of generations is not limited, the number of variants per image is.
- The user only sees the end result. Do not show the version without text.
- The image carries the message: large drawings, as little text as possible.
- Communicate briefly, in the user's language, with headings and bullets.

## House style (fixed)

- Sketchnote-like: hand-drawn lines, simple icons and figures.
- A light, calm background.
- A limited palette: black or dark grey line work plus one accent color (warm orange by default).
- Landscape, 16:9, so it fits a slide.
- Deviate only if the user says so in the request (a different style, color or format).

## Steps

### 1. Decide the text

- Derive the text yourself from the topic or the material provided.
- One short title plus at most 3 labels of one or two words. Only place a label where the image cannot be understood without that word.
- Use the language of the request or the source material.
- If the user provides literal text, use it unchanged.
- Decide the structure (for example 3 steps, 4 quadrants, a cycle). That structure drives the image prompt.

### 2. Generate one image via ElevenLabs

- Use the ElevenLabs connector (creative_generate_image; load the tool first if it is deferred).
- Request the model schema if parameter names are unknown (number of generations, aspect ratio). Do not guess parameter names.
- Explicitly set the number of generations per call to 1 (generations_count: 1). The default yields several variants of the same image, which is not the intention. If several different images are needed, make a separate call per image.
- Make the drawings large, filling most of the image.
- Aspect ratio 16:9.
- The prompt describes:
  - the house style above;
  - the structure from step 1, with the right number of parts;
  - per part an empty, calm area where a label will go later, plus empty space at the top for the title;
  - emphatically: no text, no letters, no digits, no words, no logos.
- If the ElevenLabs connector is not available: stop and say so in one line. Do not use another generator on your own initiative.

### 3. Look at the image yourself and review it

- Fetch the generated image as a file into the working environment and really look at it (open it with a file-reading tool). Use the generation id or link from the result or the run status of the flow.
- Review it against these criteria, in this order. If it fails criterion 1 or 3, the stop rules apply:
  1. No text or fake letters in the image. An image with text is rejected.
  2. Room for text: enough calm, empty areas for the title and labels.
  3. The content is right: the image expresses the topic and the structure (3 steps really is 3 parts).
  4. The style is right: sketchnote, light background, one accent color.
- Do not show the image without text to the user.

### 4. Place the text on the image

- Place the title and labels yourself with code in the working environment (for example Python with Pillow).
- Font: handwriting-like and easy to read, matching a sketchnote (for example Caveat Bold, available through the npm package @fontsource/caveat). Check that accented characters render correctly.
- Text color: the dark line work, with the accent color at most for the title or for emphasis.
- Put text in the empty areas, not over drawings. Labels visibly belong to the right part.
- Look at the result yourself before delivering it. Check: spelling, nothing cut off, no overlap, everything readable at slide size. Correct and check again until it is right.

### 5. Deliver

- Deliver one PNG in the chat, with one line of context.
- Do not save anything anywhere automatically. Only if the user names a folder, put the PNG there too and say where it is.
- Clean up intermediate files; do not deliver variants or versions without text.

## Stop rules

Stop and say in one line what went wrong, and let the user decide whether you try again, if:

- the images cannot be fetched or viewed;
- the image contains text or fake letters, or does not express the topic or the structure;
- the working environment cannot run code to place the text;
- the ElevenLabs connector is missing or returns an error.

In all these cases: do not regenerate the same image, no text via the generator, and do not use a rejected image after all.

## Out of scope

- Generating several variants of the same image or showing them to the user.
- Text in the generated image.
- Automatic saving.
- Deviating from the house style without the user asking for it.
