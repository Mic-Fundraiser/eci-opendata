# European Citizens' Initiatives — Open Data

Complete dataset of all **European Citizens' Initiatives** (ECIs) registered by the European Commission since 2012.

🔗 Interactive dashboard: [ice.michelangelogigli.it](https://ice.michelangelogigli.it)

## Contents

### SQLite (`data/eci.db`)

| Table | Rows | Description |
|---|---|---|
| `initiatives` | 153 | Core initiative data: status, dates, total signatures, funding |
| `members` | 1,162 | Organisers (representative, substitute, members) |
| `categories` | 134 | Topic areas per initiative |
| `signatures_per_country` | 1,791 | Signature counts by EU country |
| `funding_sources` | 469 | Declared sponsors and amounts |
| `progress_timeline` | 544 | Status history (registered → ongoing → answered…) |
| `linguistic_versions` | 2,689 | Title, objectives and annex in all 24 official EU languages |

### CSV (`csv/`)

Same data exported as CSV for those who don't use SQLite.

### JSON (`data/`)

- `index.json` — compact list of all initiatives
- `stats.json` — aggregates: signatures by country, top initiatives, funding, categories

## Usage examples

```sql
-- Top 10 initiatives by signatures
SELECT pub_reg_num, title, total_signatures_sos, status
FROM initiatives
ORDER BY total_signatures_sos DESC
LIMIT 10;

-- Total signatures by country
SELECT country, SUM(signatures) AS total
FROM signatures_per_country
GROUP BY country
ORDER BY total DESC;

-- Funding by sponsor
SELECT sponsor_name, SUM(amount_eur) AS total, COUNT(*) AS contributions
FROM funding_sources
WHERE sponsor_name IS NOT NULL
GROUP BY sponsor_name
ORDER BY total DESC
LIMIT 20;
```

## Source

All data comes from the official European Commission ECI register:
[citizens-initiative.europa.eu](https://citizens-initiative.europa.eu)

## Updates

Data is automatically refreshed every 6 hours from the live dashboard.

## License

[CC BY 4.0](LICENSE) — Free to use with attribution.

Original data published by the European Commission.
