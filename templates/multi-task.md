# 多任务协同(编排 / 派发 / 合并)

> 来源案例:014
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版
> 注意:子代理不继承会话上下文——派发 prompt 必须自包含

## English

### 1. Orchestration plan

```
I have [N] tasks to run in parallel/sequence: [task list].
Plan the orchestration first; deliver ORCHESTRATION.md:
1. Dependency DAG: each task = inputs (existing files / upstream
   deliverables) + output (deliverable file) + acceptance criteria.
2. Parallel-safety analysis: read-only tasks can run in parallel;
   write tasks must list the files they write; tasks writing the same
   file must be serialized.
3. Execution order and start conditions: a downstream task starts only
   after its upstream deliverable passes acceptance.

Hard rule: every task's output must be a file — never session-only output.
```

### 2. Task dispatch (self-contained)

```
Execute task [ID]: [goal].
Inputs: read [file list] (including upstream deliverable [xxx.md]).
Output: produce [deliverable file], containing: conclusions + evidence
(file paths / command outputs) + open issues list.
Acceptance criteria: [verifiable criteria].

Hard rules:
1. Treat every conclusion in upstream deliverables as a hypothesis:
   verify what you can; mark the rest "unverified" in your deliverable.
2. Write only [deliverable file]; never modify any other file.
3. Missing information → "unknown", never invent.
```

### 3. Merge review (main session)

```
All subtasks are done. Deliverables: [file list].
Do a merge review; deliver SUMMARY.md:
1. Per-deliverable acceptance: check each against its criteria.
2. Conflict detection: conclusions that contradict between deliverables.
3. Gap detection: plan goals not yet covered.
4. Summary: final conclusions + open questions.

Hard rule: report contradictions and gaps honestly — never paper over them.
```

## 中文

### 1. 编排计划

```
我有 [N] 个任务要并行/串行执行:[任务列表]。
先做编排计划,产出 ORCHESTRATION.md:
1. 依赖 DAG:每个任务 = 输入(读哪些现有文件/上游交付物)+ 输出(交付物文件)+ 验收标准
2. 并行安全分析:只读任务可并行;写任务列出写哪些文件;写同一文件的串行
3. 执行顺序与启动条件:下游启动条件 = 上游交付物验收通过
硬性要求:每个任务的输出必须是文件,不许只输出到会话里
```

### 2. 任务派发(自包含)

```
执行任务 [编号]:[目标]。
输入:读 [文件清单](含上游交付物 [xxx.md])
输出:产出 [交付物文件名],包含:结论 + 证据(文件路径/命令输出)+ 遗留问题清单
验收标准:[可验证标准]

硬性要求:
1. 上游交付物中的结论一律当假设对待:能用证据验证的验证;
   验证不了的在你的交付物里标注"未验证"
2. 只写 [交付物文件名],禁止修改任何其他文件
3. 信息不足写"未知",不编
```

### 3. 合并审阅(主会话)

```
子任务已全部完成,交付物清单:[文件列表]。
做合并审阅,产出 SUMMARY.md:
1. 逐项验收:对照各任务的验收标准确认
2. 冲突检测:交付物之间结论矛盾的地方
3. 遗漏检测:编排计划的目标还有哪些没被覆盖
4. 汇总:最终结论 + 未决问题清单
硬性要求:矛盾与遗漏如实报告,不许"和稀泥"
```