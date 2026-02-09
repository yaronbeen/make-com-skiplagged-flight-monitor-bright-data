# Import Guide

## Method 1: Import via Make.com UI

1. Download `blueprint.json` from this repository
2. Log in to [Make.com](https://www.make.com/)
3. Click **Scenarios** and then **Create a new scenario**
4. Click the **...** menu at the bottom and select **Import Blueprint**
5. Choose the downloaded `blueprint.json` file

## Method 2: Clone and Import

```bash
git clone https://github.com/yaronbeen/make-com-skiplagged-flight-monitor-bright-data.git
cd make-com-skiplagged-flight-monitor-bright-data
```

Then import `blueprint.json` via the Make.com UI.

## Post-Import Configuration

### Required Connections

| Connection      | Module              | Setup Guide                                              |
| --------------- | ------------------- | -------------------------------------------------------- |
| Bright Data MCP | Get Cheapest Flight | [SETUP.md](SETUP.md#2-set-up-bright-data-mcp-connection) |
| Google Sheets   | Store cheap flight  | [SETUP.md](SETUP.md#3-set-up-google-sheets-connection)   |

### Required Variables

| Variable     | Required | Notes                                   |
| ------------ | -------- | --------------------------------------- |
| `Source_URL` | Yes      | Must match Skiplagged URL pattern       |
| `Route`      | Yes      | 3-letter airport codes separated by `/` |
| `Date`       | Yes      | Flight date in `YYYY-MM-DD` format      |

### Google Sheets Setup

Create your output spreadsheet:

- Import `google-sheets-template.csv` into Google Sheets, **OR**
- Create a blank sheet with headers: source_url, route, date, cheapest_price, currency, prices_found_count, status

Then update the spreadsheet ID in the Google Sheets module.

## Customization Tips

- **Different routes**: Change the Source_URL, Route, and Date variables for any Skiplagged route
- **Multiple routes**: Add a feeder module to loop through multiple route/date combinations
- **Price alerts**: Add a Slack/email module after "Store cheap flight" to get notified of deals under a threshold
- **Historical tracking**: The Sheet appends rows, so you build a price history over time automatically
- **Scheduling**: Set the scenario to run daily or hourly to track price changes over time
- **Different flight sites**: Replace Skiplagged with another site by updating the URL pattern and MCP prompt

## Version History

| Version | Date       | Changes         |
| ------- | ---------- | --------------- |
| 1.0.0   | 2025-02-09 | Initial release |
