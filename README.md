# European Citizens' Initiatives — Open Data

Complete dataset of all **European Citizens' Initiatives** (ECIs) registered by the European Commission since 2012, plus the registration requests the Commission refused.

🔗 Interactive dashboard: [eci.eumans.eu](https://eci.eumans.eu)

**Snapshot of 31 October 2026:** 162 initiatives (136 registered, 26 refused requests).

## Contents

### SQLite (`eci.db`)

| Table | Rows | Description |
|---|---|---|
| `initiatives` | 162 | Core initiative data: status, dates, total signatures, funding |
| `members` | 1,267 | Organisers (representative, substitute, members) |
| `categories` | 153 | Topic areas per initiative |
| `signatures_per_country` | 1,980 | Signature counts by EU country |
| `funding_sources` | 483 | Declared sponsors and amounts |
| `progress_timeline` | 566 | Status history (registered → ongoing → answered…) |
| `linguistic_versions` | 2,856 | Title, objectives and annex in all 24 official EU languages |
| `signatures_history` | 27,928 | Total signatures of each initiative, one row per day since 5 May 2026 |

### CSV

One file per table (`initiatives.csv`, `members.csv`, …, `signatures_history.csv`), for those who don't use SQLite.

### JSON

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

-- Signatures day by day for one initiative
SELECT snapshot_at, total_signatures
FROM signatures_history
WHERE pub_reg_num = 'ECI(2026)000010'
ORDER BY snapshot_at;
```

## Source

All data comes from the official European Commission ECI register:
[citizens-initiative.europa.eu](https://citizens-initiative.europa.eu)

`signatures_history` is not published by the register: ECI Explorer saves each initiative's total once a day. Days when the register could not be read are missing (for example 22–24 September 2026). Until 31 October 2026 the totals of some ongoing initiatives lagged behind the register, because one of its lists returned outdated figures.

## Updates

The dashboard checks the register every 6 hours. This repository is a snapshot, updated periodically; the date is given above.

## License

[CC BY 4.0](LICENSE) — Free to use with attribution.

Original data published by the European Commission.
