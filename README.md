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

**Changed in December 2026:** the maps in `PET` held the squares of the evaporation and now hold the evaporation itself, which changes the flows in every long run (see [Evaporation](#evaporation)). The soil and evaporation maps now also have numbers in [Canada and Mexico](#canada-and-mexico).

## Canada and Mexico

The maps reach into Canada and Mexico because rivers cross the borders, but `wm`, `b`, `ksat`, `im` and the evaporation in `PET` had data for the United States only. Elsewhere nearly all cells were 0 or empty. EF5 counts a 0 in the maps of the soil as 0.01, so the ground there held no water, all rain ran off, and the rivers that flow from there into the US carried far too much of it. Nothing evaporated there either. These cells now hold estimates. All other cells of `wm`, `b`, `ksat` and `im` are as they were. The evaporation has its own section below.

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

- The maps in `sac_params` have one constant number in 68% of the filled cells, 0 in 14% and no data in 17%.
- In the area that `im` covers, `wm` is still 0 in 31,000 cells, `ksat` in 39,000 and `b` in 188,000.
- Some lakes, such as Okanagan Lake, have a flow direction and so got the soil around them.
- The version archived on Zenodo (the badge above) doesn't have these estimates.

## Evaporation

The 12 maps in `PET` hold the potential evaporation in mm a day, one map for each month, the same for every year. That is what would evaporate if there were always enough water. `crest.txt` and `sac.txt` read them this way (`UNIT=mm/d`). The maps had two faults, which are now corrected.

**The numbers were squares.** The maps held the squares of these numbers. Read as mm a day, they gave 4.6 m a year on average in the US, instead of 1.1 m: 5.6 times too much in July and 1.3 times in January. Every number was replaced by its root, rounded to 1/1024 mm a day. In the 12 maps together, 5.7 million US cells have the same number as their eight neighbours, and every one of these numbers is the square of one with two decimals, written with five digits, such as 18.662 for 4.32². By chance it would be 1% of them. The roots are also close to the global maps, which have 1.2 m a year in the US. Older copies of these files, such as the version on Zenodo, hold the squares. If you have taken the root yourself or changed the `UNIT` to make up for it, don't do so with these files.

**Canada and Mexico were 0.** In the cells listed above, nothing evaporated, except in 0.1 million close to the border, which had numbers and keep them (as roots). The other 5.9 million now hold the evaporation of the maps in `FAO_PET` of EF5-Global-Parameters, adjusted to the US maps. The global maps have cells of 5 arc minutes (9 km) and are in cm a month, although their names say mm a day. In the US, they have more evaporation than the US maps: summed over the US, the US maps have 0.87 to 0.96 times as much from March to October, and 0.65 to 0.84 times in the other months. So each month was multiplied by the ratio of the US map to the global one in the region, which is the sum of the one over the sum of the other in the 5 km cells where the US map has data. These cells have the weight from above, but with an L of 100 km, and all of them together count like 32 more cells at no distance. So the cells nearby decide close to the border, and the US as a whole beyond about 220 km. The ratio was worked out every 25 km. It and the global maps were interpolated linearly in between.

**How good the estimates are.** As a test, five parts of the US were taken for unknown, one after the other, and filled in the same way from the rest: the cells north of 46° N, south of 33° N, west of 112° W and east of 80° W, and the tenth of the cells with the least evaporation. The evaporation of a year came out within a factor of 1.03 to 1.07 of the US maps in half of the 5 km cells, and within 1.11 to 1.18 in 90% of them. The global maps as they are come within 1.12 to 1.22 and 1.25 to 1.34. Single months are nearly as good from March to October, when half of the cells came out within a factor of 1.03 to 1.13. In winter they are worse: in January, half of the cells north of 46° N were off by more than a factor of 7. But so little evaporates then that the middle error in January was only 0.1 to 0.2 mm a day in all five parts. Along the border, the filled cells have about 4% less than the cells beside them that had numbers.

**What this changes in long runs.** EF5 was run for four months, from 1 May to 31 August 2022, with hourly radar rain (MRMS), CREST, the kinematic wave, and soils that were 75% full at the start. The flows were compared from 1 June on.

- Rivers in the US carry much more water with the new files. With both read as in `crest.txt`, the flows at 150 places north of 46° N added up to 3.2 times those with the old files, and at 150 places south of 33° N to 2.4 times.
- With the roots in the US but still 0 beyond the borders, the soils within 100 km of the US were 94% full at the end in Canada and 93% in Mexico. With the estimates they were 36% and 30% full, and on the US side 50% and 35%. Without evaporation, the flows at 32 places with over 90% of their area in Canada added up to 2.0 times those with the estimates, and at 16 such places for Mexico to 3.5 times.
- `PET` was also taken for unknown in the US north of 46° N and south of 33° N. With 0 there, the flows at the 150 places in each of these areas added up to 2.2 times those with the US maps, with the global maps as they are to 0.93 and 0.95 times, and with the estimates to 0.98 and 1.02 times. Off by more than 10% were all 300 places with 0, 47 with the global maps, and 21 with the estimates.

The radars hardly see beyond 52° N and south of 28° N, so there was too little rain there in these runs. Except in the first comparison, each month had its own map (see below).

**What to know**

- EF5 reads the map of the next month, and it counts the months from the start of the run. A run that begins on 1 June uses July's map in June, and one that begins on 15 June uses it until 15 July. For a run that begins on the first of a month, you can give each month its own map: copy the files to a new folder under the name of the month after (`PET_06_usa.tif` as `PET_07_usa.tif`, and `PET_12_usa.tif` as `PET_01_usa.tif`), and set `LOC` to that folder. Don't rename them in place, because each would overwrite the next. In the runs above, this changed the flows by 1% in the north and 4% in the south.
- Nothing has been compared with river gauges or with measured evaporation. Parameters that were calibrated with the squares may make up for some of the error, so runs with the new maps may need a new calibration.
- In the area that `im` covers, `PET` is still 0 in 6,000 cells in all months, and in another 132,000 in one or more months from November to February.
