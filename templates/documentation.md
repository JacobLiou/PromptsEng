# 文档撰写(三步)

> 来源案例:015
> 语言选择:英文内容用英文版;中文内容/中文读者用中文版(按目标读者语言选)

## English

### Step 1 — Define the spec (most important)

```
I need to write a document on [topic]. Do not draft yet. First define
the spec; deliver DOC_SPEC.md:

1. Reader profile: who reads it? (newcomer / user / maintainer / decision
   maker) In what situation?
2. Purpose: after reading, what task must the reader be able to do?
3. Outline: based on reader and purpose, list sections with each section's
   necessity and expected length.
4. Length budget: total cap of [N] words. Each section serves one purpose;
   sections without a purpose are deleted.

Hard rules:
1. The outline needs my confirmation before any drafting.
2. Any "background" section must state which reader task it serves —
   if it can't, delete it.
```

### Step 2 — Collect facts

```
Based on DOC_SPEC.md, collect the facts the document needs; deliver
DOC_FACTS.md:
1. Extract from code / config / actual runs (not from training knowledge).
2. Every fact carries its source (file path / command output / link).
3. Any code example used in the document must be actually executed,
   with its run result attached.

Hard rules: facts you can't find are marked "unknown", never invented.
Examples that haven't been run are not allowed into the document.
```

### Step 3 — Write and verify

```
Based on DOC_FACTS.md and DOC_SPEC.md, write the document; deliver
[filename].
1. Follow the outline exactly — no added or removed sections.
2. Match terminology to the reader (newcomer reader: every term
   explained or linked).
3. Keep source annotations on every fact; mark code examples "verified".
4. Add a provenance header: generation date + corresponding code version;
   note "must be updated when the code changes".

Acceptance:
1. Length within budget.
2. Simulate the reader: list what they can and cannot do after reading;
   compare against the purpose statement; close any gaps.
3. No unsourced factual assertions anywhere.
```

## 中文

### 步骤 1 — 定规格(最重要)

```
我要写一份文档,主题是 [XX]。先别写正文,先定规格,产出 DOC_SPEC.md:

1. 读者画像:谁读?(新人/使用者/维护者/决策者)在什么场景下读?
2. 用途:读完这篇文档,读者要能完成什么任务?
3. 结构大纲:基于读者与用途列大纲,标注每部分的必要性和预计篇幅
4. 长度预算:全文上限 [N] 字;每部分一个用途,没有用途的部分删掉

硬性要求:
1. 大纲先给我确认,确认前不写正文
2. 任何"背景介绍"类部分必须说明它服务哪个读者任务,说不出的删掉
```

### 步骤 2 — 收集事实

```
基于 DOC_SPEC.md,收集文档所需的事实,产出 DOC_FACTS.md:
1. 从代码/配置/实测中提取(不是从训练知识)
2. 每个事实标注来源(文件路径/命令输出/链接)
3. 文档中要用的代码示例:全部实际运行验证过,附运行结果

硬性要求:查不到的事实写"未知",不编;示例不经过实跑不许进文档
```

### 步骤 3 — 写作与验证

```
基于 DOC_FACTS.md 和 DOC_SPEC.md,写正文,产出 [文件名]。
1. 严格按大纲,不许增删部分
2. 术语水平与读者匹配(新人读者:每个术语解释或链接)
3. 每个事实保留来源标注;代码示例标注"已验证"
4. 文档头部附溯源头:生成日期 + 对应代码版本;注明"代码变更时必须同步更新"

验收标准:
1. 长度在预算内
2. 模拟读者做自测:列出读完能做什么、不能做什么,对比用途声明,缺口要补
3. 全文无任何无来源的事实断言
```