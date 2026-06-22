# Crypto Market Data Pipeline 🪙

A fully automated **n8n** workflow that monitors cryptocurrency prices in real time,
logs market data, and sends instant email alerts when a coin makes a significant move —
with **zero manual checks**.

Built by [Fahad Al Hanbot](https://github.com/fahadalhanbot-jpg) · [Portfolio](https://fahadalhanbot-jpg.github.io)

---

## What it does

```
CoinGecko API  →  n8n Schedule  →  Price Logic (Δ > threshold?)  →  ┬─ Google Sheets (log)
                                                                    └─ Gmail (alert)
```

1. **Scheduled ingestion** — n8n polls the CoinGecko market API on a fixed interval.
2. **Threshold logic** — a function node flags coins whose price change crosses a set percentage.
3. **Historical logging** — every reading is appended to a Google Sheet for later analysis.
4. **Instant alerts** — when a threshold is crossed, an email is sent automatically via Gmail.

## Tech stack

| Layer        | Tool                          |
|--------------|-------------------------------|
| Orchestration| n8n (cloud)                   |
| Data source  | CoinGecko API                 |
| Logic        | JavaScript (n8n Function node)|
| Storage      | Google Sheets                 |
| Notifications| Gmail                         |

## How to run it yourself

1. Import `workflow.json` into your n8n instance (**Workflows → Import from File**).
2. Connect your **Google Sheets** and **Gmail** credentials in n8n.
3. Set your alert threshold and the coins you want to track in the Function node.
4. Activate the workflow — it runs on schedule from then on.

> Replace `workflow.json` with your exported n8n workflow file.

## Configuration

| Setting        | Where                  | Example        |
|----------------|------------------------|----------------|
| Coins tracked  | Function node          | `bitcoin, ethereum` |
| Alert threshold| Function node          | `5` (% change) |
| Poll interval  | Schedule node          | every 15 min   |
| Sheet target   | Google Sheets node     | your sheet ID  |

## License
MIT — feel free to fork and adapt.
