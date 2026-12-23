# PromptsEng

一个**提示词练习场**:不写业务代码,纯粹探讨 prompt 的合理性。

## 玩法

1. 你丢进来一条真实/假设的 prompt
2. 我们用六要素模型做体检,用九种失败模式做诊断
3. 得出改进版,沉淀为案例

## 分析方法

**把 prompt 当作任务规格书**:Goal(目标)、Context(背景)、Constraints(约束)、Criteria(验收标准)、Output(输出形态)、Role(视角,可选)。每个字都要"做功"。

分析框架详见 [docs/framework.md](docs/framework.md):六要素模型 + 九种失败模式。

## 目录结构

```
PromptsEng/
├── README.md              # 项目说明
├── docs/                  # 知识库(方法论、失败模式分类、结论)
│   ├── framework.md       # 核心框架(六要素 + 九种失败模式)
│   └── case-studies/      # 案例分析(真实 prompt 的解剖)
│       └── _template.md   # 案例分析标准模板
├── experiments/           # (暂存)可复现实验,待后续重启
└── templates/             # 模板库(沉淀验证过的 prompt 模板)
```

## 案例分析列表

| 编号 | 主题 | 新增框架贡献 |
|------|------|-------------|
| 001 | 大型项目上手 prompt | 失败模式 #8 任务粒度超载、#9 无证据要求 |