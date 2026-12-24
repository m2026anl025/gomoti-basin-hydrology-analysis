# Gomoti River Basin GIS Hydrology Project

A portfolio reanalysis of an undergraduate GIS-based catchment delineation project at Tripura Institute of Technology. The original project was completed by a nine-student team. Sagnik Deb is listed as a team member. This repository’s data audit and reproducible analysis were prepared by Sagnik Deb.

## Project scope

The team project concerns catchment delineation and hydrological analysis of the Gomoti/Gomati basin in Tripura. The supplied report and presentation describe GIS workflows, basin and sub-basin mapping, terrain and drainage characteristics, land use and hydrologic soil groups, and SCS Curve Number (SCS-CN) parameterization.

This portfolio package focuses on checking and summarizing the 25 sub-basin parameter rows in the supplied *hydrological analysis of gomoti.docx*. Other files in the folder refer to different basins, including Manu and Chittoor. They are indexed separately in [`project_inventory.md`](project_inventory.md).

## Team and attribution

The group report lists Suranjit Paul, Manika Kar, Jackson Debbarma, Bugra Debbarma, Asish Kuki, Abir Tripura, Parthiv Nath, Sagnik Deb and Pohor Debbarma under the guidance of Bosco Debbarma, Associate Professor, Civil Engineering Department, Tripura Institute of Technology.

The separate Gomoti hydrology report used for the numeric tables is submitted by Asish Kuki. Its numerical outputs are treated as source material for this independent review, not as sole-authored work by Sagnik Deb.

## Main findings

- The 25 listed sub-basin areas sum to **2,430.525 km²**. The reports state both 2,430 km² and 2,492 km² in different places.
- The weighted CN summary prints **8.648** for SB-2. The source’s soil and land-use products total 5,864.86, implying a reconciled weighted CN of **58.6486**. The printed CN III of 76.860 is consistent with that reconciled value.
- Under the standard AMC II to AMC III conversion, SB-1’s reported weighted CN of 51.816 gives CN III **71.578**, while the source table prints 61.950. The corresponding source storage and initial abstraction follow the printed CN III, so those values also need review.
- Area-weighting the 25 impervious percentages gives **9.237%**, while the source conclusion states 2.16%.
- The source’s Tc column has no stated unit. SB-19 is 1,903, compared with a median of 76.43.
- Event rainfall, observed discharge and simulated hydrographs were not supplied. The package therefore does not claim runoff forecasts, flood peaks, calibration or validation.

## Repository contents

- [`Gomoti_Basin_Hydrology_Analysis.pdf`](reports/Gomoti_Basin_Hydrology_Analysis.pdf) and [`Gomoti_Basin_Hydrology_Analysis.docx`](reports/Gomoti_Basin_Hydrology_Analysis.docx): detailed analysis and source audit.
- [`Gomoti_Subbasin_Analysis.xlsx`](workbooks/Gomoti_Subbasin_Analysis.xlsx): overview, source inputs, formula build, audit notes and method references.
- [`data/subbasin_metrics.csv`](data/subbasin_metrics.csv): tidy 25-row dataset. Original and reconciled values are separate.
- [`src/analyze_subbasins.py`](src/analyze_subbasins.py): standard-library Python script that reproduces descriptive summaries and key checks.
- [`analysis_report.md`](analysis_report.md): GitHub-readable report.
- [`source_audit.md`](source_audit.md): reconciliation details.
- [`project_inventory.md`](project_inventory.md): index of the supplied project materials and their different study areas.
- [`linkedin_project_copy.md`](linkedin_project_copy.md): two accurate project-section drafts.
- [`assets/source_watershed_map.png`](assets/source_watershed_map.png): supplied Gomti basin map.

## Reproduce the summary

From this directory, run:

```bash
python src/analyze_subbasins.py
```

The script reads `data/subbasin_metrics.csv` and prints a JSON summary. It uses only Python’s standard library.

## Method and references

The composite CN is area-weighted across the sub-basins. Wet-condition CN III is checked using `CNIII = CNII / (0.427 + 0.00573 × CNII)`. Retention is `S (mm) = 25,400 / CN − 254`; the source assumes `Ia = 0.2S`. The event runoff equation needs event rainfall `P`, which is absent from the supplied folder.

- [HEC-HMS Technical Reference Manual: SCS Curve Number Loss Model](https://www.hec.usace.army.mil/confluence/hmsdocs/hmstrm/canopy-surface-infiltration-and-runoff-volume/infiltration/scs-curve-number-loss-model)
- [Discover Geoscience: SCS-CN approach and AMC conversion equations](https://link.springer.com/article/10.1007/s44288-025-00291-7)

## Data limits

Source values and source units are retained in the CSV. Several headers do not specify units. Reported catchment areas, land-cover shares and imperviousness totals conflict across the supplied documents. The source map and the calculations have not been regenerated from original DEM, soil, LULC or rainfall rasters. Confirm the source GIS layers and event data before using these parameters in a design or calibrated model.
