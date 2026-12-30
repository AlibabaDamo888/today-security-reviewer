---
name: security-reviewer
description: "安全审查：对代码与配置找漏洞，按严重度出结构化报告（位置、风险、利用方式、修法），涵盖 OWASP、依赖与云配置。用户说「安全审查一下」时用。"
metadata:
  version: "today.1"
  today:
    category: security
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Grep"
---

# security-reviewer（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：代码上线前过安全审
- **用**：查一段登录/上传/支付逻辑的安全问题
- **用**：要一份带严重度的审计报告
- **不用**：替用户做渗透测试
- **不用**：保密合规审计

## 怎么做

1. 定范围（代码、配置、依赖清单）。
2. 查：输入与注入、鉴权越权、敏感数据与密钥、会话、依赖漏洞、云存储权限。
3. 每个问题给：位置、严重度（严重/高/中/低）、攻击路径、修法、修后验证。
4. 按严重度排出先修什么。

## 规则

- 每个问题必须有依据，不夸大。
- 只在自己有权审的代码上做；不做攻击性测试。
- 没扫描过的部分说明没扫。
