---
name: funpy-spider
description: 维护 FunpySpiderSearchEngine 的 Scrapy 爬虫与 ElasticSearch/MySQL 入库。用户提到知乎、拉勾、伯乐、scrapy crawl、ES pipeline、search.sql 或改蜘蛛时使用。
icon: terminal
color: green
paths:
  - "FunpySpiderSearch/**"
  - "main.py"
  - "config_template.py"
  - "search.sql"
  - "scrapy.cfg"
  - "requirements.txt"
---

# FunpySpiderSearch 爬虫

本仓库是爬虫入库端（Scrapy 1.5 + ES 6 / MySQL）。网站搜索端是另一个项目，不要在这里改 Django。

## 站点地图

| 站点 | Spider | Item / ES | 启动 |
|---|---|---|---|
| 知乎 | `FunpySpiderSearch/spiders/zhihu.py` | `sites/zhihu/` | `scrapy crawl zhihu` 或 `main.py`（默认知乎） |
| 拉勾 | `FunpySpiderSearch/spiders/lagou.py` | `sites/lagou/` | `scrapy crawl lagou` |
| 伯乐 | `FunpySpiderSearch/spiders/jobbole.py` | `sites/jobbole/` | `scrapy crawl jobbole` |

入库：

- ES：`ElasticSearchPipeline` 调 `item.save_to_es()`，映射在各站点 `es_*.py`
- MySQL：`MysqlTwistedPipeline`（settings 里默认注释）调 `item.save_to_mysql()`；表结构在根目录 `search.sql`，字符集 `utf8mb4`
- Redis 计数若被用到，保持现有 key 命名，不要另起一套

## 配置

- 密钥只放本地 `config.py`。仓库里是 `config_template.py`。不要提交账号密码，不要把已填的 `config.py` 加进 git。
- `settings.py` 从 `config` 读 `SQL_USER` / `SQL_PASSWORD` / `SQL_DBNAME`。改模板时同步字段名。
- `ROBOTSTXT_OBEY = False`、知乎侧有 sleep：改抓取节奏时先看对应 spider 的延时和登录逻辑，不要为了「快」去掉延时。

## 改代码时

1. 先读目标站点的 spider + item + `es_*.py`，确认字段和 ES 类型。
2. 只改被用户点名的站点，除非三个站点共享的 pipeline/工具函数坏了。
3. Item 字段、`save_to_es`、`save_to_mysql`、`search.sql` 一起改，避免只改一边。
4. 网站 HTML/登录年久失修。先用最小请求验证选择器是否还在，再大规模改解析。
5. 不要把 Cookie、手机号、密码写进代码或 PR。

## 验收

- 语法：改动的 Python 文件能 import / 编译。
- 说明测过什么、因缺 ES/MySQL/登录而没测什么。
- 提交说明用中文、写清站点。
