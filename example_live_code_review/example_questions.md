---
title: "Example live code review exam"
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

> **Note:** This example exam is AI-generated content, reviewed by Maggie Shi, December 18, 2026.

## Sources

| Role | Path used |
|---|---|
| README | `README.md` |
| Wrangling | `Code/preprocessing.py` |
| Writeup source | `Code/final_project.qmd` |
| Writeup PDF | `Code/final_project.pdf` |
| App | `streamlit-app/app.py` |
| Raw data | `data/raw-data/` |
| Derived data | `data/derived-data/` |
| Helpers | `Code/fisc_plots.py` duplicates the static-plot chunks in `final_project.qmd` line for line; cited via the `.qmd` instead |

## Student information

| | |
|---|---|
| Group name | |
| Group number | |
| Group members | |
| Your name | |
| Your CNetID | |

## Q1 Data description (30 points)

**Source:** `data/raw-data/`, `data/derived-data/`, `Code/preprocessing.py`; Table 2 lists 11 of the 15 derived files.

**Table 1. Raw files**

| # | File | What unit of observation does each row represent? |
|---|---|---|
| 1 | `Municipal_Boundaries.geojson` | |
| 2 | `census_tracts.shp` (+ `.dbf`/`.shx`) | |
| 3 | `fisc_data.csv` | |
| 4 | `muni_finances_merged.csv` | |
| 5 | `muni_governance_merged.csv` | |
| 6 | `police.geojson` | |
| 7 | `routes_bus.geojson` | |
| 8 | `routes_metro.geojson` | |
| 9 | `stations_bus.geojson` | |
| 10 | `stations_metro.geojson` | |
| 11 | `stl_firestat.geojson` | |
| 12 | `stl_innovation_geo.csv` | |
| 13 | `stlc_firedist.geojson` | |

**Table 2. Derived files**

| File | What does it contain, and what unit of observation does each row represent? | Raw files it draws on (numbers from Table 1) |
|---|---|---|
| `all_tracts.geojson` | | |
| `busroute.geojson` | | |
| `county_plus_newstl.geojson` | | |
| `firedist.geojson` | | |
| `firestat.geojson` | | |
| `metroroute.geojson` | | |
| `metrostat.geojson` | | |
| `munis_merged.geojson` | | |
| `newstl_dis.geojson` | | |
| `newstl_tracts.geojson` | | |
| `stl_econ.geojson` | | |

**Question 1**: Fill in the blank columns of Table 1 and Table 2.

---

## Q2 Data wrangling (30 points)

**Source:** `Code/preprocessing.py:120-147`; lines 132-142 omitted at snippet line 7; comments and blank lines removed.

```
1  stl_tracts = stl_tracts.merge(final_df, on='NAME')
2  stl_tracts.rename({'NAME':'TRACT', 'NAMELSADCO':'COUNTY'}, axis=1, inplace=True)
3  stl_tracts['AREA'] = stl_tracts['ALAND'] + stl_tracts['AWATER']
4  stl_tracts['SQMI'] = stl_tracts['AREA']*3.8610215854245E-7
5  stl_tracts['DENSITY'] = round(stl_tracts['Total Population']/stl_tracts['SQMI'])
6  stl_select = stl_tracts[(stl_tracts['COUNTY']=='St. Louis city') | (stl_tracts['DENSITY']>=3600)]
7  ...
8  stl_select = stl_select[~stl_select['TRACT'].isin(non_cont_tracts)]
9  stl_select = pd.concat([stl_tracts[stl_tracts['TRACT'].isin(add_tracts)], stl_select],
10                        ignore_index=True)
11 stl_select.drop_duplicates(inplace=True)
```

**Question 2a (10 points)**: Which summary best describes what this snippet does, taken as a whole?

* A. Joins Census demographics onto the tract shapes, computes density, keeps only tracts that are in St. Louis city and also meet the density threshold, then removes the tracts in `add_tracts` and restores the tracts in `non_cont_tracts`.
* B. Renames columns and computes density but never subsets the data; line 6 adds a flag column marking city or high-density tracts, and lines 8-11 deduplicate the full tract frame.
* C. Joins Census demographics onto the tract shapes, computes density per square mile, keeps tracts either in St. Louis city or at or above 3,600 people per square mile, then removes a listed set of non-contiguous tracts, adds back another listed set, and drops duplicates.
* D. Joins Census demographics onto the tract shapes, computes density per square mile, keeps every tract at or above 3,600 people per square mile regardless of county, then appends all remaining tracts from `stl_tracts` so the final frame covers the whole region again, and drops duplicates.

**Question 2b (10 points)**: Line 1 merges `stl_tracts` with `final_df` on `'NAME'` using the default `how`. What does this do to the rows of `stl_tracts`?

* A. Keeps only tracts whose `NAME` appears in both dataframes; unmatched rows are dropped.
* B. Keeps every tract in `stl_tracts`, filling missing demographic columns where `final_df` has no match.
* C. Keeps every tract from either dataframe, filling missing values on whichever side lacks a match.
* D. Appends the rows of `final_df` below `stl_tracts` without aligning on `NAME`.

**Question 2c (10 points)**: Change line 9 so the list passed to `pd.concat` drops the `add_tracts`-derived frame, keeping only `stl_select`. What is lost from the final `stl_select`?

* A. `stl_select` gains extra duplicate rows instead of losing any.
* B. Tracts in `add_tracts` excluded by line 6's filter are no longer restored.
* C. Nothing: the removal on line 8 already accounts for the same tracts.
* D. The dataframe loses its geometry column entirely.

---

## Q3 Static or spatial visualization (20 points)

**Source:** `streamlit-app/app.py:248-260`; blank line removed.

```
1  m_muni = fol.Map(location=[38.64293421087117, -90.32506114168913], zoom_start=10, tiles='cartodb positron')
2  fol.Choropleth(
3      geo_data=muni_plot_df,
4      name="Municipalities",
5      data=muni_plot_df,
6      columns=['Municipality', muni_demo_col],
7      key_on="feature.properties.Municipality",
8      fill_color="OrRd",
9      fill_opacity=0.7,
10     line_opacity=0.2,
11     legend_name=muni_demo_col,
12 ).add_to(m_muni)
```

**Question 3a (10 points)**: Line 6 sets `columns=['Municipality', muni_demo_col]` on this choropleth. What does one shaded polygon on this map represent?

* A. One census tract within a municipality.
* B. One county-level aggregate covering several municipalities at once.
* C. One data row from `munis_merged` before the population filter is applied, regardless of boundary.
* D. One municipality, shaded by the value of the variable selected in the sidebar.

---

**Source:** `Code/final_project.qmd:674-700`; lines 693-697 omitted at snippet line 20.

```
1  base = alt.Chart(summary_df).encode(
2      y=alt.Y('Label:N', sort='-x', title='Financial Category')
3  )
4  error_bars = base.mark_rule().encode(
5      x=alt.X('ci_lower:Q', title='Coefficient (Effect of Consolidated Govt)'),
6      x2='ci_upper:Q'
7  )
8  points = base.mark_point(filled=True, size=100, color='black').encode(
9      x=alt.X('Coeff:Q'),
10     tooltip=['Label', 'Coeff', 'P>|t|']
11 )
12 zero_line = alt.Chart(pd.DataFrame({'x': [0]})).mark_rule(
13     color='red',
14     strokeDash=[5, 5],
15     strokeWidth=3
16 ).encode(
17     x='x:Q'
18 )
19 main_plot = (zero_line + error_bars + points).properties(
20     ...
21     width=450,
22     height=300
23 )
```

**Question 3b (10 points)**: `base` is built from `summary_df` on line 1, and `zero_line` from a separate one-row dataframe on line 12; line 19 layers them together. If `summary_df` gains rows for additional financial categories, what changes?

* A. All three layers redraw with the new categories, since `zero_line` also reads from `summary_df`.
* B. `error_bars` and `points` redraw with new rows; `zero_line` stays unaffected, using its own frame.
* C. Only `zero_line` changes, since it is drawn last in the layer.
* D. Nothing changes because `properties()` fixes the chart's data at that point.

---

## Q4 Dashboard trace (20 points)

**Source:** `streamlit-app/app.py:85-92` and `streamlit-app/app.py:99-132`; lines 87-90 omitted at snippet line 3, lines 125-126 omitted at snippet line 26; comments and blank lines removed.

```
1  demo_col = st.sidebar.selectbox(
2      "Select Demographic Variable for Tract View",
3      ...
4      index=0
5  )
```
```
6  if show_all_tracts and all_tracts is not None:
7      plot_df = all_tracts.copy()
8      if demo_col == "Median Household Income" and "Median HHI" in plot_df.columns:
9          target_col = "Median HHI"
10     else:
11         target_col = demo_col
12     plot_df[target_col] = plot_df[target_col].fillna(0)
13     fol.Choropleth(
14         geo_data=plot_df,
15         name="Census Tracts",
16         data=plot_df,
17         columns=['TRACT', target_col],
18         key_on="feature.properties.TRACT",
19         fill_color="YlGnBu",
20         fill_opacity=0.7,
21         line_opacity=0.2,
22         legend_name=demo_col,
23     ).add_to(m)
24     fol.GeoJson(
25         plot_df,
26         ...
27         tooltip=fol.GeoJsonTooltip(
28             fields=['TRACT', 'COUNTY', target_col],
29             aliases=['Tract:', 'County:', f'{demo_col}:'],
30             localize=True
31         )
32     ).add_to(m)
```

**Question 4a (10 points)**: The user changes the demographic-variable selectbox from `DENSITY` to `Proportion Black`. What recomputes and what redraws?

* A. `target_col` and `plot_df` recompute, so the choropleth and the tooltip redraw with the new column.
* B. Only the choropleth redraws; the tooltip still shows the old variable's values.
* C. Nothing recomputes because `plot_df` is cached from a prior run of the app.
* D. Only the sidebar legend text changes; the map itself is unaffected until the page reloads.

---

**Source:** `streamlit-app/app.py:320-320` and `streamlit-app/app.py:365-377`.

```
1  show_econ = st.sidebar.checkbox("Economic Assets", value=True)
```
```
2  if show_econ:
3      econ = load_geojson(path_cleaned_data, 'stl_econ.geojson')
4      if econ is not None:
5          fol.GeoJson(
6              econ,
7              name="Economic Assets",
8              marker=fol.Marker(icon=fol.Icon(color='orange', icon='briefcase', prefix='fa')),
9              tooltip=fol.GeoJsonTooltip(
10                 fields=['Asset Name', 'Asset Type'],
11                 aliases=['Name:', 'Type:'],
12                 localize=True
13             )
14         ).add_to(m_infra)
```

**Question 4b (10 points)**: The user unchecks "Economic Assets" in the sidebar (line 1). What happens on the infrastructure map?

* A. The economic markers stay on the map but change color to indicate they are hidden.
* B. `stl_econ.geojson` is still loaded but rendered as an empty layer.
* C. The block at line 2 is skipped, so no economic-asset markers are added.
* D. The entire infrastructure map fails to render because a required layer is missing.

---
