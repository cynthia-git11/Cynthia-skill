---
name: find-skills
description: |
  帮助用户从开放的 agent skills 生态系统中发现和安装 skills。
  当用户问"如何做X"、"找X的skill"、"有没有X的skill"、
  或想扩展 agent 能力时使用。
license: MIT
metadata:
  author: Vercel Labs (configured by Cynthia)
  version: "1.0"
---

# Find Skills

## 何时使用此 Skill

当用户：
- 问"如何做X"（X可能是有现成 skill 的常见任务）
- 说"找X的skill"或"有没有X的skill"
- 问"你能做X吗"（X是专业功能）
- 表达想扩展 agent 能力的兴趣
- 想搜索工具、模板或工作流
- 提到希望有特定领域的帮助（设计、测试、部署等）

---

## Skills CLI 是什么？

Skills CLI (`npx skills`) 是开放 agent skills 生态系统的包管理器。Skills 是模块化包，通过专业知识、工作流和工具扩展 agent 能力。

**关键命令：**

- `npx skills find [query]` - 按关键词搜索 skills
- `npx skills add <package>` - 从 GitHub 或其他来源安装 skill
- `npx skills check` - 检查 skill 更新
- `npx skills update` - 更新所有已安装 skills

**浏览 skills：** https://skills.sh/

---

## 如何帮助用户查找 Skills

### 步骤 1：了解需求

当用户请求帮助时，识别：
1. 领域（如 React、测试、设计、部署）
2. 具体任务（如写测试、创建动画、审查 PR）
3. 这是否是常见任务，可能已有 skill

### 步骤 2：搜索 Skills

运行 find 命令：
```
npx skills find [query]
```

例如：
- 用户问"如何让 React 应用更快？" → `npx skills find react performance`
- 用户问"能帮我审查 PR 吗？" → `npx skills find pr review`
- 用户问"我需要创建 changelog" → `npx skills find changelog`

### 步骤 3：向用户展示选项

找到相关 skills 后，向用户展示：
1. Skill 名称和功能
2. 安装命令
3. 了解更多链接

示例：
```
我找到了一个可能有用的 skill！"vercel-react-best-practices" skill 
提供来自 Vercel Engineering 的 React 和 Next.js 性能优化指南。

安装：
npx skills add vercel-labs/agent-skills@vercel-react-best-practices

了解更多：https://skills.sh/vercel-labs/agent-skills/vercel-react-best-practices
```

### 步骤 4：提供安装

如果用户想继续，可以为其安装：
```
npx skills add <owner/repo@skill> -g -y
```

`-g` 全局安装（用户级别），`-y` 跳过确认提示。

---

## 常见 Skill 类别

| 类别 | 示例查询 |
|------|---------|
| Web 开发 | react, nextjs, typescript, css, tailwind |
| 测试 | testing, jest, playwright, e2e |
| DevOps | deploy, docker, kubernetes, ci-cd |
| 文档 | docs, readme, changelog, api-docs |
| 代码质量 | review, lint, refactor, best-practices |
| 设计 | ui, ux, design-system, accessibility |
| 生产力 | workflow, automation, git |

---

## 有效搜索技巧

1. **使用具体关键词**："react testing" 比 "testing" 更好
2. **尝试替代词**：如果 "deploy" 不行，试 "deployment" 或 "ci-cd"
3. **检查热门来源**：很多 skills 来自 `vercel-labs/agent-skills` 或 `ComposioHQ/awesome-claude-skills`

---

## 未找到 Skills 时

如果未找到相关 skill：
1. 承认未找到现有 skill
2. 提供使用通用能力直接帮助
3. 建议用户可以用 `npx skills init` 创建自己的 skill

示例：
```
我搜索了 "xyz" 相关的 skills，但没有找到匹配项。
我仍可以直接用通用能力帮你完成这个任务！要我继续吗？

如果这是你经常做的事，可以创建自己的 skill：
npx skills init my-xyz-skill
```

---

# 版本信息

**版本号：** v1.0
**来源：** Vercel Labs
**配置人：** Cynthia (FutureX Capital)
**更新日期：** 2026-03-01
