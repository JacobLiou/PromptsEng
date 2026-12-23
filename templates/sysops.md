# 系统运维(操作四件套)

> 来源案例:021
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

```
I need to perform [operation intent, e.g. "restart service XX"] on
[system]. Evaluate first, then execute:
1. Impact surface: who is affected (users / dependents / data)?
   For how long?
2. Rollback plan: how do we recover if it goes wrong?
3. Dry-run: produce the full command list and expected result of each
   step; execute only after I confirm.
4. Post-verification: how do we confirm the system is back in the
   desired state?

Hard rules:
1. No execution without my confirmation. No rollback plan → no execution.
2. During incident triage, "let's restart and see" is forbidden — preserve
   the scene first (logs / state snapshots); restart is a last resort.
3. Log every operation: what was done + why + result + rollback point.
```

## 中文

```
我需要对 [系统] 执行 [操作意图,如"重启 XX 服务"]。
先评估,再执行:
1. 影响面:这个操作影响谁?(用户/依赖方/数据)影响多久?
2. 回滚方案:如果出问题怎么恢复?
3. dry-run:先给出完整命令清单和每步预期结果,我确认后再执行
4. 执行后验证:如何确认系统回到了期望状态?

硬性要求:
1. 我不确认不执行;回滚方案写不出来就不许执行
2. 故障排查时禁止"先重启试试"——先保留现场(日志/状态快照),
   重启是最后手段
3. 每个操作记录:做了什么 + 为什么 + 结果 + 回滚点
```