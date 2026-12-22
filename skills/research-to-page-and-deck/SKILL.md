---
name: "research-to-page-and-deck"
description: "Use when turning a folder of research markdown files into a tabbed scrollytelling HTML page, a PowerPoint deck and a matching PDF, with contents links, an executive summary, checks and archived versions."
---

# Research to page and deck

Build three matching outputs from one set of markdown files: a web page, a PowerPoint deck and a PDF of that deck. The markdown is the source of truth. Fix a fact there first, then rebuild.

## Settle the inputs

- The `research/` folder. If there is none, suggest company-deep-dive first.
- Reader, purpose and deadline.
- Which outputs, any minimum slide count, and the file name ending.
- Where to save, and whether the result is private or public.

Defaults: all three outputs, saved locally, private, and as many slides as the content needs. Never publish or push unless asked.

## Look

Choose one palette that suits the subject: a dark color, a main color, one accent for the point that matters, and pale panels. Use the same palette, icons and evidence labels in all outputs. Don't copy the company's logo or imply that it made the work.

## Deck

Use the pptx skill if it is available. Build native, editable charts, tables and shapes, not screenshots.

1. **Cover**: subject, reader and date.
2. **Contents**: every section with its slide number, each one a link. Generate the numbers from the build, so they can't drift.
3. **Executive summary, 10 slides**, marked "1 of 10" and so on: the headline, growth rate, hiring rate, top customers, sites or capacity, top problems, comparison with the main rival, AI, the hardest operational issue, and what it means for the reader. Adapt the topics to the subject.
4. **Sections** in the order of the files, each with a divider.
5. **Appendix**: what wasn't found, where sources disagree, limits, and a linked source list.

On every slide:

- A "Contents" link at the top right that jumps to the contents slide, in the PowerPoint and the PDF. Use a text link, and leave it off the contents slide itself.
- One message, stated in the title as a finding and not a topic.
- A footer with the evidence label, linked sources and slide number.
- Body text of 14 points or more, with sources at about 11.
- Speaker notes that list full source addresses.

Vary the layouts: big numbers, charts, tables, timelines, maps, diagrams, cards and short statements.

**Charts:** label values directly and use one axis. If an axis doesn't start at zero, say so in the chart title. For a long time series use a real date axis, and check that the labels don't repeat. If a library writes the date axis elements in the wrong order, correct them, since PowerPoint may reject the file.

**Diagrams:** define each one once and draw it for both outputs: SVG for the page and native shapes for the deck. Label illustrative layouts.

## Page

Make one self-contained HTML file, with fonts, images and data inside it, that opens without a connection.

- Tabs along the top, one per section, each with its own address. The bar scrolls sideways on phones.
- In each tab: a headline, then a scroll-driven story in which a fixed visual changes as short text steps pass, then the full detail with sources from the markdown.
- 3 to 8 steps per tab. The first tab mirrors the executive summary.
- Tooltips on line charts. On phones, tables become stacked rows and wide diagrams scroll inside their own box.
- Respect reduced motion, support the keyboard, and give every visual a text alternative.
- Escape any text that came from outside before placing it in HTML.

## Build scripts

Generate everything from scripts, kept in a `build-source/` folder. Never edit the outputs by hand. Check scripts should finish within about a minute; run independent ones in parallel.

## Checks

Do all of these before saying it is done:

1. Validate the PowerPoint file.
2. Render every slide to an image and look at all of them for clipped text, overlaps, wrapped titles and crowded labels.
3. Test that each contents entry and each "Contents" link reaches the right slide, in both files.
4. Screenshot every tab and step at about 1366, 740 and 390 pixels wide. Check for script errors and sideways scrolling.
5. Trace each figure on slides and page to the markdown.
6. Compare the page and deck wherever they state the same fact.
7. Search all outputs for personal details that shouldn't be there.

After a fix, repeat the checks it affects.

## Versions

- Current files keep fixed names, such as `subject-deep-dive.html`, `subject-deep-dive-deck.pptx` and `subject-deep-dive-deck.pdf`, with any ending the person asks for.
- Before replacing them, copy the outgoing files to `archive/` with version and date, such as `subject-deep-dive-deck_v2_2026-01-31.pptx`.
- Keep `archive/VERSIONS.md`: version, date, slide count and what changed, with the current version marked.
- Before overwriting a file on someone's computer, check that they haven't changed it since you last saved it.

## Public version

Keep the public copy in its own subfolder and leave the private files untouched.

- Generalize people as the executive-role-fit skill describes. A changed name alone is not enough.
- Check visible text, speaker notes, alt text, document properties, page source and comments, link addresses, images and file names.
- Remove sources the person doesn't want named. Don't credit a finding to a different source: describe it generically, or drop it.
- If the folder is a Git repository, look at what is already committed, and tell the person exactly which files are safe to push. Remind them that history and commit email addresses become public too.

## Deliver

Lead with what was made and where it is. Then give the few caveats that affect trust: what is estimated, what is illustrative, and which date will make it out of date.