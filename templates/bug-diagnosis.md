# Bug 诊断(确定性,三步)

> 来源案例:013(偶发 bug 见案例 008)
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### Step 1 — Collect symptoms

```
I have a bug and want you to help diagnose it. Do not rush to a fix.
First collect symptoms:
1. Full error output / stack trace (I'll paste it).
2. Reproduction steps: starting state, actions, result — as precise as possible.
3. Environment: versions, config, data characteristics.
4. Recent changes: when did it last work? What changed since?

Rules: you ask for the missing information. I describe symptoms only,
not the cause I suspect.
```

### Step 2 — Locate (bisect)

```
Symptoms collected: [repro steps + full error + change timeline].
Locate the root cause:
1. Read the stack trace; pinpoint the exact throw site.
2. If this looks like a regression: design a git bisect plan
   (criteria for a good vs bad commit).
3. Shrink the repro: which steps can be removed and it still reproduces?

Deliver LOCATION.md: suspicious code sites + evidence + hypotheses to test.
Each hypothesis carries a falsifiable prediction:
"if true, we should observe X".

Hard rule: locate root-cause candidates, not "the line that threw".
```

### Step 3 — Verify hypothesis and fix

```
Hypothesis: [H1 + falsifiable prediction].
Verify: confirm the prediction in the code (read the path / add logging /
breakpoint).

After verification:
1. If confirmed: apply a minimal fix (root cause only, no side changes).
2. Reproduce the original steps to confirm the bug is gone + run related tests.
3. Add a regression test that pins the repro case.

Deliver: root-cause explanation (why this is the cause, not a symptom)
+ diff summary + verification results.
Hard rule: the fix must be explainable with "why".
"It works now" is not an explanation.
```

## 中文

### 步骤 1 — 症状收集

```
我遇到一个 bug,想让你帮我诊断。先别急着给修复方案,先收集症状:
1. 完整报错输出/栈追踪(我贴给你)
2. 复现步骤:从什么状态开始、什么操作、什么结果(越精确越好)
3. 环境:版本、配置、数据特征
4. 最近变更:上次正常是什么时候?之后改了什么?

规则:你负责追问缺的信息;我只描述现象,不描述我猜的原因
```

### 步骤 2 — 二分定位

```
症状已齐:[复现步骤 + 完整报错 + 最近变更时间线]。
定位根因:
1. 从栈追踪读,指出异常抛出的精确位置
2. 若疑似回归:设计 git bisect 计划(好/坏 commit 的判定标准)
3. 缩小复现:哪些步骤删掉后仍能复现?

产出 LOCATION.md:可疑代码位置 + 依据 + 待验证假设
(每个假设带"若为真应观测到 X")

硬性要求:定位到根因候选,不是"报错的那一行"
```

### 步骤 3 — 假设验证与修复

```
假设:[H1 描述 + 可证伪预测]。
验证:在代码中确认该预测是否为真(读代码路径/加日志/断点)。
验证后:
1. 若成立:给最小修复(只改根因,不顺手修别的)
2. 用原始复现步骤验证 bug 消失 + 跑相关测试
3. 补一个回归测试,固化复现用例

产出:根因解释(为什么这是根因不是症状)+ diff 说明 + 验证结果
硬性要求:修复必须能用"为什么"解释,不许"改了就好了"
```