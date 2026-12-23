---
name: myksm-design-system-builder
description: Build an original, themeable design-system documentation website from design docs, product screenshots and source code. Use when the user asks for a full component manual, interactive previews, a token/font extraction, or a site covering the 57-component inventory. The public MyKSM starter is an optional technical scaffold — not a look to copy.
description_zh: 从设计文档、界面截图与代码文件生成原创风格的完整设计系统文档网页；覆盖全部组件清单与交互能力，并做字体匹配。公开 MyKSM starter 只作结构脚手架，不复制它的视觉风格。
description_en: Build an original, complete design-system documentation site with component parity and matched typography from your own evidence.
version: 1.1.0
display_name: MyKSM 设计系统网页构建
display_name_en: MyKSM Design System Builder
visibility: public
---

# MyKSM Design System Builder

Turn **design documents + product screenshots + code files** into a complete, browsable design-system website. The default delivery is a dependency-free static site with a component directory, interactive previews, light/dark themes, language switching and optional design-voice variants.

Two commitments outrank everything else:

1. **Functional parity.** Cover the agreed component inventory completely: every component gets a page with its meaningful variants, states, interaction rules, usage guidance, accessibility notes and an API draft. Parity means the same capability and coverage — not copied copy, pixels or code.
2. **An original visual language and faithful typography.** Build the visual direction from the user's evidence, not from this skill's examples. Match the source typefaces, weights, metrics and character coverage as closely as the licence allows, and prove which fonts actually rendered.

The public **MyKSM starter** lives at `https://github.com/syskuku/MyKSM` (live demo: `https://syskuku.github.io/MyKSM/`). Treat it as an optional, working **technical scaffold**: routing, component-slot data shape, search, state and tests. **Do not copy its khaki palette, brand mark, typography, layout or demo copy as your own design.** If the user explicitly asks for the MyKSM house style, follow that request; otherwise replace the visual layer and make the new site clearly belong to the user's product.

## 0. Clarify only what blocks the build

Ask for:

- Which design system, which deliverables and which sources are canonical. Default precedence: **code for current behaviour → screenshot for visible layout → docs for intent.** State assumptions instead of inventing values.
- Which material may go public. For a **public starter**, never copy a private design wholesale: keep all component slots but show the unauthorised or not-yet-evidenced pages as honest **Empty slot** pages (recommended), or replace them with clearly original demos. A complete private/own build needs real pages for every component in scope.
- Brand/name/language and whether the user wants a light/dark theme, language switch or design-voice variants. If they ask for an independent design, choose a direction from their product — do not inherit MyKSM's defaults.

## 1. Commit to a direction and a parity target

Before drawing, write these five short lines for the user's product:

- **Product / audience:** who reads this manual and what they must know or do.
- **Character:** two or three specific qualities (not “modern” or “clean”).
- **World:** the material, place or metaphor that sets the palette and imagery.
- **Moments:** where richness belongs — usually one strong cover/overview and the live component stages.
- **Signature:** one small, repeatable product-specific detail. Omit rather than fake one.

Then write the **visual independence statement**: what the new direction does differently from the public starter and from any private reference; how colours, type, shape, rhythm, layout and motion each express it. A good test: replace the product name on the page; if the exact same MyKSM-looking page would fit any product, the direction is not independent yet.

Use **[`references/component-parity.md`](references/component-parity.md)** as the functional checklist whenever the user asks for “all components” or the 57-component scope. The checklist is a capability manifest, not a visual template. Record a `demo-ready / private / empty` status for every row; a directory of slots alone is not parity. Claim a complete build only when every in-scope row has a real page and verification evidence.

## 2. Inventory the evidence

1. **Docs:** walk the tree; extract names, categories, purpose, usage rules, variants, states and accessibility guidance. Record the source file/paragraph for each item.
2. **Screenshots:** inspect full-size images. Record visible states (default / hover / focus / disabled / error), geometry, icons, density, copy and type clues. Measure where exact pixels matter; never estimate silently.
3. **Code:** read component files, token definitions, theme files and tests. Treat CSS custom properties, enums and tests as hard evidence. Inspect at least the entry points, token source, one component implementation and one state test.

The optional helper lists candidate sources, colours and component-like files:

```bash
python scripts/scan_design_sources.py <project-root> --json design-sources.json
```

It is a starting point, not a substitute for reading the sources.

## 3. Extract the design language — and match the fonts

### Tokens

- Colours → semantic CSS variables (`--bg`, `--surface`, `--ink`, `--ink-soft`, `--accent`, `--accent-deep`, `--accent-soft`, `--line`, `--green`, `--red`, …). One accent, one neutral ramp; check text contrast (≥4.5:1 normal, ≥3:1 large/UI boundaries).
- Type → display / section / title / body / caption roles with explicit size, line-height, weight and tracking. Record responsive clamps.
- Space, radius and shadow → a small scale on a consistent grid. Keep interactive hit areas ≥44dp where practical.
- Themes → override semantic variables under `html[data-theme="dark"]`; keep live preview stages light with their own variable reset when needed.
- Language → `data-lang="en"` + a chrome dictionary and structural metadata translations. Hide secondary Chinese labels in English mode. Machine translations are drafts and must be marked for review.
- The project's existing tokens and accepted brand win over any default in this skill. Never fabricate design rules to force the starter's appearance.

### Font matching (hard gate)

Do this early; typography drives contrast, line wrapping and the whole character of the page.

1. **Identify the source fonts.** Collect `fontFamily` / `font` / tokens / `@font-face`, heading and body weights, sizes, line-heights, letter-spacing, OpenType features and numeric style. Use screenshots for stroke contrast, width, x-height and CJK/Latin pairing. Also identify fallback order and the glyphs that must exist (Chinese punctuation, digits, Latin).
2. **Use the closest lawful match per role.** Exact font when the user has rights, otherwise a documented alternative chosen for classification, proportions, stroke contrast, width, weight range and glyph coverage. Prefer an official online webfont or a licensed webfont package. Never redistribute a font file without its licence; state the licence and source in README/NOTICE.
3. **Load the weights the design actually uses.** Do not load only one 400 file and rely on browser faux-bold when distinct weights exist. Prefer a variable font or one CSS/font-face per real weight (for example 400/500/600/700/900). Set family names and fallback stacks in `--font-body`, `--font-display`, `--font-code` as needed. Do not suggest a font family that is not loaded.
4. **Verify what rendered.** Wait for `document.fonts.ready`; check key selectors with `getComputedStyle(...).fontFamily` and `document.fonts.check(...)`; confirm network requests for the CSS and font files are 200. Capture title/body/button metrics. Test Chinese + Latin text, digits, punctuation and weights. Check 390px wrapping and overflow. Record exact matches, substitutes and their trade-offs in the coverage ledger.
5. **The demo must stay legal and online when hosted.** For GitHub Pages, use an online, attributed web font (e.g. the open MiSans npm package via jsDelivr) rather than a private local font. Do not commit unbundled proprietary font files into a public repo. README/NOTICE must tell readers which fonts load, from where and under what licence.

## 4. Build the coverage ledger and information architecture

Create one row per component: `name | category | docs | screenshot | code | demo-ready | typography notes`. Deduplicate aliases. Start from the user's inventory; if they ask for the 57-component manual, use the canonical rows in `references/component-parity.md`.

Do not borrow another product's copy or assets. Public generic component names (Button, Dialog, …) may be used for the directory; write descriptions, examples, visuals and API drafts for the user's own product. If a component's behaviour is uncertain, say so and mark the missing evidence rather than inventing completeness.

## 5. Assemble the page

If you use the public MyKSM starter, start from its **wiring** and replace what makes it MyKSM:

- `index.html` — shell: brand, topbar, sidebar, search dialog, toast region.
- `app.js` — hash router (`#/overview`, `#/category/<id>`, `#/components/<slug>`, `#/variants`), directory, search, preferences, TOC.
- `data.js`, `data-en.js`, `ui-en.js` — categories + component slots and metadata.
- `previews.js` — only fully implemented demos.
- CSS (`styles.css`, your own theme layer, `demo.css`) — doc shell, themes and per-demo stages. **Replace the visual layer for an independent design.** You may change layout, marks, radii, motion and imagery; keep only the route/state contract you need.

A complete component page has: large title + description; badges/meta; **interactive preview with Preview/Code tabs**; meaningful variants and states; usage guidance; accessibility notes; an API *draft* labelled as such; related components; previous/next. Empty-slot pages keep the directory entry and title, and clearly say the page is yours to fill — no fake preview or copied design.

Required shell UX:

1. Overview cover + category overview + how-to-read + honest scope/boundary statement.
2. Search across all slots (Ctrl/⌘K); arrow keys, Enter, Escape.
3. Light/dark theme switch (persisted where storage is allowed) and a ZH/EN switch when language parity is asked for. Do not spend that slot on an unrelated external link.
4. An original variants page showing a few voices of the *same* design, with token notes — not copies of MyKSM's variants.
5. Responsive 390px layout; visible focus; semantic roles for tabs, dialogs and forms; reduced-motion handling.

Never claim an API draft is a published API. Never claim a preview is production UI.

## 6. Prove it

- Serve locally (`python -m http.server 8080`) and check the live site at ~1440×1000 and ~390×844: no horizontal overflow, clipped text, console errors or missing assets.
- Exercise **every implemented preview**: buttons, inputs, menus, overlays, keyboard paths and focus labels.
- In both themes and languages, test overview, a category, a complete component and the variants page; confirm switching back restores the prior state.
- Verify all routes: completed rows render real previews; empty slots show the empty state; deep links refresh correctly.
- Run the font checks above and record computed font-family, loaded families/weights, source URLs and fallbacks.
- If hosted in Artideck, run `adeck check --artifact html/<artifact-id>` with browser runtime evidence.
- Capture the overview, one interactive component and the variants page at desktop; at least the overview at 390px.

## 7. Package the hand-over

Include README(s), LICENSE (code) and NOTICE that separates code from brand/private design. Do not copy the full private manual, private previews, font files or images into a public starter. If this skill is maintained in its own repo, link to it from the starter README instead of duplicating it. Describe in README: live URL, repo URL, fonts + licence/source, what is fully demoed, what is intentionally empty, design independence, tests and anything not verified.
