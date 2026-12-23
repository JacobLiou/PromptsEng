# 模板库(Templates)

从案例中提取的高频 prompt 模板,**中英双语**,可直接复制使用。

## 语言选择规则

| 任务类型 | 用哪版 |
|---------|-------|
| 代码/技术任务(英文代码库、英文技术栈) | 英文版 |
| 中文内容任务(中文读者/中文文档/中文用户) | 中文版 |
| 混合场景 | 指令中文、术语英文 |
| 其他 | 优先用你思考所用的语言 |

**原则:prompt 的语言影响模型,文档的语言影响你。** 模板是模型输入,所以双语;知识库是给你读的,所以中文。

(依据:案例 007 语言选择讨论 + 外部证据 "Do Llamas Work in English?" arXiv:2402.10588——Llama-2 内部概念空间偏向英语,但未外推至前沿模型,标注未验证。)

## Token 层注意事项(v0.3)

粘贴模板时遵守物理层原则(synthesis.md 第七节):
- 数据/上下文放前,指令放后(高注意力端)
- 多区段用开放标签 `<SECTION>`,指令中用相同标签名引用
- 关键约束放首尾,不埋中间
- 表格数据转成记录块(字段紧贴值)

## 模板清单

### 高频五件套

| 模板 | 来源案例 | 用途 |
|------|---------|------|
| [code-generation.md](code-generation.md) | 009 | 新功能生成 + 修改现有代码 |
| [bug-diagnosis.md](bug-diagnosis.md) | 013(关联 008) | 确定性 bug 三步诊断 |
| [code-review.md](code-review.md) | 019 | PR 审查 |
| [documentation.md](documentation.md) | 015 | 三步文档撰写 |
| [research.md](research.md) | 003 | 市场地图 + 深度对标 |

### 全量模板(按工作流)

| 模板 | 来源案例 | 用途 |
|------|---------|------|
| [project-onboarding.md](project-onboarding.md) | 002 + 001 | 陌生/零文档项目四阶段上手 |
| [requirements.md](requirements.md) | 004 | 定义问题(苏格拉底)+ 收敛 MVP |
| [architecture-design.md](architecture-design.md) | 005 | 概念建模 → 架构设计 → 详细设计 |
| [task-breakdown.md](task-breakdown.md) | 006 | 里程碑划分 + 任务分解(纵向切片) |
| [intermittent-bug.md](intermittent-bug.md) | 008 | 偶发 bug:假设枚举/观测设计/置信度更新 |
| [architecture-analysis.md](architecture-analysis.md) | 010 | 架构评价四阶段(尺子/事实/诊断/建议) |
| [refactoring.md](refactoring.md) | 011 | 跨文件重构:安全网/小步计划/逐步执行 |
| [build-test.md](build-test.md) | 012 | 测试生成/构建修复/测试审查 |
| [multi-task.md](multi-task.md) | 014 | 多任务:编排/派发/合并审阅 |
| [personalization.md](personalization.md) | 016 | 偏好提取/规则生成/规则审计 |
| [security-audit.md](security-audit.md) | 017 | 安全审计(威胁模型+可利用性论证) |
| [performance.md](performance.md) | 018 | 性能优化:基线/单变量/守卫 |
| [data-pipeline.md](data-pipeline.md) | 020 | 数据管道(数据契约+质量断言) |
| [sysops.md](sysops.md) | 021 | 运维操作四件套 |

## 维护规则

- **案例是源,模板是提取物**:案例更新时同步模板,模板不单独演化
- 新增模板先有案例,再有模板(保持可追溯)
- 模板只含"可直接复制"的 prompt 部分,分析说明留在案例里