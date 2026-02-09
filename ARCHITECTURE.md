# Architecture

## Flow Diagram

```
[9] Build Search Inputs (URL, Route, Date)
 |
 v
[10] Router: Validate Input Format
 |                         |
 v                         v
Route 1                   Route 2
(Valid Format)            (Invalid Format)
 |                         |
 v                         v
[18] Get Cheapest         [20] Log
Flight (MCP) ----+        "Invalid URL"
 |               |
 |             onerror:
 |               [24] MCP Error Info
 |               [25] Break (retry x1)
 v
[22] Parse MCP Result -----> onerror:
 |                            [26] Parse JSON Error Info
 v
[23] Router: Check Status
 |                    |
 v                    v
Route 1              Route 2
(Success)            (Not Success)
 |                    |
 v                    v
[27] Store in        [28] Log
Google Sheets        Error Status
```

## Module Inventory

| ID  | Type                    | Name                        | Purpose                                              |
| --- | ----------------------- | --------------------------- | ---------------------------------------------------- |
| 9   | `util:SetVariables`     | Build Search Inputs         | Set Source_URL, Route, and Date variables            |
| 10  | `builtin:BasicRouter`   | Flow control (match format) | Validate input formats with regex before proceeding  |
| 18  | `mcp-client:DoAnAction` | Get Cheapest Flight (MCP)   | Scrape Skiplagged page and extract cheapest price    |
| 24  | `util:SetVariables`     | MCP Error Info              | Capture MCP error source and message (error handler) |
| 25  | `builtin:Break`         | Stop the execution          | Retry failed MCP call once after 1 minute, then stop |
| 22  | `json:ParseJSON`        | Parse MCP Result JSON       | Parse MCP response into structured flight data       |
| 26  | `util:SetVariables`     | Parse JSON Error Info       | Capture JSON parse error details (error handler)     |
| 23  | `builtin:BasicRouter`   | Check status of MCP         | Route based on whether MCP returned success status   |
| 27  | `google-sheets:addRow`  | Store cheap flight          | Save successful flight data to Google Sheets         |
| 28  | `util:SetVariable2`     | Store error success         | Log non-success status for debugging                 |
| 20  | `util:SetVariable2`     | Error / invalid URL         | Log invalid input format errors                      |

## Module Details

### [9] Build Search Inputs

Sets three variables with roundtrip scope:

- `Source_URL`: Full Skiplagged search URL
- `Route`: Airport code pair (e.g., `NYC/LAX`)
- `Date`: Flight date in `YYYY-MM-DD` format

### [10] Flow Control (Validate Format) Router

Two-way router with fallback. Route 1 passes only when all three regex patterns match:

- Source_URL: `^https:\/\/skiplagged\.com\/flights\/[A-Z]{3}\/[A-Z]{3}\/\d{4}-\d{2}-\d{2}$`
- Route: `^[A-Z]{3}\/[A-Z]{3}$`
- Date: `^\d{4}-\d{2}-\d{2}$`

Route 2 (fallback) catches any invalid inputs.

### [18] Get Cheapest Flight (MCP)

Calls Bright Data MCP with a prompt to load the Skiplagged page and find the cheapest visible flight price. Falls back to JSON-LD structured data if no visible prices exist. Returns a JSON object with: source_url, route, date, cheapest_price, currency, prices_found_count, status.

### [25] Break (Retry)

On MCP error, retries the execution once after a 1-minute interval. If the retry also fails, the scenario stops.

### [22] Parse MCP Result JSON

Converts the MCP string response into structured data with fields: source_url, route, date, cheapest_price, currency, prices_found_count, status.

### [23] Check Status Router

Two-way router with fallback:

- **Route 1**: Filter `status == "success"` -- valid result, save to Sheets
- **Route 2**: Filter `status != "success"` -- logical failure, log the error

### [27] Store Cheap Flight

Appends a new row to Google Sheets with all 7 fields: source_url (A), route (B), date (C), cheapest_price (D), currency (E), prices_found_count (F), status (G).

## Error Handling

1. **Invalid Inputs**: Router [10] regex validation catches malformed URLs, routes, or dates before any MCP call is made
2. **MCP Error**: Module [18] onerror --> [24] captures error details --> [25] retries once after 1 minute
3. **JSON Parse Error**: Module [22] onerror --> [26] captures error_source="Parse JSON" and error_message
4. **Logical Failure**: Router [23] catches non-success status and logs it via [28]

## Router Logic

| Router | Route | Filter Condition                          | Action                            |
| ------ | ----- | ----------------------------------------- | --------------------------------- |
| [10]   | 1     | URL, Route, Date all match regex patterns | Proceed to MCP scraping           |
| [10]   | 2     | Fallback (any pattern fails)              | Log "invalid URL" error           |
| [23]   | 1     | `status == "success"`                     | Save flight data to Google Sheets |
| [23]   | 2     | Fallback (`status != "success"`)          | Log "not success" error           |

## Data Flow

```
Input Variables (Source_URL, Route, Date)
    |
    v
Regex Validation (3 patterns must pass)
    |
    v
MCP scrapes Skiplagged page
    |
    v
JSON object: {source_url, route, date, cheapest_price, currency, prices_found_count, status}
    |
    v
Status check: "success"?
    |
    +-- Yes --> Append row to Google Sheets (7 columns)
    +-- No  --> Log failure status
```
