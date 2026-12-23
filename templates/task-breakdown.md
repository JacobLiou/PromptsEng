# 任务分解(里程碑 + 任务图)

> 来源案例:006
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### Stage 1 — Milestones

```
Based on ARCHITECTURE.md and design docs, define milestones first;
deliver MILESTONES.md.

1. Each milestone = a demonstrable slice of user value (what the user
   can see/use), not a technical phase.
2. Order by value progression; the first milestone must be minimal but
   viable.
3. Each milestone: target user value + modules involved + acceptance
   criteria.

Hard rules:
1. No milestone named after a technical layer ("database phase",
   "API phase").
2. 3-5 milestones; the first must yield a demonstrable version
   within 2 weeks.
```

### Stage 2 — Task breakdown

```
Based on MILESTONES.md, break milestone 1 into tasks; deliver TASKS-M1.md.

Rules:
1. Vertical slices: each task cuts through from interface to data.
   No horizontal splitting ("build all tables first, then all endpoints").
2. Each task: ID + one-line goal + acceptance criteria (testable)
   + dependencies + complexity (S/M/L).
3. Output a task dependency graph (mermaid).
4. Each task carries its source (design doc ID / requirement ID).
5. Order: highest risk first.

Hard rules:
1. No task exceeds L (~2 days); bigger ones must be split further.
2. Technically uncertain items become spike tasks (output = a verified
   conclusion), never fake implementation tasks.
3. Every task's acceptance criteria must be auto-testable or demoable;
   a task without writable acceptance criteria is not a task.
```

## 中文

### 阶段 1 — 里程碑划分

```
基于 ARCHITECTURE.md 和设计文档,先划分里程碑,产出 MILESTONES.md。

1. 每个里程碑 = 一段可演示的用户价值(用户能看到/用到什么),不是技术阶段
2. 按价值递进排序;首个里程碑必须最小可行
3. 每个里程碑标注:目标用户价值 + 涉及模块 + 验收标准

硬性要求:
1. 禁止按技术分层划分里程碑(如"数据库阶段"、"API 阶段")
2. 里程碑 3-5 个;首个里程碑必须能在 2 周内做出可演示版本
```

### 阶段 2 — 任务分解

```
基于 MILESTONES.md,把里程碑 1 分解成任务,产出 TASKS-M1.md。

分解规则:
1. 纵向切片:每个任务从接口到数据完整穿透,
   禁止"先做所有表再写所有接口"的横向拆分
2. 每个任务:编号 + 一句话目标 + 验收标准(可测试) + 依赖任务 + 复杂度(S/M/L)
3. 输出任务依赖图(mermaid)
4. 每个任务标注来源(设计文档编号/需求编号)
5. 排序:风险最高的先做

硬性要求:
1. 任何任务复杂度不得超过 L(约 2 天),超过就继续拆
2. 技术不确定点写成 spike 任务(产出 = 技术验证结论),不许假装成实现任务
3. 每个任务的验收标准必须可自动测试或可演示,写不出验收标准的任务不算任务
```