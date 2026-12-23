# Code Review

> 来源案例:019
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

```
Review this PR / code change: [diff or file scope].
The PR's intent: [PR description / requirement link].

Review focus (by priority, one focus per round):
Round 1 Correctness: logic errors, edge cases, null handling,
        concurrency, error handling.
Round 2 Security: injection, authorization, sensitive data exposure.
Round 3 Maintainability: naming, duplication, complexity.
(style issues go last, in a single final round)

Rules:
1. For critical paths, simulate execution with 2-3 concrete input values.
   Report where "actual behavior" diverges from "intended behavior".
2. Each finding: code location + problem + triggering consequence
   + suggested fix + severity (blocker / major / minor).
3. No "looks good overall" conclusions. If nothing found, say exactly that
   and list what you checked.
4. Mark uncertain items as "needs confirmation" — never fake certainty.
```

## 中文

```
审查这个 PR/代码变更:[diff 或文件范围]。
该 PR 的意图:[PR 描述/需求链接]。

审查焦点(按优先级,一轮只做一类):
第 1 轮 正确性:逻辑错误、边界条件、空值、并发、错误处理
第 2 轮 安全:注入、越权、敏感信息泄露
第 3 轮 可维护性:命名、重复、复杂度
(风格问题单独最后一轮,一次给完)

规则:
1. 对关键路径,用 2-3 组具体输入值模拟执行,
   报告"实际行为"与"预期行为"不符之处
2. 每条意见:代码位置 + 问题 + 触发后果 + 建议修法 +
   严重度(阻断/重要/建议)
3. 禁止"总体不错"类结论;没发现问题就明确说
   "未发现该类问题",并列出你检查了什么
4. 不确定的标"需确认",不许装确定
```