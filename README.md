AGE 418 Practical Assignment 2

Farm-Level Assessment of Seasonal Cropping Systems and Vegetation Performance in Mlimba District, Morogoro Region, Tanzania (2021–2025)

Item	Detail
Student:	Frank Magori
Registration number: AGE/D/2023/0012	
Programme:	BSc Agricultural Engineering
Institution:	Sokoine University of Agriculture
Course	AGE 418: Sensors and Controls for Precision Agriculture, 2026/2027
Objective

To assess seasonal and interannual vegetation performance of six farms using Sentinel-2 vegetation indices, Sentinel-1 radar and CHIRPS rainfall.

Study area
Farm	Ward	Area (ha)	Area (acres)
A1	Chita	2.43	6.02
A2	Chita	2.57	6.35
A3	Mngeta	2.30	5.69
A4	Mngeta	3.18	7.86
A5	Mchombe	2.43	6.00
A6	Mchombe	2.87	7.09

Boundaries were interpreted from Google Earth imagery. They are not legal boundaries. Ward membership still needs checking against a dated administrative boundary dataset.

Data sources
Data	Source	Use
Sentinel-2 L2A	COPERNICUS/S2_SR_HARMONIZED	NDVI, EVI, SAVI, NDRE, NDMI, GNDVI, MSAVI2, NBR
Sentinel-1 GRD	COPERNICUS/S1_GRD (ascending, orbit 28)	VV, VH, ratios, RVI
CHIRPS daily	UCSB-CHG/CHIRPS/DAILY	Monthly rainfall
Google Earth imagery	Manual digitising	Farm polygons
Repository structure
report/    Technical report (PDF)
scripts/   Google Earth Engine and Python scripts
polygons/  Farm boundaries (KML, GeoJSON)
data/      Exported tables and Sentinel-1 median raster
results/   Farm-by-year-by-season table
figures/   Charts and maps
How to reproduce
Clone or download this repository.
In Google Earth Engine, import the farm polygons from polygons/ as a table asset.
Run the Earth Engine scripts in scripts/, setting the asset path to your own, and export the tables to data/.
Install Python packages: pip install pandas numpy
Run python scripts/build_season_table.py to rebuild the table in results/.
Season definitions
Masika: 1 March to 31 May
Vuli: 1 October to 31 December

Southern Morogoro has one main rainy season (about November to April), so these are analytical windows and not two confirmed cropping seasons.

Main findings
Mean seasonal NDVI was 0.570 in Masika and 0.230 in Vuli.
Farm A3 had the highest five-year mean NDVI (0.424) and A1 the lowest (0.350).
Annual mean NDVI was highest in 2023 (0.405).
Sentinel-1 VH agreed well with NDVI (r = 0.74).
No separate Vuli crop cycle was confirmed.
Limitations

The farms are a small purposive sample. There is no field validation, so crop type, yield and irrigation are unknown. CHIRPS rainfall is much coarser than the farms, and 32 of 360 farm-months have no optical data.
