# HLS ancillary data latency: GDAS, GFS and VIIRS

This repository evaluates how long HLS (Harmonized Landsat Sentinel-2) granules wait for the ancillary data they need:
GDAS/GFS meteorological files and VIIRS products. For each Landsat (L30) and Sentinel-2 (S30) granule, the notebooks
find the matching ancillary files, record when they became available, and measure the delay relative to the granule,
both from the time the granule entered the HLS system (`entered`) and from the time the scene was sensed
(`sensing_time`).

## Repository layout

| Folder | Contents | Section |
|---|---|---|
| `Landsat/` | GDAS/GFS latency runs for Landsat (L30) granules, Aug to Nov 2026 | [GDAS and GFS latency](#gdas-and-gfs-latency) |
| `Sentinel2/` | GDAS/GFS latency runs for Sentinel-2 (S30) granules, Aug to Nov 2026 | [GDAS and GFS latency](#gdas-and-gfs-latency) |
| `cumulative/` | Cumulative % of granules produced in under *h* hours, Aug to Nov 2026: operational pipeline, runs V0 to S3, USGS/ESA publication | [Cumulative latency](#cumulative-latency-cumulative) |
| `notebooks/` | GDAS/GFS cadence and gap studies, and earlier S30 GDAS notebooks (May to Aug 2026) | [GDAS and GFS data cadence, gaps and sources](#gdas-and-gfs-data-cadence-gaps-and-sources), [Earlier notebooks](#earlier-notebooks) |
| VIIRS (in HLS_CMR) | Scripts that calculate latency for the operational pipeline with VIIRS auxiliary data | [VIIRS latency](#viirs-latency) |

## GDAS and GFS latency

GDAS and GFS files are read from the NOAA Open Data Dissemination (NODD) bucket `s3://noaa-gfs-bdp-pds` (public,
no credentials needed). A file's landing time is its S3 `LastModified` time (UTC).

### Runs

Each run uses a pair of ancillary files for LaSRC atmospheric correction. For a scene sensed between cycles C1 and
C2 (GDAS/GFS cycles run every 6 hours, at 00, 06, 12 and 18 UTC):

| Run | Ancillary files used by LaSRC |
|---|---|
| V0: GDAS analyses | GDAS C1 analysis + GDAS C2 analysis |
| S1: GDAS forecast | GDAS C1 analysis + C1 6-h forecast |
| S2: GFS forecast | GFS C1 analysis + C1 6-h forecast |
| S3: GFS, 12-h lead | GFS 6-h and 12-h forecasts from the previous cycle (C1 − 6 h) |

Each run has one notebook per month and sensor (4 runs × 4 months × 2 sensors = 32 notebooks), named
`<Sensor>_<gdas|gfs>_latency_<Aug|Sep|Oct|Nov>_updated_new_<Run>.ipynb`, for example
`Landsat_gdas_latency_Nov_updated_new_V0.ipynb`.

### Method

1. **Match files.** C1 is the sensing time rounded down to the 6-hour cycle. Each granule gets two files, the
   *previous* and the *after* file, as defined by its run. Files are matched by cycle time, not by landing time.
2. **Measure delays from `entered`.** For each file, delay = landing time − granule's CMR `entered` time. A negative
   delay means the file was already in the bucket when the granule arrived.
3. **Estimate when the granule can be processed.** The granule waits until both files have landed (zero wait if
   they already have), then runs:

   time to process = max(wait for previous file, wait for after file) + processing time

   Processing time is the granule's measured atmospheric-correction time: `ac_h` for Landsat, `processing_h`
   for Sentinel-2. The Landsat notebooks also repeat each result with tiling included
   (`ac_h + tile_wait_h + tiling_h`).
4. **Repeat from `sensing_time`** (section 7). The same two files are used, but the clock starts at the granule's
   `sensing_time`:

   time from sensing = max(`entered`, landing time of the file(s)) − `sensing_time` + processing time

   Processing starts only once the granule has been entered and the file (or both files) has landed. This
   includes the time the granule takes to reach HLS: Landsat granules are entered a median of 5.2–6.0 h after
   sensing, Sentinel-2 granules 3.6–4.0 h.

### What each notebook produces

| Cell | Output |
|---|---|
| 3 | Landing times of every GDAS or GFS file in the month, from the NODD bucket |
| 4b | Previous and after file for every granule, with landing times and delays |
| 4c | Share of granules whose previous file had not landed yet, or whose after file had already landed, overall and by sensing hour (UTC) |
| 4d | Charts of both files' landing times relative to `entered` |
| 4e | Daily share of granules processed within 1–6 h of `entered`, for each file on its own |
| 4f | The same, waiting for both files (the realistic case) |
| 4g | Cumulative % of granules produced within 1–24 h (Sentinel-2) or 1–59 h (Landsat) of each pipeline time, from `sensing_time` to `entered`, waiting for both files |
| 4h | The same as 4g, using the previous file only |
| 4e2, 4f2, 4g2, 4h2 | *Landsat only:* 4e, 4f, 4g and 4h with tiling time included |
| 5–6 | Writes the per-granule results to `outputs/<Run>_<YYYY-MM>_granules.csv.gz` |
| 7a | Delay of each file from `sensing_time`, overall and by sensing hour (UTC) |
| 7b | Chart of both files' landing times relative to `sensing_time` |
| 7c | Daily share of granules processed within set hours of `sensing_time` (1–6 h for Sentinel-2; 3, 6, 9, 12, 24 and 48 h for Landsat), for each file and for both |
| 7d | Cumulative % of granules processed within 1–24 h (Sentinel-2) or 1–59 h (Landsat) of `sensing_time` |
| 7e | Adds the delays from 7a to the output `.csv.gz` file |

### Results from `entered`

Granules processed within 3 h and 6 h of `entered`, waiting for both files (cell 4f, without tiling). Median is the
median time to process.

| Sensor, month | Granules | V0 ≤3 h / ≤6 h (median) | S1 ≤3 h / ≤6 h (median) | S2 ≤3 h / ≤6 h (median) | S3 ≤3 h / ≤6 h (median) |
|---|---|---|---|---|---|
| Landsat, Aug | 174,927 | 26.6% / 66.2% (4.8 h) | 93.6% / 100% (0.24 h) | 100% / 100% (0.22 h) | 100% / 100% (0.22 h) |
| Landsat, Sep | 153,933 | 31.7% / 68.6% (4.7 h) | 92.9% / 100% (0.23 h) | 100% / 100% (0.21 h) | 100% / 100% (0.21 h) |
| Landsat, Oct | 137,132 | 44.0% / 73.3% (3.7 h) | 94.8% / 100% (0.21 h) | 100% / 100% (0.20 h) | 100% / 100% (0.20 h) |
| Landsat, Nov | 94,041 | 42.2% / 66.6% (4.4 h) | 93.3% / 99.9% (0.21 h) | 100% / 100% (0.20 h) | 100% / 100% (0.20 h) |
| Sentinel-2, Aug | 274,982 | 11.7% / 44.4% (6.4 h) | 83.6% / 99.8% (0.81 h) | 99.9% / 100% (0.64 h) | 100% / 100% (0.63 h) |
| Sentinel-2, Sep | 240,145 | 9.8% / 44.7% (6.4 h) | 83.8% / 99.3% (0.81 h) | 99.9% / 100% (0.64 h) | 100% / 100% (0.63 h) |
| Sentinel-2, Oct | 206,639 | 8.2% / 42.9% (6.5 h) | 82.3% / 99.9% (0.78 h) | 100% / 100% (0.62 h) | 100% / 100% (0.60 h) |
| Sentinel-2, Nov | 155,173 | 6.7% / 39.8% (6.6 h) | 81.9% / 99.8% (0.81 h) | 100% / 100% (0.62 h) | 100% / 100% (0.60 h) |

Granule counts exclude granules entered outside the month.

- **V0 is limited by the C2 analysis.** For most granules (63–87% for Landsat, 95–98% for Sentinel-2) the C2
  analysis is the last file to land and so sets the wait. For the rest, both files had already landed.
- **S1 removes most of the wait.** Both files come from cycle C1, which has usually landed by the time the granule
  arrives.
- **S2 and S3 remove nearly all of it.** GFS lands about 3.3 h earlier than GDAS (see the next section). In S3 both
  files had already landed for every granule, so the time to process equals the processing time.
- **For Landsat, tiling becomes the limit.** With tiling included (cell 4f2), S1–S3 reach about 84–89% within 6 h,
  against 55–63% for V0. The long tail comes from `tile_wait_h`, not from the ancillary files.

### Results from `sensing_time`

Granules processed within 6, 12 and 24 h of `sensing_time`, waiting for both files (cell 7d, without tiling).
Granule counts exclude granules sensed outside the month.

| Sensor, month | Granules | V0 ≤6 / ≤12 / ≤24 h | S1 ≤6 / ≤12 / ≤24 h | S2 ≤6 / ≤12 / ≤24 h | S3 ≤6 / ≤12 / ≤24 h |
|---|---|---|---|---|---|
| Landsat, Aug | 175,876 | 0% / 72.6% / 94.0% | 45.9% / 89.8% / 94.0% | 58.3% / 89.8% / 94.0% | 58.3% / 89.8% / 94.0% |
| Landsat, Sep | 154,991 | 0% / 72.7% / 93.8% | 42.4% / 88.3% / 93.8% | 54.5% / 88.3% / 93.8% | 54.5% / 88.3% / 93.8% |
| Landsat, Oct | 137,612 | 0% / 59.9% / 81.1% | 38.7% / 71.0% / 81.1% | 47.5% / 71.0% / 81.1% | 47.5% / 71.0% / 81.1% |
| Landsat, Nov | 94,602 | 0% / 54.7% / 80.5% | 45.2% / 64.7% / 80.5% | 54.0% / 64.7% / 80.5% | 54.0% / 64.7% / 80.5% |
| Sentinel-2, Aug | 276,332 | 0% / 75.5% / 98.6% | 58.6% / 97.4% / 98.6% | 78.9% / 97.4% / 98.6% | 78.9% / 97.4% / 98.6% |
| Sentinel-2, Sep | 240,467 | 0% / 76.5% / 98.4% | 58.6% / 98.0% / 98.4% | 80.1% / 98.0% / 98.4% | 80.1% / 98.0% / 98.4% |
| Sentinel-2, Oct | 207,035 | 0% / 79.7% / 98.8% | 64.2% / 98.8% / 98.8% | 83.4% / 98.8% / 98.8% | 83.4% / 98.8% / 98.8% |
| Sentinel-2, Nov | 155,612 | 0% / 79.5% / 98.1% | 68.1% / 97.7% / 98.1% | 86.7% / 97.7% / 98.1% | 86.7% / 97.7% / 98.1% |

- **No V0 granule is processed within 6 h of sensing.** The C2 analysis lands about 7 h after C2, so 7–13 h after
  sensing. In V0 neither GDAS file had landed by `sensing_time` for any granule.
- **S2 and S3 give the same result from sensing.** In both runs the GFS files have almost always landed by the time
  the granule is entered, so what remains is the granule's own delivery to HLS plus processing.
- **Past 12 h the ancillary files no longer matter.** By 24 h all four runs agree; the granules still missing are
  ones that reached HLS late. Landsat has more of them in October and November (about 19% not processed within
  24 h, against about 6% in August and September).

### Inputs and outputs

| Sensor | Input (one per month) | Outputs |
|---|---|---|
| Landsat | `hls_l30_latency_2026-<MM>_granules.csv.gz` (Aug to Nov) | `outputs/<Run>_2026-<MM>_granules.csv.gz` |
| Sentinel-2 | `hls_s30_latency_2026-<MM>_<Mon>_updated.csv.gz` (Aug, Sep), `hls_s30_latency_2026-<MM>_<Mon>.csv.gz` (Oct, Nov) | `outputs/<Run>_2026-<MM>_granules.csv.gz` |

Every output goes to the sensor's `outputs/` folder, named `<Run>_<YYYY-MM>_<clock>_<file>_<kind>.<ext>` (see cell
1), so runs and months do not overwrite each other:

- `clock`: `entered`, `sensing`, or `allrefs` (one column per pipeline time)
- `file`: `prev`, `after`, `max` (both files), `both` (previous and after on one chart) or `all`; `-tiled` adds
  tiling time (Landsat only)
- `kind`: for example `daily-within`, `cumulative`, `hist`

Outputs (`.csv`, `.csv.gz`, `.png`) are not committed. The `hls_l30_latency_2026-0?_granules_et*.csv.gz` files in
`Landsat/` are Aug and Sep outputs from an earlier version of the notebooks, which wrote next to the notebook.

The Landsat inputs are the `granules` sheet of each month's `hls_l30_latency_2026-<MM>.xlsx`. From October the
column names changed, so the October and November inputs also carry copies under the earlier names
(`crit_scene` = `critical_scene`, `ac_h` = `ac_processing_h`, `tile_wait_h` = `neighbour_wait_h`, and so on), and the
notebook code is unchanged. Each notebook's first cell lists the mapping.

Inputs are stored as `.csv.gz` to stay under GitHub's 100 MB file limit. Notebooks read and write files in their
own folder.

## Cumulative latency (`cumulative/`)

The notebooks in `cumulative/` combine Aug to Nov 2026 into cumulative tables and charts: the share of granules
produced **in under *h* hours** of `sensing_time` or `entered`. They compare:

- **Operational:** the current HLS pipeline, which waits for VIIRS ancillary data ("VIIRS" in file names). For Landsat
  this includes tiling. The scripts that measure it are in
  [NASA-IMPACT/HLS_CMR/VIIRS_latency](https://github.com/NASA-IMPACT/HLS_CMR/tree/main/VIIRS_latency).
- **Runs V0 to S3:** the GDAS/GFS runs from the monthly notebooks above.
- **Publication:** when USGS (Landsat) or ESA (Sentinel-2) published the input scene, as a reference.

The tables follow the rules of the HLS sensing-table notebook (`4_hls_L30_sensing_table.ipynb` in NASA-IMPACT/HLS_CMR):
every granule acquired in the month, end time = CMR insert (`cmr_insert`), "under *h* hours" = strictly `< h`.

### Notebooks

Run them in this order. Their inputs are committed (the monthly files in `Landsat/` and `Sentinel2/`, and the
per-granule GDAS/GFS delays in `cumulative/inputs/`), so they run from a fresh clone.

| Notebook | What it does |
|---|---|
| `cumulative_notebook_rules.ipynb` | Builds the cumulative tables: operational, runs V0 to S3 and publication |
| `landsat_viirs_by_satellite_notebook_rules.ipynb`, `sentinel2_viirs_by_satellite_notebook_rules.ipynb` | Operational pipeline split by satellite (L8/L9, S2A/S2B/S2C) |
| `cumulative_charts_notebook_rules.ipynb` | Draws the charts from the tables |
| `landsat_tiling_notebook_rules.ipynb` | How long Landsat granules wait between atmospheric correction (AC) and tiling, and how that affects publication |

Tables go to `tables_notebook_rules/` (0–59 h; `to_96h/` runs to 96 h) and charts to `charts_notebook_rules/`.
Both are committed through exceptions in `.gitignore`.

### Results

Mean of Aug to Nov 2026, % of granules produced in under *h* hours of `sensing_time` (range across months in
brackets for the operational pipeline):

| | < 12 h | < 24 h | < 48 h | < 72 h | < 96 h |
|---|---|---|---|---|---|
| Landsat, operational (incl. tiling) | 0 | 0 | 46.4 (30.2–59.3) | 63.3 (48.4–72.6) | 79.4 (66.1–89.4) |
| Landsat, V0 (incl. tiling) | 52.5 | 75.5 | 83.3 | | |
| Landsat, S2 and S3 (incl. tiling) | 66.9 | 76.0 | 83.9 | | |
| Sentinel-2, operational | 0 | 0 | 58.0 (33.8–72.8) | 69.5 (50.0–78.9) | 76.6 (60.8–86.4) |
| Sentinel-2, V0 | 77.7 | 98.5 | 99.9 | | |
| Sentinel-2, S2 and S3 | 98.0 | 98.5 | 99.9 | | |

- **No operational granule is produced within 24 h of sensing**, because the VIIRS file for the day arrives the
  next day. The tail is long: half of the granules take 42–77 h, depending on the month, and November is the slowest.
- **With GDAS or GFS, Sentinel-2 is nearly complete within 12 h.**
- **For Landsat the limit is tiling, not the ancillary files.** All runs level off at about 84% by 48 h. 13–17% of
  Landsat granules wait a day or more between AC and tiling, mostly on tiles covered by a single scene.

## GDAS and GFS data cadence, gaps and sources

Two notebooks in `notebooks/` check when GDAS and GFS files land in NODD, which files are missing, and where else
the files can be found. Both cover all four cycles and use the 1° GRIB2 product (`pgrb2.1p00`).

### `gdas_gaps_2013_2026_noNCAR.ipynb`: GDAS f000, f003, f006, f009, 2013 to 2026

- **Landing times.** NODD has received GDAS in real time since 2021-02-12. The f000 analysis lands a median of
  6.8–7.0 h after the cycle time, and f009 about 10 minutes later.
- **2026 drift in the 18Z cycle.** The 18Z files land about 2–3.5 minutes later each day, from about 6.9 h to
  7.8 h after the cycle, then reset. This has repeated roughly monthly since 2026-02-20.
- **Older timestamps.** Files before 2021-02-12 were copied into NODD in 2022–2023, so their `LastModified` is the
  copy date, not the arrival time. Latency is computed only for files that landed within 48 h of their cycle.
- **File names.** NODD's key layout changed in 2015, 2017 and 2021. The notebook tries every layout.
- **Gaps.** Of 81,152 expected files, 2,029 are missing from NODD. All of them are in 2013–2020, with most in 2018
  and 2019. None have been missing since 2021.
- **Other sources.** The SSEC ancillary archive (University of Wisconsin) holds f000 only, as GRIB1, and fills 504
  of the 507 missing f000 files. Its copy is typically written 13–20 minutes after NODD's (yearly medians). No online source checked,
  other than NCAR, holds the 1,525 missing f003, f006 and f009 files. They would need an NCEI HAS order
  (`GDAS_Hrly`).

### `gfs_gaps_2021_2026.ipynb`: GFS f000, f006, f012, 2015 to 2026

- **Sources.** NODD from 2021-01-01, received in real time since 2021-02-26. For 2015-01-15 to 2020-12-31 the
  notebook uses the NCAR GDEX d084001 archive (0.25°).
- **Landing times.** GFS f000 lands a median of about 3.5–3.6 h after the cycle time, and f012 a few minutes later.
  That is about 3.3 h before the same cycle's GDAS files, which is why runs S2 and S3 wait less.
- **Gaps.** 30 of 25,800 expected NODD files are missing, on 5 days in early February 2021. NCAR has all 30.
  NCAR d084001 is missing 3 files.
- **NCAR timing.** NCAR's timestamps record when NCAR ingested each file, usually 1–3 days after the cycle, so they
  don't show NCEP's own latency.
- **Not available.** No online source checked holds GFS forecasts for 2013-01-01 to 2015-01-14.

## Earlier notebooks

These notebooks in `notebooks/` cover Sentinel-2 (S30) granules from May to August 2026, using the closest GDAS
f000 file to each granule. The Excel files they use are in this Google Drive folder:
https://drive.google.com/drive/folders/1Q2fU7LWZ6PYD835C9vWnnolEkZXUzDmc?usp=sharing

**`cmr_granule_gdas_delay_all<Month>`**
1. Reads one month's Excel file and finds the earliest and latest date and time across all S2 granules.
2. Lists the GDAS files in the NOAA AWS bucket for that range.
3. Adds three columns to the `granules` sheet: the closest GDAS file, its UTC landing time in the bucket, and its
   delay relative to the S2 granule's `entered` time.

**`gdas_daily_latency_<Month>2026`**
1. Calculates the daily mean, median and 90th percentile of the delay.
2. Calculates the daily percentage of granules processed within different hour thresholds.
3. Plots the share of granules waiting 4–6 hours or longer for the next GDAS file.
4. Calculates the ingestion delay: the time between S2 `entered` and publication, i.e. the time to download the
   S2 granule into the HLS AWS processing system.

## VIIRS latency

<!--
Suggested outline (edit freely):
- Which VIIRS products are evaluated, and where they are read from
- Scenarios or methods, and how delays are measured
- Notebooks in VIIRS/ and the steps each one performs
- Input and output files, and where large files are stored
-->

The scripts that measure the operational VIIRS latency are in
[NASA-IMPACT/HLS_CMR/VIIRS_latency](https://github.com/NASA-IMPACT/HLS_CMR/tree/main/VIIRS_latency).
