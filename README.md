# 工程规范助手

按专业、地区和项目阶段查中国工程建设标准。回答时分别列出版本效力、条文内容和项目适用性，给出可回查的公告、正文位置及检索日期。

[完整 SKILL.md](plugins/engineering-standards/skills/engineering-standards/SKILL.md) · [验收标准](plugins/engineering-standards/skills/engineering-standards/SKILL.md#验收标准) · [3 个测试用例](plugins/engineering-standards/skills/engineering-standards/SKILL.md#3-个测试用例)

## 安装

在支持插件市场的 Codex CLI 中运行以下命令。

```sh
codex plugin marketplace add hujr23/engineering-standards --ref main
codex plugin add engineering-standards@hujr23-engineering
codex plugin list --marketplace hujr23-engineering
```

在新对话中输入 `$engineering-standards`，或直接描述要核对的工程规范问题。也可只安装 [Skill 目录](plugins/engineering-standards/skills/engineering-standards) 到 `~/.agents/skills/engineering-standards/`。选择一种安装方式即可。

## 试用

> 请用 $engineering-standards 核对北京一栋新建普通办公楼的节能设计依据。施工图在 2025 年 3 月首次送审。请分列国家通用规范和地方标准，说明还缺哪些信息才能确定适用版本。

> 请按我提供的两版正式全文，对照同一事项的适用条件、条号、限值、单位和例外，并核查哪些条款已废止。

## 使用边界

插件只包含 Markdown 工作指令和界面配置，不附带标准全文或数据库账号。实时核验需要可访问的官方来源或已授权资料。只有公告时，可核对公告涉及的版本事实，具体条款写“未核实到条款”，并标为“待核实”。

检索结果不替代注册工程师签审和正式合规审查。
