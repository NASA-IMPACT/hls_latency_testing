# HLS latency: findings on VIIRS, Landsat publication and tiling (Aug to Nov 2026)

Summary of what the cumulative tables and charts in `tables_notebook_rules/` and `charts_notebook_rules/` show, and
why. Numbers are for granules acquired August to November 2026. "Operational" is the current HLS pipeline, which
waits for VIIRS ancillary data; "runs" are the GDAS/GFS scenarios V0 to S3. Sources: `cumulative_notebook_rules.ipynb`,
`cumulative_charts_notebook_rules.ipynb`, `landsat_tiling_notebook_rules.ipynb` and the monthly Landsat and Sentinel-2
input files.

## 1. The operational curves bend at 48 h because of the daily VIIRS file

The operational pipeline cannot start atmospheric correction (AC) until the VIIRS ancillary file for the acquisition
day is ready. The file for day D is ready at about 00:05 UTC on D+2: 48.1 h after the start of D (median and
interquartile range, September, both sensors). The whole day is then processed in 1–2 h (median `cmr_insert − aux_ready`:
1.2 h Landsat, 1.6 h Sentinel-2).

So the 48 h is mostly waiting, not processing. Each granule's wait depends on when in the day it was sensed:

| Sensed on 1 Sep at (UTC) | VIIRS file for 1 Sep ready | Wait from sensing |
|---|---|---|
| 00:30 | 3 Sep 00:05 | ~48 h |
| 12:00 | 3 Sep 00:05 | ~36 h |
| 23:00 | 3 Sep 00:05 | ~25 h |

This explains the shape of the operational (green) curves in `variability_Aug-Nov*.png`:

- **0–24 h after sensing:** nothing is produced; no VIIRS file exists yet for that day.
- **24–48 h:** a steady climb, because sensing times are spread evenly over the day. Median latency by sensing hour
  (Sentinel-2): 48.6 h for 00–04 UTC, 44.7 h, 41.0 h, 35.6 h, 32.4 h, down to 28.4 h for 20–24 UTC.
- **At 48 h:** the granules sensed just after 00 UTC are the last of their day to finish, so the climb stops. Since
  sensing, the curve gains 2.9–3.7 percentage points an hour from 40 to 48 h and 0.8–1.1 an hour after.
- **After 48 h:** a slow tail of granules whose VIIRS file came late, retries, and for Landsat the tiling hold
  (section 3). See "After 48 h" below.
- **Since `entered`:** the same edge appears slightly earlier (about 45–47 h) and less sharply, because granules enter
  HLS a few hours after sensing.

The GDAS/GFS runs have no such edge: those files are released every 6 h, not once a day two days late.

### After 48 h: late VIIRS files arrive in batches

The operational curves flatten after 48 h, at about 55–65% of granules, instead of rising towards 100%. The
granules still missing at 48 h are not waiting for the next hour: they are held for days, mostly because their
day's VIIRS file was late.

There is one VIIRS file per acquisition day, and every granule waits for its own day's file. On a normal day all of
that day's granules get the same `aux_ready`, 00:02–00:09 UTC on D+2. Landsat and Sentinel-2 get exactly the same
ready time on every day, so both sensors wait on the same file and are delayed together.

When the file is late, it is late for several days in a row: no new file arrives for days, then the backlog arrives
in one or a few batches. The lateness counts down by one day per acquisition day because the days are released
together. Acquisition days whose file was ready more than 2.1 days after the start of the day:

| Month | Acquisition day | VIIRS file ready (UTC) | Days after start of acquisition day |
|---|---|---|---|
| Aug | 24–29 Aug | 31 Aug 18:09 | 7.8 → 2.8 |
| Sep | 2 Sep | 4 Sep 12:07 | 2.5 |
| | 9 Sep | 14 Sep 18:02 | 5.75 |
| | 10–11 Sep | 15 Sep 00:08 | 5.0, 4.0 |
| | 12–13 Sep | 15 Sep 06:02 | 3.25, 2.25 |
| Oct | 12–13 Oct | 21 Oct 00:08 | 9.0, 8.0 |
| | 14–15 Oct | 21 Oct 18:12 | 7.8, 6.8 |
| | 16–19 Oct | 22 Oct 00:07 | 6.0 → 3.0 |
| | 20 Oct | 22 Oct 06:02 | 2.25 |
| | 27 Oct | 31 Oct 06:10 | 4.3 |
| | 28–29 Oct | 31 Oct 12:08 | 3.5, 2.5 |
| Nov | 3–4 Nov | 7 Nov 00:24 | 4.0, 3.0 |
| | 5 Nov | 11 Nov 18:03 | 6.75 |
| | 6 Nov | 14 Nov 00:07 | 8.0 |
| | 7 Nov | 14 Nov 18:02 | 7.75 |
| | 8 Nov | 15 Nov 18:02 | 7.75 |
| | 9 Nov | 17 Nov 18:02 | 8.75 |
| | 10–11 Nov | 17 Nov 00:06–00:14 | 7.0, 6.0 |
| | 12–15 Nov | 17 Nov 06:02 | 5.25 → 2.25 |
| | 18 Nov | 21 Nov 00:07 | 3.0 |
| | 20 Nov | 25 Nov 00:05 | 5.0 |
| | 21–23 Nov | 25 Nov 06:02 | 4.25 → 2.25 |
| | 27–28 Nov | 1 Dec 00:06–00:08 | 4.0, 3.0 |

All other days were on time (about 2.0 days). By month:

| Month | Acquisition days with a late file | Longest wait for the file | Sentinel-2 granules with a late file |
|---|---|---|---|
| Aug | 6 of 31 | 7.8 days | 20% |
| Sep | 6 of 30 | 5.75 days | 21% |
| Oct | 12 of 31 | 9.0 days | 38% |
| Nov | 20 of 30 | 8.75 days | 66% |

Notes:

- The batches are not always released in date order: the file for 9 Nov came after the file for 10 Nov.
- On 21–22 Oct the Landsat file time was 22 h and 5 h later than the Sentinel-2 time, which was on time. This points
  to something on the Landsat processing side that week, not to the VIIRS file.
- A few days (for example 1, 15 and 16 Aug) have several ready times: most granules got the normal file and a few
  hundred were processed later, which looks like retries.
- The data give the time each file became ready, not why it was late. The cause needs the VIIRS provider's or HLS
  operations' logs.

What holds up the granules that finish 50 h or more after sensing (% of all the month's granules; each granule counted
under its largest delay):

| | Landsat Aug | Sep | Oct | Nov | Sentinel-2 Aug | Sep | Oct | Nov |
|---|---|---|---|---|---|---|---|---|
| **Finishing 50 h or more after sensing** | **37.2** | **45.4** | **51.9** | **67.9** | **22.8** | **29.8** | **36.5** | **63.2** |
| VIIRS file later than D+2 | 20.4 | 19.4 | 39.1 | 58.1 | 6.0 | 16.9 | 34.9 | 52.1 |
| Tiling hold (Landsat only) | 12.8 | 15.3 | 11.0 | 7.1 | – | – | – | – |
| Queue or retries before AC | 3.8 | 10.3 | 1.5 | 2.5 | 14.9 | 12.8 | 1.6 | 11.0 |
| Other | 0.2 | 0.5 | 0.3 | 0.1 | 1.9 | 0.1 | 0.0 | 0.2 |

So the level of the flat part after 48 h follows each month's VIIRS outages: August highest, November lowest. The
width of the band across months in `variability_Aug-Nov*.png` is that month-to-month difference, not random noise. It
is also why November is the slowest operational month for both sensors. The GDAS/GFS runs do not use VIIRS, so these
outages do not affect them.

## 2. Why the Landsat runs stay below Sentinel-2

Mean of the four months, run S2 (V0, S1 and S3 behave the same way), % of granules done within h hours of sensing:

| | 6 h | 12 h | 24 h | 36 h | 48 h | 59 h |
|---|---|---|---|---|---|---|
| Sentinel-2: ESA publishes the scene | 86.9 | 98.1 | 98.4 | 99.6 | 99.8 | 99.9 |
| Sentinel-2: run S2 | 82.2 | 98.0 | 98.5 | 99.8 | 99.9 | 100 |
| Landsat: USGS publishes the scene | 56.6 | 78.7 | 87.4 | 90.9 | 93.2 | 98.5 |
| Landsat: run S2, no tiling | 53.3 | 78.4 | 87.4 | 90.9 | 93.2 | 98.5 |
| Landsat: run S2, with tiling | 42.9 | 66.9 | 76.0 | 80.2 | 83.9 | 95.5 |

Two causes, neither of them GDAS or GFS:

1. **USGS publishes Landsat scenes more slowly than ESA publishes Sentinel-2 scenes.** A run cannot start a granule
   before its scene reaches HLS (`entered`). From 12 h on, the Landsat no-tiling curve follows the USGS publication
   curve almost exactly; since `entered`, the no-tiling run is at 100% within the first hours.
2. **Tiling holds back another 13–17% of Landsat granules for 1–2 days** (section 3). This takes about 10–12
   percentage points off the Landsat curve between 12 and 48 h. Since `entered`, the tiled curve stays at about 87–90%
   until 48 h and rises to 97% when the held granules are released.

## 3. Tiling delays 13–17% of Landsat granules after AC

Operational pipeline. The delay is `tile_wait_h` = `tile_start − ac_end` (`neighbour_wait_h` in the October and November
inputs). Tiling itself takes 3–4 min, and publication to CMR follows within minutes, so this wait goes straight into the
publication time: 97.8–99.8% of granules are in CMR within 15 min of `tile_start`.

| | Aug | Sep | Oct | Nov |
|---|---|---|---|---|
| Tiled within 1 h of AC | 85.0% | 83.5% | 87.0% | 85.9% |
| **Delayed more than 1 h** | **15.0%** | **16.5%** | **13.0%** | **14.1%** |
| of which 1 h to 1 day | 2.1% | 1.2% | 1.8% | 6.8% |
| 1 to 2 days | 10.4% | 11.5% | 7.9% | 6.2% |
| 2 to 3 days | 2.2% | 3.4% | 2.2% | 1.0% |
| 3 days or more | 0.3% | 0.5% | 1.1% | 0.2% |
| Median wait of delayed granules | 47.2 h | 47.2 h | 47.3 h | 40.9 h |
| Longest wait | 3.7 d | 3.8 d | 4.2 d | 3.8 d |

Charts: `Landsat_tiling-delay_by_month.png`, `Landsat_published-after-AC_by_month.png`.

**Every granule is tiled and published within a few days.** No granule waits more than 4.2 days before tiling. Only
26 granules (all acquired 21–22 October, one per tile) waited more than 4 days, and 0.5% more than 3 days. The last
granule of each month was published 3.8–4.9 days after AC. In September about 0.2% of granules appear in CMR 5–25 days
after AC, but they were tiled straight away: they are revised granules re-published after reprocessing.

### What the wait is, and what it is not

- **Not USGS publication.** The wait starts after the granule's own AC has finished.
- **Not a wait for neighbouring scenes.** About 90% of delayed granules are on tiles covered by a single scene; for
  multi-scene tiles the neighbouring scene had reached HLS at the same time and finished AC 29–47 h before tiling.
- **A scheduled release tied to the acquisition date.** 91% of delayed granules start tiling in the 00 UTC run and 6%
  in the 06 UTC run. AC usually ends on D+2 (80%), and the granule is released on D+4 (74%) or D+5 (20%), where D is
  the acquisition date. AC ending around 01 UTC on D+2 and release at 00 UTC on D+4 gives the 47 h peak. If each
  delayed granule were released at the first 00 or 06 UTC run after AC, the median wait would be 5 h instead of 47 h.
  It looks like the tiler holds a tile that it expects more data for until about four days after acquisition; the
  scheduler's configuration would confirm this.
- **Checking more often would not help much.** The batch already runs at 00 and 06 UTC and the held tiles skip those
  runs. A shorter hold, not holding tiles that will never get a second scene that day, or tiling at once and re-tiling
  if another scene arrives would.

### Which granules are delayed: scenes per tile

| Delayed more than 1 h | Aug | Sep | Oct | Nov |
|---|---|---|---|---|
| Tile covered by 1 scene | 33.6% | 36.4% | 30.0% | 32.4% |
| Tile covered by 2 scenes | 2.4% | 2.7% | 2.3% | 2.3% |
| Single-scene tiles' share of all delayed granules | 89.8% | 90.4% | 89.0% | 90.3% |

About 40% of granules are on single-scene tiles, but they account for about 90% of the delay. Single-scene tiles are
usually at the edge of an acquisition (first or last row of a path segment, coastlines, polar ends). Delay rates are
highest at the polar ends (39% in latitude band X, 29% in F, against 9–16% in mid-latitude bands) and near the date
line (33%). Landsat 8 and 9 are delayed at the same rate. Chart: `Landsat_tiling-delay_by_scenes.png`.

### Single-scene tiles

Table: `Landsat_single-scene-tiles_wait.csv` (one row per MGRS tile, from the dates it is covered by a single scene).

- 27.7% of single-scene granules (62,110 of 223,912) waited more than one day, on 14,878 tiles.
- For most tiles it comes and goes. Of 12,745 tiles with at least 5 single-scene acquisitions: 19% never waited more
  than a day, 40% did up to a quarter of the time, and 5% (635 tiles) did every time.
- Tiles (at least 3 single-scene acquisitions) that wait every time: more than 1 day, 1,454; more than 2 days, 78;
  more than 3 days, 10 (all on path edges, mostly UTM zones 35–38 around the Black Sea and Caucasus); more than
  4 days, none. Example: 37TCF waited 74–85 h on each of its 7 single-scene dates and was tiled within an hour on
  almost every two-scene date.

## 4. Checks

- **The tiling charts agree with the variability charts.** For runs S2 and S3 since `entered`, AC finishes within
  about an hour, so the largest gap between the no-tiling and tiling curves should equal the share delayed: it is
  15.1, 16.5, 13.1 and 14.2 points (S2) against 15.0, 16.5, 13.0 and 14.1% delayed. The gap closes by 72–96 h, as
  the maximum wait of about 4 days predicts.
- **Every run reuses the operational `tile_wait_h`,** so the tiling drop is the same for V0 to S3 and does not depend
  on GDAS or GFS.

## 5. Caveats

- **The tiled run curves may be optimistic for held granules.** The runs add the operational wait as a fixed number of
  hours after AC. If the hold is tied to the acquisition date, a held tile would still wait until about D+4 even when
  GDAS/GFS lets AC finish much earlier: 2–3 days for those granules instead of about 47 h. In operations, delayed
  granules are released a median 92 h after sensing.
- **Data issue in the inputs:** 935 granules in October and 379 in November have `tile_start` before `ac_end`
  (negative `tile_wait_h`, down to −306 h). They are left out of the tiling-delay numbers.
- The input files do not say why a given acquisition is held; that needs the HLS tiling scheduler's logs or
  configuration.
