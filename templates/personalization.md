# 个性自动化(偏好提取 / 规则生成 / 规则审计)

> 来源案例:016
> 语言选择:按你思考所用语言;规则文件语言与被约束的任务语言一致

## English

### 1. Preference extraction (interview)

```
I want to persist my preferences as rule files. Act as an interviewer;
extract my preferences through questions:
1. My top 3-5 concerns (what output would make me dissatisfied?)
2. In my common scenarios, what do I repeat every time?
3. What have I corrected you on? (the strongest preference signal)
Deliver a preference list: each item = a behavioral rule + one example
+ scope (global / project / session).
Hard rule: rules must be executable ("reply in Chinese"), never wishes
("be professional").
```

### 2. Rule file generation

```
Based on the preference list, generate the rule file:
1. Each rule: one-line behavioral instruction + example.
2. Tiers: must / prefer / avoid.
3. Total no more than [10] rules; extras get merged or moved to
   skills/templates.
Hard rules: only currently-effective rules, no wishes; on conflict with
existing rules, surface the conflict for my judgment — never override.
```

### 3. Rule audit (periodic)

```
Audit my rule file [path]:
1. Which rules are outdated or conflict with current reality?
2. Which rules were never triggered? (possibly ineffective)
3. Which rules are frequently violated? (possibly poorly written)
4. Which preferences do I keep correcting verbally but haven't
   made it into the rule file?
Deliver: keep / modify / delete / add list for my line-by-line confirmation.
```

## 中文

### 1. 偏好提取(让 AI 面试你)

```
我想把对你的偏好固化成规则文件。以面试官身份,通过提问提取我的偏好:
1. 我最在意的 3-5 件事(看到什么输出我会不满意?)
2. 我常用场景里,哪些话我每次都重复交代?
3. 我纠正过你哪些点?(最强的偏好信号)
产出偏好清单:每条 = 行为化规则 + 一个例子 + 适用层级(全局/项目/会话)
硬性要求:规则必须可执行("用中文回复"),不许写成愿望("要专业")
```

### 2. 规则文件生成

```
基于偏好清单,生成规则文件:
1. 每条规则:一句话行为指令 + 示例
2. 分级:必须/尽量/避免
3. 总数不超过 [10] 条,超出的合并或移到技能/模板
硬性要求:只写现在有效的,不写愿望;与已有规则冲突时指出让我裁决
```

### 3. 规则审计(定期)

```
审计我的规则文件 [路径]:
1. 哪些过时/与现状冲突?哪些从未被触发?(可能无效)
2. 哪些经常被违反?(可能是规则写得不好)
3. 哪些偏好我反复口头纠正、但还没进规则文件?
产出:保留/修改/删除/新增清单,让我逐条确认
```