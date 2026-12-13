# Show dashboard breakdowns over time

Status: active
Branch: codex/dashboard-time-trends
Pull request: https://github.com/immeasurablematt/well-and-good-websites/pull/83
Updated: 2026-11-16 09:10 EST by Codex on Mac

## Goal
Show how the existing private performance dashboard values change over time while preserving its three views, layout, identity and reviewed source evidence.

## Next step
Review the pull request for the chart templates and the updated dashboard build command. The private local dashboard already uses the verified build. Do not merge main without Matthew's authorization.

## Done so far
- Changed five traffic breakdown charts to daily page-view series for Week and Month, and monthly series for All time. Categories rank inside the selected dates.
- Changed search page and query charts to daily impression series using retained dated history.
- Preserved observed zeroes and rendered missing observations as gaps. Source inspection keeps actual rows, without synthetic gap rows.
- Added an optional trafficHistory contract with per-day and per-month reconciliation for pages, referrers, devices and countries. Aggregate charts remain available when no dated history is imported.
- Collected and reconciled the historical breakdowns for the existing saved windows. Existing totals, queries, capture timestamps and reporting dates were preserved.
- Passed 13 focused tests and the private dashboard build. Verified Week, Month and All time for traffic and search, the health view, source inspection and the existing presentation in the browser.
- Updated the private local preview and portable HTML only after validation. Archived the previous successful private backup before replacement.

- Completed the November 2 refresh: Vercel through November 1 Toronto, Search Console final data through October 31 Pacific, matching browser bounce rates and hostname scope, and eight current GET checks. Independent totals and all 144 dated category reads reconcile. The 30-day source has 721 hourly rows because November 1 has 25 hours.
- Reran the three saved exact-page search detail requests. Retained original daily history, observed zeroes, source scopes and separate capture times. GA4 property 560094220 reads through October 31 returned no processed rows; Clarity and confirmed receipt remain unavailable.
- Rebuilt and verified all three periods on all three tabs, source inspection, narrow-screen rendering and live presentation preservation. The existing preview and portable HTML are refreshed; the prior successful backup is preserved in the visualization folder under performance-before-refresh-20261102.
- Updated the existing automation refresh-growth-dashboard-monthly to weekly, Mondays at 09:00 America/Toronto. Kept the same automation ID and local execution. The Mac and Codex must be available. Updated the runbook and replaced fixed traffic date captions with source-driven dates.

- Completed the November 14 private refresh. Reconciled the source windows and dated breakdowns, ran all 13 dashboard tests, checked all nine tab and period combinations and source inspection, and opened the verified preview on its usual local address. The earlier report is saved as performance-before-refresh-20261114 beside the private backup.
- Updated the dashboard build command for the current analytics plugin directory layout, retaining compatibility with the earlier layout.

- Published the verified private dashboard to the owner-only here.now site at Matthew's request. The hosted file matched the local export and a signed-out request returned HTTP 401. Future weekly refreshes use the same site. Its publication record is saved in the durable private backup.

- Completed the November 16 weekly refresh using the same reviewed templates and private artifact. Reconciled the dated source requests and retained history, passed all 13 focused tests, and verified all nine tab/period combinations, source inspection, narrow rendering and the portable export. The existing local preview serves the new saved snapshot.
- Updated the existing owner-only here.now report. Authenticated readback matches the export and anonymous requests remain gated. The verified publication record is in the durable private backup. Archived the previous successful report as performance-before-refresh-20261116 beside that backup. Private analytics and source receipts remain outside Git.

## Waiting on Matthew
- Nothing for the completed data refresh. The public-safe template changes remain in the existing draft pull request for review.

## Notes for the next tool
- The most recent refresh used the isolated checkout /private/tmp/wgg-performance-refresh-20261114. If temporary files expire, restore the branch and the durable private backup into a fresh checkout. Do not disturb the unrelated changes in the canonical checkout.
- Read reporting/performance/README.md for the dated history contract and collection recipe. Preserve component IDs, user presentation and source boundaries.
- The live preview remains http://127.0.0.1:4187/?view=1&tab=traffic and requires the Mac's local server. Do not start a competing server.
- Private files and receipts remain outside Git. The durable private backup is in the existing Codex visualization folder under performance-backup; the prior version is its sibling performance-before-time-trends-20261101.
- The November 2 refresh is complete. Private receipts and assembly/collection scripts are in private/performance/raw/2026-11-02; dated category receipts are in raw/2026-11-02-chart-history. The latest successful snapshot is also in the durable private backup. Future refreshes advance each source independently and must never reuse old bounce rates for newer traffic dates.
- Update only the existing owner-only here.now site for dashboard refreshes. Keep private analytics out of Git.
