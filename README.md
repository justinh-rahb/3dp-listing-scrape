# 3D Printer Listing Tracker

Track 3D printer listings across Kijiji and retailer sites, then automatically detect price drops and deals.

## Features

- **Automated Scraping**: Periodically scrape Kijiji plus selected retailer pages
- **Price Tracking**: Monitor price changes over time with historical snapshots
- **Multi-Currency Storage**: Store one canonical `price` plus `currency` per listing
- **Sale Detection**: Detect sale pricing and keep nominal (non-sale) price when available
- **Deal Detection**: Automatically identify listings with:
  - Price drops from original listing price
  - Prices significantly below MSRP
  - Prices below current retail (via Aurora Tech Channel integration)
- **Brand/Model Detection**: Automatically identify printer brands and models
- **Retail Price Integration**: Compare against live retail prices from Aurora Tech Channel
- **Web Dashboard**: View listings, deals, and price history in a clean interface
- **CLI Tools**: Command-line interface for scraping, viewing deals, and stats

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/justinh-rahb/3dp-listing-scrape.git
   cd 3dp-listing-scrape
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Initialize the database**:
   ```bash
   python migrate_db.py
   ```

## Usage

### Command Line

**Run the server (default behavior)**:
```bash
python cli.py
```
Then visit http://127.0.0.1:5000

**Run the server (explicit command)**:
```bash
python cli.py serve --host 0.0.0.0 --port 5000 --workers 1
```

**Run a scrape**:
```bash
python cli.py scrape
```

**View top deals**:
```bash
python cli.py deals --limit 20
```

**Update retail prices from Aurora Tech Channel**:
```bash
python cli.py update-retail-prices
```

**View database statistics**:
```bash
python cli.py stats
```

**Start the server using production entrypoint**:
```bash
python server.py
```

### Docker / Compose

**Build and run with Docker Compose**:
```bash
docker compose up --build -d
```

**View logs**:
```bash
docker compose logs -f tracker
```

**Stop**:
```bash
docker compose down
```

### Web Dashboard

The web dashboard provides:
- **Listings**: Browse all active listings with filtering
- **Deals**: View listings sorted by deal quality
- **Price History**: See price changes over time
- **Settings**: Configure scraping behavior and search queries
- **Run History**: Inspect each query's status, failing URL, HTTP status, page counts, and error details

## Configuration

### Settings Page Password

To protect the Settings page and settings-management API endpoints, set:

```bash
export SETTINGS_PASSWORD="your-strong-password"
```

When `SETTINGS_PASSWORD` is set, opening `/settings` will require HTTP Basic auth.
The same credential protects listing mutations, imports/exports, query management,
and scheduler controls. If it is unset or empty, administrative access is intentionally open.
If `SETTINGS_PASSWORD` is unset or empty, settings auth is disabled.

### Search Queries

By default, the scraper searches Hamilton (ON) Kijiji for:
- 3d printer
- bambu lab
- prusa
- creality
- ender 3
- anycubic
- voron

It also includes:
- Sovol Zero product page (`sovol3d.com`)
- Formbot Voron collection page (`formbot3d.com`)

You can modify search queries in the Settings page of the web dashboard or by editing the database directly.

### Reference-price catalog

The bundled printer catalog in `msrp_data.json` records evidence with every curated
price: the manufacturer page, verification date, price basis, product status, and
model aliases. CAD and USD are independent fields. A missing currency stays empty;
the app does not estimate it using an exchange rate or compare it with listings in a
different currency.

`manufacturer_list_price` means the manufacturer's displayed regular/compare-at
price, while `manufacturer_launch_price` is a dated launch price and
`manufacturer_current_price` is used only when the official store exposes no
separate list price. Entries can remain in the catalog without a price so their
aliases still improve model detection.

On first startup after a catalog revision, the reference-price table is replaced
with the bundled source-backed catalog. JSON export/import retains all provenance
fields.

### Scraping Settings

Configure scraping behavior in Settings:
- **Scrape Interval**: Hours between automated scrapes (if using scheduler)
- **Max Pages**: Maximum pages to scrape per search query
- **Request Delay**: Random delay between requests (2-5 seconds)
- **Inactive Threshold**: Missed runs before marking a listing inactive
- **FX Rates to USD**: Used for USD-equivalent price change detection (`fx_rates_to_usd`)

### Webhook Notifications

Webhook notifications can be configured in **Settings > General > Webhook Notifications**.

Supported providers:
- `generic` (canonical JSON payload)
- `discord` (Discord webhook payload)
- `google_chat` (Google Chat incoming webhook payload)

Supported events:
- `scrape_completed`
- `new_deal_detected`
- `scrape_failed`

Failure notifications identify every failed query (up to the provider message limit),
including its label, configured URL, actual failing page URL, outcome type, HTTP status,
error message, and scrape run ID.

## Scrape Reliability

Each source adapter reports one of: `success`, `empty`, `partial`, `blocked`,
`failed`, or `unsupported`. Per-query outcomes are stored separately from aggregate
scrape runs. Partial results are retained, but missing-listing counters are updated
only after an authoritative successful query. Running a single query cannot age or
deactivate listings owned by other queries.

Deal notifications are recorded after successful delivery, so an unchanged deal is
not announced on every scheduled run. A changed price creates a new notification state.

## Aurora Tech Channel Integration (Currently Disabled)

The Aurora Tech Channel integration has been temporarily disabled due to HTML parsing complexity. The website structure changes frequently, making reliable scraping difficult.

**Current workaround**: Manually update [msrp_data.json](msrp_data.json) with current prices.

**Future enhancement**: Consider using an API or more robust scraping approach when available.

Running `python cli.py update-retail-prices` will show a message that this feature is disabled.

## Deal Scoring

Deals are scored based on multiple factors:
1. **Savings vs Retail** (highest priority): Amount saved compared to current retail price
2. **Price Drop Percentage**: Discount from original listing price
3. **Newness**: Bonus points for recently listed items
4. **Below Retail Ratio**: Extra points for listings significantly below retail

## Database Schema

The database tracks:
- **listings**: All scraped listings with current and original prices
- **price_snapshots**: Historical price data for each listing
- **scrape_runs**: Log of all scraping operations
- **msrp_entries**: Brand/model MSRP and retail price data
- **brand_keywords**: Keywords for brand detection
- **search_queries**: Configured search URLs
- **settings**: Application configuration

## Development

### Running Tests

```bash
python -m unittest discover -s tests -v
```

### Database Migration

After updating the schema, run:
```bash
python migrate_db.py
```

### Adding New Brands

Add brand keywords in Settings or edit `config.py`:

```python
DEFAULT_BRAND_KEYWORDS = {
    "brand_name": ["keyword1", "keyword2", "model1", "model2"],
}
```

## Scheduled Scraping

The built-in scheduler now starts automatically with the server by default.
Configure scrape interval in the Settings page (`scrape_interval_hours`).

## Notes

- **Be Respectful**: The scraper includes delays to avoid overloading Kijiji's servers
- **Hamilton Only**: Currently configured for Hamilton, ON listings
- **Price Format**: Listings store both `price` and `currency`
- **Aurora Data**: Retail prices are in USD but tracked as CAD for comparison

## Contributing

Pull requests welcome! Please ensure code follows existing style and includes tests.

## License

MIT License - see LICENSE file for details

## Acknowledgments

- [Aurora Tech Channel](https://auroratechchannel.com/) for providing comprehensive 3D printer pricing data
- Kijiji for providing a platform for local buying/selling


## Contributing and security

See the [contribution guide](.github/CONTRIBUTING.md), [code of conduct](.github/CODE_OF_CONDUCT.md), and [security policy](.github/SECURITY.md). Use issues for bugs and feature requests; report vulnerabilities privately.

## License

[MIT](LICENSE). Third-party dependencies and assets retain their own licenses.
