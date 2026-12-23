# MyKSM Design System Builder

[English](README.md) · [简体中文](README.zh-CN.md)

A dedicated DeepSeek Harness / agent skill for turning **design documents, product screenshots and code files** into a complete, themeable **design-system documentation website**.

The skill guides an agent through the full workflow: source inventory → token and component extraction → information architecture → MyKSM-style webpage → interactive demos and empty slots → theme/language switches → browser verification → a sanitized open-source hand-over.

## Install

Copy this repository (or its `myksm-design-system-builder` folder) into your skill directory:

```bash
git clone https://github.com/syskuku/myksm-design-system-builder.git
mkdir -p ~/.dsh/skills
cp -R myksm-design-system-builder ~/.dsh/skills/
```

In DeepSeek Harness the skill appears in the skill catalog as `myksm-design-system-builder`. Other agent runtimes that read `SKILL.md` folders can use the same files.

## What it contains

- [`SKILL.md`](SKILL.md) — the main workflow and trigger description.
- [`references/quality-gates.md`](references/quality-gates.md) — scope, accessibility, verification and hand-over checklist.
- [`scripts/scan_design_sources.py`](scripts/scan_design_sources.py) — optional stdlib-only helper that lists docs, candidate components, colors and CSS variables in a project.

## Example usage

> Build a complete design-system website for my product using the design docs, these screenshots and the code in `app/`. Include the full component directory, interactive previews where evidence exists, and leave unsupported pages as empty slots. Use a khaki MyKSM theme with light/dark and Chinese/English switches.

The skill directs the agent to the public starter: [syskuku/MyKSM](https://github.com/syskuku/MyKSM) — live demo: https://syskuku.github.io/MyKSM/

## Repository boundary

This repository contains **only the skill and its helper files**. No MyKSM full design, private previews, images or fonts are included.

The public starter has **57 component slots** but only six complete demo components (Button, Checkbox, Switch, Badge, Tabs, Toast); the other 51 are intentionally empty. The full private MyKSM design and brand are not open-sourced. See the starter's [README](https://github.com/syskuku/MyKSM/blob/main/README.md) and `NOTICE.md` for the exact code/content boundary.

The skill content is released under the MIT License (`LICENSE`). The MyKSM name and the private design content are not part of that grant.

## 简体中文

请阅读 [README.zh-CN.md](README.zh-CN.md)。
