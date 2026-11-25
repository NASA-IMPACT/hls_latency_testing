# HLS ancillary data latency: GDAS, GFS and VIIRS

This repository evaluates how long HLS (Harmonized Landsat Sentinel-2) granules wait for the ancillary data they need:
GDAS/GFS meteorological files and VIIRS products. For each Landsat (L30) and Sentinel-2 (S30) granule, the notebooks
find the matching ancillary file, record when it became available, and measure the delay relative to the granule.

## Repository layout

| Folder | Contents | Section |
|---|---|---|
| `Landsat/` | GDAS/GFS latency scenarios for Landsat (L30) granules, Aug and Sep 2026 | [GDAS and GFS latency](#gdas-and-gfs-latency) |
| `Sentinel2/` | GDAS/GFS latency scenarios for Sentinel-2 (S30) granules, Aug and Sep 2026 | [GDAS and GFS latency](#gdas-and-gfs-latency) |
| `notebooks/` | Earlier S30 GDAS notebooks (May to Aug 2026) and GDAS/GFS archive gap studies | [Earlier notebooks](#earlier-notebooks-notebooks) |
| `VIIRS/` | *To be added* | [VIIRS latency](#viirs-latency) |

## GDAS and GFS latency

GDAS and GFS files are read from the NOAA Open Data Dissemination (NODD) bucket `s3://noaa-gfs-bdp-pds`. A file's
landing time is its S3 `LastModified` time (UTC).

### Scenarios

Each scenario has one notebook per month and sensor, named `<Sensor>_<gdas|gfs>_latency_<Aug|Sep>_updated_new_<Scenario>.ipynb`.

| Scenario | Model | "Previous" file | "After" file |
|---|---|---|---|
| C0 | GDAS | Landsat: last f000 that landed before sensing time. Sentinel-2: none | Landsat: first f000 that landed after sensing time. Sentinel-2: first f000 that landed at or after `entered` |
| S1 | GDAS | f000 of the latest cycle at or before sensing time | f006 forecast from the same cycle |
| S2 | GFS | f000 of the latest cycle at or before sensing time | f006 forecast from the same cycle |
| S3 | GFS | f006 of the cycle *before* the latest one | f012 forecast from that same earlier cycle |

S3 uses files with the same valid times as S2, but they come from an earlier run that has normally already landed.
Example: sensing at 08:30 UTC → latest cycle 06z → S3 uses `gfs.t00z.pgrb2.1p00.f006` and `gfs.t00z.pgrb2.1p00.f012`.

Delays are measured from the granule's CMR `entered` time.

### Inputs and outputs

| Sensor | Input (one per month) | Outputs |
|---|---|---|
| Landsat | `Landsat/hls_l30_latency_2026-0?_granules.csv.gz` | `Landsat/hls_l30_latency_2026-0?_granules_et*.csv.gz` |
| Sentinel-2 | `Sentinel2/hls_s30_latency_2026-0?_*_updated.csv.gz` | Written next to the notebook (not committed) |

Inputs are stored as `.csv.gz` to stay under GitHub's 100 MB file limit. The notebooks read and write files in their
own folder, so run them from that folder.

## Earlier notebooks (`notebooks/`)

The Excel files these notebooks use are in this Google Drive folder:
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

**Archive gap studies**
- `gdas_gaps_2013_2026_noNCAR.ipynb`: landing times of GDAS 1° f000–f009 files from 2013 to 2026 in NODD and the SSEC
  archive, missing files, and other archives that can fill the gaps.
- `gfs_gaps_2021_2026.ipynb`: landing times of GFS f000/f006/f012 files (NODD from 2021, NCAR d084001 for 2015–2020)
  and missing files, cycles and days.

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

## Contributing

- Add new work in its own folder, and give it a section and a row in the layout table above.
- Don't commit files over 100 MB. Compress large CSVs to `.csv.gz`, or link to them on Google Drive.
- `.gitignore` excludes `*.csv`, `*.csv.gz`, `*.png` and `*.xlsx`. Add a required input with `git add -f <file>`.
- Run `git pull` before starting work, and edit only your own section of this README to avoid merge conflicts.
