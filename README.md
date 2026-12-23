# MyKSM Design System Builder

[English](README.md) · [简体中文](README.zh-CN.md)

A dedicated DeepSeek Harness / agent skill for turning **design documents, product screenshots and code files** into a complete, themeable **design-system documentation website**.

It is deliberately more than a theme to copy. The skill requires **functional parity with the agreed component inventory**, an **original visual language derived from the user's product**, and **measured font matching**. MyKSM's public starter is an optional technical scaffold — not the appearance the agent should clone.

## What the skill enforces

- **Functional parity** — cover every agreed component with a real page: meaningful variants and states, an interactive preview, usage guidance, accessibility notes, an API draft and related entries. When the scope is the full manual, use the 57-type checklist in [`references/component-parity.md`](references/component-parity.md); directory slots alone are not parity.
- **Visual independence** — write a product-specific direction (audience, character, world, moments, signature) and replace the starter's khaki palette, mark, type, layout, demo copy and preview styling with that direction. Name-swap test: the result must not still read as MyKSM.
- **Font matching** — read the real family, weight, size, line-height and CJK/Latin coverage from code, docs and screenshots; use the actual face with permission, an official webfont, or a documented closest substitute; load every weight in use and verify computed fonts and network loading in the browser.
- **Honest public scope** — an unauthorised or unevidenced slot may stay visible as an **Empty slot**; it must never be counted as a finished demo. A public starter does not have to publish the private design in full.

## Install

Copy this repository (or its `myksm-design-system-builder` folder) into your skill directory:

```bash
git clone https://github.com/syskuku/myksm-design-system-builder.git
mkdir -p ~/.dsh/skills
cp -R myksm-design-system-builder ~/.dsh/skills/
```

In DeepSeek Harness the skill appears in the skill catalog as `myksm-design-system-builder`. Other agent runtimes that read `SKILL.md` folders can use the same files.

## What it contains

- [`SKILL.md`](SKILL.md) — the workflow, originality rules, 57-type parity gate and font-matching procedure.
- [`references/component-parity.md`](references/component-parity.md) — the eight-family, 57-component functional checklist. It is not a visual spec and contains no private design content.
- [`references/quality-gates.md`](references/quality-gates.md) — scope, independence, typography, accessibility, render evidence and hand-over checks.
- [`scripts/scan_design_sources.py`](scripts/scan_design_sources.py) — optional stdlib-only helper that lists docs, candidate components, colours and CSS variables in a project.

## Example usage

> Build a complete design-system website for my product from these design docs, screenshots and the code in `app/`. Derive a fresh visual direction from my product rather than copying MyKSM or my private draft. Match the source fonts and weights and record any substitutes. Cover all components in the full inventory with interactive previews, variants and states, usage, accessibility and API drafts; keep the light/dark and Chinese/English switches.

The skill points to the public starter: [syskuku/MyKSM](https://github.com/syskuku/MyKSM) — live demo: https://syskuku.github.io/MyKSM/

The public starter shows the wiring: routing, search, theme/language state and three voice variants. It contains **six complete sanitized demo pages** (Button, Checkbox, Switch, Badge, Tabs, Toast) and **51 intentional Empty slots** out of 57. Its live demo loads **MiSans as an online webfont** (open-source npm package via jsDelivr; Apache-2.0); it is not a visual template for your own design. Use the starter's structure only if it helps, and replace its visual layer.

## Repository boundary

This repository contains **only the skill and its helper files**. No MyKSM full design, private previews, images or proprietary fonts are included.

The public starter has 57 component slots but only six complete demo components; the other 51 are intentionally empty. The full private MyKSM design and brand are not open-sourced. See the starter's [README](https://github.com/syskuku/MyKSM/blob/main/README.md), [README.zh-CN.md](https://github.com/syskuku/MyKSM/blob/main/README.zh-CN.md) and `NOTICE.md` for the exact code/content boundary.

The skill content is released under the MIT License (`LICENSE`). The MyKSM name and the private design content are not part of that grant.

## 简体中文

请阅读 [README.zh-CN.md](README.zh-CN.md)。
