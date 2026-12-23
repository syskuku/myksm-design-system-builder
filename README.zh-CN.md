# MyKSM Design System Builder

[English](README.md) · **简体中文**

一个专为 DeepSeek Harness 等 Agent 运行时编写的 skill，用于把**设计文档、产品界面截图和代码文件**整理成一个完整、可切换主题的设计系统文档网页。

它把完整流程写进指令：输入取证 → 提取设计令牌与组件清单 → 规划信息架构 → 用 MyKSM 风格搭建页面 → 做可交互示例和空槽位 → 接入明暗主题与中英切换 → 浏览器验证 → 输出边界清楚的公开版本。

## 安装

```bash
git clone https://github.com/syskuku/myksm-design-system-builder.git
mkdir -p ~/.dsh/skills
cp -R myksm-design-system-builder ~/.dsh/skills/
```

在 DeepSeek Harness 中，skill 名称为 `myksm-design-system-builder`，会出现在可用 skill 列表里。

## 仓库内容

- [`SKILL.md`](SKILL.md)：触发条件、工作流程和质量标准。
- [`references/quality-gates.md`](references/quality-gates.md)：范围、无障碍、渲染证据和交付检查表。
- [`scripts/scan_design_sources.py`](scripts/scan_design_sources.py)：可选的纯标准库脚本，用来列出项目里的文档、疑似组件文件、颜色与 CSS 变量。

## 使用示例

> 用这些设计文档、截图和 `app/` 里的代码，为我的产品做一个完整的设计系统网页：保留全部组件目录，有证据的组件做可交互预览，没有完成或未授权的页面留成空槽位；使用卡其色 MyKSM 主题，支持明暗主题与中文/英文切换。

Skill 会引导 Agent 配合公开 starter 工作：仓库 [syskuku/MyKSM](https://github.com/syskuku/MyKSM)，在线示例：https://syskuku.github.io/MyKSM/

## 边界说明

**本仓库只有 skill 与辅助文件**，不包含 MyKSM 的完整私有设计、预览组件、图片或字体。

公开 starter 保留 **57 个组件槽位**，但只包含 **6 个完整示例**（Button、Checkbox、Switch、Badge、Tabs、Toast）；其余 51 个故意显示为空槽位。MyKSM 完整私有设计与品牌本身不开源。完整的代码/内容边界请阅读 starter 仓库的 [README](https://github.com/syskuku/MyKSM/blob/main/README.md)、[README.zh-CN.md](https://github.com/syskuku/MyKSM/blob/main/README.zh-CN.md) 与 `NOTICE.md`。

Skill 内容采用 MIT 许可证（见 `LICENSE`）；MyKSM 名称及私有设计内容不包含在该授权内。

## 相关链接

- 公开 starter 仓库：[syskuku/MyKSM](https://github.com/syskuku/MyKSM)
- 在线示例文档：[https://syskuku.github.io/MyKSM/](https://syskuku.github.io/MyKSM/)
