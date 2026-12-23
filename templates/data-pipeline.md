# 数据管道(契约先行)

> 来源案例:020
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

```
Design / review a [data pipeline] that processes [source data] →
[target data].

Define the data contract before discussing implementation:
1. Input/output schema per node (fields, types, constraints).
2. Data-quality assertions per node: row-count ranges, null-rate caps,
   uniqueness, value domains, distribution-change thresholds, business
   invariants (e.g. "order amount = sum of line items").
3. Lineage: every output field traces back to an input field or a
   transformation step; fields appearing from nowhere must be explained.

Hard rules:
1. "Success" means all quality assertions pass — not "the run finished
   without errors".
2. Assertion failures must raise explicit alerts — never silently
   swallowed.
3. Lineage must come from real code paths, not guesses.
4. Boundary cases are explicit: empty input, type errors, dirty data,
   resume-from-checkpoint.
```

## 中文

```
设计/审查 [数据处理管道],处理 [源数据] → [目标数据]。

先定义数据契约,再谈实现:
1. 每个节点的输入/输出 schema(字段、类型、约束)
2. 每个节点的数据质量断言:行数范围、空值率上限、唯一性、
   值域、分布变化阈值、业务不变量(如"订单金额=明细之和")
3. 血缘:每个输出字段追溯到输入字段或变换步骤,
   凭空出现的字段必须解释

硬性要求:
1. 管道"成功"的定义 = 全部质量断言通过,不是"跑完没报错"
2. 断言失败必须显式报警,不许静默吞掉
3. 数据血缘必须来自真实代码路径,不是猜测
4. 边界情况明确:空输入、类型错误、脏数据、断点重跑
```