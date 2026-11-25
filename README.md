# HLS ancillary data latency: GDAS, GFS and VIIRS

This repository evaluates how long HLS (Harmonized Landsat Sentinel-2) granules wait for the ancillary data they need:
GDAS/GFS meteorological files and VIIRS products. For each Landsat (L30) and Sentinel-2 (S30) granule, the notebooks
find the matching ancillary files, record when they became available, and measure the delay relative to the granule.

## Repository layout

| Folder | Contents | Section |
|---|---|---|
| `Landsat/` | GDAS/GFS latency runs for Landsat (L30) granules, Aug and Sep 2026 | [GDAS and GFS latency](#gdas-and-gfs-latency) |
| `Sentinel2/` | GDAS/GFS latency runs for Sentinel-2 (S30) granules, Aug and Sep 2026 | [GDAS and GFS latency](#gdas-and-gfs-latency) |
| `notebooks/` | GDAS/GFS cadence and gap studies, and earlier S30 GDAS notebooks (May to Aug 2026) | [GDAS and GFS data cadence, gaps and sources](#gdas-and-gfs-data-cadence-gaps-and-sources), [Earlier notebooks](#earlier-notebooks) |
| `VIIRS/` | *To be added* | [VIIRS latency](#viirs-latency) |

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

Each run has one notebook per month and sensor, named
`<Sensor>_<gdas|gfs>_latency_<Aug|Sep>_updated_new_<Run>.ipynb`, for example
`Landsat_gdas_latency_Aug_updated_new_V0.ipynb`.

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

### What each notebook produces

| Cell | Output |
|---|---|
| 3 | Landing times of every GDAS or GFS file in the month, from the NODD bucket |
| 4b | Previous and after file for every granule, with landing times and delays |
| 4c | Share of granules whose previous file had not landed yet, or whose after file had already landed, overall and by sensing hour (UTC) |
| 4d | Charts of both files' landing times relative to `entered` |
| 4e | Daily share of granules processed within 1–6 h of `entered`, for each file on its own |
| 4f | The same, waiting for both files (the realistic case) |
| 4g | Cumulative % of granules produced 1–24 h after sensing time and after `entered`, waiting for both files |
| 4h | The same as 4g, using the previous file only |
| 4e2, 4f2, 4g2 | *Landsat only:* 4e, 4f and 4g with tiling time included |
| 5–6 | Writes the per-granule results to a `.csv.gz` file |

### Results

Granules processed within 3 h and 6 h of `entered`, waiting for both files (cell 4f, without tiling). Median is the
median time to process.

| Sensor, month | Granules | V0 ≤3 h / ≤6 h (median) | S1 ≤3 h / ≤6 h (median) | S2 ≤3 h / ≤6 h (median) | S3 ≤3 h / ≤6 h (median) |
|---|---|---|---|---|---|
| Landsat, Aug | 174,927 | 26.6% / 66.2% (4.8 h) | 93.6% / 100% (0.24 h) | 100% / 100% (0.22 h) | 100% / 100% (0.22 h) |
| Landsat, Sep | 153,933 | 31.7% / 68.6% (4.7 h) | 92.9% / 100% (0.23 h) | 100% / 100% (0.21 h) | 100% / 100% (0.21 h) |
| Sentinel-2, Aug | 274,982 | 11.7% / 44.4% (6.4 h) | 83.6% / 99.8% (0.81 h) | 99.9% / 100% (0.64 h) | 100% / 100% (0.63 h) |
| Sentinel-2, Sep | 240,145 | 9.8% / 44.7% (6.4 h) | 83.8% / 99.3% (0.81 h) | 99.9% / 100% (0.64 h) | 100% / 100% (0.63 h) |

Granule counts exclude granules entered outside the month.

- **V0 is limited by the C2 analysis.** For most granules (84–87% for Landsat, 95–96% for Sentinel-2) the C2
  analysis is the last file to land and so sets the wait.
- **S1 removes most of the wait.** Both files come from cycle C1, which has usually landed by the time the granule
  arrives.
- **S2 and S3 remove nearly all of it.** GFS lands about 3.3 h earlier than GDAS (see the next section). In S3 both
  files had already landed for every granule, so the time to process equals the processing time.
- **For Landsat, tiling becomes the limit.** With tiling included (cell 4f2), S1–S3 reach about 84–86% within 6 h,
  against about 55% for V0. The long tail comes from `tile_wait_h`, not from the ancillary files.

### Inputs and outputs

| Sensor | Input (one per month) | Outputs |
|---|---|---|
| Landsat | `hls_l30_latency_2026-0?_granules.csv.gz` | `hls_l30_latency_2026-0?_granules_et<tag>.csv.gz` (committed) |
| Sentinel-2 | `hls_s30_latency_2026-0?_<Mon>_updated.csv.gz` | `hls_S30_latency_VIIRS_<Mon>_<gdas\|gfs>_updated_et<tag>.csv.gz` (not committed) |

The output tag shows the run: none for V0, `_f006` for S1, `_gfs_f006` for S2 and `_gfs_pre_f006_f012` for S3
(Sentinel-2 S2 and S3 use `_f006` and `_pre_f006_f012`). Charts (`.png`) and cumulative tables (`.csv`) are also
written next to the notebook and are not committed.

Inputs are stored as `.csv.gz` to stay under GitHub's 100 MB file limit. Notebooks read and write files in their
own folder.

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

> **Status:** in progress. Maintainer: _name / GitHub handle_.

<!--
Suggested outline (edit freely):
- Which VIIRS products are evaluated, and where they are read from
- Scenarios or methods, and how delays are measured
- Notebooks in VIIRS/ and the steps each one performs
- Input and output files, and where large files are stored
-->

_Notebooks and a description will be added to the `VIIRS/` folder._
