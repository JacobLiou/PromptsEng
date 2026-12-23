# 构建与测试(生成 / 修复 / 审查)

> 来源案例:012
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

### 1. Test generation

```
Write tests for [module/function].
Behavior spec source: [DESIGN-xxx / requirement ID / interface contract].
Do not infer behavior from the implementation.

Constraints:
1. Cover: happy path + boundaries + error paths (per spec).
2. Every assertion must map to one behavior in the spec; behaviors with
   no spec source are not to be tested.
3. Write a test list first (what to test + which spec item), get
   confirmation, then write code.

Acceptance:
1. Actually run the tests; report results.
2. On failure: judge whether the implementation or the test is wrong.
   Never make tests pass by modifying/deleting them; if a test changes,
   explain which spec item it violates.
```

### 2. Build failure repair (short loop)

```
Build/tests are failing. Full error output: [paste].

Rules:
1. The error output is the only truth — don't guess beyond it.
2. Multiple errors: fix the first one (later ones may be cascading).
   Change one thing at a time.
3. Rebuild after every change; loop until green or a real blocker.

Hard rules: report "what changed → result" at every step.
Never go green by skipping tests or disabling checks.
```

### 3. Test effectiveness review (after generation)

```
Review these AI-generated tests:
1. Would each assertion actually ever fail? (never-failing assertions
   get deleted.)
2. Does each test target behavior or implementation details?
   (mark implementation-coupling ones.)
3. Any test that just restates the implementation? (tautological tests.)
4. What's missing compared to the spec?
Deliver a review list: keep / modify / delete / add.
```

## 中文

### 1. 测试生成

```
为 [模块/函数] 写测试。
行为规格来源:[DESIGN-xxx / 需求编号 / 接口契约],不要从实现推测行为。

约束:
1. 覆盖:正常路径 + 边界 + 错误路径(按规格)
2. 每个断言必须对应规格中的一条行为,写不出来源的行为不许测
3. 先写测试清单(测什么 + 对应哪条规格),确认后再写代码

验收:
1. 实际运行测试,报告结果
2. 若失败:判定是"实现错"还是"测试错",不许通过修改/删除测试来变绿;
   若改测试,必须说明它违反了哪条规格
```

### 2. 构建修复(短循环)

```
构建/测试失败,这是完整错误输出:[粘贴]。
规则:
1. 以错误输出为唯一事实,不许猜输出之外的原因
2. 多个错误时先修第一个(后续可能是级联),每次只改一处
3. 每改一处就跑一次构建,循环直到绿或卡点
硬性要求:每步报告"改了什么 → 运行结果";不许通过跳过测试/禁用检查来变绿
```

### 3. 测试有效性审查(生成后必做)

```
审查这些 AI 生成的测试:
1. 每个断言真的会失败吗?(永远不会失败的断言删掉)
2. 测的是行为还是实现细节?(测实现的标记出来)
3. 有没有测试只是复述了实现?(tautological tests)
4. 有没有该测没测的?(对照规格)
产出审查清单:保留/修改/删除/补测
```