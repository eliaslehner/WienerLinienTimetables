# Wiener Linien Timetables

A public JSON feed of **last scheduled departures** by platform, line and direction on Vienna's transit network. It is built from Wiener Linien open timetable data and covers scheduled service only.

[Download the JSON feed](https://raw.githubusercontent.com/eliaslehner/WienerLinienTimetables/main/last-departures.json) · [Refresh runs](https://github.com/eliaslehner/WienerLinienTimetables/actions/workflows/refresh.yml)

<p>
  <img src="./assets/readme/departure-board.svg" width="100%" alt="Timetable example for 7 December 2026. U1 from Karlsplatz towards Leopoldau at 00:30 Vienna time.">
</p>

## Why this repository exists

The **wl.** iPhone app uses `last-departures.json` to identify the last scheduled departure for a saved platform, line and direction. Publishing the compiled timetable here gives the app a stable URL for timetable updates between app releases.

The app is currently in testing and its source repository is private. [App website on GitHub Pages](https://eliaslehner.github.io/WienerLinienApp/) · [App data sources](https://eliaslehner.github.io/WienerLinienApp/data-sources)

## Read a departure record

This excerpt from the 7 December 2026 feed shows the U1 at Karlsplatz towards Leopoldau. The first timestamp, `1796599800`, is **00:30 on 7 December in Vienna**.

```json
{
  "diva": "60200657",
  "line": "U1",
  "directionID": "1",
  "stopIDs": ["4109"],
  "platforms": {
    "4109": "at:49:657:0:15"
  },
  "lastDepartures": [
    1796599800, 1796772600,
    1796859000, 1796945400
  ]
}
```

1. **Check the validity window.** The feed uses Unix timestamps in seconds. Use it from `validFrom` up to but excluding `validUntil`. The window ends at the earlier of the official calendar cutoff or midnight in Vienna 14 days after the GTFS export date.
2. **Match the platform selection.** Use `diva` (stop identifier), `line` and the complete set of platform IDs (RBLs) in `stopIDs`. The record’s `directionID` is the direction from the current official route data. The `platforms` field maps RBLs to GTFS stop IDs.
3. **Check the scheduled time.** Use the last-departure label only when the scheduled timestamp appears in `lastDepartures`. Keep the ordinary departure label when the feed is expired or the match is missing.

## How departures are verified

The compiler matches the official service and platform using the line and operator, the ordered route and platform coordinates. Ambiguous matches and platform pairs over 150 metres apart are excluded. On long metro routes, a unique route match can retain verified stops around an isolated coordinate mismatch.

A departure qualifies when it ends a service day and the timetable shows a break of **at least three hours** before the next departure. The compiler checks adjacent service dates, calendar exceptions, services after midnight and Vienna’s daylight-saving changes. The [platform catalogue](catalogue.json) defines the supported selections. Adding selections requires a reviewed catalogue update.

## How the feed is refreshed

GitHub Actions runs the refresh daily at **04:23 UTC**, on pushes to `main` and on manual request. Within 48 hours of expiry and after expiry, it also attempts a refresh at **00:23, 11:23, 17:23 and 23:23 Vienna time**. Scheduled runs can start late.

Before replacing the feed, the job checks the export date, service for the current day in Vienna, calendar coverage and consistency of the route CSVs. It requires all five metro lines and at least 75% of the larger of the reference route count or the previous feed’s route count.

If a refresh fails, clients can use the previous file up to its original `validUntil`. Check the [refresh runs](https://github.com/eliaslehner/WienerLinienTimetables/actions/workflows/refresh.yml) for failures and the feed’s `provenance` for the GTFS export date and input checksums.

## Rebuild locally

From the repository root, run these commands with Python 3.11 or newer. The first runs the test suite. The second downloads the official inputs and writes the compiled feed to `out.json`.

```sh
python -m unittest discover
python refresh_feed.py --output out.json
```

If Python cannot find the `Europe/Vienna` time zone, install `tzdata` in your virtual environment.

## Data sources and licenses

**Datenquelle: Wiener Linien.** The source data, platform catalogue and derived timetable are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The compiler is [MIT licensed](LICENSE). This project is maintained independently of Wiener Linien.

- [GTFS timetable](https://www.wienerlinien.at/ogd_realtime/doku/ogd/gtfs/gtfs.zip)
- [Stops CSV](https://www.wienerlinien.at/ogd_realtime/doku/ogd/wienerlinien-ogd-haltepunkte.csv)
- [Lines CSV](https://www.wienerlinien.at/ogd_realtime/doku/ogd/wienerlinien-ogd-linien.csv)
- [Ordered routes CSV](https://www.wienerlinien.at/ogd_realtime/doku/ogd/wienerlinien-ogd-fahrwegverlaeufe.csv)
- [CSV version](https://www.wienerlinien.at/ogd_realtime/doku/ogd/wienerlinien-ogd-version.csv)
