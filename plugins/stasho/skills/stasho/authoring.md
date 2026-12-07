# Writing a Stasho memory page

Read this before you write any page for Stasho. The save steps are in `SKILL.md`.

There is no template and no fixed look. Choose the layout, colours and diagrams that fit the topic. The principles below say what a good page does; how it looks is your call. If this app has a design skill, use it so the page looks designed, not generic.

A short note needs less than a full page: a title, a sentence, one diagram or code block. The same rules apply.

## How the reader should experience the page

1. **Get it at first sight.** The first screen shows the title, one or two sentences saying what this is, and the main diagram. Five seconds on the diagram should give the overall idea: about 5 to 9 boxes at the top level, short names, a clear direction of flow, related parts grouped by position or a light background. Colour carries meaning (one colour per kind of part, one accent for the important path), not decoration.
2. **Click a part to learn about it.** Every part of a diagram is clickable. A click shows its explanation in a detail panel next to or under the diagram (never a pop-up that hides the diagram): what it is, why it exists, how it connects to its neighbours, real names, paths and commands. The selected part is highlighted, and so are its connections. One part is selected when the page opens, so the panel is never empty.
3. **Zoom in for depth.** A part with its own inner structure opens a more detailed diagram of itself, with a clear way back ("back to overview"). Go from overview to part to internals, not everything at once.
4. **The overview never hides behind clicks.** Clicks add depth; they never gate the main story. Every box shows its name and one short line without clicking. A flow shows all its steps at once, numbered, not one step at a time behind Back and Next buttons.
5. **Easy to navigate.** Short sections in learning order: the big picture first, details later, a cheat sheet or glossary at the end. A sticky bar with section links when the page has more than about three sections. Headings say what the section answers.
6. **Easy to read.** Short sentences and common words, in the user's language. Explain a technical term in a few words the first time. Explain a hard part twice if it helps: once in plain words (an everyday comparison), once for experts (exact names). Generous spacing, a clear type scale, a comfortable line length.
7. **Clickable things look clickable.** A pointer cursor, a hover state and a focus ring; the keyboard works (Tab, then Enter or Space). A small hint such as "click any box" near the diagram.
8. **Real visuals.** Diagrams are HTML, CSS or SVG, never ASCII art. Commands and key snippets go in code blocks with a Copy button. Addresses are links.
9. **Facts that change name their source.** Versions, paths and values say which file, commit or command they came from, so the reader can check them again.

## What a diagram is

A diagram is boxes connected by arrows, placed by how they relate. It is not a grid of cards.

- Place boxes in space to show their relationships: callers at the top, storage at the bottom, parts of one system together. Arrows show direction, and each arrow has a short label saying what travels along it.
- A group is a tinted background with a small label. A colour legend sits under the diagram. The main path uses the accent colour and a thicker arrow.
- A sequence is still drawn as a path: steps linked by arrows in order, or swimlanes (one row per system, so you see where each step runs). A branch or fallback is a dashed side arrow, not one more card in the row.
- A list of steps belongs in a numbered list under a real diagram, not in place of one.

## Motion: only where it explains

Interactive comes first. Motion is optional, and it earns its place only when it shows something a still picture cannot.

- **Good uses:** the steps of a flow lighting up in order, or a dot running once along each arrow, when the reader presses Play; a short, smooth change when a detail opens, so the eye follows where it went.
- **Never:** decoration that loops forever, motion that starts by itself and moves the layout, or a fact that only the animation carries. Everything the motion shows must also be written in the text.
- **Respect "reduce motion".** Put every animation inside `@media (prefers-reduced-motion: no-preference) { ... }`, or stop it under `prefers-reduced-motion: reduce`. With motion off, the page must still make full sense.
- **Keep it light.** CSS transitions and animations, or a few lines of script. One moving thing at a time, about a second or less per change, and a way to replay it.

## Rules of Stasho's page frame

Stasho shows each page in a locked-down frame. These are rules, not style:

- **One self-contained file.** CSS and script inline; images as inline SVG or `data:` addresses. No outside files, scripts or fonts: they will not load. The page must work offline.
- **Fits any width, no sideways scroll.** The frame is about 450 to 700 px wide in Stasho's preview and the full window when opened. Diagrams scale or reflow (`max-width: 100%`, SVG `viewBox`); the detail panel moves under the diagram on narrow widths; code blocks scroll on their own (`overflow-x: auto`).
- **Set explicit page colours** on `html` and `body`. A transparent background reads as white. Stasho reads the page's background: a page with one look is inverted when it does not match Stasho's theme (pictures stay as they are). A page can also offer both looks with `prefers-color-scheme`, which inside Stasho follows Stasho's own light or dark theme.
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
- [ ] Any motion explains something, is also said in text, and stops under "reduce motion".
- [ ] Nothing scrolls sideways at 450 px wide.
- [ ] Clickable things look clickable and work with the keyboard.
- [ ] `<title>` and `<meta name="description">` are filled in; key facts are not only in script or SVG.
- [ ] One file, no outside files, no browser storage, no wheel handlers, no prompt blocks.
