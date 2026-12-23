# 概念建模与架构设计(三步)

> 来源案例:005
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### Step 1 — Domain modeling

```
Based on PROBLEM.md and MVP_SCOPE.md, do domain modeling; deliver
DOMAIN_MODEL.md. Scope: MVP requirements only.

Contents:
1. Core concept list: name + one-line definition + key attributes
   (business meaning, not field types).
2. Concept relationship diagram (mermaid).
3. Business invariants: rules that must always hold.
4. Each concept annotated with its source requirement ID.

Hard rules:
1. No implementation traces allowed: no tables, field types, class names,
   interface names.
2. Every concept must trace back to a requirement; untraceable ones
   are deleted.
3. Challenge the model with 3 boundary scenarios (e.g. order
   cancellation, concurrent conflicts) and revise accordingly.
```

### Step 2 — Architecture design

```
Based on DOMAIN_MODEL.md, design the system architecture; deliver
ARCHITECTURE.md.

Steps:
1. First ask me for quality-attribute priorities (delivery speed /
   maintainability / performance / scalability). Don't assume.
2. Give 2 candidate architectures per the priorities, each covering:
   module decomposition, data flow, trade-offs (what you gain / lose).
3. Each candidate carries a "complexity bill": what problem each
   component solves, and what happens if you don't introduce it.

Deliverables:
1. Candidate comparison table.
2. ADRs: each decision = context + decision + rationale + alternatives.
3. Module list and dependency direction.

Hard rules:
1. Every decision traces to a requirement or quality attribute;
   untraceable ones are labeled "habit/preference".
2. V1 defaults to a monolith. Any proposal of distributed systems /
   microservices / message queues must prove necessity.
```

### Step 3 — Detailed design

```
Based on ARCHITECTURE.md, design module [X] in detail; deliver
DESIGN-X.md: interface definitions (inputs/outputs, error conventions),
key data structures, core algorithm flow, acceptance criteria.
Hard rule: contracts before implementation; each design point carries
its requirement ID.
```

## 中文

### 步骤 1 — 概念建模

```
基于 PROBLEM.md 和 MVP_SCOPE.md 做概念建模,产出 DOMAIN_MODEL.md。
范围:仅 MVP 需求。

产出:
1. 核心概念清单:名称 + 一句话定义 + 关键属性(业务含义,不是字段类型)
2. 概念关系图(mermaid)
3. 业务不变量:必须恒成立的规则
4. 每个概念标注来源需求编号

硬性要求:
1. 禁止任何实现痕迹:表、字段类型、类名、接口名
2. 每个概念必须能追溯到需求条目,追溯不到的删除
3. 用 3 个边界场景挑战模型(如取消订单、并发冲突),据此修正
```

### 步骤 2 — 架构设计

```
基于 DOMAIN_MODEL.md 设计系统架构,产出 ARCHITECTURE.md。

步骤:
1. 先问我质量属性优先级(交付速度/可维护性/性能/可扩展性),不要默认
2. 按优先级给出 2 个候选架构,每个说明:模块划分、数据流、取舍
3. 每个候选附"复杂度账单":每个组件解决什么问题,不引入会怎样

产出:
1. 候选方案对比表
2. ADR:每个决策 = 背景 + 决策 + 理由 + 替代方案
3. 模块清单与依赖方向

硬性要求:
1. 每个决策追溯到需求或质量属性,追溯不到的标注"习惯/偏好"
2. 第一版默认单体优先;凡建议分布式/微服务/消息队列,必须证明必要性
```

### 步骤 3 — 详细设计

```
基于 ARCHITECTURE.md 对模块 [X] 做详细设计,产出 DESIGN-X.md:
接口定义(输入输出、错误约定)、关键数据结构、核心算法流程、验收标准。
硬性要求:先定义契约再谈实现;每个设计点标注对应需求编号。
```