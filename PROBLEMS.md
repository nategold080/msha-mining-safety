# Problems Tracker — MSHA Mining Safety Tracker

## P1 — MSHA blocks Python HTTP libraries (DONE)
MSHA's web server (Microsoft-IIS behind Akamai CDN) returns 403 for requests from httpx/requests. Fixed by using `subprocess.run(["curl", ...])` for downloads.

## P2 — Operator profile build was O(N*M) (DONE)
Original `build_operator_profiles()` ran 13+ individual SQL queries per operator — with 49K+ operators and 8M+ records, this was extremely slow (30+ min). Rewrote to use 5 bulk GROUP BY queries that complete in seconds.

## P3 — Penalties table deduplication (DONE)
CivilPenaltyDocketsDecisions dataset had duplicate docket_no entries. Using INSERT OR IGNORE drops duplicates correctly (477K raw → 93K unique dockets).

## P4 — Deploy DB vs full DB size discrepancy (DONE)
The full database (`msha_full.db`, 1.5GB, 8.7M records) exceeds Railway's slug size limits. A sampled deploy database (`msha.db`, 175MB, 1.1M records) is used for the deployed dashboard — large tables (accidents, violations, inspections, assessed_violations) are sampled at ~2.5%, while reference tables (mines, operator_profiles, penalties) are kept complete. README and outreach materials reference the full 7.7M+ record count, which is accurate for the downloadable dataset. Added clarification to README distinguishing the deployed demo from the full dataset.
