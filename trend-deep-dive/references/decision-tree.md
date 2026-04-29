# Decision tree — picking `analysis_type`

Worked examples for routing a user request to the right `analyze_topic_trend` call. The skill body has the canonical table; this file is for harder cases and combinations.

## Single-intent examples

| User says | Route to |
|---|---|
| "DeepSeek 这周热度怎么样" | `trend`, granularity=`day`, window=last 7d |
| "DeepSeek 现在还火吗" | `lifecycle` |
| "DeepSeek 这波是不是被刷的" | `viral`, `spike_threshold=3.0`, `time_window="24h"` |
| "DeepSeek 接下来 24 小时还会涨吗" | `predict`, `lookahead_hours=24`, `confidence_threshold=0.6` |
| "网友怎么看 DeepSeek" | `trend` (for context) + `analyze_sentiment` (the real deliverable) |

## Multi-intent — run sequentially

Order: `trend` → `lifecycle` → `viral` → `predict`. Each later call benefits from the curve produced earlier.

| User says | Calls in order |
|---|---|
| "深挖一下 DeepSeek,这波怎么演变的,接下来会怎样" | `trend` → `lifecycle` → `predict` |
| "把 DeepSeek 说清楚,是不是异常热度,后面还能火多久" | `trend` → `viral` → `lifecycle` → `predict` |
| "DeepSeek 全方位分析" | all four, in canonical order |

## Granularity selection

| Window length | `granularity` | Why |
|---|---|---|
| ≤ 24h | `hour` | Day buckets collapse to one point — useless |
| 25–72h | `hour` | Intraday shape matters for short bursts |
| 3–14 d | `day` | Default; clean curves |
| 14–60 d | `day` | Still day-level; hour buckets too noisy |
| > 60 d | `day` | Consider asking user if they want weekly aggregation downstream |

## Anomaly thresholds (`viral`)

- `spike_threshold=3.0` — default; "3x baseline within window".
- Lower to `2.0` for niche topics with low base volume (otherwise nothing ever flags).
- Raise to `5.0` for already-popular topics where 3x is normal noise.
- `time_window` should match the user's framing: "今天突然爆了" → `"24h"`; "这两小时刷屏" → `"2h"`.

## Prediction confidence

- `confidence_threshold=0.6` is the default for surfacing a forecast.
- If `predict` returns confidence below threshold, **do not** state a direction — report "信号不足,模型置信度 < 0.6, 不下预测". Offer to widen the window or re-run after more data lands.

## Polysemy disambiguation

When the topic could mean multiple things:

1. Run `find_related_news(reference_title=<topic>, limit=10)` first.
2. Inspect titles. Group into clusters by topic sense.
3. If exactly one sense dominates (≥80% of the 10), proceed with it and note the assumption in the final report.
4. If two or more senses are non-trivial, **stop** and ask the user to disambiguate. Show them the top title from each cluster as evidence.

Examples requiring disambiguation:
- "苹果" — company vs fruit
- "Mercury" — planet vs element vs Freddie Mercury
- "巴菲特" — Warren vs his son Howard
- "Apple Vision" — Apple Vision Pro vs generic computer-vision phrase
