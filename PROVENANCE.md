# Provenance: Colorado 2026 Regular Session

This repo is the archive of one finished legislative session: **Colorado 2026 Regular Session**
(OpenStates session id `2026A`, 2026-01-14 to 2026-05-13). It holds only that session's folder:

    country:us/state:co/sessions/2026A/

| | |
|---|---|
| Bills | 714 |
| Files | 9,058 |
| Bills with roll-call votes | 698 |
| OpenStates' count when copied | 714 (API 2026-11-28) |
| Copied from | [`govbot-history/co-legislation-data`](https://github.com/govbot-history/co-legislation-data) (until 2026-11-27: `govbot-data/co-legislation`) |
| Source commit | [`524ebf0e95b604ffad32ca695ae23f0908a8112d`](https://github.com/govbot-history/co-legislation-data/tree/524ebf0e95b604ffad32ca695ae23f0908a8112d) (2026-11-25T17:56:25-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/co-legislation-scraper`](https://github.com/govbot-history/co-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/co-legislation-data.git src
    git -C src checkout 524ebf0e95b604ffad32ca695ae23f0908a8112d
    diff -r src/country:us/state:co/sessions/2026A country:us/state:co/sessions/2026A   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
