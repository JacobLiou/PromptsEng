# 性能优化(三步)

> 来源案例:018
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### 1. Goals and measurement

```
I want to optimize the performance of [system/function].
Do not give optimization advice yet. First define goals and measure:
1. Performance goal: which metric? (P99 latency / throughput / memory /
   startup time) What target value? Based on what business need?
2. Current baseline: actual measurement data (profile report / load test
   results / monitoring). Where are the hotspots?
3. What fraction of total does each hotspot account for?
   (What's the max gain from optimizing it?)
Deliver PERF_GOAL.md: target metrics + baseline data + hotspots ranked
by share.

Hard rules: sections without measurement data are marked "unknown".
Optimization advice without measurement is rejected outright.
```

### 2. Hypotheses and single-variable optimization

```
Based on PERF_GOAL.md, propose optimization hypotheses for hotspot [X]
([P]% of total):
1. Each hypothesis: mechanism (why it's slow) + expected gain
   (quantified) + risk.
2. Rank by expected gain × confidence.
Execute the first hypothesis:
- Change only that one thing; re-measure immediately; compare against
  baseline.
- Report: what changed → measurement → did the gain meet expectations?

Hard rules: one change at a time. If the gain missed expectations,
report honestly — "feels faster" is not allowed.
```

### 3. Verify and guard

```
The optimization is in effect: [change + before/after measurements].
1. Confirm the gain: data comparison (same measurement method — not a
   feeling).
2. Add performance guards: benchmark tests / monitoring alerts to
   prevent regressions.
3. Record: why this change works (root-cause explanation).
Hard rule: any added complexity must be backed by a quantified gain.
```

## 中文

### 1. 定目标与测量

```
我要优化 [系统/函数] 的性能。
先别给任何优化建议,先定目标和测量:
1. 性能目标:哪个指标?(P99 延迟/吞吐/内存/启动时间)
   目标值多少?基于什么业务需求?
2. 当前基线:实际测量数据(profile 报告/压测结果/监控),热点在哪?
3. 每个热点占整体比例?(优化它最多能带来多少收益)
产出 PERF_GOAL.md:目标指标 + 基线数据 + 热点清单(按占比排序)

硬性要求:没有测量数据就写的部分标"未知";
不测量就给的优化建议一律拒绝
```

### 2. 假设与单变量优化

```
基于 PERF_GOAL.md,对热点 [X](占整体 [P]%)提出优化假设:
1. 每个假设:机制解释(为什么慢)+ 预期收益(量化)+ 风险
2. 按"预期收益 × 置信度"排序
选第一个假设执行:
- 只改这一处,改完立即重新测量,对比基线
- 报告:改了什么 → 测量结果 → 收益是否达到预期

硬性要求:一次只改一处;没达到预期如实报告,不许"感觉快了"
```

### 3. 验证与守卫

```
优化已生效:[改动 + 前后测量对比]。
1. 确认收益:数据对比(同一测量方法,不是感觉)
2. 补性能守卫:基准测试/监控告警,防性能回退
3. 记录:为什么这样改有效(根因解释)
硬性要求:新增复杂度必须有量化收益支撑
```