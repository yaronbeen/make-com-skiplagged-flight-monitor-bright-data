# Setup Guide

## 1. Import the Blueprint

1. Download `blueprint.json` from this repository
2. Open [Make.com](https://www.make.com/) and go to your dashboard
3. Click **Create a new scenario**
4. Click the **...** menu (bottom of the editor) and select **Import Blueprint**
5. Upload the `blueprint.json` file

## 2. Set Up Bright Data MCP Connection

### What is Bright Data MCP?

Bright Data MCP is a free AI-powered web scraping tool that connects directly to Make.com via the Model Context Protocol. It handles proxies, browser rendering, CAPTCHA solving, and anti-bot bypass automatically.

### Free Tier

- **5,000 free credits** on signup
- **No credit card required**
- Credits cover SERP scraping, webpage scraping, and batch operations

### Setup Steps

1. Sign up at [brightdata.com](https://brightdata.com) (free account)
2. Navigate to **MCP Integrations** in your dashboard
3. Copy your **MCP token**
4. In Make.com, click the **MCP Client** module ("Get Cheapest Flight")
5. Click **Add** next to Connection
6. Configure:
   - **Connection type**: SSE (Server-Sent Events)
   - **Server URL**: `mcp.brightdata.com`
   - **Authentication**: Token (paste your token)
7. Click **Save**

### Available MCP Tools

| Tool                  | Description                                      |
| --------------------- | ------------------------------------------------ |
| `search_engine`       | Scrape SERP results from Google, Bing, or Yandex |
| `scrape_as_markdown`  | Scrape a webpage and return content as Markdown  |
| `search_engine_batch` | Run multiple search queries simultaneously       |
| `scrape_batch`        | Scrape multiple URLs simultaneously              |

## 3. Set Up Google Sheets Connection

1. Click the **Google Sheets** module ("Store cheap flight") in the scenario
2. Click **Add** next to Connection
3. Sign in with your Google account and grant permissions
4. Create a new Google Sheet:
   - Import the provided `google-sheets-template.csv`, **OR**
   - Create a blank sheet with headers: `source_url`, `route`, `date`, `cheapest_price`, `currency`, `prices_found_count`, `status`
5. Update the **Spreadsheet ID** in the module to point to your new sheet
6. Ensure the sheet name is **Sheet1** (or update the module to match your sheet name)

> **How to find your Spreadsheet ID**: Open your Google Sheet in a browser. The URL looks like `https://docs.google.com/spreadsheets/d/YOUR_SPREADSHEET_ID/edit`. Copy the long string between `/d/` and `/edit`.

## 4. Configure Input Variables

Click the **Build Search Inputs** module and update:

| Variable     | What to Set                                                              |
| ------------ | ------------------------------------------------------------------------ |
| `Source_URL` | Skiplagged URL, e.g. `https://skiplagged.com/flights/NYC/LAX/2026-02-04` |
| `Route`      | Airport codes, e.g. `NYC/LAX`                                            |
| `Date`       | Flight date, e.g. `2026-02-04`                                           |

### Input Format Requirements

The automation validates inputs with regex before scraping:

| Variable     | Pattern                                             | Example                                             |
| ------------ | --------------------------------------------------- | --------------------------------------------------- |
| `Source_URL` | `https://skiplagged.com/flights/XXX/XXX/YYYY-MM-DD` | `https://skiplagged.com/flights/NYC/LAX/2026-02-04` |
| `Route`      | `XXX/XXX` (3-letter airport codes)                  | `NYC/LAX`                                           |
| `Date`       | `YYYY-MM-DD`                                        | `2026-02-04`                                        |

## 5. Test the Scenario

1. Click **Run once** in the Make.com editor
2. Check each module for green checkmarks
3. Verify the router correctly validated your inputs
4. Open your Google Sheet to verify the flight result was saved
5. Try an invalid URL format to confirm the validation route catches it

## 6. Troubleshooting

| Issue                        | Solution                                                                           |
| ---------------------------- | ---------------------------------------------------------------------------------- |
| MCP connection fails         | Verify your Bright Data token is correct and hasn't expired                        |
| "Invalid URL" logged         | Check that Source_URL, Route, and Date match the required regex patterns           |
| No prices found              | Skiplagged may not have flights for that route/date. Try a popular route           |
| Status is not "success"      | The MCP scraped the page but found no visible prices. Try a different date         |
| Invalid JSON errors          | The MCP response format may vary. Check the error handler output                   |
| Google Sheets not updating   | Verify the spreadsheet ID and sheet name match your configuration                  |
| Can't find error details     | Click the error handler module (pink) after a failed run to see captured variables |
| MCP retried and still failed | Check Bright Data dashboard for credit balance and service status                  |
