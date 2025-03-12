Here we detail how Curve2Flood estimates a flood inundation map. 

First, let's talk inputs.

# Curve2Flood Flood Inundation Map Inputs

## VDT Database or VDT Curvefile
Curve2Flood currently accepts using the [Automated Rating Curve (ARC) tools](https://github.com/MikeFHS/automated-rating-curve) [VDT database](https://github.com/MikeFHS/automated-rating-curve/wiki/Running-ARC-and-Looking-at-ARC-Outputs) or the [VDT Curvefile](https://github.com/MikeFHS/automated-rating-curve/wiki/Running-ARC-and-Looking-at-ARC-Outputs). 

These files contain pre-computed hydraulic outputs that provide Curve2Flood a means to convert streamflow or discharge into water depth and top-width. 

These inputs are supplied to Curve2Flood by providing the 'Print_VDT_Database' and 'Print_Curve_File' arguments in your Curve2Flood input file. These arguments are the path to the VDT Database and Curvefile. 

## Streamflow

Curve2Flood requires the 'COMID_Flow_File' argument in its input file to simulate a flood inundation map. This points to a comma-separated value (CSV) file containing the streamflow for the stream reaches in your VDT Database and Curvefile. 

Curve2Flood requires at least one streamflow column in this file but can accept multiple streamflows. Curve2Flood will build a probabilistic flood inundation map based upon the number of streamflows provided and the number of times each cell in the output flood inundation map is flooded. 

Here is what an example 'COMID_Flow_File' looks like:

![image](https://github.com/user-attachments/assets/93c1fde0-8d80-4279-a1d9-be30fff9adb8)

## DEM/Topobathymetric Surface
Here we can provide Curve2Flood either the original DEM we used when running ARC or the DEM that has been processed by [Curve2Flood](https://github.com/MikeFHS/curve2flood/wiki/Creating-a-Topobathymetric-Surface-with-Curve2Flood).

The argument 'DEM_File' is required in the Curve2Flood input file and points Curve2Flood to the path where the DEM file is stored. 

This is terrain that Curve2Flood will use to perform its flood inundation mapping. 

## Land Cover Dataset (Optional)
We can optionally provide Curve2Flood a path to a land use raster that has the same grid as our input DEM file. 

The argument 'LU_Raster_SameRes' points Curve2Flood to this *.tif file input. 

Curve2Flood will add all land use raster cells classified as water to our output flood inundation map.

The argument 'LAND_WaterValue' will provide Curve2Flood the pixel value in the 'LU_Raster_SameRes' raster that corresponds to water.




