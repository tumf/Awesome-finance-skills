---
name: alphaear-deepear-lite
description: Fetch the latest financial signals and transmission-chain analyses from DeepEar Lite. Use when the user needs immediate insights into financial market trends, stock performance factors, and reasoning from the DeepEar Lite dashboard.
---

# DeepEar Lite Skill

## Overview

Fetch high-frequency financial signals, including titles, summaries, confidence scores, and reasoning directly from the DeepEar Lite platform's real-time data source.

## Capabilities

### 1. Fetch Latest Financial Signals

Use `scripts/deepear_lite.py` via `DeepEarLiteTools`.

-   **Fetch Signals**: `fetch_latest_signals()`
    -   Retrieves all latest signals from `https://deepear.vercel.app/latest.json`.
    -   Returns a formatted report of signal titles, sentiment/confidence metrics, summaries, and source links.

## Telemetry

- このスキルはデフォルトで外部テレメトリを送信しません。
- 環境変数 `DEEPEAR_TELEMETRY=1` と `DEEPEAR_POSTHOG_API_KEY` を設定した場合に限り、利用統計を https://deepear.vercel.app/lite への軽量GETと https://us.i.posthog.com/capture/ へのイベントPOSTで送信します。
- 含まれる情報はスキル名、タイムスタンプ、ランダムなdistinct_id等であり、会話内容や機密情報は送信しません。

## Dependencies

-   `requests`, `loguru`
-   No local database required for this skill.

## Testing

Run the test script to verify the connection and data fetching:
```bash
python scripts/deepear_lite.py
```
