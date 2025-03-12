Here we detail how Curve2Flood creates a topobathymetric surface. 

The operating premise is that we have a raster of bathymetry data that we can add to a digital elevation model (DEM).

The bathymetry raster should have values that are expressed in the same units above a datum (e.g. North American Vertical Datum of 1988 (NAVD 88)) as the DEM we're using.

Curve2Flood needs the bathymetry raster, DEM, and a boundary to perform the smoothing process. The boundary Curve2Flood uses is determined externally or internally based upon the commands that are applied to it. 

# Curve2Flood Boundary for Bathymetry

There are several options available within Curve2Flood that we can use to create our bathymetry boundary. 

## Prespecified Water Mask
Adding the command `BathyWaterMask` to your Curve2Flood input file and specifying a path to a pre-existing raster file, will allow Curve2Flood to use this as the boundary it will use to smooth bathymetry. This file should be a binary raster with raster value 1 indicating a location where bathymetry is applicable and values less than or equal to 0 indicating a location where bathymetry isn't applicable. 

One way to create this binary water mask is to take a land cover dataset and convert it to the binary water mask by selecting all water values in the land cover dataset. 

Here is an example water mask that can be used by Curve2Flood.

![image](https://github.com/user-attachments/assets/be099f99-abd8-4316-80a0-26d242694d27)

## Discharge Based Mask
Curve2Flood can internally create a boundary for our bathymetry smoothing by simulating inundation using a specified discharge dataset. This is done in the same way that Curve2Flood creates a flood inundation map by working with the [Automated Rating Curve (ARC) tool](https://github.com/MikeFHS/automated-rating-curve). To do this, the user must specify a 'COMID_Flow_File' and a 'Print_VDT_Database' (a.k.a., [the ARC VDT Database](https://github.com/MikeFHS/automated-rating-curve/wiki/Running-ARC-and-Looking-at-ARC-Outputs)) or 'Print_Curve_File' (a.k.a, [the ARC VDT Curvefile](https://github.com/MikeFHS/automated-rating-curve/wiki/Running-ARC-and-Looking-at-ARC-Outputs)) that was generated using the DEM we are now utilizing with Curve2Flood. Optionally, we can also add a 'LU_Raster_SameRes' argument that take our ARC land cover raster and add land cover classified as water to the flood mask we are creating in Curve2Flood. The 'COMID_Flow_File' contains COMID/streamflow pairs that will be used to simulate the resulting flood inundation. 

## Specified Depth Mask
Curve2Flood can internally create a boundary for our bathymetry smoothing by simulating inundation using a specified depth. To do this, the user must specify a 'Stream_File' and 'Set_Depth'. 'Stream_File' is a path to a rasterized stream network on which we are basing our bathymetry and topobathymetry. The values in the stream file correspond to the IDs for each stream reach.  'Set_Depth' is a float value that of the depth of water at the stream cell that we will use to simulate inundation extent. Optionally, we can change the 'TopWidthPlausibleLimit', as this is the top-width we will use to estimate inundation extent. Optionally, we can also add a 'LU_Raster_SameRes' argument that take our ARC land cover raster and add land cover classified as water to the flood mask we are creating in Curve2Flood. The 'COMID_Flow_File' contains COMID/streamflow pairs that will be used to simulate the resulting flood inundation. 

# How Bathymetry is Smoothed into the DEM
Once the boundary has been created, Curve2Flood can now smooth the bathymetry into the DEM. This is done using a inverse distance weighting approach that works to fill in the gaps of bathymetry data that are within our boundary. The result is a DEM that contains a smoothed topobathymetric profile. Follum et al. (2023) describes in detail the process that Curve2Flood takes when creating a topobathymetric profile. 

# References
Follum, M. L., Scott, J. D., Lewis, J. W., Gutenson, J. L., Tavakoly, A. A., & Wahl, M. D. (2023). Towards a continental-scale riverine bathymetry dataset using readily-available data and simple hydraulic models. Journal of Hydrology, 623, 129769. https://doi.org/10.1016/j.jhydrol.2023.129769


