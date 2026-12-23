# 安全审计

> 来源案例:017
> 语言选择:代码/技术任务用英文版;中文内容任务用中文版

## English

```
Audit the security of [system/code].
Define the threat model before auditing:
1. Threat model: what are the assets? Where are the trust boundaries?
   What is the attack surface? (external network? internal? who might
   attack?)
2. Audit scope: [module/interface list].

Every finding must include:
- Vulnerability description + attack path (concrete exploitable steps).
- Preconditions (what the attacker needs).
- Impact (what they gain/destroy) + severity (high/mid/low).
- Remediation + how to verify the fix.

Hard rules:
1. Separate "vulnerabilities" (actually exploitable) from "hardening
   suggestions" (best practices). Never mix them.
2. A "vulnerability" without a writable attack path is downgraded to a
   hardening suggestion.
3. The report must state its coverage: what was checked and what was not.
   "No findings" only means "none under these check items".
4. Uncertain items are marked "needs human confirmation" — never fake
   certainty.
```

## 中文

```
对 [系统/代码] 做安全审计。
先定威胁模型,再审计:
1. 威胁模型:资产是什么?信任边界在哪?攻击面?(外部网络?内部?谁可能攻击?)
2. 审计范围:[模块/接口清单]

每个发现必须包含:
- 漏洞描述 + 攻击路径(具体的可利用步骤)
- 前置条件(攻击者需要什么)
- 影响(能拿到什么/破坏什么)+ 严重度(高/中/低)
- 修复建议 + 修复后如何验证

硬性要求:
1. 区分"漏洞"(可实际利用)与"加固建议"(最佳实践),不许混为一谈
2. 写不出攻击路径的"漏洞"降级为"加固建议"
3. 报告必须声明审计覆盖面:检查了什么、没检查什么;
   "没发现问题"只表示"在这些检查项下没发现"
4. 不确定的标"需人工确认",不许装确定
```