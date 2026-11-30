# subway-sampler

[한국어](README.md) · **English**

A collector that measures **when Seoul subway trains actually pass each station** during the weekday morning rush (07:00–09:00).
It polls the real-time train position API every 4 minutes, turns positions into per-station, per-direction passage times, and builds headway statistics from them.

## Why this exists

Timetables tell you how often trains are *supposed* to come. Commuters care about how often they *actually* come at 8 a.m. on a Tuesday. Seoul publishes real-time train positions, but not the history, so there is no open record of real rush-hour headways. This repo builds that record with nothing but a free API key and a scheduled GitHub Action.

The output feeds two small public-data services, a housing tool that shows "real morning headway at the station near this building" and a monthly city-numbers page, but the passage-time data and the method are useful on their own.

## How it works

1. **Collect.** On weekdays, GitHub Actions calls the real-time position API for each line every 4 minutes from 06:58 to 09:02 (`pipeline/collect.py --morning`). Weekends and public holidays exit immediately.
2. **Passages.** Each train reports a state (approaching, arrived, departed, departed previous station), a station and a timestamp. Between two events of the same train, stations in between get an interpolated passage time (`pipeline/passages.py --finalize`).
3. **Statistics.** Per station and direction: typical headway, longest gap, trains per hour, over the most recent 20 weekdays.

### Method notes (from measured runs)

- Timestamps differ per train (median 30–60 s before fetch time) and station codes follow the line's direction. Because one early-morning sample had all timestamps identical on a line, the "typical headway" uses the median of two-gap average intervals. In a synthetic test this gave 156 s for a true 150 s and 210 s for a true 210 s.
- Interpolated passage times were checked by holding out one real arrival at a time: median error 21 s, 9 out of 10 within 62 s.
- Express trains count only at stations where an express actually stopped that day.
- Days with few trains (under 80% of the median, e.g. holidays) and days with under 70% collection coverage are excluded.
- A long gap counts only if the neighboring station was empty at the same time, to filter out gaps caused by missed polls.

## Daily API budget

The real-time subway key allows **1,000 calls per day**. The sampler uses 448 (14 lines × 32 polls). Lines are taken in the order of `lines` in `config/settings.json` until the budget is reached (`python pipeline/collect.py --plan` shows today's plan). Call counts are tracked per day in `data/state/`.

## Commands

```bash
python pipeline/collect.py --probe          # first run after adding a key: format and support per line
python pipeline/collect.py --plan           # how many lines × polls today
python pipeline/collect.py --morning        # weekday morning collection
python pipeline/passages.py --finalize      # raw day → passage times (data/daily) + gzip the raw file
python pipeline/export_villa.py             # commute headways, last 20 weekdays
python pipeline/export_life.py --ym 2026-12 # monthly subway numbers
python pipeline/stations.py                 # refresh station coordinates (general key)
python -m unittest discover -s tests        # Python tests
node --test tests/commute_lookup.test.mjs   # JS lookup module tests
```

The `.bat` files are one-click Windows helpers for the same commands.

## Folders

| Path | Content |
|---|---|
| `config/settings.json` | Lines, time window, interval, budget, public holidays |
| `config/station_master.json` | Coordinates of 784 stations (Seoul station master) |
| `data/raw/` | Raw daily polls (`.jsonl` while collecting, `.jsonl.gz` after) |
| `data/daily/` | Daily passage times `.json.gz` |
| `data/state/` | Calls used per day (budget guard) |
| `export/` | Files consumed by downstream services |
| `.github/workflows/morning.yml` | Weekday collection. Scheduled runs can start late, so it is triggered four times (03:30, 04:40, 05:40, 06:40 KST) and the first run to start waits until 06:58 |

## Run your own

1. Fork the repo.
2. Get a **real-time subway** key from [Seoul Open Data Plaza](https://data.seoul.go.kr/) (it is a different key from the general one; a general key returns `ERROR-338`).
3. Add it as the repository secret `SEOUL_SUBWAY_KEY`. Locally, put it in `.env` (ignored by git).
4. Enable Actions. Data is committed back to the repo after each run.

## Contributing

Ideas, bug reports and pull requests are welcome in English or Korean, especially better interpolation, more lines within the budget, or evening rush sampling.

## License

- Code: [MIT](LICENSE) · data and content terms: [DATA_LICENSE.md](DATA_LICENSE.md)
- Data: Seoul Open Data Plaza, Korea Open Government License Type 1 (attribution required)

Made by hwarang
