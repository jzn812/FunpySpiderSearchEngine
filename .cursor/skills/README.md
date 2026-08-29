# 自建技能清单

本仓库的项目级 Agent Skills。云端代理会从 `.cursor/skills/` 自动发现它们；本地桌面端也会加载。用户级目录 `~/.cursor/skills/` **不会**同步到云端代理，所以个人常用流程写在这里。

官方说明：[Cursor Agent 技能](https://cursor.com/cn/docs/skills) · [开放标准](https://agentskills.io)

## 怎么用

- 聊天输入 `/` 再搜技能名，例如 `/research-plan-execute`
- `@技能名` 把技能附到当前消息
- Option+Enter（Mac）或 Alt+Enter（Windows）把技能当成整段会话的自定义模式
- 描述写清楚时，代理也可能自动选用

`name` 必须等于文件夹名，只能用小写字母、数字和连字符。

## 已落地（可直接调用）

| 技能 | 分类 | 调用 | 何时用 |
|---|---|---|---|
| [research-plan-execute](workflow/research-plan-execute/SKILL.md) | 工作流 | `/research-plan-execute` | 跨应用调研、规划、落地；默认任务节奏 |
| [gmail-inbox](apps/gmail-inbox/SKILL.md) | 应用 | `/gmail-inbox` | 查信、分类、起草、回复（未明确要求不发送） |
| [drive-files](apps/drive-files/SKILL.md) | 应用 | `/drive-files` | 在 Google Drive 里找、读、整理文件 |
| [market-cycle](investing/market-cycle/SKILL.md) | 投资 | `/market-cycle` | 按网盘《市場週期評估表》做周期评分 |
| [dcf-valuation](investing/dcf-valuation/SKILL.md) | 投资 | `/dcf-valuation` | 按网盘 DCF 模板做现金流估值 |
| [funpy-spider](project/funpy-spider/SKILL.md) | 本仓库 | `/funpy-spider` | 改知乎 / 拉勾 / 伯乐爬虫或 ES/MySQL 入库 |

## 建议后续自建（先别写空技能）

只在做过一轮真实任务、能抽出步骤和踩坑后再建。下面是按现有工具和网盘列的候选：

| 候选 | 触发场景 | 建议素材 |
|---|---|---|
| `weekly-brief` | 「本周邮件/网盘摘要」 | Gmail + Drive 最近 7 天 |
| `inbox-zero` | 「清收件箱」 | `gmail-inbox` 之上的批次处理规则 |
| `drive-dedupe` | 「整理重复表格」 | 估值模板副本很多时 |
| `zh-commit` | 频繁中文提交说明不一致 | 本仓库近期 commit 文风 |
| `es-reindex` | ElasticSearch 映射或 IK 分词变更 | `sites/es_*` 与线上 mapping |

不要为「绕过学时」「未授权定位/追踪」这类请求建技能。

## 目录约定

```text
.cursor/skills/
├── README.md                 ← 本清单
├── workflow/                 ← 做事节奏
├── apps/                     ← Gmail / Drive 等 MCP
├── investing/                ← 绑定你网盘里的真实模板
└── project/                  ← 只服务本仓库代码
```

类别文件夹只负责归类。技能身份是含 `SKILL.md` 的那一层目录名。

## 新增技能检查单

1. 先用代理做完一件真事，再把可复用步骤抽出来。
2. 建 `.cursor/skills/<分类>/<name>/SKILL.md`，`name` 与文件夹一致。
3. `description` 同时写「做什么」和「什么时候用」，并带上会触发的中文关键词。
4. 只写代理不知道的约定、工具语法和踩坑；不要复述常识。
5. 主文件保持短；长参考放到 `references/`，并写明何时才读。
6. 更新本清单表格。
7. 提交后云端代理下次拉到该提交即可用。

## Cursor 已有、不必自建

`/create-skill` `/create-rule` `/review` `/canvas` `/babysit` `/loop` `/split-to-prs` `/migrate-to-skills` `/subscribe` 等由 Cursor 维护。自建技能用来补它们没有的个人流程和本仓库约定。
