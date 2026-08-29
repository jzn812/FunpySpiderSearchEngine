---
name: gmail-inbox
description: 用 Gmail MCP 搜索、阅读、标记和起草邮件。用户提到收件箱、查信、未读、回复、转发、草稿时使用。未明确要求发送时只建草稿。
icon: book-open
color: cyan
---

# Gmail 收件箱

先发现工具 schema，再调用。命名空间是 `Gmail`。

## 搜索

`search_threads` 的 `query` 必须是 Gmail 语法，不要丢自然语言。

常用：

```text
in:inbox is:unread
from:someone@example.com newer_than:7d
subject:关键词 has:attachment
is:unread -in:draft
label:<标签ID>
```

注意：

- `label:` 要标签 **ID**，先 `list_labels`，不要用显示名。
- 默认不含草稿。要找草稿用 `in:draft`。
- 只要收件箱时加 `in:inbox`（已归档/已发送默认会被搜到）。
- `pageSize` 最大 50。先看主题和摘要，需要正文再 `get_thread`。

## 读信

`search_threads` 没有正文。对需要处理的线程调用 `get_thread`。

回信前确认：最新一封是谁发的、要不要回复全员、有没有已有草稿。

## 写与发

| 用户说法 | 做法 |
|---|---|
| 查 / 总结 / 列清单 | 只读，不写 |
| 起草 / 写一封 | `create_draft`，把草稿链接给用户 |
| 按某封回复 | `reply`；未说「发送」就停在草稿（若工具允许） |
| 「发出去」「现在发送」 | 才 `send_message` / 真正发送 |

禁止：

- 用户没点名却群发
- 把验证码、密码、证件号写进聊天或提交到仓库
- 把整封邮件原文贴进公开 PR

## 标签与整理

改标签用 `label_thread` / `unlabel_thread` 或消息级对应工具。先 `list_labels` 对齐 ID。新建标签只有用户明确要求时才 `create_label`。
