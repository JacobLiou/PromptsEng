# 项目上手(陌生/零文档项目,四阶段)

> 来源案例:002(百万行零文档)+ 001(overview 上手)
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### Stage 0 — Recon

```
I'm facing a ~1M-line codebase at [path] with zero documentation.
Do a quick recon; deliver RECON.md (one page max).

Explore strictly in this order, without going deep:
1. Build config & dependency manifests → language, framework, key libraries.
2. Top-level directory structure → subprojects/modules.
   Exclude: node_modules, vendor, generated, dist, third-party dirs.
3. Entry points (main / startup classes / route registration).

RECON.md contents:
- Tech stack list (from dependency manifests, with source file paths).
- Module map (subprojects + one-line guessed responsibility each,
  marked "unverified").
- Entry point list.

Acceptance:
1. Every conclusion carries a file-path evidence.
2. Strictly separate "confirmed" from "unverified"; guesses must be labeled.
3. Read at most 50 files. If information is missing, write "unknown" —
   never invent.
```

### Stage 1 — Environment setup

```
Based on RECON.md, get this project running; deliver SETUP.md.

1. Derive build / test / run commands from the build config.
2. Identify external dependencies: database, message queue, cache,
   required env vars and config files.
3. Actually execute the build; report real results. If it fails,
   fix until it passes, or report the blocker.

Acceptance:
1. Every command was actually executed and verified — not guessed.
2. Each command in SETUP.md carries its execution result.
3. Report blockers honestly: what you tried, where you're stuck.
```

### Stage 2 — Architecture overview

```
This project has little documentation. Produce overview.md to give me
the overall picture.
Reader: a developer about to dive into this project.
Depth: architecture level — no class internals.

Explore in order; don't rely on README and file names alone:
1. README, build config, top-level structure.
2. Locate entry files; trace the core call chain of the main business flow.
3. Extract real module dependencies from dependency manifests.

Contents:
- Project overview (what problem it solves).
- Tech stack.
- Architecture diagram (mermaid; must reflect real relationships from
  manifests, not a directory-tree retelling).
- Core business & data flows (along the real call chain; annotate key
  steps with file paths).

Acceptance:
1. Every business-flow claim points to a concrete code file (path cited).
2. Every edge in the architecture diagram is traceable to a manifest.
3. No class-internal implementation details.
```

### Stage 3 — Core classes (separate step)

```
Based on overview.md, pick 10-15 core classes. For each: one-line
responsibility + file path + who calls it / what it calls.
Acceptance: each responsibility cites real method names or code snippets —
never inferred from the class name alone.
```

## 中文

### 阶段 0 — 快速侦察

```
我在一个约 100 万行、零文档的代码库 [路径] 前。做一次快速侦察,产出 RECON.md(一页以内)。

严格按序探索,不要深入:
1. 构建配置与依赖清单 → 确定语言、框架、关键三方库
2. 顶层目录结构 → 识别子项目/模块划分
   排除:node_modules、vendor、generated、dist、三方依赖目录
3. 入口文件(main/启动类/路由注册)

RECON.md 内容:
- 技术栈清单(从依赖声明提取,附出处文件路径)
- 模块地图(子项目 + 各自一句话职责猜测,标注"待验证")
- 运行入口列表

验收标准:
1. 每个结论附文件路径证据
2. "已确认"与"待验证"严格区分,猜测必须标注
3. 最多读 50 个文件,信息不足就写"未知",不许编造
```

### 阶段 1 — 环境搭建

```
基于 RECON.md,让我把这个项目跑起来,产出 SETUP.md。

1. 从构建配置推导构建、测试、运行命令
2. 识别外部依赖:数据库、消息队列、缓存、所需环境变量与配置文件
3. 实际执行构建命令并报告真实结果;失败就修复到通过,或报告卡点

验收标准:
1. 每条命令都是实际执行验证过的,不是推测
2. SETUP.md 中每条命令标注执行结果
3. 卡点如实报告:试了什么、卡在哪,不许绕过编造
```

### 阶段 2 — 架构理解

```
这个项目文档很少。请产出一份 overview.md,帮我建立整体认知。
目标读者:准备深入此项目的开发者;深度:架构层面,不涉及类内部实现。

按以下顺序探索,不要只读 README 和文件名:
1. README、构建配置、顶层目录结构
2. 定位入口文件,沿核心调用链追踪业务主流程
3. 从依赖声明文件提取模块间真实依赖关系

产出内容:
- 项目概述(解决什么问题)
- 基础技术栈
- 架构组织图(mermaid;必须反映依赖声明中的真实关系,而非目录树复述)
- 核心业务流与数据流(沿真实调用链,每个关键环节标注文件路径)

验收标准:
1. 每个业务流结论都能指向具体代码文件(文中附路径)
2. 架构图中的每条依赖都能在依赖声明中找到出处
3. 不写任何类内部实现细节
```

### 阶段 3 — 核心类(单独一步)

```
基于 overview.md,挑出 10-15 个核心类,每个类给出:
职责一句话 + 文件路径 + 被谁调用、调用了谁。
验收标准:每个类的职责描述引用其真实方法名或代码片段,不得仅凭类名推测。
```