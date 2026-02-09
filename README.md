# Skiplagged Flight Monitor with Bright Data MCP

[![Make.com](https://img.shields.io/badge/Make.com-6D00CC?style=flat&logo=make&logoColor=white)](https://www.make.com/)
[![Bright Data MCP](https://img.shields.io/badge/Bright%20Data-MCP-00D4AA?style=flat)](https://brightdata.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A Make.com automation that scrapes cheap flight prices from Skiplagged using Bright Data MCP, validates inputs with regex, and stores the cheapest flight deals in Google Sheets.

## What It Does

- Scrapes Skiplagged flight search pages for the cheapest available prices
- Validates input URL, route, and date formats using regex before scraping
- Extracts structured flight data: price, currency, number of prices found, and status
- Saves successful results to Google Sheets with full flight details
- Handles invalid inputs, MCP errors, and logical failures separately
- Retries MCP failures automatically (1 retry with 1-minute interval)

## How It Works

```
Build Search Inputs --> Router (Validate Format):
    |-- Valid Inputs --> MCP Fetch Cheapest Flight --> Parse JSON --> Router (Check Status):
    |       |-- Success --> Google Sheets
    |       +-- Not Success --> Log Error
    +-- Invalid Inputs --> Log "Invalid URL"
```

You provide a Skiplagged URL with route and date (e.g., `NYC/LAX` on `2026-02-04`). The automation validates the input format using regex patterns, then uses Bright Data MCP to scrape the page and extract the cheapest flight price. Successful results are saved to Google Sheets.

## Input Variables

| Variable     | Default                                             | Description                  |
| ------------ | --------------------------------------------------- | ---------------------------- |
| `Source_URL` | `https://skiplagged.com/flights/NYC/LAX/2026-02-04` | Skiplagged flight search URL |
| `Route`      | `NYC/LAX`                                           | Airport codes (origin/dest)  |
| `Date`       | `2026-02-04`                                        | Flight date (YYYY-MM-DD)     |

## Output Schema

| Column             | Type   | Description                        |
| ------------------ | ------ | ---------------------------------- |
| source_url         | text   | Skiplagged search URL used         |
| route              | text   | Flight route (e.g., NYC/LAX)       |
| date               | text   | Flight date                        |
| cheapest_price     | number | Lowest price found                 |
| currency           | text   | Price currency (e.g., USD)         |
| prices_found_count | number | Total number of prices on the page |
| status             | text   | Result status (success/failure)    |

## Prerequisites

- [Make.com](https://www.make.com/) account (free or paid)
- [Bright Data](https://brightdata.com/) account with MCP access (free tier: 5,000 credits, no credit card required)
- Google account (for Google Sheets output)

## Quick Start

1. **Import** the `blueprint.json` into Make.com ([IMPORT-GUIDE.md](IMPORT-GUIDE.md))
2. **Connect** Bright Data MCP ([SETUP.md](SETUP.md))
3. **Create** a Google Sheet using the [CSV template](google-sheets-template.csv)
4. **Configure** the search inputs (URL, route, date)
5. **Run** the scenario

## Error Handling

- **Invalid inputs**: Regex validation catches malformed URLs, routes, or dates before making any MCP call
- **MCP errors**: If the Bright Data MCP call fails, error details are captured and the scenario retries once after 1 minute
- **Invalid JSON**: If the MCP response can't be parsed, the error is logged separately
- **Logical failures**: If MCP returns data but status is not "success", the result is logged without saving to Sheets

## Documentation

- [SETUP.md](SETUP.md) -- Step-by-step setup guide
- [ARCHITECTURE.md](ARCHITECTURE.md) -- Technical deep-dive
- [IMPORT-GUIDE.md](IMPORT-GUIDE.md) -- How to import and customize

## License

MIT
