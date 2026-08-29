---
name: drive-files
description: 用 Google Drive MCP 查找、阅读、复制和整理文件。用户提到网盘、表格、文档、估值模板、市場週期或「在 Drive 里找」时使用。
icon: book-open
color: cyan
---

# Google Drive 文件

先发现工具 schema，再调用。命名空间是 `Google-drive`。

## 搜索

`search_files` 的 `query` 是 Drive 结构化语法，**不是** Lucene，也不是 `技能 OR skill` 这种裸 OR。

```text
title contains '週期'
fullText contains 'WACC'
owner = 'me'
sharedWithMe = true
parentId = 'root'
modifiedTime > '2024-01-01T00:00:00Z'
mimeType = 'application/vnd.google-apps.spreadsheet'
```

条款用 `and` / `or` / `not` 和括号连接。字符串用单引号。

踩坑：

- 不要把「表格、文档、PDF、文件夹」写进 `title contains` / `fullText contains`。类型用 `mimeType`。
- 电子表格：`application/vnd.google-apps.spreadsheet`
- 文档：`application/vnd.google-apps.document`
- 文件夹：`application/vnd.google-apps.folder`
- 空结果先放宽条件，再换 `fullText`；不要改成非法 query。

## 阅读

- 自然语言摘要用 `read_file_content`。
- 要原样导出再 `download_file_content`（Google 类型需设 `exportMimeType`）。
- 权限用 `get_file_permissions`。共享文件常常只有读权限。

## 写入

| 用户说法 | 做法 |
|---|---|
| 找 / 读 / 总结 | 只读 |
| 基于某表做一份自己的 | `copy_file` 到用户自己的目录，再改副本 |
| 新建清单/文档 | `create_file`；文本用 `textContent` |
| 改已有文件 | `update_file`，且确认用户可写 |

不要改他人共享模板（例如别人的估值表、周期表）。先复制。

## 本用户已有锚点

最近网盘里常见、优先按标题搜：

- 《市場週期評估表》— 周期评分，走 `market-cycle`
- 《DCF現金流估值模型》与《現金流折現估值模型(含WACC).xlsx》— 走 `dcf-valuation`
- 「Google 地球」文件夹 — 仅用户明确提到地图/地球时打开
