# Vibe Coding 全栈交付

> 文档驱动 × 任务拆解 × 证据闭环 —— 一套从 0 到 1 使用 AI 交付 Web/APP 双端全栈项目的完整方法论。

## 这是什么？

一个面向 AI 编码助手（Claude Code、Cursor、Codex 等）的技能文件（skill），定义了一套**以文件契约为核心**的全栈项目交付流程。

核心理念：**人是指挥官，文件系统是裁判，AI 是执行者。** 每一步执行前先创建目标文件，把决策、边界、标准、验收方式固化为机器可读文本，杜绝 AI 自由发挥。

## 快速开始

1. 将 `SKILL.md` 复制到你的 AI 编码工具的 skills 目录：

   ```
   # Claude Code
   ~/.claude/skills/vibe-coding-fullstack/SKILL.md

   # Codex
   ~/.agents/skills/vibe-coding-fullstack/SKILL.md
   ```

2. 在对话中提及"全栈交付"、"从零做项目"、"vibe coding"等关键词，AI 会自动加载该技能。

3. 开始前，先按技能文件中的「使用前配置」声明你的技术栈选择。

## 目录结构

```
vibe-coding-fullstack/
├── SKILL.md          # 技能文件（核心）
└── README.md         # 本文件
```

## 适用场景

- 从零开始的 Web + APP 双端全栈项目
- 5+ 功能模块的中大型项目
- 需要多人（人+AI）协作、需要可追溯交付证据的项目

不适用于快速原型、单平台项目、Bug 修复。

## License

MIT
