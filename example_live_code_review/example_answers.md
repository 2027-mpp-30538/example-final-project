---
title: "Example live code review exam: answer key"
format:
  html:
    embed-resources: true
    code-overflow: wrap
    toc: false
    include-in-header:
      text: |
        <style>
        pre code { font-size: 0.8em; }
        td:empty { height: 3em; }
        table { width: 100%; }
        @media print { pre code { font-size: 7.5pt; white-space: pre-wrap; } body { font-size: 10.5pt; } td:empty { height: 3em; } }
        </style>
---

> **Note:** This answer key is AI-generated content, reviewed by Maggie Shi, December 18, 2026.

## Q1 Data description

- **Answer 1:** the two tables below, filled in.

| # | File | What unit of observation does each row represent? |
|---|---|---|
| 1 | `Municipal_Boundaries.geojson` | One boundary polygon in St. Louis County: an incorporated municipality or an unincorporated piece (129 rows; 38 unincorporated pieces; a municipality can span several rows; St. Louis city not included) |
| 2 | `census_tracts.shp` (+ `.dbf`/`.shx`) | One Missouri census tract (statewide file, 1,654 tracts; the code keeps the 340 city and county tracts) |
| 3 | `fisc_data.csv` | One Fiscally Standardized City in one year |
| 4 | `muni_finances_merged.csv` | One municipality's finance figures |
| 5 | `muni_governance_merged.csv` | One municipality's governance figures |
| 6 | `police.geojson` | One police jurisdiction polygon, not a station point: mostly one per municipality, with St. Louis city split into its 6 police districts and unincorporated county into precinct areas (104 rows) |
| 7 | `routes_bus.geojson` | One whole bus route (59 rows, one per route) |
| 8 | `routes_metro.geojson` | A single row: the entire MetroLink network as one multi-line |
| 9 | `stations_bus.geojson` | One bus stop |
| 10 | `stations_metro.geojson` | One MetroLink station |
| 11 | `stl_firestat.geojson` | One St. Louis city fire station |
| 12 | `stl_innovation_geo.csv` | One economic/innovation asset (point) |
| 13 | `stlc_firedist.geojson` | One fire service area polygon in St. Louis County (60 rows, 43 districts; a district can span several rows) |

| File | What does it contain, and what unit of observation does each row represent? | Raw files it draws on |
|---|---|---|
| `all_tracts.geojson` | All city and county tracts with Census demographics joined on; one row per census tract | 2 (plus a live Census API pull) |
| `busroute.geojson` | Cleaned bus route geometries; one row per bus route | 7 |
| `county_plus_newstl.geojson` | All tracts dissolved into a single polygon; one row for the whole region | 2 |
| `firedist.geojson` | Cleaned county fire service areas; one row per polygon (60 rows, 43 districts) | 13 |
| `firestat.geojson` | Cleaned city fire stations; one row per fire station | 11 |
| `metroroute.geojson` | Unchanged copy of the MetroLink file; a single row for the whole network | 8 |
| `metrostat.geojson` | Cleaned MetroLink stations; one row per station | 10 |
| `munis_merged.geojson` | Municipal boundaries merged with finance/governance data; one row per entity in the finance data (90 municipalities plus St. Louis city and unincorporated St. Louis County), except Pacific, which spans 3 polygon rows; Mackenzie and Vinita Terrace have no geometry (94 rows) | 1, 4, 5 (plus tract geometry, from 2, for the two hand-filled boundaries) |
| `newstl_dis.geojson` | The proposed "New St. Louis" tracts dissolved into one polygon; one row | 2 |
| `newstl_tracts.geojson` | The tracts selected for the proposed new city, not dissolved; one row per tract | 2 |
| `stl_econ.geojson` | Innovation/economic assets converted to points; one row per asset | 12 |

---

## Q2 Data wrangling

- **Answer 2a:** C.
    - What the code does, line by line:
        - Line 1 merges demographics onto tract geometries.
        - Lines 3-5 compute area, square miles, and density.
        - Line 6 uses `|` (or), so a tract qualifies by city membership or density.
        - Line 8 removes `non_cont_tracts`.
        - Line 9 adds back only the tracts in `add_tracts`, not all of `stl_tracts`.
        - Line 11 drops duplicates.
    - Why the other options are wrong:
        - A swaps or for and, and swaps the roles of the two lists.
        - B misreads line 6, which is boolean indexing that subsets rows, not a column assignment.
        - D drops the city condition and misreads line 9 as restoring every tract.
- **Answer 2b:** A. `merge` defaults to `how='inner'`, so only rows whose `NAME` matches in both `stl_tracts` and `final_df` are kept.
- **Answer 2c:** B. `add_tracts` was added back specifically to restore tracts the density/city filter on line 6 excluded; without that piece of the concat, those tracts stay excluded.
    - The final frame drops from 189 tracts to 166: 23 of the 24 `add_tracts` fail line 6's filter, and the 24th (`2120.02`) is already in `stl_select`.

---

## Q3 Static or spatial visualization

- **Answer 3a:** D. `columns=['Municipality', muni_demo_col]` and `key_on="feature.properties.Municipality"` join the data to `geo_data` on the municipality boundary, so each shaded polygon is one municipality.

---

- **Answer 3b:** B. `error_bars` and `points` both derive from `base`, which reads `summary_df` (line 1); `zero_line` is built from its own one-row literal frame (line 12) and does not depend on `summary_df` at all, so it is unaffected by new rows.

---

## Q4 Dashboard trace

- **Answer 4a:** A. Changing the selectbox changes `demo_col`, which recomputes `target_col` (lines 8-11) and the `fillna`'d `plot_df` column (line 12) on every script rerun, so both the choropleth (lines 13-23) and the `GeoJsonTooltip` (lines 27-30), which both read `target_col`, redraw with the new variable.

---

- **Answer 4b:** C. Unchecking the box makes `show_econ` `False`, so the `if show_econ:` block (lines 2-14) that loads `stl_econ.geojson` and builds its `fol.GeoJson` markers never runs, and no economic-asset markers are added to `m_infra`.

---
