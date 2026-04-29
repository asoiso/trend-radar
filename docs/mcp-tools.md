# `mcp__trendradar__*` 工具速查

最后更新：2026-04-29。本文档面向 skill 内 prompt 引用，按用途分组，每条只列**何时用** + **关键参数**。完整 schema 以 MCP server 自带描述为准。

## 1. Discovery（找话题 / 找素材）

| 工具 | 何时用 | 关键参数 |
| --- | --- | --- |
| `get_latest_news` | 抓最新原始 news 流 | `limit`, `platforms`, `since` |
| `get_trending_topics` | 跨平台热搜榜聚合 | `platforms`, `top_n`, `date_range` |
| `get_latest_rss` | 取最新 RSS 条目（媒体/博客） | `limit`, `feed_ids?`, `since` |
| `search_news` | 关键词命中 news | `query`, `platforms?`, `date_range`, `limit` |
| `search_rss` | 关键词命中 RSS | `query`, `feed_ids?`, `date_range`, `limit` |
| `list_available_dates` | 知道哪些日期有数据 | `source?` (news/rss) |
| `get_news_by_date` | 取指定一天的 news 全集 | `date` (YYYY-MM-DD), `platforms?`, `limit?` |

## 2. 单条 / 批量读文章

| 工具 | 何时用 | 关键参数 |
| --- | --- | --- |
| `read_article` | 拿单篇原文 + 元数据 | `article_id` |
| `read_articles_batch` | 一次拿多篇（深挖时常用） | `article_ids: string[]` |

## 3. Analysis（深挖 / 趋势 / 情感 / 数据）

| 工具 | 何时用 | 关键参数 |
| --- | --- | --- |
| `analyze_topic_trend` | 单话题完整分析（核心） | `topic`, `mode`, `date_range`, `extract_mode` |
| `find_related_news` | 找同主题/相邻话题素材 | `seed`（topic 或 article_id）, `limit` |
| `analyze_sentiment` | 情感极性 + 强度分布 | `articles` 或 `topic`, `granularity` |
| `analyze_data_insights` | 量化分析（数量/分布/Top） | `dimension`（platform/keyword/time）, `date_range` |
| `compare_periods` | 同比/环比 | `topic`, `period_a`, `period_b` |
| `aggregate_news` | 聚合切片（按平台/时间/tag） | `group_by`, `date_range`, `filters?` |

`analyze_topic_trend.mode` 可选值：

- `trend` — 时间序列热度走势
- `lifecycle` — 萌芽/上升/高峰/衰退阶段判定
- `viral` — 病毒系数 / 传播路径 / 是否能爆
- `predict` — 未来 24-72h 走势预测

## 4. Reporting

| 工具 | 何时用 | 关键参数 |
| --- | --- | --- |
| `generate_summary_report` | 生成 markdown/json 报告 | `topic?`, `date_range`, `template`（daily/weekly/topic/comparison）, `format` |
| `resolve_date_range` | 自然语言→标准 range | `expr`（"今天"/"上周"/"近30天"/{start,end}） |

## 5. Notifications

| 工具 | 何时用 | 关键参数 |
| --- | --- | --- |
| `get_notification_channels` | 看可用渠道 | — |
| `get_channel_format_guide` | 取某渠道排版规范 | `channel` |
| `send_notification` | 实际推送 | `channel`, `title`, `body`, `payload?` |

## 6. System / Ops

| 工具 | 何时用 | 关键参数 |
| --- | --- | --- |
| `get_system_status` | 服务健康检查 | — |
| `get_storage_status` | 存储/数据库容量 | — |
| `get_rss_feeds_status` | RSS 抓取健康度 | — |
| `get_current_config` | 看当前生效配置 | — |
| `check_version` | 版本号 | — |
| `trigger_crawl` | 主动触发抓取 | `source?`, `platforms?` |
| `sync_from_remote` | 从远端拉数据 | `since?` |

## 通用参数模式

### `date_range`

接受预设字符串或显式区间：

| 预设 | 含义 |
| --- | --- |
| `"today"` | 今天 |
| `"yesterday"` | 昨天 |
| `"last_week"` | 最近 7 天 |
| `"last_month"` | 最近 30 天 |
| `{ "start": "2026-04-01", "end": "2026-04-29" }` | 显式区间（YYYY-MM-DD） |

不确定时先调 `resolve_date_range` 把自然语言 expr 转成 `{start,end}`。

### `platforms`

可组合传入：

```
zhihu, weibo, douyin, bilibili-hot-search, baidu, toutiao,
thepaper, ifeng, tieba, cls-hot, wallstreetcn-hot
```

- 全网热搜：`["weibo","douyin","baidu","toutiao","bilibili-hot-search"]`
- 财经/资讯：`["cls-hot","wallstreetcn-hot","thepaper","ifeng"]`
- UGC/社区：`["zhihu","tieba","bilibili-hot-search"]`

### `extract_mode`

仅 `analyze_topic_trend` 等分析类用：

- `keywords` — 已有清晰关键词，按词命中（精确，召回低）
- `auto_extract` — 让模型从 topic 描述自动抽词（模糊话题用，召回高）

### Article ID 流转

`get_*` / `search_*` 返回的 `id` 字段，可以直接喂给 `read_article` / `read_articles_batch` / `find_related_news`，深挖链路上注意复用，不要二次搜索。
