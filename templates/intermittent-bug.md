# 偶发 Bug 调查(缺数据时,三步)

> 来源案例:008(确定性 bug 见 bug-diagnosis.md)
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### Step 1 — Hypotheses (enumerate, don't single out)

```
I have an intermittent bug: [symptom, e.g. "payment callbacks randomly
drop ~1/1000 times; recovers after restart"].
Do not give me a fix. As a debugging coach, enumerate all possible root
cause categories; deliver HYPOTHESES.md.

Each hypothesis must include:
1. Mechanism: how it produces this symptom.
2. Falsifiable prediction: if true, what should we observe?
3. Exclusion experiment: what experiment would prove it false?

Hard rules:
1. Enumerate first, then rank by prior probability. Never give only
   "the most likely one".
2. A hypothesis without a falsifiable prediction is not a hypothesis —
   delete it.
```

### Step 2 — Observation design

```
Based on HYPOTHESES.md, design an observation plan; deliver
INSTRUMENTATION.md:
1. Minimal-invasive instrumentation / logging / metrics locations.
2. How to correlate intermittent events with context (request ID,
   time window, environment snapshot).
3. Scene preservation: core dump, request replay, memory snapshot.

Hard rule: every instrument must map to at least one hypothesis;
unmapped instruments get deleted.
```

### Step 3 — Update with data

```
Here is the new observation data: [logs / metrics].
Do a confidence update against HYPOTHESES.md:
1. Which hypotheses are strengthened / weakened? How does confidence shift?
2. What is the next most valuable observation or experiment?

Hard rules: strictly separate "conclusions directly supported by data"
from "speculation"; correlation must not be written as causation.
```

## 中文

### 步骤 1 — 假设枚举

```
我遇到一个偶发 bug:[现象,如"支付回调偶发丢单,约 1/1000 次,重启后恢复"]。
不要给我修复方案。以调试教练身份,枚举所有可能的根因类别,产出 HYPOTHESES.md:

每个假设必须包含:
1. 机制解释:它如何导致这个现象
2. 可证伪预测:若它为真,我们应该观测到什么
3. 排除实验:什么实验能证明它不对

硬性要求:
1. 先枚举再排序(按先验概率),不许只给"最可能的那个"
2. 写不出"可证伪预测"的假设不算假设,直接删掉
```

### 步骤 2 — 观测设计

```
基于 HYPOTHESES.md,设计观测方案,产出 INSTRUMENTATION.md:
1. 最小侵入的埋点/日志/指标位置清单
2. 如何把偶发事件与上下文关联(请求 ID、时间窗、环境快照)
3. 现场保留方案:core dump、请求重放、内存快照

硬性要求:每个埋点对应至少一个待验证假设,没有对应假设的埋点删掉。
```

### 步骤 3 — 数据更新

```
这是新增的观测数据:[日志片段/指标]。
结合 HYPOTHESES.md 做置信度更新:
1. 哪些假设被加强/削弱?置信度如何变化?
2. 下一步最值得做的观测或实验是什么?
硬性要求:严格区分"数据直接支持的结论"与"推测";相关性不许写成因果。
```