# AGENTS.md

## Writing slide content

- Avoid stock LLM wording: no "seam", no "not X, but Y" contrasts, no filler. When turning a draft comment into a slide, reuse the authors' own phrasing.
- Don't use the "**Bold lead.** Sentence" bullet format.
- Keep slides short; put the detail, with linked sources, in the speaker notes (the last `<!-- -->` on a slide).
- Check every factual claim (dates, repo names, PR numbers, licences) against the source before it goes on a slide or in notes.

## Images and third-party assets

- Use only images whose licence allows reuse in a CC BY 4.0 deck (CC BY, CC BY-SA unmodified). No trademark logos without a licence.
- Copy them into the talk's `assets/` unmodified, check SVGs for `<script>` and `on*=` handlers, credit them on the slide where they appear, and add a line to the Licence section of the root `README.md`.

## Raw HTML in slides

- Markdown doesn't work inside HTML blocks: write links as `<a href>`, and type curly apostrophes (`’`) yourself, since Slidev only curls them in Markdown.
- The theme styles a paragraph straight after a slide title as a grey subtitle, overriding its colour and margin. For body text there, use a `<div>`, not a `<p>` or a bare Markdown paragraph.
- Only the `ph` (Phosphor) and `carbon` icon sets are installed. A wrong `i-ph-*` class renders nothing, so check the name first:
  `node -e 'console.log(!!require("./node_modules/@iconify-json/ph/icons.json").icons["NAME"])'` (run in the talk directory).
- Icons inside running text (a heading, a table cell, a sentence) need `inline-block` as well as the icon class, or they collapse to zero size.

## Checking a change

- Render the slides you touched and look at them before saying they're done:
  `npx slidev export --format png --range <n> --output /tmp/render` (in the talk directory). `<n>` counts every slide in the deck, section dividers included.
- If headless Chromium fails on missing shared libraries and you have no root, `dnf download` the packages, unpack them with `rpm2archive - < pkg.rpm | tar xz`, and point `LD_LIBRARY_PATH` at the extracted `usr/lib64`.

## Before a talk

- Time-sensitive figures are marked in the slides with `<!-- REFRESH-BEFORE-TALK: … -->` comments, each giving the value as of a date and the command that recomputes it. When asked to refresh a deck, run `grep -rn REFRESH-BEFORE-TALK pages/` in the talk directory, work through every hit, and update the comment's value and date along with the slide.
- Keep these comments directly under a slide's title. Slidev treats only a comment that ends a slide as speaker notes, so one placed there would replace the notes.
