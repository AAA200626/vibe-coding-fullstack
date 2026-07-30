---
name: vibe-coding-fullstack
description: Use when starting a full-stack Web+APP project from scratch and the user wants a document-driven, evidence-closed-loop delivery process with rigid task decomposition. Triggers on phrases like "从零做一个项目", "全栈交付", "vibe coding", or when the user describes a multi-module app needing both Web and mobile. NOT for quick prototypes, single-platform projects, or bug fixes.
---

# Vibe Coding 全栈交付

## 核心理念

**文档驱动 × 任务拆解 × 证据闭环。** 全程以文件契约约束 AI 执行，不靠自由发挥。

### 三角色契约

| 角色 | 谁 | 职责 |
|------|----|------|
| 指挥官 | 人 | 决定需求取舍、架构方向、任务启停、结果裁决 |
| 裁判 | 文件系统 | 统一标准、限制范围、承载历史决策 |
| 执行者 | AI（Claude Code 等） | 编写代码、执行检查、生成交付证据 |

**铁律：AI 严禁自行猜测需求。** 所有歧义由人工裁决后写入文件标注编号，形成后续所有任务的唯一需求源。

## 使用前配置

开始前，声明本项目的技术栈选择，后续所有步骤以此为基准：

```markdown
## 技术栈配置
- Web 框架：{Next.js / Vue / SvelteKit / ...}
- Web 语言：{TypeScript / JavaScript / ...}
- APP 框架：{Flutter / React Native / SwiftUI+Kotlin / ...}
- APP 语言：{Dart / TypeScript / Swift+Kotlin / ...}
- 包管理器：{pnpm / npm / yarn / ...}
- AI 规则文件名：{cloud.md / CLAUDE.md / .cursorrules / ...}
- E2E 测试工具 Web：{Playwright / Cypress / ...}
- E2E 测试工具 APP：{Integration Test / Detox / Maestro / ...}
```

## 项目目录结构

```
项目根目录/
├── docs/                  # 全部产品与开发文档
│   ├── prd.md             # 产品需求文档
│   ├── interaction.md     # 交互说明
│   ├── openAPI.yaml       # 接口定义 / API 契约
│   ├── requirement_audit.md  # Step 1 产出
│   ├── architecture.md       # Step 2 产出
│   ├── tasks.md              # Step 4 产出
│   ├── acceptance.md         # Step 11 产出
│   └── evidence/             # 每任务证据文件
├── design/
│   ├── web/                # Web 端设计稿
│   └── app/                # APP 端设计稿
├── rules/                  # 跨平台业务规则 JSON
├── mock/                   # 模拟接口
├── {AI 规则文件}            # Step 3 产出（cloud.md / CLAUDE.md）
├── {E2E 流程文件}           # Step 10 产出（trade_flow.json / e2e_flow.json）
└── src/
    ├── web/                # Web 工程
    └── app/                # APP 工程
```

## 十一（11）步交付流程

每一步都**先创建目标文件，再让 AI 按文件执行**。

---

### Step 1：需求审查落地

产出 `docs/requirement_audit.md`，结构化六大维度：

- 页面清单（Web + APP）
- 页面状态（loading / empty / error / edge case）
- 用户流程（核心路径 × 异常路径）
- Web/APP 差异点
- 页面-接口映射
- 待确认问题（标注编号供人工裁决）

AI 自动比对 PRD × 交互稿 × 设计稿 × 接口定义，识别需求冲突后由人工决策并标注编号写入文件。**杜绝 AI 自行猜测需求。**

---

### Step 2：架构说明书冻结

产出 `docs/architecture.md`，明确技术边界：

- Web 端框架、语言、构建工具
- APP 端框架、语言、构建工具
- Mock 接口目录、共享规则目录、设计 Token 目录
- 各端代码检查标准（lint / 类型检查 / 测试命令）

核心原则：**不硬共享代码。** 两端分别从 `openAPI.yaml` 生成对应语言类型与模型，避免跨端互相牵制。

AI 必须检查循环依赖、归属模糊等问题，检查通过后再进入工程初始化。

---

### Step 3：AI 工作规则宪法

在根目录创建 AI 规则文件，作为每次会话的必读规则：

```markdown
- {Web 语言} 开启严格模式，{APP 语言} 通过静态检查
- 所有网络请求走封装层
- 接口模型仅能由 openAPI.yaml 生成，严禁手写模型
- 严禁修改已确认的需求文件
- 任务完成标准：
  - Web：lint + 类型检查 + 单元测试 全部通过
  - APP：格式检查 + 静态检查 + 测试 全部通过
  - 任一失败 → 任务未完成，强制提交修改文件、命令日志与剩余风险
```

---

### Step 4：任务板 + 单任务文件

产出 `docs/tasks.md`（总看板），每条任务标注：

| ID | 名称 | 依赖 | 状态 | 说明路径 |

刚性约束：依赖未完成的任务禁止开工。修改不同工程且无依赖关系的任务可并行。

每个任务配独立说明文件，定义：

```markdown
# T{n}: {名称}
- 依赖：T{x}, T{y}
- 目标：一句话
- 输入源：哪些文件
- 允许修改：精确目录
- 禁止触碰：排除清单
- 交付物：文件列表
- 验收命令：可执行 shell
- 证据格式：evidence/t{n}.md 内容
```

典型任务拆分示例：

| ID | 名称 | 依赖 |
|----|------|------|
| T1 | 工程初始化 | — |
| T2 | 接口通路（API 类型生成 + Mock） | T1 |
| T3 | 业务规则 JSON 编写 | T1 |
| T4 | Web 登录页 | T2, T3 |
| T5 | APP 登录页 | T2, T3 |
| ... | ... | ... |
| T(n-1) | 跨页面流程集成 | 全部页面任务 |
| T(n) | 交付验收 | T(n-1) |

---

### Step 5：工程初始化（T1）

仅创建 `src/web/`、`src/app/`、`mock/` 基础目录与配置文件，**禁止编写业务代码**：

- Web：安装依赖，初始化工程骨架
- APP：初始化工程 + 配置静态检查
- Mock：仅创建空服务与启动命令，不填业务数据

验收存 `docs/evidence/t1.md`，全部检查通过才标记完成。

---

### Step 6：接口通路（T2）

- 基于 `openAPI.yaml` 自动生成两端对应语言类型
- `mock/scenarios.json` 定义 N 类场景（至少覆盖：成功、认证失败、空数据、超时、参数错误、服务器错误）
- 两端调用统一 mock 端点

接口结构冻结后不可修改。

---

### Step 7：业务规则先行

在 `rules/` 下创建 JSON 文件（如 `login_cases.json`、`order_cases.json`），以条目形式明确所有校验逻辑：

```json
{
  "rules": [
    {
      "id": "ORDER-003",
      "field": "quantity",
      "rule": "multiple_of: 100",
      "message": "买入数量须为 100 的整数倍",
      "applies_to": ["web", "app"]
    }
  ]
}
```

关键原则：

- 金额以最小单位（分）计算，避免浮点误差
- **两端测试框架读取同一份规则文件驱动校验**
- 规则覆盖 Step 1 识别的全部边界条件后才进入页面开发

---

### Step 8：页面并行开发

按任务依赖图安排开发：

- 修改不同工程且不依赖彼此结果的任务可并行（如 Web 登录 ∥ APP 登录）
- 每个任务**只读公共文件**，仅修改对应端工程，**禁止越界修改**
- 端特有逻辑（软键盘适配、安全区域、平台 API 差异）在对应任务文件中明确要求

---

### Step 9：证据驱动验收

每个任务完成后生成 `docs/evidence/t{n}.md`，三栏缺一不可：

| ① 代码检查 | ② 行为检查 | ③ 视觉检查 |
|-----------|-----------|-----------|
| lint / 类型检查 / 单元测试结果 | 按钮状态、错误提示、跳转逻辑 | 截图 vs 设计稿比对 |

**任一栏 FAIL → 任务不允许关闭，修复后重验。**

---

### Step 10：跨页面流程集成

在根目录创建 E2E 流程文件（如 `trade_flow.json`）定义完整端到端用户路径：

- Web：E2E 测试工具自动执行
- APP：E2E 测试工具自动执行
- **同一路径，双端对照**

出现路由错位、状态不同步必须回溯修复后重跑全流程。**禁止手动验证。** 全部通过后记录结果到证据文件。

---

### Step 11：交付验收

1. 产出 `docs/acceptance.md`：每条 PRD 需求 → Web 实现位置 → APP 实现位置 → 对应测试 → 证据文件，全量映射
2. 最终检查：
   - 清理临时日志
   - 移除密钥 / 敏感配置
   - 清零跳过测试
   - 确认无超需求功能
3. 交付资产 = 代码 + docs + rules + mock + evidence，**全部可追溯，项目才算完成交付**

## 行为红线

| 红线 | 说明 |
|------|------|
| 不先写文档就写代码 | 每一步先创建目标文件，AI 按文件执行 |
| 不越界修改 | 每个任务只写自己允许的目录 |
| 不跳过证据 | 任何任务无论多"简单"都产出三栏证据 |
| 不让 AI 猜需求 | 所有歧义在 requirement_audit.md 由人裁决 |
| 不手动验证 | 集成测试必须用 E2E 工具自动化执行 |
| 不修改已确认需求 | 变更需走新审计轮次 |
| 不硬共享代码 | 两端从 openAPI.yaml 独立生成类型 |

## 红牌信号

以下任一出现 → **停止并重新对齐**：

- 代码写在了任务 spec 文件创建之前
- 任务修改了不在允许列表里的目录
- 证据文件缺少三栏中任一栏
- 需求在被"解读"而非引用 Step 1 的决策编号
- "这个太简单了不需要证据"
- "我点过了没问题"（代替自动化验证）
- 验收表中任一 PRD 条目无法追溯到证据文件

## 常见错误

| 错误 | 修正 |
|------|------|
| AI 猜未决需求 | 写入 `requirement_audit.md` 由人裁决后再编码 |
| 先写业务逻辑再补规则 | `rules/*.json` 先写，实现对照执行 |
| "太简单了跳过证据" | 每个任务三栏证据，没有例外 |
| 双端共享代码 | 各端从 `openAPI.yaml` 独立生成 |
| 手动点一遍算验收 | Step 10/11 必须自动化 |
| 修改已确认的架构文件 | 变更需走新审计轮次 |
