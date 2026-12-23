# Quality gates for a MyKSM-style design-system page

Use this alongside SKILL.md when the page is ready for review.

## Scope and truthfulness

- [ ] Every named component from the agreed inventory exists in the directory.
- [ ] When the agreed scope is the full manual, all **57 types in `references/component-parity.md`** have been accounted for in a coverage ledger, with an honest state for each row.
- [ ] A “complete” component has a real page, meaningful interactive states and verification evidence; a slot or Empty-slot page is reported as structural coverage, never as a finished component.
- [ ] Full interactive pages appear only for components with permission + evidence + real demos.
- [ ] Other slots are visibly empty ("Empty slot"), not fake placeholders with invented copy.
- [ ] Every API example is labelled a proposal/草稿 unless the code shows it already exists.
- [ ] No vendor name, logo or documentation copy appears without permission.
- [ ] Private designs, full preview libraries, fonts and artwork are absent from the public export unless the user explicitly licensed them.

## Visual independence and parity

- [ ] The site has an explicit design direction written from the product's audience, character, world, moments and one signature detail.
- [ ] Unless the user asked for MyKSM's house style, the khaki palette, brand mark, typography, page layout, preview canvases, variants and sample copy have been replaced with the user's own direction.
- [ ] Name-swap test: replacing the product name would not leave an exact MyKSM-looking page.
- [ ] The new visual language still supports every agreed component capability: variants, states, interactive preview, usage, accessibility, API draft and related links.
- [ ] The page does not present the public MyKSM starter's six complete examples as parity for a 57-component claim.

## Source fidelity

- [ ] Code-derived tokens/sizes include source path + line/selector.
- [ ] Screenshot-derived values note the image and measured coordinates.
- [ ] Docs-derived rules link to section/paragraph.
- [ ] Conflicts have a stated precedence (code behaviour → screenshot appearance → docs intent).
- [ ] Font evidence is recorded: source declaration or screenshot observation, family, each weight actually used, size/line-height/tracking and CJK/Latin coverage.

## Typography and font loading

- [ ] Every type role (display / section / title / body / caption, and code if used) names the chosen family, weight and fallback stack.
- [ ] Font choice is lawful: the actual face with permission, an official webfont, or a documented closest substitute. No unpublished proprietary font files are copied into a public repository.
- [ ] All weights used by the design are loaded (variable font range or one face per weight); do not rely on faux-bold for a weight that exists in the source.
- [ ] Online font sources for a hosted demo are public, attributed and stated with their licence in README/NOTICE (for example MiSans from its open npm package via a CDN).
- [ ] The browser shows the chosen families in the computed styles of headings, body and buttons; `document.fonts.ready` completed and key fonts pass `document.fonts.check(...)`.
- [ ] The network responses for the font CSS and the used WOFF2/WOFF files are successful (no 404/blocked fallback), and Chinese, Latin, digits and punctuation render from the matched face.
- [ ] Desktop and 390px wrapping, line breaks and clipping were compared with the reference after fonts loaded; substitutions and remaining differences are stated.

## Interaction and accessibility

- [ ] Every interactive control works with mouse and keyboard.
- [ ] All focusable controls have visible focus (`:focus-visible`).
- [ ] Inputs/labels are associated; icons-only buttons have `aria-label`; toggles use `aria-pressed`/`aria-checked`.
- [ ] Dialogs/tabs use the correct roles, tab semantics or labelled regions where implemented.
- [ ] Live preview stages meet ≥4.5:1 for normal text; default-accent filled elements use white text as requested.
- [ ] `prefers-reduced-motion` is respected through CSS media query where animations exist.

## Render evidence

Run in a real browser at 1440×1000 and 390×844:

- [ ] No horizontal page overflow.
- [ ] Preview canvases do not clip content horizontally at 390px.
- [ ] No runtime exceptions or failed assets (including favicon).
- [ ] Theme light ↔ dark: docs readable; live stage remains legible.
- [ ] Language ZH ↔ EN: routes, headings, titles, search placeholder and metadata switch; switching back restores Chinese.
- [ ] Every slot route opens; empty slots do not show a fake preview.
- [ ] Refresh/deep-link with `#/components/<slug>` works.
- [ ] If hosting via Artideck, `adeck check --artifact html/<id>` is clean.
- [ ] Typography was re-checked after theme and language changes: heading/body/button computed font families, loaded weights and fallback fonts are as documented.
- [ ] The same production build was checked at the live GitHub Pages URL after deployment (or the unverified status is stated).

## Hand-over

- [ ] README states: included demos, empty slots on purpose, run command, file map, license/code-content boundary.
- [ ] README(s) describe the independent visual direction, the 57-row coverage ledger semantics and the font families with their source/licence.
- [ ] Public demo font loading is online and legal; README/NOTICE no longer claim a font-free page once a web font is linked.
- [ ] The GitHub repository homepage points at the live demo, and both README(s) link to it.
- [ ] About description uses the user-facing language and explains the public starter / private-design boundary in the README.
- [ ] LICENSE and NOTICE match the actual content (public code only, no private design grant).
- [ ] GitHub repository is public only after the user asked for open source.
- [ ] Installed skill copy is identical to the repository copy (if installed globally).
