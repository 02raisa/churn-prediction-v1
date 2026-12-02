| Decision | Default |
|---|---|
| Consumption | Accessed + Shared. Stored is context only |
| Missing vs zero | Absent from **both** stream files = missing (NaN). Absent from **one** file = 0 for that stream. A missing month **never** counts toward a zero run |
| Lead | Every month strictly **below 500** |
| Churned | 3+ consecutive zero months after first use, still zero at the latest month, **start ≥ 2026-01** (a config value that can be widened) |
| Latest month | 2026-09, asserted in code |
| Precedence | Never consumed → Lead → Churned → Pre-2026 dormant → Recovered → Unresolved → Active |
| Test, demo and internal accounts | Flagged by a name pattern, then **manually confirmed** |
| Level | Account level first. Parent roll-up comes later |
