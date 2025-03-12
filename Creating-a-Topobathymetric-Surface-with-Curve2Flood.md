Here we detail how Curve2Flood creates a topobathymetric surface. 

The operating premise is that we have a raster of bathymetry data that we can add to a digital elevation model (DEM).

The bathymetry raster should have values that are expressed in the same units above a datum (e.g. North American Vertical Datum of 1988 (NAVD 88)) as the DEM we're using.

Curve2Flood needs the bathymetry raster, DEM, and a boundary to perform the smoothing process. The boundary Curve2Flood uses is determined internally based upon the commands that are applied to it. 

# Curve2Flood Boundary for Bathymetry

There are several options available within Curve2Flood that we can use to create our bathymetry boundary. 

## Land Cover Mask

## Discharge Based Mask

## Specified Depth Mask


