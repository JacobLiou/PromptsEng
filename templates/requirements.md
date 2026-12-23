# 需求分析(定义问题 + 收敛 MVP)

> 来源案例:004
> 语言选择:按你思考所用语言;中文内容任务用中文版

## English

### Step 1 — Define the problem (Socratic)

```
I'm building a product from scratch. Direction: [your one-line idea].
Do not give me any feature list or solution yet.

Act as a Socratic product coach; define the problem through questioning:
1. Who is the target user? What is the most painful concrete scenario?
2. How do they solve it today? What's inadequate about the current
   solution?
3. If this product succeeds, what measurable phenomenon will happen?

Rules:
- Each round, listen to my answer first, then ask the next question
  based on it. Don't rush to solutions.
- After 3 consecutive rounds where I give opinions/guesses instead of
  facts, call out my assumptions explicitly.
- Finally deliver PROBLEM.md: one-line problem statement + user profile
  & core scenario + measurable success metrics + key assumptions
  (each with a validation method).
```

### Step 2 — Converge on MVP (force cuts)

```
Based on REQUIREMENTS_POOL.md, converge on an MVP.
1. Evaluate each requirement: value (how much pain it solves) × cost
   (implementation difficulty), with rationale.
2. Classify with MoSCoW.
3. Challenge me: if we cut it, will users still use the product?

Deliver MVP_SCOPE.md:
- MVP scope (Must Have).
- Non-goals list (Won't Have / Not Now).
- Cut requirements and the reasons.

Hard rule: the non-goals list must have at least 10 entries —
otherwise keep cutting.
```

## 中文

### 步骤 1 — 定义问题(苏格拉底式)

```
我要做一个从零到一的产品,方向是[你的一行想法]。
先不要给我任何功能清单或方案。

以苏格拉底式产品教练的身份,通过追问帮我定义问题:
1. 目标用户是谁?最痛的具体场景是什么?
2. 他们现在怎么解决?现有方案的不足是什么?
3. 如果成功了,什么可量化的现象会发生?

规则:
- 每次先听我回答,再基于回答提出下一个追问,不要急着给方案
- 连续 3 轮我没给出事实(而不是观点/猜测)时,明确指出我的假设
- 最后产出 PROBLEM.md:问题定义一句话 + 用户画像与核心场景 +
  成功指标(可量化) + 关键假设清单(每条标注验证方法)
```

### 步骤 2 — 收敛 MVP(砍需求)

```
基于 REQUIREMENTS_POOL.md,帮我收敛 MVP。
1. 每条需求评估:价值(解决多少痛点) × 成本(实现难度),标注依据
2. 用 MoSCoW 分级
3. 挑战我:如果砍掉它,用户还愿意用吗?

产出 MVP_SCOPE.md:
- MVP 范围(Must Have)
- 非目标清单(Won't Have / Not Now)
- 被砍需求及砍掉理由

硬性要求:非目标清单至少 10 条,否则继续砍。
```