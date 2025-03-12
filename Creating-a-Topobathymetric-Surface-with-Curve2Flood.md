Here we detail how Curve2Flood creates a topobathymetric surface. 

The operating premise is that we have a raster of bathymetry data that we can add to a digital elevation model (DEM).

The bathymetry raster should have values that are expressed in the same units above a datum (e.g. North American Vertical Datum of 1988 (NAVD 88)) as the DEM we're using.

Curve2Flood needs the bathymetry raster, DEM, and a boundary to perform the smoothing process. The boundary Curve2Flood uses is determined externally or internally based upon the commands that are applied to it. 

# Curve2Flood Boundary for Bathymetry

There are several options available within Curve2Flood that we can use to create our bathymetry boundary. 

## Prespecified Water Mask
Adding the command `BathyWaterMask` to your Curve2Flood input file and specifying a path to a pre-existing raster file, will allow Curve2Flood to use this as the boundary it will use to smooth bathymetry. This file should be a binary raster with raster value 1 indicating a location where bathymetry is applicable and 0 indicating a location where bathymetry isn't applicable. 

One way to create this binary water mask is to take a land cover dataset and convert it to the binary water mask by selecting all water values in the land cover dataset. 

## Discharge Based Mask
Curve2Flood can internally create a boundary for our bathymetry by simulating inundation using a specified discharge dataset. This is done in the same way that Curve2Flood creates a flood inundation map. To do this, the user must specify a 'COMID_Flow_File'


## Specified Depth Mask


