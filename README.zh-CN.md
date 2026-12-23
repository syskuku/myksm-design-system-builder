# MyKSM Design System Builder

[English](README.md) · **简体中文**

一个专为 DeepSeek Harness 等 Agent 运行时编写的 skill：把**设计文档、产品界面截图和代码文件**整理成一个完整、可切换主题且原创的设计系统文档网页。

它不是换皮模板。这个 skill 同时要求：**覆盖约定的完整组件清单**、**从用户产品出发建立独立视觉语言**、**按证据匹配字体**。MyKSM 公开 starter 只能作为可选的工程脚手架，不是要照抄的外观。

## 这个 skill 强制什么

- **功能对齐** — 每个约定组件都要有真实页面：有意义的变体与状态、可交互预览、用法、无障碍、API 提案与关联条目。若范围是完整手册，以 [`references/component-parity.md`](references/component-parity.md) 里的 8 族 57 类型为检查表；一个目录或空槽位不等于完成。
- **视觉独立** — 从产品、受众、性格、世界观、重点时刻与标志细节写出明确设计方向，再用它替换 starter 的卡其配色、标志、字体、版式、示例文案和预览样式。名称替换测试：把产品名换掉后，页面不应仍像一份 MyKSM 手册。
- **字体匹配** — 从代码、文档、截图提取真实字体家族、字重、字号、行高及中文/西文覆盖；有授权时用原字体，否则使用官方在线字体或记录最接近的替代字体；设计实际使用的字重都要加载，并用浏览器核对计算字体、字重与网络加载。
- **诚实公开边界** — 未获授权或没有证据的槽位可以保留为 **Empty slot**，但绝不能算作完成示例；公开 starter 不需要把私有设计全部开源。

## 安装

```bash
git clone https://github.com/syskuku/myksm-design-system-builder.git
mkdir -p ~/.dsh/skills
cp -R myksm-design-system-builder ~/.dsh/skills/
```

在 DeepSeek Harness 中，skill 名称为 `myksm-design-system-builder`，会出现在可用 skill 列表里。

## 仓库内容

- [`SKILL.md`](SKILL.md) — 完整流程、原创性规则、57 类型覆盖要求、字体匹配步骤与质量门。
- [`references/component-parity.md`](references/component-parity.md) — 8 族 57 个组件的功能覆盖检查表；不是视觉规格，也不含私有设计。
- [`references/quality-gates.md`](references/quality-gates.md) — 范围、独立设计、字体、无障碍、渲染证据与交付核对。
- [`scripts/scan_design_sources.py`](scripts/scan_design_sources.py) — 可选的纯标准库项目扫描器，列出文档、疑似组件文件、颜色与 CSS 变量。

## 使用示例

> 用这些设计文档、截图和 `app/` 里的代码，为我的产品做一个完整的设计系统网页。请根据我的产品推导独立的视觉方向，不要照抄 MyKSM 或我的私有草稿；匹配原字体与字重并记录替代字体。覆盖完整清单里的所有组件，包含可交互预览、变体与状态、用法、无障碍与 API 提案；保留明暗主题和中英文切换。

Skill 会引导 Agent 使用公开 starter：[syskuku/MyKSM](https://github.com/syskuku/MyKSM)，在线示例：https://syskuku.github.io/MyKSM/

公开 starter 展示了工程接线：hash 路由、搜索、主题/语言状态与三种设计语气变体。它包含 **6 个完整的脱敏示例页面**（Button、Checkbox、Switch、Badge、Tabs、Toast）和 **51 个故意留空的 Empty slot**（共 57 个槽位）。在线示例的字体使用**在线 MiSans**（开源 npm 包，经 jsDelivr 加载，Apache-2.0）；它是字体接入示例，不是让你复刻的视觉模板。可使用 starter 的结构，但视觉层应由你的来源重新设计。

## 与旧版 skill 的差别（v1.1）

- 新增「功能对齐 vs 独立视觉」的明确约束与名称替换测试。
- 新增 57 类型覆盖清单，避免把 6 个示例 + 51 个空槽位误报为完整组件库。
- 新增字体匹配硬门：来源取证、字重加载、合法在线字体、`document.fonts` 与 computed-style 验证、替代说明。
- 公开 starter 的在线示例改为在线 MiSans，并在 README/About 写清来源、许可与边界。

## 边界说明

**本仓库只有 skill 与辅助文件**，不包含 MyKSM 的完整私有设计、预览组件、图片或私有字体。

公开 starter 保留 **57 个组件槽位**，但只包含 **6 个完整示例**；其余 51 个是 Empty slot。MyKSM 完整私有设计与品牌本身不开源。代码/内容边界见 starter 仓库的 [README](https://github.com/syskuku/MyKSM/blob/main/README.md)、[README.zh-CN.md](https://github.com/syskuku/MyKSM/blob/main/README.zh-CN.md) 与 `NOTICE.md`。

Skill 内容采用 MIT 许可证（见 `LICENSE`）；MyKSM 名称及私有设计内容不包含在该授权内。

## 相关链接

- 公开 starter 仓库：[syskuku/MyKSM](https://github.com/syskuku/MyKSM)
- 在线示例文档：[https://syskuku.github.io/MyKSM/](https://syskuku.github.io/MyKSM/)
- Skill 仓库：[syskuku/myksm-design-system-builder](https://github.com/syskuku/myksm-design-system-builder)
