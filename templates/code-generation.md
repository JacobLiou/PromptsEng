# 代码生成与修改(Code Generation)

> 来源案例:009
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版;混合场景指令中文、术语英文

## English

### New feature

```
Implement [feature] based on [DESIGN-xxx.md / task ID].
Before coding: read [file list] and [project conventions / AGENTS.md].

Constraints:
1. Use only existing project dependencies (check the manifest, not memory).
   A new dependency requires separate justification.
2. Minimal change: touch only files this feature needs. Do not refactor or
   "improve" unrelated code.
3. Follow existing project style (naming, error handling, layering).
   When unsure, ask.

Acceptance:
1. Actually run the relevant tests and build; report real results.
2. On failure, paste the full error output and keep fixing until green,
   or report the blocker honestly.
```

### Modify existing code

```
Modify [file/function]. Goal: [behavior change, e.g. "this endpoint must
return within 1 second"].
Before coding: read the function, its callers, and related tests.

Constraints:
1. Write/update a test describing the new behavior first, then change the
   implementation.
2. Minimal change: the diff must serve only this goal. No side changes.
3. Do not change the external behavior contract (unless explicitly required).

Acceptance:
1. Run all related tests; report real results.
2. Report what changed, why, and the impact surface.
```

## 中文

### 新功能生成

```
基于 [DESIGN-xxx.md / 任务编号],实现 [功能]。
动手前:先读 [相关文件清单] 和 [项目约定文件/AGENTS.md]。

约束:
1. 只用项目已有依赖(查依赖清单,不许凭记忆);确需新增必须单独说明理由
2. 变更最小化:只改实现本功能必需的文件,禁止顺手重构/优化无关代码
3. 遵循项目现有风格(命名/错误处理/分层),不确定时先问

验收:
1. 写完实际运行相关测试与构建,报告真实结果
2. 失败时贴出完整错误输出,继续修,直到通过或如实报告卡点
```

### 修改现有代码

```
修改 [文件/函数],目标:[行为变更,如"这个接口要在 1 秒内返回"]。
动手前:先读该函数、调用方、相关测试。

约束:
1. 先写/改测试来描述新行为,再改实现
2. 变更最小化:diff 必须只服务这个目标,禁止夹带
3. 不改对外行为契约(除非明确要求)

验收:
1. 运行全部相关测试,报告真实结果
2. 输出变更说明:改了什么、为什么、影响面
```