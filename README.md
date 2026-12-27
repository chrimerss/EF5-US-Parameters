[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.4009759.svg)](https://doi.org/10.5281/zenodo.4009759)

# EF5-US-Parameters

This dataset consists of the Ensemble Framework For Flash Flood Forecasting (EF5; https://github.com/HyDROSLab/EF5) model parameters developed for the first version of the implementation running within the Flooded Locations And Simulated Hydrographs (FLASH) system, which was transitioned to flash flood warning operations in the United States' National Oceanic and Atmospheric Administration (NOAA) National Weather Service (NWS) in November of 2016.

Analysis of simulations based on these parameters were also featured in EF5's publication:

**Flamig, Z.L., Vergara, H. and Gourley, J.J., 2020. The Ensemble Framework For Flash Flood Forecasting (EF5) v1. 2: Description and Case Study. Geoscientific Model Development Discussions, pp.1-26.**


**Chen, M., Li, Z., Vergara, H. J., Gourley, J. J., Xue, M., Hong, Y., Hu, X., Mayol Novoa, H., Martin, E. R., McPherson, R. A., Gao, S., Vitaliano Perez, A., & Yanqui Morales, I. (2023). Conus-wide model calibration and validation for CRESTv3.0 – An improved Coupled Routing and Excess STorage distributed hydrological model. Journal of Hydrology, 626, 130333. https://doi.org/10.1016/j.jhydrol.2023.130333**

Parameters included correspond to the following models:

- Coupled Routing and Excess STorage (CREST)
- Sacramento Soil Moisture Accounting (SAC-SMA)
- Kinematic Wave (KW)
- Linear Reservoirs (LR)

Digital Elevation Model (DEM) data and its derivatives (Flow direction and accumulation), and potential evapotranspiration (PET) monthly estimates are also included.

EF5 configuration files for CREST+KW+LR and SAC-SMA+KW+LR are also included.

## Canada and Mexico

The maps reach into Canada and Mexico because rivers cross the borders, but `wm`, `b`, `ksat` and `im` had data for the United States only. Elsewhere nearly all cells were 0 or empty. EF5 counts a 0 as 0.01, so the ground there held no water, all rain ran off, and the rivers that flow from there into the US carried far too much of it. These cells now hold estimates. All other cells are as they were.

**Which cells were filled.** Those that have a flow direction, lie outside the area that `im` covers (the US and a narrow strip beyond its borders), and were 0 or empty: 6.0 million, of them 4.7 million in Canada and 1.3 million in Mexico. The sea and most large lakes have no flow direction and are as they were.

**With which numbers.** The soil type and the impervious area come from the 5 km maps of [EF5-Global-Parameters](https://github.com/HyDROSLab/EF5-Global-Parameters) (commit 0536b45, https://doi.org/10.5281/zenodo.4694759; Clark et al., 2017, Bulletin of the American Meteorological Society, 98(8), 1697-1715). In the 3% of the cells without a soil type there, the nearest type counts.

| File | Number in the filled cells |
|-|-|
| `crest_params/im_usa.tif` | The impervious area of the global map, in % |
| `crest_params/b_usa.tif` | The `b` of the global map, which depends on the soil type only |
| `crest_params/wm_usa.tif`, `crest_params/ksat_usa.tif` and its copy `kw_params/ksat_usa.tif` | An average of the US map over the cells with the same soil type |

For these averages, the US maps were first reduced to 5 km: a 5 km cell has the median of its 25 cells, if at least 13 of them have data (more than 0) in `wm`, `b` and `ksat`. The average is the geometric mean over all US cells of the same soil type, with the weight exp(-d²/(2L²)), where d is the distance and L is 200 km. The median of that type in the US counts like 32 more cells at no distance. So the neighbours decide near the border, and the median beyond about 450 km. Silty clay (300 filled cells) has too few cells in the US and takes all types together.

The global maps' own `wm` and `ksat` don't fit here: that `wm` is the effective porosity times 200 mm everywhere, and that `ksat` is in cm/h, although it is labelled mm/h.

**How good they are.** They are smooth estimates, not measurements. As a test, four parts of the US were taken for unknown, one after the other, and filled in the same way from the rest. Half of the 5 km cells came out within a factor of 1.2 to 1.5 of the US map for `wm`, 1.4 to 1.9 for `ksat`, and 1.0 to 1.2 for `b`. Off by more than a factor of 2 were 5 to 27% of the cells for `wm` and 23 to 48% for `ksat`. The same number in all cells, the median of the rest of the US, did nearly as well.

EF5 was also run with CREST and the kinematic wave over the storm of 18 June 2024, with the US north of 46° N and south of 33° N taken for unknown. With 0 in the cells there, the flows in the rivers of these two areas added up to 2.7 and 1.8 times those of the run with the US maps, and with filled cells to 1.04 times in both. So in this storm the estimates end the false floods. One number did that just as well, so the tests don't show that the pattern is right. Nothing has been compared with river gauges.

**What is not covered**

- The maps in `PET` are 0 in 98% of the filled cells. Nothing evaporates there, so in runs of months the soils fill up, and more rain runs off than should. With full soils there, the storm above brought 177 m³/s down the Okanogan River, against 1 m³/s with soils 75% full and 311 m³/s with the old maps.
- The maps in `sac_params` have one constant number in 68% of the filled cells, 0 in 14% and no data in 17%.
- In the area that `im` covers, `wm` is still 0 in 31,000 cells, `ksat` in 39,000 and `b` in 188,000.
- Some lakes, such as Okanagan Lake, have a flow direction and so got the soil around them.
- The version archived on Zenodo (the badge above) doesn't have these estimates.
