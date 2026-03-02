| Parameter String | Required/Optional | Input Type | Default | Value Description |
|------------------|-------------------|------------|---------|-------------------|
| DEM_File | Required | str | `""` | Path to the DEM (digital elevation model) raster. |
| Stream_File | Required | str | `""` | Path to the stream raster. |
| LU_Raster_SameRes | Optional | str | `""` | Land‐use (land‐cover) raster at the same resolution as the DEM. |
| StrmShp_File | Optional | str | `""` | Path to the vector stream shapefile. |
| Flow_Direction_File | Optional | str | `""` | Flow direction raster (used for FLDPLN mode). |
| StrmOrder_Field | Optional | str | `""` | Stream order field name in the stream shapefile. |
| Downstream_Link_Field | Optional | str | `""` | Downstream link field name in the stream shapefile. |
| OutFLD | Required | str | `""` | Output path for the flood map (GeoTIFF). |
| OutDEP | Optional | str | `""` | Output path for the depth raster; empty skips output. |
| OutWSE | Optional | str | `""` | Output path for the water surface elevation raster; empty skips output. |
| OutVEL | Optional | str | `""` | Output path for the velocity raster; empty skips output. |
| FloodImpact_File | Optional | str | `""` | Output path for a flood‐impact summary file. |
| COMID_Flow_File / Comid_Flow_File | Required | str | `""` | CSV/parquet file listing COMID‐specific flows for each event. |
| Print_VDT_Database | Optional | str | `""` | Path to a VDT database file for depth/top‐width lookups. |
| Print_Curve_File | Optional | str | `""` | Path to a curve‐parameter file for depth/top‐width lookups. |
| LU_Manning_n | Optional | str | `""` | Manning’s n table file for land‐use classes. |
| Use_FLDPLN_Model | Optional | bool | `False` | Enable FLDPLN behavior when set to true/yes/1. |
| FLDPLN_fldmn | Optional | float | `0.01` | FLDPLN minimum floodplain parameter. |
| FLDPLN_fldmx | Optional | float | `3.0` | FLDPLN maximum floodplain parameter. |
| FLDPLN_dh | Optional | float | `0.5` | FLDPLN vertical increment parameter. |
| FLDPLN_mxht0 | Optional | float | `0.0` | FLDPLN maximum height offset parameter. |
| FLDPLN_ssflg | Optional | str | `""` | FLDPLN steady‐state flag (string parsed in core). |
| Q_Fraction | Optional | float | `1.0` | Fraction of peak flow to apply (e.g. baseflow multiplier). |
| TopWidthPlausibleLimit | Optional | float | `1000.0` | Maximum plausible top width (map units) to consider in flood spread. |
| TW_MultFact | Optional | float | `3.0` | Multiplier for top‐width when building weight masks. |
| Set_Depth | Optional | float | `-1.1` | Global constant depth to apply (if > 0), otherwise ignored. |
| FloodSpreader_SpecifyDepth | Optional | float | `-1.1` | Alternate key for specifying a global depth (same behavior as Set_Depth). |
| LocalFloodOption | Optional | bool | `False` | Enable “local flood” option around each stream cell. |
| FloodLocalOnly | Optional | bool | `False` | Alternate key for the local flood flag. |
| BathyWaterMask | Optional | str | `""` | Raster mask indicating where bathymetry water cells exist. |
| BATHY_Out_File | Optional | str | `""` | Output path for ARC bathymetry output. |
| FSOutBATHY | Optional | str | `""` | Output path for Curve2Flood topobathymetric results. |
| Flood_WaterLC_and_STRM_Cells | Optional | bool | `False` | If True, always flood cells flagged as water in LC or stream rasters. |
| LAND_WaterValue | Optional | int | `80` | The numeric value in the land‐use raster that represents water. |
| Bathy_Use_Banks | Optional | bool | `False` | If True, incorporate bank elevations when computing bathymetry. |
| Make_Output_GPKG | Optional | bool | `False` | If True, outputs the OutFLD as a polygon geopackage. |




