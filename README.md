# today-security-reviewer

```yaml
skill: security-reviewer
repo: https://github.com/AlibabaDamo888/today-security-reviewer
for: Today (todayai.cn) local skill
category: security
what: "安全审查：对代码与配置找漏洞，按严重度出结构化报告（位置、风险、利用方式、修法），涵盖 OWASP、依赖与云配置。"
use_when:
  - "代码上线前过安全审"
  - "查一段登录/上传/支付逻辑的安全问题"
  - "要一份带严重度的审计报告"
not_for:
  - "替用户做渗透测试"
  - "保密合规审计"
triggers:
  - "安全审查一下"
  - "查下有没有漏洞"
  - "这段代码有安全风险吗"
  - "帮我做安全审计"
skill_path: ~/.today/skills/user/security-reviewer/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-security-reviewer.git ~/.today/skills/user/security-reviewer
commands:
  - "读 references/upstream-skill.md 的完整流程（Jeffallan/claude-skills）"
input: "代码目录、文件或配置"
output: "分级安全报告 + 修法"
runtime: "纯提示词；可配合 grep"
upstream: https://github.com/Jeffallan/claude-skills
upstream_stars: "12829"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)（2026-12-28：12829 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-security-reviewer.git ~/.today/skills/user/security-reviewer
```

「审查下我登录和上传这块代码的安全」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/infrastructure-security.md
references/penetration-testing.md
references/report-template.md
references/sast-tools.md
references/secret-scanning.md
references/upstream-skill.md
references/vulnerability-patterns.md
```

## 致谢

- 上游：[Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)

## 许可证

MIT，见 `LICENSE`。
