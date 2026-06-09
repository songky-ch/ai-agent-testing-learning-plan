# Week 1 Day 1 Learning Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 建立学习仓库的最小管理结构，并完成第一次可验证的 Codex 任务描述练习。

**Architecture:** 使用 Markdown 文件保存每日课程、进度和练习答案；第一天只建立最小必要结构，不提前生成后续 12 周的全部内容。练习使用一个后续可扩展的 Python CLI 场景，但今天仅完成需求表达和验收标准，不实现业务代码。

**Tech Stack:** Markdown、Git、Codex、Python 3、pytest

---

### Task 1: 创建第一天课程页

**Files:**
- Create: `计划/第01周/第01天-Codex协作基础.md`

- [ ] **Step 1: 写入今日目标**

课程页应明确今天需要掌握：

```text
1. 区分聊天式提问和可执行工程任务。
2. 掌握 Prompt 四要素：Goal、Context、Constraints、Done when。
3. 理解 Codex 的基本闭环：读取、计划、修改、执行、验证、汇报。
4. 独立写出一个可验证的任务 Prompt。
```

- [ ] **Step 2: 写入 60 分钟安排**

```text
10 分钟：学习核心概念
10 分钟：分析正反 Prompt 示例
15 分钟：观察仓库和工具状态
15 分钟：独立编写任务 Prompt
10 分钟：讲解答案并记录反思
```

- [ ] **Step 3: 写入练习场景和验收标准**

练习场景固定为“设计一个文本统计 CLI”，避免同时引入 Web、数据库或模型 API。

验收标准：

```text
- Prompt 同时包含 Goal、Context、Constraints 和 Done when。
- 至少定义 3 个正常场景和 2 个异常场景。
- 明确要求运行 pytest。
- 不要求 Codex 自行猜测输入格式或错误行为。
```

### Task 2: 创建学习进度记录

**Files:**
- Create: `进度/学习进度.md`
- Create: `进度/薄弱点与错题.md`

- [ ] **Step 1: 创建每日状态表**

`进度/学习进度.md` 使用以下字段：

```text
日期 | 周/日 | 状态 | 实际用时 | 产出 | 自评分 | 备注
```

- [ ] **Step 2: 记录第一天为进行中**

第一条记录使用：

```text
2026-06-09 | W1D1 | 进行中 | - | - | - | 开始学习
```

- [ ] **Step 3: 创建薄弱点模板**

`进度/薄弱点与错题.md` 使用以下字段：

```text
日期 | 主题 | 问题或误区 | 正确理解 | 后续复习日期 | 状态
```

### Task 3: 创建第一天独立练习

**Files:**
- Create: `exercises/week01/day01/prompt.md`

- [ ] **Step 1: 写入任务背景**

```text
我们准备开发一个 Python 命令行工具 text-stats。
它读取一个 UTF-8 文本文件，并输出行数、单词数和字符数。
```

- [ ] **Step 2: 保留学习者作答区域**

作答区必须包含以下标题，但不包含参考答案：

```markdown
## Goal

## Context

## Constraints

## Done when

## 我认为需要覆盖的测试场景
```

- [ ] **Step 3: 添加自检清单**

```text
- 是否说明最终要实现什么？
- 是否给出了仓库、语言和输入输出上下文？
- 是否限制了依赖、改动范围和错误处理？
- 是否定义了可执行的完成标准？
- 是否要求运行并报告测试结果？
```

### Task 4: 完成第一天互动学习

**Files:**
- Modify: `exercises/week01/day01/prompt.md`
- Modify: `进度/学习进度.md`
- Modify: `进度/薄弱点与错题.md`

- [ ] **Step 1: 学习者独立填写 Prompt**

学习者只填写 `prompt.md` 的五个作答部分，不实现 Python 代码。

- [ ] **Step 2: Codex 按量表审查**

每项按 0 至 2 分评分：

```text
Goal：是否具体、单一、可执行。
Context：是否足以减少关键猜测。
Constraints：是否限制范围并说明技术约束。
Done when：是否可以通过命令或行为验证。
测试场景：是否包含正常、边界和异常情况。
```

总分 10 分，达到 8 分视为通过。低于 8 分时只指出最重要的两个改进点，由学习者修改后再次审查。

- [ ] **Step 3: 完成口头检查**

学习者应能回答：

```text
1. 为什么“帮我写个文本统计工具”不是一个高质量工程 Prompt？
2. Context 和 Constraints 有什么区别？
3. 为什么 Done when 对编码 Agent 很重要？
```

- [ ] **Step 4: 更新进度**

通过后，将 W1D1 更新为“已完成”，记录实际用时、产物、自评分和至少一条反思。

- [ ] **Step 5: 提交当天产物**

```bash
git add 计划/第01周/第01天-Codex协作基础.md 进度/学习进度.md 进度/薄弱点与错题.md exercises/week01/day01/prompt.md
git commit -m "learn: complete week 1 day 1"
git push origin main
```

预期：提交成功，GitHub `main` 包含第一天课程、练习和进度记录。

