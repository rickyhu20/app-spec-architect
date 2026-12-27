# app-spec-architect（应用需求与架构引导师）

[English](README.md) | **简体中文**

> 在写下第一行代码之前，先让 AI 变成你的「技术合伙人」。

`app-spec-architect` 是一个面向 AI 编程助手（Claude Code / Codex / Antigravity / Cursor 等）的 Agent Skill。通过分阶段引导提问、边界锁定、UI-First 视觉对齐与交付物拆解，将模糊的应用想法转化为无歧义的 `SPEC.md` 与分步开发指令（Phase 1～3）。

## 为什么需要它？

直接对 AI 说「帮我做个极简、好用的 XX 应用」，通常会发生三件事：

- UI 充满塑料工程原型感
- 需求越跑越偏，堆满第一版用不到的功能
- 遇到平台或权限限制时，AI 静默降级交差，最后全得推倒重来

`app-spec-architect` 用 **7 条硬护栏**和 **4 个阶段**，把这些问题拦截在编码之前。

## 核心特性

- **严禁提前写代码**：确认最终视觉方案与 `SPEC.md` 前，不写任何业务功能代码。
- **拒绝信息轰炸**：每轮严格控制在 3～4 个核心问题，每个问题附带 `[推荐]` 默认选项，支持回复「按推荐来」或触发 Fast-track 快速通道。
- **对抗模糊形容词**：把「极简」「好用」「智能」「高级」翻译为具体的交互行为、状态变化与视觉参数。
- **工程性价比纠偏**：及时指出「实现成本极高、体验收益很低」的需求，并收进 `Anti-Scope`。
- **UI-First 视觉对齐**：支持参考图复刻、成熟产品对标，或在编码前先生成 2～3 套带 Hex 色值/圆角/字号的静态预览稿供选择。
- **严禁静默降级**：任何环节发现已约定功能受限于平台机制、权限或技术条件无法完全实现，必须当场停下说明原因、影响边界与替代方案。
- **静默探测工作区**：开聊前自动检查已有代码底座，有则直接沿用，跳过重复选型。

## 工作流（Workflow）

1. **Step 0 — 静默探测工作区**：检查目录与配置文件（`package.json`、`pyproject.toml`、`Cargo.toml` 等）。
2. **阶段一 — 核心闭环与运行形态**：确认核心路径、Anti-Scope 与运行形态（Web / 小程序 / 插件 / 桌面或 CLI）。
3. **阶段二 — 数据结构、外部依赖与边界状态**：对齐核心实体、存储方案、外部 API 与空状态/异常/反馈。
4. **阶段三 — 视觉锚点、UI 预览与技术栈**：通过截图、对标产品或静态预览稿锁定视觉规范，并确定开发栈与响应式要求。
5. **阶段四 — 交付物生成与交接**：输出两份可直接落地的文档：
   - `SPEC.md`：定位、MVP 路径、Anti-Scope、数据结构、外部依赖、视觉规范、边界状态、技术栈与可勾选验收清单。
   - **分步开发指令（Phase 1～3）**：骨架与数据层 → UI 与交互打磨 → 自测与边界修复。

## 目录结构

```text
app-spec-architect/
├── SKILL.md                 # Skill 核心定义、护栏与 4 阶段工作流
├── references/
│   └── templates.md         # SPEC.md 与 Phase 1～3 标准交付物模板
├── README.md                # 英文说明文档
├── README.zh-CN.md          # 中文说明文档
└── LICENSE
```

## 安装与使用

将本仓库克隆到你的项目或全局 Skills 目录中：

```bash
# 项目级（以 .agents/skills 为例）
git clone https://github.com/rickyhu20/app-spec-architect.git .agents/skills/app-spec-architect

# 或 Claude Code 全局目录
git clone https://github.com/rickyhu20/app-spec-architect.git ~/.claude/skills/app-spec-architect
```

然后在支持 Agent Skills 的工具中，直接描述你的应用想法即可触发，例如：

- 「我想做一个本地用的剪贴板历史管理工具，先帮我理需求和架构」
- 「从 0 到 1 帮我设计一个轻量番茄钟 Web 应用，先写 SPEC」

> **不适用场景**：需求已完全明确、仅需修改现有代码、局部 Bug 修复或纯技术问答。

## License

MIT © [rickyhu20](https://github.com/rickyhu20)
