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

## Make It Your Own

This blueprint is a **flexible building block**, not a rigid template. Every part of it -- the prompts, the validation rules, the data structure, and the output -- is designed to be adjusted. Use it as-is for Skiplagged flight tracking, or reshape it into any "validate, scrape, and store" workflow.

### Adjust the MCP Prompt

The MCP prompt is where the magic happens. It tells Bright Data what to scrape and how to structure the response. You can rewrite it to extract completely different data:

- **Extract more flight details**: Add `airline`, `departure_time`, `arrival_time`, `layovers`, `flight_duration` to the prompt
- **Compare multiple results**: Instead of just the cheapest, ask for the top 3 or top 5 cheapest options
- **Add conditions**: Tell the MCP to "only return direct flights", "ignore red-eye flights", or "prefer flights with carry-on included"
- **Change the output format**: Request a JSON array of flights instead of a single cheapest result

### Swap the Data Source

The input doesn't have to be Skiplagged. You can replace it with:

- **Google Flights** URLs for mainstream flight search
- **Kayak or Skyscanner** for broader flight comparison
- **Hotel booking sites** (Booking.com, Hotels.com) for accommodation price tracking
- **A webhook** that receives route/date combinations from another system
- **A Google Sheets feeder** that loops through multiple routes and dates in one run

### Change the Output

Google Sheets is just one option. Replace the output module with:

- **Airtable** for a structured flight deals database with custom views and filters
- **Notion** for a travel planning dashboard shared with your team or group
- **Slack/Email** for instant alerts when a flight drops below your target price
- **A webhook** to feed deals into a travel bot, price comparison API, or booking system
- **Telegram** for mobile-friendly price alerts on the go

### Extend the Logic

The validate-scrape-route pattern is a building block you can expand:

- **Multi-route scanning**: Add a feeder that loops through a list of routes (NYC/LAX, SFO/JFK, etc.)
- **Date range sweeps**: Iterate over a range of dates to find the cheapest day to fly
- **Price threshold alerts**: Add a filter after the status check to only save/notify when price < your budget
- **Historical tracking**: The Sheet already appends rows, so you automatically build a price history over time
- **Round-trip support**: Duplicate the MCP call for the return leg and combine results
- **Schedule runs**: Set the scenario to run hourly or daily to catch price drops

### Example: Turn This Into a Hotel Price Monitor

1. Change the URL to a Booking.com or Hotels.com search page
2. Update the regex validation patterns to match hotel URLs
3. Adjust the MCP prompt to extract: `hotel_name`, `price_per_night`, `rating`, `location`, `availability`
4. Update the Google Sheet columns to match
5. Add a Slack alert for deals under your nightly budget

The blueprint handles the hard parts (input validation, MCP connection, JSON parsing, status routing, retry logic, error handling). You just change what goes in and what comes out.

## Documentation

- [SETUP.md](SETUP.md) -- Step-by-step setup guide
- [ARCHITECTURE.md](ARCHITECTURE.md) -- Technical deep-dive
- [IMPORT-GUIDE.md](IMPORT-GUIDE.md) -- How to import and customize

## License

MIT
