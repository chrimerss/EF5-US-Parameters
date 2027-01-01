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

**Changed in December 2026:** the maps in `PET` held the squares of the evaporation and now hold the evaporation itself, which changes the flows in every long run (see [Evaporation](#evaporation)). The soil and evaporation maps now also have numbers in [Canada and Mexico](#canada-and-mexico). In `crest.txt`, `b` went from 1.0 to 0.05 and `ke` from 1.0 to 1.5, because CREST gave far too much water once the evaporation was right (see [CREST's factors](#crests-factors)). `crest_regional.txt` is new. It reads ten maps of its own, which fit rivers that they hadn't seen better than one set of factors for the whole country (see [The regional maps](#the-regional-maps)).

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

EF5 was also run with CREST and the kinematic wave over the storm of 18 June 2024, with the US north of 46° N and south of 33° N taken for unknown. With 0 in the cells there, the flows in the rivers of these two areas added up to 2.7 and 1.8 times those of the run with the US maps, and with filled cells to 1.04 times in both. So in this storm the estimates end the false floods. One number did that just as well, so the tests don't show that the pattern is right. The estimates haven't been compared with river gauges.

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

**What this changes in long runs.** EF5 was run for four months, from 1 May to 31 August 2022, with hourly radar rain (MRMS), CREST with the factors of that time (`b=1.0` and `ke=1.0`), the kinematic wave, and soils that were 75% full at the start. The flows were compared from 1 June on.

- Rivers in the US carry much more water with the new files. With both read as in `crest.txt`, the flows at 150 places north of 46° N added up to 3.2 times those with the old files, and at 150 places south of 33° N to 2.4 times.
- With the roots in the US but still 0 beyond the borders, the soils within 100 km of the US were 94% full at the end in Canada and 93% in Mexico. With the estimates they were 36% and 30% full, and on the US side 50% and 35%. Without evaporation, the flows at 32 places with over 90% of their area in Canada added up to 2.0 times those with the estimates, and at 16 such places for Mexico to 3.5 times.
- `PET` was also taken for unknown in the US north of 46° N and south of 33° N. With 0 there, the flows at the 150 places in each of these areas added up to 2.2 times those with the US maps, with the global maps as they are to 0.93 and 0.95 times, and with the estimates to 0.98 and 1.02 times. Off by more than 10% were all 300 places with 0, 47 with the global maps, and 21 with the estimates.

The radars hardly see beyond 52° N and south of 28° N, so there was too little rain there in these runs. Except in the first comparison, each month had its own map (see below).

**What to know**

- EF5 reads the map of the next month, and it counts the months from the start of the run. A run that begins on 1 June uses July's map in June, and one that begins on 15 June uses it until 15 July. For a run that begins on the first of a month, you can give each month its own map: copy the files to a new folder under the name of the month after (`PET_06_usa.tif` as `PET_07_usa.tif`, and `PET_12_usa.tif` as `PET_01_usa.tif`), and set `LOC` to that folder. Don't rename them in place, because each would overwrite the next. In the runs above, this changed the flows by 1% in the north and 4% in the south. With the factors that `crest.txt` has now, the month matters more. Over five years, the maps as they are give the rivers 13% less water from January to April than each month's own map would, 9% less in May and June, 8% more from July to September, and 22% more from October to December. The water of the whole year changes by less than 1% (medians over the 666 gauges [below](#crests-factors)).
- The maps haven't been compared with measured evaporation. With the factors of that time, CREST fitted the river gauges worse with these maps than with the squares, because it has errors of its own that the squares had made up for (see [CREST's factors](#crests-factors)). Parameters that you calibrated with the squares need a new calibration.
- In the area that `im` covers, `PET` is still 0 in 6,000 cells in all months, and in another 132,000 in one or more months from November to February.

## CREST's factors

`crest.txt` multiplies each map with one number for the whole country. In December 2026, two of these numbers changed: `b` from 1.0 to 0.05, and `ke`, which has no map, from 1.0 to 1.5. All others, and `sac.txt`, are as they were. So `crest.txt` is no longer the setup of the EF5 paper, which had 1.0 for both. To repeat its runs, use the version on Zenodo with the evaporation maps in it.

**Why.** With the corrected evaporation and the old factors, CREST gave the rivers far too much water. The squares in the old evaporation maps had hidden this, because they let too much evaporate. There are two main causes:

- **`b` was far too large.** It is the exponent of CREST's infiltration curve. The larger it is, the more of a rain runs off while the soil still has room. [CREST's manual](https://xinyi-shen.uconn.edu/wp-content/uploads/sites/2836/2019/11/CREST-User-Manual-v2.1.3.pdf) (version 2.1, table 3-7) gives 0.25 as its usual value and 0.05 to 1.5 as its range. The map `b_usa.tif` has a median of 5.25 in the US, and nearly all of its cells are above 1.5. The EF5 paper (table 2) took its numbers from Cosby et al. (1984, Water Resources Research, 20(6), 682-690). They are the exponent of another curve, which tells how strongly a soil holds its water as it dries. With 0.05, the median becomes 0.26.
- **CREST lets too little evaporate from a soil that isn't full.** Rain evaporates first, up to the potential evaporation. The soil then gives off what is left of that times its fullness, so without rain, a soil that is 30% full gives off 30% of the potential evaporation. `ke` multiplies the potential evaporation, and 1.5 makes up for a part of this. The price: while it rains, and from a soil that is more than two thirds full, more can then evaporate than the potential evaporation in the maps. The manual gives 0.95 as the usual value of `ke` and 0.1 to 1.5 as its range.

**How the new factors fit river gauges.** CREST and the kinematic wave ran over the water years 2022 to 2026 (October 2021 to September 2026) with radar rain (MRMS) in steps of 10 minutes. The program was a faster version of EF5. In a test over ten weeks, it had the same flows (to within 0.02 m³/s) as https://github.com/chrimerss/EF5 in its version of October 2026 at 667 of 669 gauges; the other two have at most 10 cells upstream. Older versions and https://github.com/HyDROSLab/EF5 compute the flow in the rivers differently, so the table may not hold for them. HyDROSLab's EF5 was tested separately (see below). The older versions weren't tested. Each year was a run of its own, which began in July of the year before with the soils and rivers of a longer run with the corrected maps and the old factors. The evaporation maps were read as they are, so each month had the map of the next one (see [Evaporation](#evaporation)).

The hourly flows were compared with those of 666 USGS gauges that aren't marked as regulated. Half of them are on rivers that drain less than 400 km², and only one drains more than 10,000 km², so the table says nothing about large rivers. The numbers are medians over the gauges, but the flood days are counted at all gauges together. Water and the highest hour are the run's number over the gauge's, so 1 is right. A flood day has an hour above the flow that the gauge exceeds in 0.5% of all hours, and it counts as found if the other has one within a day.

| | Old maps (squares), `b=1.0`, `ke=1.0` | `b=1.0`, `ke=1.0` | `b=0.05`, `ke=1.0` | **`b=0.05`, `ke=1.5`** | `b=0.05`, `ke=2.0` |
|-|-|-|-|-|-|
| Water, whole year | 0.96 | 1.47 | 1.12 | **0.84** | 0.68 |
| Water, January to April | 0.69 | 0.99 | 0.77 | **0.59** | 0.49 |
| Water, May and June | 0.67 | 1.50 | 1.00 | **0.73** | 0.58 |
| Water, July to September | 1.88 | 3.38 | 2.26 | **1.66** | 1.34 |
| Water, October to December | 1.64 | 1.93 | 1.67 | **1.33** | 1.16 |
| Highest hour in the five years | 1.22 | 1.90 | 1.77 | **1.37** | 1.08 |
| Correlation of the hourly flows | 0.47 | 0.45 | 0.48 | **0.51** | 0.52 |
| Kling-Gupta efficiency of the hourly flows (1 is perfect) | 0.14 | -0.29 | -0.06 | **0.15** | 0.13 |
| Flood days of the gauges that the run also had | 58% | 73% | 67% | **57%** | 49% |
| Flood days of the run that the gauges didn't have | 83% | 86% | 82% | **81%** | 80% |

With the corrected maps, the new factors have a better Kling-Gupta efficiency than the old ones at 71% of the gauges, and a better correlation at 77%. Against the old files, they have the better correlation at 81%, but the better efficiency at only 53%. They are nearer to the gauge's water from July to September at 69%, but over the whole year at only 38%: in the old files, too little water in spring and too much in summer and autumn cancelled out. The highest hour, too, is nearer to the gauge's with the old files at 59%.

If you give each month its own evaporation map, as described under [Evaporation](#evaporation), the new factors have a better Kling-Gupta efficiency than in the table at 73% of the gauges. The water of the four seasons is then 0.70, 0.81, 1.52 and 1.05 times the gauge's, the correlation 0.54, and the efficiency 0.16.

**HyDROSLab's EF5.** The newest version on its master branch (commit d71621b, August 2019) ran over the same five years at 442 of these gauges, those with at most 1,000 cells upstream (up to 1,000 km²). The old maps were read as they are, and the corrected ones so that each month had its own. The new factors help there too:

| | Old maps (squares), `b=1.0`, `ke=1.0` | `b=1.0`, `ke=1.0` | **`b=0.05`, `ke=1.5`** |
|-|-|-|-|
| Water, whole year | 1.27 | 1.92 | **1.18** |
| Water, July to September | 2.42 | 4.06 | **2.01** |
| Highest hour in the five years | 1.36 | 2.02 | **1.51** |
| Correlation of the hourly flows | 0.54 | 0.53 | **0.60** |
| Kling-Gupta efficiency of the hourly flows | -0.05 | -0.62 | **0.01** |
| Flood days of the gauges that the run also had | 66% | 81% | **69%** |
| Flood days of the run that the gauges didn't have | 79% | 84% | **75%** |

With the corrected maps, the new factors have a better efficiency than the old ones at 82% of these gauges. Against the old files, it is better at 64%, but the highest hour is nearer to the gauge's with the old files at 61%. The rivers still get too much water, above all in summer. With the same maps and factors, HyDROSLab's EF5 gives them 1.4 times as much as the program used for the first table (1.3 to 1.5 times at half of the gauges). With the new factors, that program has 0.83 times the gauge's water at these 442 gauges and an efficiency of 0.22. No other factors were tried for this table.

**Where they fit.** One number for the whole country doesn't fit everywhere. This is the water of the five years, run over gauge, as the median of each of the USGS's water resources regions (region 9 is left out, because it has only three gauges):

| Region | Gauges | Old maps, old factors | Corrected maps, old factors | **Corrected maps, new factors** |
|-|-|-|-|-|
| East (1 to 8) | 320 | 0.94 | 1.42 | **0.83** |
| Missouri (10) | 43 | 1.05 | 1.90 | **0.97** |
| Arkansas, White and Red (11) | 53 | 1.20 | 2.14 | **1.06** |
| Texas (12) | 53 | 2.67 | 5.88 | **2.54** |
| Rio Grande (13) | 12 | 6.52 | 10.34 | **5.29** |
| Lower Colorado (15) | 37 | 4.50 | 8.50 | **4.02** |
| Upper Colorado (14) | 18 | 0.10 | 0.15 | **0.07** |
| Great Basin (16) | 22 | 0.43 | 0.60 | **0.32** |
| Pacific Northwest (17) | 55 | 0.49 | 0.54 | **0.47** |
| California (18) | 50 | 0.66 | 0.83 | **0.61** |

In the last four regions, the rivers already got too little water, and the new factors make it worse. The radar rain is far too low there: at 63 of the 145 gauges, the river carried more water in the five years than fell in its basin in these runs, against 1 of 320 in the East. No factor can make up for that. These runs also had no snow model, so the timing is off where much snow falls. Single gauges can be far from these medians: with the new factors, the water is within a factor of 1.5 of the gauge's at 68% of the gauges in the East and at 29% elsewhere (77% and 31% with the old files).

**What to know**

- The new factors were chosen by hand from the manual's ranges and a few runs. They aren't the result of a calibration. The maps of `crest_regional.txt` were fitted to river gauges (see [The regional maps](#the-regional-maps)). 0.05 brings the median of `b` close to the manual's usual 0.25, and 1.5 is the manual's highest `ke`. With 2.0, the rivers would have even less water in the first half of the year, and fewer floods would be found. The summer of 2022 suggested the new factors, but the comparison comes out the same without that water year.
- With `under=0.0001`, half of the cells away from the rivers keep their slow water for four years or more. In runs that begin with little of it, the flows grow from year to year. The table's runs do this too: the water was 0.66 times the gauge's in 2022, 0.89 times in 2025, and 1.18 times in 2026, a dry year. And each of them began with the slow water of the run with the old factors, which has more of it. In one long run with the new factors, the rivers have less water than in the table: the runs that had gone on for a year had 6 to 8% less water in September than those that had just begun (medians).
- These runs had steps of 10 minutes, but `crest.txt` has steps of 5. In a test at 20 small rivers over a year (with `ke=1.2`), steps of 5 minutes made the highest hour 1 to 5% higher, and changed the year's water and the low flows by less than 1%.
- Use these factors only with the corrected evaporation maps. With the squares, the rivers would get too little water: with the old factors, the program of the first table already gave them 0.96 times the gauge's, and both new factors lower that. HyDROSLab's EF5 wasn't run with the squares and the new factors.

## The regional maps

`crest_regional.txt` is `crest.txt` with ten maps of its own, in `crest_regional_params`. They give each cell its own numbers for CREST and for the waves on the slopes and in the rivers, where `crest.txt` multiplies the public maps with the same factors in the whole country. The maps hold the final numbers, so all ten factors in the file are 1. Four other things differ from `crest.txt`: each month gets its own evaporation map (`FREQ=1d`), the states have a folder of their own, the gauges outside the maps are left out, and no output grids are asked for. The steps are 5 minutes, as in `crest.txt`.

**How they were made.** A small neural network learned how the factors depend on the soil, the land cover, the climate, the terrain, the groundwater and the radar's rain. Four of its inputs are fixed numbers for each place from Stage IV, NOAA's rain analysis with rain gauges: the yearly rain, the radar's share of it, and that share in the warm and in the cold season. The factors themselves were fitted on the radar's rain alone. The network was trained at 999 USGS gauges with their hourly flows of the water years 2022 to 2024. These gauges aren't marked as regulated, get less than 15% of their precipitation as snow, and drain 9 to 3,100 km². Cells with similar land within about 75 km of a training gauge were also shifted part of the way toward the factors that suit this gauge best. Where a cell has a soil, climate or terrain that none of the training basins has, the maps mostly hold one set of factors for the whole country, the best one for the same gauges. That is so in about a third of the cells (between 25° and 49° N), above all in the mountains and deserts of the West. In rivers that drain more than 20,000 km², `alpha` and `beta` are 1.0, as in `crest.txt`.

**How they fit.** 175 other gauges were set aside for a test at the end, together with all gauges up- and downstream of them. They aren't marked as regulated either, get as little snow, and drain 13 to 9,400 km². The water years 2025 and 2026 were kept out as well, at every gauge. Neither these gauges nor these years were used to make the maps, and the maps weren't changed after the first look at them. Half of the 175 gauges have a training gauge within 35 km, on another river. So the test shows how the maps do on other rivers, not in regions without any gauge.

The numbers of both files ran over six years without a stop, with steps of 5 minutes and with the evaporation maps that each file reads (`crest.txt` those of the next month, `crest_regional.txt` each month's own). The efficiencies (Kling-Gupta, hourly flows) are medians over the gauges.

| 175 gauges that weren't used for the maps | `crest.txt` | `crest_regional.txt` |
|-|-|-|
| Efficiency, water years 2025 and 2026 | 0.20 | **0.43** |
| Flood days that the run also had | 60% | 64% |
| Flood days that only the run had, for each one of the gauge | 3.1 | 1.4 |
| Gauges with an efficiency above 0.5 | 13% | 43% |
| Efficiency, water years 2022 to 2024 | 0.18 | **0.53** |

- The maps are better at 83% of the gauges in 2025 and 2026. The median gains 0.23, with a standard error of 0.09. `b` and `ke` in `crest.txt` had been chosen with these gauges and years among others, so the comparison favours it.
- A part of the gain comes from the evaporation months and the time step. With each month's own map and steps of 10 minutes for both, `crest.txt` reaches 0.23 in 2025 and 2026 and the maps 0.44. The gain in the median is then 0.21, with a standard error of 0.13, and the maps are better at 75% of the gauges. A score that also counts the floods favours them clearly in that comparison, too.
- **Where they are good and where not** (2025 and 2026, efficiency):

| Region | Gauges | `crest.txt` | `crest_regional.txt` |
|-|-|-|-|
| New England and Mid-Atlantic | 23 | 0.16 | 0.43 |
| South Atlantic and eastern Gulf | 17 | 0.15 | 0.59 |
| Great Lakes, Upper Mississippi, Red River of the North | 22 | 0.21 | 0.58 |
| Ohio | 16 | 0.40 | 0.54 |
| Tennessee | 10 | 0.31 | 0.62 |
| Lower Mississippi | 13 | 0.35 | 0.60 |
| Missouri | 8 | 0.47 | 0.58 |
| Arkansas, White and Red Rivers | 15 | 0.17 | 0.33 |
| Texas | 19 | -0.93 | 0.15 |
| Rio Grande, Colorado, Great Basin | 12 | -17.6 | -1.6 |
| Pacific Northwest | 3 | 0.53 | 0.75 |
| California | 17 | -0.15 | -0.04 |

- In the driest regions both files fail. Where a river hardly carries any water, small errors give very low efficiencies.
- At 46 larger rivers, of 3,000 to 9,000 km², the efficiency was 0.55 in 2025 and 2026, against 0.22 with `crest.txt`, and the maps were better at 83% of them. With so few gauges the gain in the median is uncertain. These gauges had also helped to choose `alpha` for large rivers, though with the years 2022 to 2024. Rivers that drain more than 10,000 km² are hardly tested, because nearly all of them have dams above.

**What to know**

- **They belong to plain radar rain (MRMS, radar only).** The radar misses more rain the farther away it is, and the maps make up for a part of this with less evaporation: in the middle of the country `ke` is about 1.35 within 40 km of a radar and about 0.95 beyond 160 km. With rain from other sources they would give too much or too little water.
- **The radar's rain with which the maps were fitted and tested had been cleaned of false echoes from the ground,** with Stage IV as the guide. That took out 0.05% of it. On the radar's rain as it comes, maps made in nearly the same way, but with a snow model, kept their median efficiency (0.61 at 2,024 gauges in the water years 2022 to 2024, many of them used to make those maps). At 45 of these gauges it was lower by more than 0.05. The tests' rain had one radar map for every 10 minutes, where the file reads one for every 5.
- **There is no snow model.** Where 15% or more of the precipitation falls as snow, the maps don't raise the efficiency: at 48 such gauges it was -0.32 in 2025 and 2026, about as with `crest.txt` (-0.33). They gave fewer false floods there (2.1 instead of 4.6 for each real one), but also found fewer of the real ones (52% instead of 66%).
- **Dams aren't in the model.** Below reservoirs the flows are those of a river without them. In a run of the whole country the median efficiency was only 0.26 at 1,311 gauges with at least a tenth of a year of flow stored above them (daily flows, water years 2022 to 2024). In dry land, where the potential evaporation is at least 1.5 times the precipitation, rivers below dams got 1.3 times their measured water (median of 430 gauges).
- `under_usa.tif` and `leaki_usa.tif` depend on the time step. These are for 5 minutes and wrong for any other step.
- **They are made for https://github.com/chrimerss/EF5** in its version of October 2026, and for the faster version of EF5 with which they were tested. As it is, the file is for the first of the two, because the faster version reads rain only from GeoTIFFs. A copy of the file, changed to use other rain files, dates, output settings and gauge positions, ran in both for one day of the whole country. The flows were the same to within 0.03 m³/s at 601 gauges. (With the positions in the file itself, the two programs put some gauges into different cells.) HyDROSLab's EF5 (d71621b) gives the rivers 1.4 times as much water, so the maps gain much less there. An earlier version of them had an efficiency of 0.32 in it, against 0.22 with `crest.txt`, at 223 of the gauges that it had learned from. In the faster version it was 0.68 against 0.30.
- Use the maps only with the corrected evaporation maps. The file looks up the month anew each day (`FREQ=1d`), so each month gets its own map except on its last day.
- Don't start a run from states that were saved with `crest.txt`. With that file the soil keeps its slow water for years. With the maps this water would run off within a few months and raise the rivers. The file therefore has a states folder of its own, `states_crest_regional`.
- The file leaves out the 453 gauges of `crest.txt` that lie outside the maps, in Alaska, the Caribbean, Hawaii and other Pacific islands, because the faster version of EF5 stops at them.
- As it is, the file writes no results. Like `crest.txt`, it has `outputts=false` at every gauge, and it asks for no grids, because the faster version lacks the two that `crest.txt` asks for. Set `output_grids`, or `outputts=true` at the gauges you want, before a run.
