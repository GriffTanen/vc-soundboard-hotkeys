# Traffic log

Collected automatically every Monday by `.github/workflows/metrics.yml`.
GitHub's traffic API only exposes a rolling 14-day window, so this file is the only
long-term record.

**Views/clones are 14-day totals**, not weekly deltas — compare stars and referrers
across rows to see what a post actually did.

`n/a` means the traffic columns were not measured, which is not the same as zero.
GitHub's traffic API needs admin rights that the built-in `GITHUB_TOKEN` cannot be
given, so those columns are only filled once a `METRICS_TOKEN` secret exists (a personal
access token with `repo` scope). Stars and forks are recorded either way.

The first row is the baseline: the repository had never been visited. Anything above zero
in a later row came from somewhere — the referrer column says where.

New rows are appended to the end of this file, so the table must stay last.

| Date | Stars | Forks | Views (14d) | Uniques | Clones | Referrers |
|---|---|---|---|---|---|---|
| 2026-08-23 | 0 | 0 | 0 | 0 | 0 | — |
| 2026-08-24 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-08-31 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-09-07 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-09-14 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-09-21 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-09-28 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-10-05 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-10-12 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-10-19 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-10-26 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-11-02 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-11-09 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-11-16 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-11-23 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-11-30 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-12-07 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-12-14 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-12-21 | 0 | 0 | n/a | n/a | n/a | n/a |
| 2026-12-28 | 0 | 0 | n/a | n/a | n/a | n/a |
