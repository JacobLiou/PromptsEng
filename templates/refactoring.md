# 跨文件重构(四阶段)

> 来源案例:011
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### Stage 1 — Safety net (most skipped)

```
I'm refactoring [target module]. Goal: [structural change, e.g. split X
into two modules].
Precondition: behavior must not change. Build the safety net now:
1. Find the module's observable behaviors: public interfaces, side
   effects, boundary cases.
2. Write characterization tests for unprotected behaviors: pin the
   current behavior as-is — even if it looks wrong, pin it first.
   No "fixing it along the way".
3. Run all existing tests; record the baseline.
Deliver BASELINE.md: test baseline + list of uncovered behaviors.
Hard rule: uncovered behaviors must be listed honestly — never pretend
full coverage.
```

### Stage 2 — Small-step plan

```
Based on IMPACT.md and BASELINE.md, split the refactoring into small
steps; deliver REFACTOR_PLAN.md:
1. Each step = one mechanical transformation (rename/extract/move/inline).
   No multi-purpose steps.
2. Each step: transformation + affected files + verification method
   (which tests to run).
3. Mark "design decision points" that need a human call; stop and ask.
   Never decide them yourself.

Hard rules:
1. No big-bang rewrites. A step touching more than [N] files must be split.
2. Every step must be behavior-preserving: test results before and after
   must match.
3. Mechanical transformations vs design judgment are separate: you execute
   the former; only a human decides the latter.
```

### Stage 3 — Execute step by step

```
Execute step [N] of REFACTOR_PLAN.md:
1. Do only this step. No behavior changes smuggled in.
2. Run the step's verification tests; report real results.
3. Report what changed, and why it is behavior-equivalent.
Acceptance: before/after test results match the baseline; the diff looks
mechanical and explainable.
```

## 中文

### 阶段 1 — 安全网(最容易被跳过)

```
我要重构 [目标模块],目标是:[结构变更,如"把 X 拆成两个模块"]。
重构的前提是行为不能变。现在补安全网:
1. 找出模块的可观测行为:公开接口、副作用、边界情况
2. 为没有测试保护的行为补特征测试(characterization tests):
   把当前行为原样固化,即使它看起来不合理也先固化,不许"顺手修正"
3. 跑通全部现有测试,记录基线结果
产出 BASELINE.md:测试基线 + 未覆盖行为清单
硬性要求:未覆盖行为清单必须如实列出,不许假装全覆盖
```

### 阶段 2 — 小步计划

```
基于 IMPACT.md 和 BASELINE.md,把重构拆成小步序列,产出 REFACTOR_PLAN.md:
1. 每步 = 一个机械变换(rename/extract/move/inline),禁止一步多事
2. 每步标注:变换内容 + 影响文件 + 该步验证方式(跑哪些测试)
3. 标注"设计决策点":需要人拍板的地方,停下来问,不许自行决定

硬性要求:
1. 禁止大爆炸重写;单步涉及超过 [N] 个文件的必须继续拆
2. 每步必须行为保持:该步前后测试结果一致
3. 机械变换与设计判断分开:前者你执行,后者只能人拍板
```

### 阶段 3 — 逐步执行

```
按 REFACTOR_PLAN.md 执行第 [N] 步:
1. 只做这一步,禁止夹带任何行为变更
2. 执行后跑该步验证测试,报告真实结果
3. 输出变更说明:改了什么、为什么行为等价
验收标准:该步前后测试结果与基线一致;diff 看起来机械、可解释
```