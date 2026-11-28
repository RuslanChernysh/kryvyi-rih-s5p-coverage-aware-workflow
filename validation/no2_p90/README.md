# NO2 P90 persistence verification

These files document the check behind the v1.1.3 correction. The diagnostic exports were derived from the six stored Stage-2C annual layers for 2019–2024 on a fixed EPSG:4326 grid. They are not the final scientific publication raster. See the [public-release audit](../../docs/PUBLIC_RELEASE_AUDIT.md) for the comparison with earlier versions.

| File | Content |
| --- | --- |
| [`ESBUR_NO2_P90_DIAGNOSTIC_AOI_CELLS.csv`](ESBUR_NO2_P90_DIAGNOSTIC_AOI_CELLS.csv) | 528 cells in the AOI analysis set, with geographic centre coordinates, six annual binary exceedance values, annual counts of valid months, and derived audit fields. |
| [`ESBUR_NO2_P90_DIAGNOSTIC_STACK.tif`](ESBUR_NO2_P90_DIAGNOSTIC_STACK.tif) | 18-band raster containing counts, fractions, annual exceedance and month-count layers, and completeness diagnostics on the same grid as the final raster. |

## Recheck from the exported files

1. For each CSV row, add the six fields `hotspot_2019` through `hotspot_2024`. A value of 1 denotes a strict exceedance of the stored P90 for that year; 0 denotes no exceedance in that cell and year. The sum must equal `hotspot_occurrence_count`; the sum divided by six must equal `hotspot_persistence_fraction` within Float32 rounding.
2. Count the rows for which the sum equals 6, equals 5, or is at least 5. The results are **9**, **22**, and **31**, respectively, out of **528**. The `strict_12of12` flag identifies the **466** cells with 12 valid months in each of the six years. All 9 cells with a sum of 6 remain in this subset.
3. Use the CSV cell centre coordinates (`longitude`, `latitude`), or zero-based pixel column and row from the integer parts of `grid_x` and `grid_y` on the shared grid, to locate each cell in the diagnostic raster. Bands 1 and 2 are `hotspot_occurrence_count` and `hotspot_persistence_fraction`. They match the corresponding bands of the [two-band publication raster](../../data/rasters/ARTICLE4_FINAL_HOTSPOT_PERSISTENCE_NO2_AOI_KRYVYI_RIH_2019_2024_R02.tif). The raster footprint is not the AOI counting mask: the AOI denominator is the 528 CSV rows, not the 698 finite pixels in the exported footprint.

These checks reproduce the persistence counts from the archived annual binary layers. They do not recalculate the annual P90 thresholds from satellite observations.

