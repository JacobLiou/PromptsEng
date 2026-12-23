# 市场调研(地图 + 对标)

> 来源案例:003
> 语言选择:调研全球市场用英文版;调研中文生态用中文版;搜索语言可与提示语言不同,可加一句指定

## English

### Stage 1 — Market map

```
I'm building [category, e.g. a lightweight knowledge-base tool for small
teams] from scratch.
This research serves a decision: [e.g. whether this market still has room,
and where to differentiate].

Use web search as the sole source of truth. Do not use training data.
Scope: open-source projects + commercial products, global market.

Deliver MARKET_MAP.md:
- Full list, one line per product: name | open/commercial | one-line
  positioning | website/GitHub link | last activity date
- Shortlist: mark 5 products worth deep-diving, with reasons.

Hard rules:
1. Every entry carries a link + information date.
2. Only information from the last 12 months; unknown → "unknown",
   never invented.
3. Key data (stars, funding, user counts) needs two independent sources.
```

### Stage 2 — Deep comparison

```
Based on MARKET_MAP.md, deep-dive the selected 5 products.
Dimensions: feature matrix | positioning & pricing | technical architecture
| community activity | documentation quality | real strengths & weaknesses.

Deliver COMPARISON.md:
1. Comparison matrix (dimension × product); each judgment carries a source link.
2. Differentiation insights: each product's true strength (not the
   marketing copy).
3. Conclusions: what this means for my greenfield project — opportunities,
   red oceans to avoid, design ideas worth borrowing.

Hard rules:
1. Separate "fact" from "inference" explicitly.
2. The conclusion must answer: what should my differentiation be, and why?
```

## 中文

### 阶段 1 — 市场地图

```
我要从零做一个 [品类,如:面向中小团队的轻量级知识库工具]。
调研服务于决策:[如:判断这个赛道是否还有机会、找差异化定位]。

请用 web search 搜索,以搜索结果为唯一依据,不要使用训练数据。
范围:开源项目 + 商业产品,全球市场。

产出 MARKET_MAP.md:
- 全景清单,每个产品一行:名称 | 开源/商业 | 一句话定位 | 官网/GitHub 链接 | 最后活跃时间
- 初筛:标注建议深挖的 5 个对象及理由

硬性要求:
1. 每个条目附链接 + 信息获取日期
2. 只采用近 12 个月的信息,查不到写"未知",不许编造
3. 关键数据至少两个独立来源交叉验证
```

### 阶段 2 — 深度对标

```
基于 MARKET_MAP.md,对选定的 5 个产品深度对标。
维度:功能矩阵 | 定位与定价 | 技术架构 | 社区活跃度 | 文档质量 | 真实优劣势

产出 COMPARISON.md:
1. 对比矩阵(维度 × 产品),每个判断附来源链接
2. 差异化洞察:每个产品真正的强项是什么(不是官网自述)
3. 结论:对我从零做这个项目意味着什么——机会点、应避开的红海、可借鉴的设计

硬性要求:
1. "事实"与"推断"分开标注
2. 结论部分必须回答:我的差异化应该是什么?为什么?
```