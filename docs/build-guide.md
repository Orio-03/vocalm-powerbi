# Vocalm voice analytics: Power BI build guide

A star-schema dataset for a one-page Power BI report. The data is **synthetic**: it comes from Vocalm's demo mode
(`vocalm/demo.py`, seed 7), which simulates 75 days of gaming sessions in four made-up games. There's no real
voice data in it, so you can share it freely.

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

| Table | Grain | Key columns |
|---|---|---|
| **FactMinute** | one row per minute per app | DateKey, HourKey, AppKey, SessionKey |
| **FactLoudMoment** | one row per loud moment (voice over the line) | DateKey, HourKey, AppKey, SessionKey |
| DimDate | one row per day, 12 Aug – 26 Oct 2026, no gaps | DateKey |
| DimHour | 24 hours, with part of day | HourKey |
| DimApp | 4 games + Discord | AppKey |
| DimSession | one gaming session | SessionKey |

Two fact tables at different grains share the same dimensions. That's why minutes (time talked) and loud moments
(events) can be combined in one measure: loud moments per hour of talking.

## Build steps (about 30–45 minutes)

1. **Import:** Home > Get data > Text/CSV, once for each of the 6 files. Choose **Load**.
2. **Check types** in Power Query (Transform data):
   - `DimDate[Date]` and `DimDate[WeekStart]`: **Date**
   - `MinuteStart`, `Timestamp`, `SessionStart` and `SessionEnd`: **Date/Time**
   - all the `...Key` columns: **Whole number**
   - all the dB and seconds columns: **Decimal number**

   If decimals load as whole numbers, set the file's locale to English (United States).
3. **Relationships** (Model view): all of them single-direction, one-to-many, from the dimension to the fact.
   - DimDate[DateKey] → FactMinute[DateKey] and → FactLoudMoment[DateKey]
   - DimHour[HourKey] → FactMinute[HourKey] and → FactLoudMoment[HourKey]
   - DimApp[AppKey] → FactMinute[AppKey] and → FactLoudMoment[AppKey]
   - DimSession[SessionKey] → FactMinute[SessionKey] and → FactLoudMoment[SessionKey]

   Delete any relationships Power BI auto-created that aren't on this list.
4. **Mark DimDate as the date table:** select DimDate > Table tools > Mark as date table > `Date`.
5. **Sort columns:**
   - DimDate[WeekdayName] and [WeekdayShort] by `WeekdayNo`
   - DimDate[MonthName] by `MonthNo`
   - DimHour[HourLabel] by `HourKey`
6. **Hide key columns** in the fact tables (right-click > Hide in report view), so report users only see the
   dimensions' fields.
7. **Measures:** create the ones in `Measures.dax` (Home > New measure).

## Report page (one page is enough)

- **KPI cards:** Talking Hours, Loud Moments, Loud Moments per Talking Hour, Loud per Hour WoW %.
- **Line chart:** Loud Moments per Talking Hour by `DimDate[WeekStart]`, to show the trend.
- **Matrix heatmap:** rows `WeekdayShort`, columns `HourLabel`, values Loud Moments per Talking Hour, with
  background-colour conditional formatting.
- **Bar chart:** by `AppName`, showing Loud Moments *and* Loud Moments per Talking Hour side by side. This is the
  key insight (see below).
- **Slicers:** date range, AppType.

Export a PDF or screenshot of the page (File > Export > PDF) and keep the `.pbix`.

## What you should see (to check your numbers)

| | Talking hours | Loud moments | Loud / hour |
|---|---|---|---|
| Ironfall Tactics | 7.4 | 166 | **22.4** |
| Skyreach Arena | 9.7 | 177 | 18.3 |
| Discord | 4.7 | 59 | 12.6 |
| Neon Drift | 9.6 | 107 | 11.1 |
| Hollow Pines | 8.2 | 49 | 5.9 |
| **Total** | **39.6** | **558** | **14.1** |

Today's last session depends on the time the data was generated, so the latest day may differ slightly.

## The three talking points

1. **Normalisation changes the ranking.** By raw count, Skyreach Arena has the most loud moments (177). Per hour
   of talking, Ironfall Tactics is clearly the loudest game (22.4 vs 18.3). Raw counts reward games you simply play
   more. The rate measure is the fair comparison.
2. **Trend:** loud moments per talking hour fell from about 18.9 in the first four weeks to about 13.2 in the
   last four, roughly 30% calmer.
3. **Data-quality caveat:** the loudness line (`LineDbfs`) was recalibrated around 5 Sep 2026, from −21 to
   −24 dBFS. A stricter line flags *more* moments, so the real improvement is probably larger than the chart
   shows. Put a note on the line chart rather than hiding it.
