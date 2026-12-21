# Writing a Stasho memory page

Read this before you write any page for Stasho. The save steps are in `SKILL.md`.

Every page you save is **designed, drawn and alive**: it has a look made for its topic, at least one real diagram or chart, and motion. This is the default. The user does not have to ask for it, and a plain page of headings, paragraphs and bullet lists is not finished. The look itself is your call: there is no template. If this app has a design skill, use it too.

A short note is a smaller page, not a plainer one: a title, a sentence, one drawn and animated visual.

## Give the page its own look

Decide these four things before you write any HTML, from the topic itself (a trip, a market and a database migration should not look like the same page):

1. **A palette:** a page background, a text colour, one strong main colour and one accent, taken from the topic's world. Light or dark, whichever suits the topic: design one look and finish it. Use the main colour in large areas, such as a full-width header band or a coloured panel, not only on links.
2. **Type with contrast:** a big, confident title (about 36 to 60 px, smaller on narrow widths) against calm 16 to 18 px text. Outside fonts do not load, so pick a system stack with character: a serif such as Georgia or Charter, a rounded or a condensed face, a monospace for labels and data.
3. **A signature visual:** the one thing the reader will remember, drawn in SVG or CSS for this topic. **Draw the thing itself when it has a shape:** a jar whose dough rises through the day, a route over a map, a house in cross-section, a night drawn as a clock. Use boxes and arrows when the topic really is a system or a process with no shape of its own. It sits on the first screen and is large.
4. **Changing rhythm:** sections differ in shape. Mix a full-width band, a wide figure, two columns, a row of big numbers, a table, a quote. Two sections in a row do not use the same layout.

**Easy on the eye:** plenty of empty space, one idea per screen, lines of about 60 to 75 characters, few borders and shadows. Every text clearly stands out from what is right behind it (at least the WCAG AA contrast level for normal text), chart labels and text inside SVG included: dark text on light and mid-tone colours (orange, teal, yellow), white only on deep ones. Rich means well drawn, not crowded.

**Draw it instead of listing it.** Turn what the content already holds into a picture: numbers into bars or a line, dates into a timeline, steps into a flow, options into a comparison, parts into a map, before and after into two states side by side. Use only facts and numbers you really have; never invent data to fill a chart.

## How the reader should experience the page

1. **Get it at first sight.** The first screen shows the title, one or two sentences saying what this is, and the main diagram. Five seconds on the diagram should give the overall idea: about 5 to 9 boxes at the top level, short names, a clear direction of flow, related parts grouped by position or a light background. Inside a diagram, colour carries meaning: one colour per kind of part, one accent for the important path.
2. **Click a part to learn about it.** Every part of a diagram is clickable. A click shows its explanation in a detail panel next to or under the diagram (never a pop-up that hides the diagram): what it is, why it exists, how it connects to its neighbours, real names, paths and commands. The selected part is highlighted, and so are its connections. One part is selected when the page opens, so the panel is never empty.
3. **Zoom in for depth.** A part with its own inner structure opens a more detailed diagram of itself, with a clear way back ("back to overview"). Go from overview to part to internals, not everything at once.
4. **The overview never hides behind clicks.** Clicks add depth; they never gate the main story. Every box shows its name and one short line without clicking. A flow shows all its steps at once, numbered, not one step at a time behind Back and Next buttons.
5. **Easy to navigate.** Short sections in learning order: the big picture first, details later, a cheat sheet or glossary at the end. A sticky bar with section links when the page has more than about three sections. Headings say what the section answers.
6. **Easy to read.** Short sentences and common words, in the user's language. Explain a technical term in a few words the first time. Explain a hard part twice if it helps: once in plain words (an everyday comparison), once for experts (exact names). Generous spacing, a clear type scale, a comfortable line length.
7. **Clickable things look clickable.** A pointer cursor, a hover state and a focus ring; the keyboard works (Tab, then Enter or Space). A small hint such as "click any box" near the diagram.
8. **Real visuals.** Diagrams are HTML, CSS or SVG, never ASCII art. Commands and key snippets go in code blocks with a Copy button. Addresses are links.
9. **Facts that change name their source.** Versions, paths and values say which file, commit or command they came from, so the reader can check them again.

## What a diagram is

For a system or a process, a diagram is boxes connected by arrows, placed by how they relate. It is not a grid of cards.

- Place boxes in space to show their relationships: callers at the top, storage at the bottom, parts of one system together. Arrows show direction, and each arrow has a short label saying what travels along it.
- **Leave room for the arrows.** The gap between two boxes is wider than the label on its arrow plus the arrow head, usually 90 px or more. Labels sit above the line, clear of every box, line and other label. When a row does not fit, use fewer boxes per row or run the flow downwards; on narrow widths draw it top to bottom, so its text stays at 12 px or more on screen.
- A group is a tinted background with a small label. A colour legend sits under the diagram. The main path uses the accent colour and a thicker arrow.
- A sequence is still drawn as a path: steps linked by arrows in order, or swimlanes (one row per system, so you see where each step runs). A branch or fallback is a dashed side arrow, not one more card in the row.
- A list of steps belongs in a numbered list under a real diagram, not in place of one.

## Motion: every page has it

Motion makes the page feel alive and shows the reader where to look. Use at least these three kinds:

1. **Entrance, once, by itself.** The first screen arrives in order: title, summary, then the main visual draws itself (lines draw, bars grow, numbers count up, boxes appear along the flow). It is finished within about a second and a half. Further down, drawings and charts do the same, once, as they scroll into view. Text below the first screen is simply there: it never waits for a scroll or a script to appear.
2. **Flow in the main visual.** Something travels along the main path: dots moving along the arrows (drawn under the boxes, so they never cover text), a dashed line marching, a pulse on the live part. It may start by itself and repeat, slow and quiet, with a small Pause button beside it. One such loop on a screen; the rest of the page is still while people read.
3. **Response to the reader.** Hover, selection and opening a detail change smoothly (about 150 to 300 ms), so the eye follows what changed. A process with steps also gets a Play button that lights them up in order.

Make it smooth and safe:

- Animate `transform`, `opacity` and SVG `stroke-dashoffset`, with an ease-out curve. Motion never moves text the reader is already reading, and never flashes.
- **The page is complete without motion.** The normal styles show the finished state; only the animation starts from hidden or empty. If a script fails, or the page is printed, everything is still visible. Anything the motion shows is also written in the text.
- **Respect "reduce motion".** Put every animation inside a media query that asks for `prefers-reduced-motion` with the value `no-preference`, and check the same setting before a script animates anything.

## Rules of Stasho's page frame

Stasho shows each page in a locked-down frame. These are rules, not style:

- **One self-contained file.** CSS and script inline; images as inline SVG or `data:` addresses. No outside files, scripts or fonts: they will not load. The page must work offline.
- **Fits any width, no sideways scroll.** The frame is about 450 to 700 px wide in Stasho's preview and the full window when opened. Diagrams scale or reflow (`max-width: 100%`, SVG `viewBox`); the detail panel moves under the diagram on narrow widths; code blocks scroll on their own (`overflow-x: auto`).
- **Set explicit page colours** on `html` and `body`. A transparent background reads as white. Stasho reads the page's background: a page with one look is inverted when it does not match Stasho's theme (pictures stay as they are). A page can also offer both looks with `prefers-color-scheme` (then every colour, SVG text included, needs a value in both), which inside Stasho follows Stasho's own light or dark theme.
- **No browser storage.** `localStorage` and `sessionStorage` do not work in the frame. Keep state in script variables.
- **Do not take over the mouse wheel** or Ctrl / Cmd + wheel: Stasho uses them to scroll and zoom the frame. Zoom a diagram with + and − buttons or by clicking into a part.
- **No prompts for other AI apps** inside the page. The page is only the explanation.

## Make the page findable

Stasho builds the search text from the `<title>`, the `<meta name="description">` and the visible body text. It skips scripts, styles, buttons, SVG, `nav`, `footer`, and anything with the `hidden` attribute or `aria-hidden="true"`. So:

- Text that lives only in script data, inside an SVG or on a button cannot be found by search.
- Put the key facts in the `<meta name="description">`: one full paragraph with what it is, how it works, the key names and the traps.
- Write detail text in the HTML, and hide inactive panels with a CSS class rather than the `hidden` attribute, so they stay searchable.

## Check before saving

- [ ] The first screen has the title, a one-sentence summary and the main diagram; the idea is clear without clicking.
- [ ] Diagrams are boxes and labelled arrows placed by relationship, not a grid of numbered cards.
- [ ] Every diagram part is clickable and shows details next to or under the diagram; one is selected when the page opens.
- [ ] Every flow shows all its steps at once.
- [ ] The page has its own palette, a large title and a signature visual made for this topic; it could not be mistaken for a page about something else.
- [ ] Numbers, dates, steps and comparisons are drawn, not only listed, and nothing in a chart is invented.
- [ ] Go through every text in the drawings: it is readable on its background, touches no box, line or other label, and is not cut off at the drawing's edge.
- [ ] The page moves: an entrance, a flow in the main visual with Pause, smooth responses. Under "reduce motion", or with the script off, all of it is still there and readable.
- [ ] Nothing scrolls sideways at 450 px wide.
- [ ] Clickable things look clickable and work with the keyboard.
- [ ] `<title>` and `<meta name="description">` are filled in; key facts are not only in script or SVG.
- [ ] One file, no outside files, no browser storage, no wheel handlers, no prompt blocks.
