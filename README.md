# Vocalm voice analytics in Power BI

A one-page Power BI report built on a star-schema semantic model over data from
[Vocalm](https://github.com/Orio-03/Vocalm). Vocalm is a Windows app I built that measures how loud you get on
voice chat while gaming.

![The report: KPI cards, a weekly trend, raw vs per-hour rankings by app, and a weekday × hour heatmap](docs/report.png)

The data is **synthetic**. It comes from Vocalm's demo mode, which simulates 75 days of gaming sessions in four
made-up games, so it contains no real voice data.

## The model

```
                 DimDate (76)          DimHour (24)
                      |  \               /   |
                      |   \             /    |
 DimApp (5) ---- FactMinute (5,518) ----     |
      |               |                      |
      |          DimSession (67)             |
      |               |                      |
      +-------- FactLoudMoment (558) --------+
```

| Table | Grain |
|---|---|
| **FactMinute** | one row per minute per app: talking seconds, seconds over the line, voice level, peak |
| **FactLoudMoment** | one row per loud moment: peak and how far it went over the line |
| DimDate | one row per day with no gaps, marked as the date table |
| DimHour | 24 hours, with part of day |
| DimApp | four games plus Discord |
| DimSession | one gaming session |

- **Relationships:** two fact tables at different grains share four dimensions. All relationships are single-direction, one-to-many.
- **Measures:** about 10 DAX measures (see [`Measures.dax`](Measures.dax)), including:
  - **loud moments per talking hour**, which combines both fact tables
  - a time-weighted average voice level
  - a week-over-week change using `DATEADD`
- **Hygiene:** sort-by columns, hidden key columns, auto date/time turned off.

## What the data shows

1. **Normalising changes the ranking.** By raw count, Skyreach Arena has the most loud moments (177). Per hour of
   talking, Ironfall Tactics is clearly the loudest game (22.4 vs 18.3). Raw counts reward games you simply play
   more, so the rate is the fair comparison.
2. **Calmer over time.** Loud moments per talking hour fell from about 18.9 in the first four weeks to about 13.2 in
   the last four, roughly 30% lower.
3. **A data-quality note.** The loudness line was recalibrated on 5 Sep 2026, from −21 to −24 dBFS. A stricter
   line flags *more* moments, so the real improvement is probably larger than the chart shows.

## Repository layout

| Path | Contents |
|---|---|
| `report/` | The report as a **Power BI project (PBIP)**: the semantic model in TMDL and the report in PBIR. Both are plain text, so they can be diffed and versioned in Git. |
| `data/` | The six star-schema CSVs |
| `Measures.dax` | The DAX measures, with comments |
| `docs/` | A PDF export, the screenshot, and a step-by-step build guide |

## Open it yourself

1. Install [Power BI Desktop](https://aka.ms/pbidesktopstore) (free).
2. Clone this repository and open `report/Vocalm.pbip`.
3. Go to Transform data > Edit parameters. Set **DataFolder** to the full path of this repository's `data\` folder,
   including the trailing backslash.
4. Click Refresh.
