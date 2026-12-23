# 架构分析(四阶段)

> 来源案例:010
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### Stage 1 — Define the ruler

```
I want to analyze the architecture of [project]. First define the
evaluation ruler; deliver ANALYSIS_SPEC.md:
1. Purpose: who is this for? What decision does it serve?
   (refactoring budget / tech-debt governance / onboarding?)
2. Quality-attribute priorities: maintainability / extensibility /
   performance / reliability — rank and justify.
3. Scope: whole repo or [module]?

Hard rule: no analysis before the ruler is confirmed.
```

### Stage 2 — Collect facts

```
Based on ANALYSIS_SPEC.md, collect architectural facts; deliver FACTS.md:
1. Module dependency graph (from manifests/references; mark cycles).
2. Module size distribution: LOC/files; top 20 largest files
   (god-class detection).
3. Change frequency: git log commit counts per module over the last
   [N] months.
4. Test coverage distribution.

Hard rules: everything from actual measurement, each number carries its
method; unknown → "unknown".
```

### Stage 3 — Diagnose

```
Based on FACTS.md, diagnose; deliver FINDINGS.md.
Each finding = problem description + evidence (cite FACTS.md data)
+ affected attribute + severity (high/mid/low).
Separate symptoms (large modules, messy dependencies) from root causes
(missing boundary conventions, unclear ownership).

Hard rules:
1. Evidence-free "feelings" are not allowed.
2. For each severe problem, first ask: "Is this really a problem?
   Under what circumstances is it a reasonable trade-off?"
   (challenger's view)
```

### Stage 4 — Recommend

```
Based on FINDINGS.md, give evolution recommendations; deliver
RECOMMENDATIONS.md:
1. Improvement items ordered by impact × cost; each: goal + steps + risk.
2. Explicit "don't do" list: things that look like problems but aren't
   worth fixing.
3. Incremental path: what to change first, then next.

Hard rules: no "rewrite from scratch" recommendations; every item must
answer the quality attributes in the ruler.
```

## 中文

### 阶段 1 — 定尺子

```
我要分析 [项目] 的软件架构,先定评价尺子,产出 ANALYSIS_SPEC.md:
1. 分析目的:给谁看?要做什么决策?(重构预算/技术债治理/新人培训?)
2. 质量属性优先级:可维护性/可扩展性/性能/可靠性,排序并说明
3. 分析范围:全仓还是 [模块]?
硬性要求:尺子未确认前不做任何分析
```

### 阶段 2 — 收集事实

```
基于 ANALYSIS_SPEC.md,收集架构事实,产出 FACTS.md:
1. 模块依赖图(从依赖声明/引用关系提取,标注循环依赖)
2. 模块规模分布:行数/文件数/单文件行数 TOP20(上帝类探测)
3. 变更频率:git log 统计近 [N] 个月各模块提交数
4. 测试覆盖分布
硬性要求:全部来自实际测量,每个数据标注获取方式;查不到写"未知"
```

### 阶段 3 — 诊断

```
基于 FACTS.md,做诊断,产出 FINDINGS.md:
每个发现 = 问题描述 + 证据(引用 FACTS.md 数据)+ 影响的属性 + 严重度
症状(模块大、依赖乱)与根因(边界约定缺失、所有权不清)分开列

硬性要求:
1. 无证据的"感觉"不许出现
2. 对每个严重问题,先问"这真的是问题吗?什么情况下它是合理取舍?"(挑战者视角)
```

### 阶段 4 — 建议

```
基于 FINDINGS.md,给出演进建议,产出 RECOMMENDATIONS.md:
1. 按"影响 × 成本"排序的改进项,每项:目标 + 步骤 + 风险
2. 明确"不建议做的事":看起来是问题但改起来不值得的
3. 渐进路径:先改什么、后改什么
硬性要求:禁止"推倒重来"类建议;每项建议必须回应尺子里的质量属性
```