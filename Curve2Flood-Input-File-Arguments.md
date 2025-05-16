Here is a table explaining what each of the different arguments do when you run Curve2Flood. This isa 

| Parameter String                             | Required/Optional | Input Type | Default   | Value Description                                                                                   |
|----------------------------------------------|-------------------|------------|-----------|-----------------------------------------------------------------------------------------------------|
| `DEM_File`                                   | Required          | `str`      | `""`      | Path to the DEM (digital elevation model) raster.                                                   |
| `Stream_File`                                | Required          | `str`      | `""`      | Path to the stream raster.                                                                          |
| `LU_Raster_SameRes`                          | Optional          | `str`      | `""`      | Land‐use (land‐cover) raster at the same resolution as the DEM.                                      |
| `StrmShp_File`                               | Optional          | `str`      | `""`      | Path to the vector stream shapefile.                                                                |
| `OutFLD`                                     | Required          | `str`      | `""`      | Output path for the flood map (GeoTIFF).                                                            |
| `OutDEP`                                     | Optional          | `str`      | `None`    | Output path for the depth raster; if `None`, depth output is skipped.                               |
| `OutWSE`                                     | Optional          | `str`      | `None`    | Output path for the water surface elevation raster; if `None`, WSE output is skipped.               |
| `FloodImpact_File`                           | Optional          | `str`      | `""`      | Output path for a flood‐impact summary file.                                                        |
| `COMID_Flow_File` / `Comid_Flow_File`        | Required          | `str`      | `""`      | CSV/parquet file listing COMID‐specific flows for each event.                                       |
| `Print_VDT_Database`                         | Optional          | `str`      | `""`      | Path to a VDT database file for depth/top‐width lookups.                                            |
| `Print_Curve_File`                           | Optional          | `str`      | `""`      | Path to a curve‐parameter file for depth/top‐width lookups.                                         |
| `Q_Fraction`                                 | Optional          | `float`    | `1.0`     | Fraction of peak flow to apply (e.g. baseflow multiplier).                                          |
| `TopWidthPlausibleLimit`                     | Optional          | `float`    | `1000.0`  | Maximum plausible top width (map units) to consider in flood spread.                                |
| `TW_MultFact`                                | Optional          | `float`    | `3.0`     | Multiplier for top‐width when building weight masks.                                                |
| `Set_Depth`                                  | Optional          | `float`    | `-1.1`    | Global constant depth to apply (if > 0), otherwise ignored.                                         |
| `FloodSpreader_SpecifyDepth`                 | Optional          | `float`    | `-1.1`    | Alternate key for specifying a global depth (same behavior as `Set_Depth`).                         |
| `LocalFloodOption`                           | Optional          | `bool`     | `False`   | Enable “local flood” option around each stream cell.                                                |
| `FloodLocalOnly`                             | Optional          | `bool`     | `False`   | Alternate key for the local flood flag.                                                             |
| `BathyWaterMask`                             | Optional          | `str`      | `""`      | Raster mask indicating where bathymetry water cells exist.                                          |
| `BATHY_Out_File`                             | Optional          | `str`      | `""`      | Output path for bathymetry file output from the [Automated Rating Curve (ARC)](https://github.com/MikeFHS/automated-rating-curve) tool.                                               |
| `FSOutBATHY`                                 | Optional          | `str`      | `""`      | Output path for Curve2Flood topobathymetric results that combine ARC bathymetry with the DEM data.                                             |
| `Flood_WaterLC_and_STRM_Cells`               | Optional          | `bool`     | `False`   | If `True`, always flood cells flagged as water in LC or stream rasters.                             |
| `LAND_WaterValue`                            | Optional          | `int`      | `80`      | The numeric value in the land‐use raster that represents water.                                     |
| `Bathy_Use_Banks`                            | Optional          | `bool`     | `False`   | If `True`, incorporate bank elevations when computing bathymetry.                                   |

