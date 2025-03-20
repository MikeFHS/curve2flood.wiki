This webpage documents several test cases where the [Automated Rating Curve (ARC) software](https://github.com/MikeFHS/automated-rating-curve) was used to estimate hydraulic parameters that were passed to the Curve2Flood software to map flood inundation. We refer to these simulations as ARC-Curve2Flood simulations. The resulting flood inundation maps were compared to flood inundation maps created by local hydraulic models developed specifically for the test locations by the U. S. Geological Survey (USGS). A low, median, and high flow event were simulated for each test case.

# Test Cases
1. [White River at Spencer, Indiana (USGS Gage No. 03357000)](https://fim.wim.usgs.gov/fim/?site_no=03357000)
2. [Muskingum River at McConnelsville, Ohio (USGS Gage No. 03150000)](https://fim.wim.usgs.gov/fim/?site_no=03150000)
3. [Susquehanna River at Harrisburg, Pennsylvania (USGS Gage No. 01570500)](https://fim.wim.usgs.gov/fim/?site_no=01570500)
4. [Saluda River near Greenville, South Carolina (USGS Gage No. 02162500)](https://fim.wim.usgs.gov/fim/?site_no=02162500)
5. [Medina River at Bandera, Texas (USGS Gage No. 08178880)](https://fim.wim.usgs.gov/fim/?site_no=08178880)

# Methods
For this test, we used [ARC version 0.2.0](https://github.com/MikeFHS/automated-rating-curve/releases/tag/v0.2.0) and [Curve2Flood version 0.1.4](https://github.com/MikeFHS/curve2flood/releases/tag/v0.1.4).

Similar to Follum et al. (2020), we used the F-Statistic statistic (Bates and De Roo, 2000) and error bias (Wing et al., 2017) to compare the USGS FIM to the ARC-Curve2Flood FIM. 

$$F-Statistic = 100(A_A/(A_O + A_S − A_A))$$
$$Error Bias = A_V/A_U$$

Where $$A_O$$ is the area of flooding from the USGS flood maps, $$A_S$$ is the area of flooding from the ARC-Curve2Flood simulation, $$A_A$$ is the area where both ARC-Curve2Flood and the USGS flood map show flooding, $$A_V$$ is the area where only the ARC-Curve2Flood shows flooding, and $$A_U$$ is the area where only the USGS flood map shows flooding.  

A low, median, and high-flow were selected to be modeled and compared at each USGS gage location, using the gage's rating curve. The values used are in the table below. A baseflow was determined by taking the average annual flow from each USGS gage location.

We used [the European Space Agency (ESA) WorldCover 2021](https://worldcover2021.esa.int/) for land cover that was used to estimate composite Manning's n values for ARC. We also added land cover classified as water to the resulting flood inundation maps from Curve2Flood. Here are the roughness coefficients we used for each land cover type in the ESA WorldCover 2021 data.

| Land Cover Type | Manning's n value
| -------- | -------- | 
| White River at Spencer, Indiana (USGS Gage No. 03357000) | 83.9 | 
| Muskingum River at McConnelsville, Ohio (USGS Gage No. 03150000) | 207.647 |
| Susquehanna River at Harrisburg, Pennsylvania (USGS Gage No. 01570500) | 987.375 |
| Saluda River near Greenville, South Carolina (USGS Gage No. 02162500) | 28 | 
| Medina River at Bandera, Texas (USGS Gage No. 08178880) | 3.725 |

The high-flow was used to construct the ARC velocity, depth, and top-width database. In conjunction with [ARC's water surface elevation based bathymetry technique](https://github.com/MikeFHS/automated-rating-curve/wiki/Estimating-Bathymetry-in-ARC), the baseflow was used to estimate bathymetry. 

| Location | Baseflow (cubic meters per second) | Low Streamflow (cubic meters per second) | Median Streamflow (cubic meters per second) | High Streamflow (cubic meters per second) 
| -------- | -------- | -------- | -------- | -------- |
| White River at Spencer, Indiana (USGS Gage No. 03357000) | 83.9 | 164.0 | 577.7 | 2027.5 |
| Muskingum River at McConnelsville, Ohio (USGS Gage No. 03150000) | 207.647 | 828.268 | 1764.137 | 3171.482 |
| Susquehanna River at Harrisburg, Pennsylvania (USGS Gage No. 01570500) | 987.375 | 4516.502 | 15306.264 | 36103.920 |
| Saluda River near Greenville, South Carolina (USGS Gage No. 02162500) | 28 | 79.6 | 222.9 | 373.8 |
| Medina River at Bandera, Texas (USGS Gage No. 08178880) | 3.725 | 67.075 | 1073.182 | 4203.812 |

# Results
## F-Statistic
- F-Statistic values for the ARC-Curve2Flood simulations are of a similar magnitude to those found in Follum et al. (2020) for AutoRoute-FloodSpreader simulations but we observed a general trend of improvement.
- F-Statistic values for ARC-Curve2Flood ranged from 40.93-94.34. Ranges for AutoRoute-FloodSpreader in Follum et al. (2020) ranged from 39.3-93.5.
- Saluda River near Greenville, South Carolina (USGS Gage No. 02162500)
  - F-Statistics for both ARC-Curve2Flood were slightly higher than those reported in Follum et al. (2020) for AutoRoute-FloodSpreader for the same location using AutoRoute-FloodSpreader.
- White River at Spencer, Indiana (USGS Gage No. 03357000)
  - Except for the median flow scenario in the ARC-Curve2Flood results, F-Statistics for were slightly higher that those reported in Follum et al.(2020) for the same location using AutoRoute-FloodSpreader.

![image](https://github.com/user-attachments/assets/7c74c2e4-f779-46ec-b8b0-e674739164b7)

## Error Bias
Error bias magnitude for ARC-Curve2Flood ranged from 0.19-3402080.84. Ranges for AutoRoute-FloodSpreader in Follum et al. (2020) ranged from 0.09-10.97. This indicates a general tendency for the ARC-Curve2Flood results to have a higher over-prediction bias that those reported in Follum et al. (2020). However, the higher over-prediction bias is generally concentrated on the Muskingum River at Mcconnelsville, Ohio (USGS Gage No. 03150000) and Susquehanna River at Harrisburg, Pennsylvania (USGS Gage No. 01570500) test cases.

![image](https://github.com/user-attachments/assets/a11283c4-cb3a-4f09-a825-d9e9c752864c)


# References
Bates, P. D., & de Roo, A. P. J. (2000). A simple raster-based model for flood inundation simulation. Journal of Hydrology, 236, 54–77. https://doi.org/10.1016/S0022-1694(00)00278-X

Follum, M. L., Vera, R., Tavakoly, A. A., & Gutenson, J. L. (2020). Improved accuracy and efficiency of flood inundation mapping of low- , medium- , and high-flow events using the AutoRoute model. Natural Hazards and Earth System Sciences, 20(2), 625–641. https://doi.org/10.5194/nhess-20-625-2020

Wing, O. E. J., Bates, P. D., Sampson, C. C., Smith, A. M., Johnson, K. A., & Erickson, T. A. (2017). Validation of a 30 m resolution flood hazard model of the conterminous United States. Water Resources Research, 53(9), 7968–7986. https://doi.org/10.1002/2017WR020917


