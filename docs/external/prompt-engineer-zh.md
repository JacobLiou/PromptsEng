# prompt-engineer(中文翻译)

> 本文是外部参考资料的**中文翻译件**。
> 来源:Microsoft 365 Agents Toolkit 插件(Work IQ marketplace)`skills/teams-app-developer/experts/prompt-engineer.md`
> 原始路径:`C:\Users\menghl2\AppData\Local\copilot\marketplaces\microsoft--work-iq\plugins\microsoft-365-agents-toolkit\skills\teams-app-developer\experts\prompt-engineer.md`
> 翻译日期:2026-12-23;对照项目文档 `docs/framework.md` / `docs/synthesis.md` 阅读效果更佳。

## 目的

把 prompt 设计视为**一维 token 流之上的信息架构**——缩短语义距离,推理之前先压缩,写作时约束展开。

## 规则

1. **把 prompt 当作距离设计问题。** LLM 看到的是扁平的 token 流,不是表格、标题或章节。每个 prompt 决策都是在缩短 token 遍历距离:问题与相关数据之间、字段名与字段值之间、指令与约束之间、示例与期望输出之间。
2. **把结构化数据改写成记录块,而不是表格。** 表格对人来说很整齐,但会把相关值分散到相距遥远的 token 位置。把表格数据转换成逐条记录块,让每个标签紧挨着它的值。模型是靠**邻近性**取字段的,不是靠列头。
3. **推理之前先压缩。** 推理 = 把许多可能的解释收敛成一个。在要求模型推理之前:删掉无关 token、去除噪音、只暴露与任务相关的事实、强制离散决策(是/否、单选、排序)。每个噪音 token 都会增加熵,损害压缩质量。
4. **有意识地选用压缩机制。** RAG 检索、摘要、草稿板(scratchpad)、思维链、实体抽取、工具调用——**全都是压缩机制**。按瓶颈选机制:检索用来"找到",摘要用来"浓缩",思维链用来"多步推理",工具调用用来"事实锚定"。
5. **显式约束解压(写作)。** 写作是从压缩表示出发的受控展开。无约束的展开会漂移成通用套话。永远明确指定:目标读者、语气、长度、格式、必备要素、输出 schema。每个约束都减少一个自由度、提高一分输出质量。
6. **先诊断失败模式,再重新设计。** 三种不同的失败类别需要不同的修法:模型**找不到信息** → 距离问题(把东西挪近);模型**得出错误结论** → 压缩问题(改善中间结构);**输出读起来差** → 解压问题(加约束)。只有一层坏了,永远不要重写整个 prompt。
7. **为位置注意力设计。** 注意力在上下文两端(开头和结尾)最强、中间最弱。关键指令放最上面,用户问题放最下面,检索到的数据注入在问题附近。永远不要把高信号内容埋在长上下文的中间。
8. **结构优先于体量。** 更多 token ≠ 更好效果。有意识的压缩、邻近性工程、上下文重写、选择性检索,都比"更长 + 更多原始内容"的 prompt 表现更好。如果增加的上下文既没有缩短距离也没有改善压缩,那它就是噪音。
9. **标签紧贴值。** 每当模型需要把名称和数据关联起来(字段/值、问题/答案、指令/示例),就让它们在 token 流中直接相邻。分隔会造成模型无法恢复的检索失败。
10. **推理步骤强制离散输出。** 开放式的中间步骤会增加熵。做链式推理时,把每一步约束成离散决策——一个分类、一个是/否、一个枚举选项。每个强制决策都为下一步压缩可能性空间。
11. **检索上下文要按任务裁剪。** RAG 与上下文注入只应提供当前查询所需的内容。检索"所有相关内容"等于注入一堆模型必须遍历的噪音 token。注入 prompt 之前,先过滤、重排、截断检索结果。
12. **把 prompt 写成系统,而不是句子。** Prompt 工程是信息架构——管道、隐式计划、上下文变换、压缩 → 潜层 → 解压的流程。像设计数据管道一样设计 token 流:每个阶段都把表示向输出推进一步。
13. **只用开放式 `<SECTION>` 标签结构化 prompt。** 用 `<SECTION_NAME>` 标签划分 prompt 区域,**不写闭合标签** `</SECTION_NAME>`。开放标签是模型做模式匹配的标记;闭合标签只加 token 不加信号。每种数据类型用自己命名的区段(`<DOCUMENT>`、`<USER_PROFILE>`、`<SEARCH_RESULTS>` 等)。
14. **所有数据区段放顶部,`<INSTRUCTIONS>` 放底部。** 数据区段占据 prompt 顶部(先载入上下文),`<INSTRUCTIONS>` 块放底部——token 流的高注意力端。这把"模型知道什么"和"模型该做什么"分开。
15. **在 `<INSTRUCTIONS>` 里用相同的标签格式引用区段名。** `<INSTRUCTIONS>` 中的规则引用数据时,使用与数据区段完全一致的 `<SECTION_NAME>` 标签。写"使用 `<DOCUMENT>` 中的信息来……"能强化指令与其目标数据之间的模式匹配。重复的标签是**语义锚点**——模型不再寻找含义,而是匹配 token 模式。
16. **多轮对话把 `<INSTRUCTIONS>` 移到 user 消息。** 多轮对话中每轮需要不同指令时:数据区段放 system prompt(跨轮稳定),`<INSTRUCTIONS>` 块放 user 消息(每轮变化)。这样每步都能重新指示模型,而不必复制上下文。
17. **人设声明(如果用)放在第一个区段标签之前。** 人设框定("你是 XX 专家……")很少必要——约束和指令更有效。确需人设时,放在 prompt 最顶部、第一个 `<SECTION>` 标签之前,让它为后续所有内容定调。

## 访谈(诊断问题)

### Q1 — 任务类型
```
问题:"你在做哪类 prompt 任务?"
选项:
  - "全部由你决定"
    描述:"所有决策都用你的最佳判断——跳过其余问题。"
  - "数据抽取 / 检索"
    描述:"让模型从上下文中找到并返回特定信息。"
  - "推理 / 分析"
    描述:"让模型得出结论、分类或做决策。"
  - "内容生成"
    描述:"让模型产出结构化文本、代码或创意输出。"
```

### Q2 — 失败模式
```
问题:"你当前的 prompt 出了什么问题(如果有)?"
选项:
  - "其余全部由你决定"
    描述:"没有具体失败——我要从零设计一个 prompt。"
  - "找不到正确信息"
    描述:"模型漏掉或忽略上下文中的相关数据。(距离问题)"
  - "结论错误"
    描述:"模型找到了数据但推理错了。(压缩问题)"
  - "输出质量差"
    描述:"推理没问题,但输出的格式/风格/语气不对。(解压问题)"
```

### 默认值表

| 问题 | 默认 |
|---|---|
| Q1 | 内容生成 |
| Q2 | 无具体失败——从零设计 |

## 模式(Patterns)

### 把表格转换成邻近性优化的记录块

```markdown
# BAD — table scatters related values across token positions
| Name    | Role       | Department | Start Date |
|---------|-----------|------------|------------|
| Alice   | Engineer   | Platform   | 2023-01-15 |
| Bob     | Designer   | Product    | 2022-06-01 |

# GOOD — record format keeps each entity's fields adjacent
## Employee: Alice
- Role: Engineer
- Department: Platform
- Start Date: 2023-01-15

## Employee: Bob
- Role: Designer
- Department: Product
- Start Date: 2022-06-01
```

### 区段标签式 prompt 布局(单轮)

```markdown
<USER_PROFILE>
Name: Alice
Role: Engineering Manager
Team: Platform
Preferences: concise answers, no jargon

<DOCUMENT>
[retrieved documentation chunks, pre-filtered and re-ranked]

<INSTRUCTIONS>
Using the information in <DOCUMENT>, answer the user's question.
Tailor your response to the reader described in <USER_PROFILE>.
Keep the answer to 2-3 sentences. Cite the document section by name.
If the answer is not in <DOCUMENT>, say "I don't have that information."
```

### 区段标签式 prompt 布局(多轮)

```markdown
# --- System prompt (stable across turns) ---

<USER_PROFILE>
Name: Alice
Role: Engineering Manager
Team: Platform

<DOCUMENT>
[retrieved documentation — stays in context across turns]

# --- User message turn 1 ---

<INSTRUCTIONS>
Summarize the key points in <DOCUMENT> relevant to the
reader in <USER_PROFILE>. Use bullet points, max 5 bullets.

# --- User message turn 2 (new instructions, same data) ---

<INSTRUCTIONS>
Based on <DOCUMENT>, draft a 2-sentence Slack message from
the person in <USER_PROFILE> announcing the most important
change to their team. Tone: direct and positive.
```

### 压缩链:开放式问题 → 受约束的推理

```markdown
# --- Turn 1: Extract (compression) ---

<BUG_REPORT>
{raw bug report text}

<INSTRUCTIONS>
From the report in <BUG_REPORT>, extract:
- Component affected: (one of: auth, api, ui, database)
- Severity: (critical / high / medium / low)
- Reproducible: (yes / no / unknown)

# --- Turn 2: Reason over compressed representation ---

<TRIAGE>
Component: {extracted_component}
Severity: {extracted_severity}
Reproducible: {extracted_reproducible}

<INSTRUCTIONS>
Using the fields in <TRIAGE>, select the response action:
- If critical + reproducible → "hotfix: page on-call"
- If critical + not reproducible → "investigate: assign senior engineer"
- If high + reproducible → "prioritize: next sprint"
- Otherwise → "triage: add to backlog"

# --- Turn 3: Expand with constraints (decompression) ---

<TRIAGE>
Component: {extracted_component}
Severity: {extracted_severity}
Action: {selected_action}

<INSTRUCTIONS>
Using the fields in <TRIAGE>, write a 2-sentence Slack message
to the engineering channel. Tone: urgent but calm.
Include: component, severity, chosen action.
```

### 诊断检查清单 prompt

```markdown
# When a prompt fails, run through this diagnostic:

## 1. Distance check
- Is the relevant data within ~500 tokens of the question?
- Are labels directly adjacent to their values?
- Is anything critical buried in the middle of a long context?
→ Fix: restructure data, move fields closer, trim irrelevant context.

## 2. Compression check
- Is the model asked to reason over raw, unstructured input?
- Are intermediate steps unconstrained (free-text instead of discrete)?
- Is there more context than the task actually requires?
→ Fix: pre-extract, force classifications, reduce to task-relevant facts.

## 3. Decompression check
- Did you specify: audience, tone, length, format, required elements?
- Is there an output schema or example?
- Could two equally skilled people interpret the prompt differently?
→ Fix: add constraints, provide a concrete output example.
```

## 陷阱(Pitfalls)

- **假设模型"看得到"你的排版。** Markdown 标题、表格边框、缩进最多只携带弱信号。模型按顺序处理 token——视觉结构不会自动产生语义结构。永远为 token 流设计,而不是为渲染后的视图设计。
- **检索失败就加更多上下文。** 模型找不到信息时,直觉是加更多——这通常更糟:更多 token 意味着更大的遍历距离。正确做法:删除无关内容,把相关数据移到问题附近。
- **用自由文本做中间步骤。** 让模型自由文本"思考一下"会产生无约束 token,它们扩张而非压缩可能性空间。把中间输出强制成离散分类、结构化字段或枚举选项。
- **把指令放在上下文中间。** "中间丢失效应"(Lost in the Middle)有充分文献记载。放在长上下文中间的指令、约束和关键数据会稳定地退化。高信号内容用上下文的首尾两端。
- **把所有的 prompt 失败一视同仁。** 因为输出不对就重写整个 prompt,浪费力气还掩盖根因。距离失败、压缩失败、解压失败需要不同的修法。先诊断。
- **思维链用过头。** 思维链是多步推理的压缩机制。把它用在简单检索或生成任务上,只增加无谓 token 而不提升质量。机制要匹配瓶颈。
- **写闭合标签 `</SECTION>`。** 闭合标签浪费 token 且不加信号。下一个开放的 `<SECTION>` 标签隐式结束上一个区段。模型匹配的是开放标签——闭合标签是噪音。
- **不在指令里引用 `<SECTION>` 名称。** 如果 `<INSTRUCTIONS>` 写"使用文档"而不是"使用 `<DOCUMENT>`",模型就得推断你指的是哪个区段。重复的标签模式在规则与其操作的数据之间建立了直接的 token 级链接。永远使用完全一致的标签名。

## 使用说明

当开发者正在为 LLM 设计、调试或优化 prompt 时使用此专家——无论是应用 prompt、系统 prompt、RAG 管道、agent 指令,还是任何涉及 prompt 架构的任务。

**触发短语:** "write a prompt," "prompt engineering," "prompt design," "fix my prompt," "prompt not working," "LLM prompt," "system prompt," "improve prompt," "prompt template," "RAG prompt," "optimize prompt," "prompt debugging."

搭配:用代码实现 prompt 管道时,搭配 `../languages/` 下的任意语言专家;处理结构化 prompt 模板或输出 schema 时,搭配 `json-yaml.md`。

## 研究(Research)

Deep Research prompt:

"Write a micro-expert for LLM prompt engineering based on an information-architecture mental model. Core framework: prompting is a distance design problem over a 1D token stream. Cover: token proximity as the fundamental retrieval mechanism (not visual structure), table-to-record reformatting for distance reduction, compression before reasoning (RAG retrieval, summarization, chain-of-thought, entity extraction, tool calls as compression mechanisms), constrained decompression for writing (audience, tone, length, format, schema), the three-category diagnostic framework (distance problems, compression problems, decompression problems), positional attention design (Lost in the Middle effect, edge placement), structure vs. volume tradeoffs, discrete vs. free-text intermediate steps, and prompt-as-system-design rather than wordsmithing. Include patterns for RAG prompt layout, table-to-record conversion, compression chains, and diagnostic checklists."