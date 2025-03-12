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

![image](https://github.com/user-attachments/assets/1897aebe-4884-41d6-8a2e-a8a1580c3371)



## DEM/Topobathymetric Surface

## Land Cover Dataset (Optional)
