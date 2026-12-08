# Northern Hemisphere Avalanche Susceptibility Analysis

**Project members:** Vincent Desjardins, Onin Casey-Tanner, and Jasper Clark

This project flags road segments with **high or medium avalanche susceptibility** in ArcGIS Pro. It can run anywhere in the Northern Hemisphere, and the example here covers the Alberta Rockies.

| Version | Link |
|---|---|
| **Universal design (final)** | [Flag Avalanche Susceptible Roads (ArcGIS Online, about 4 GB)](https://unbgis.maps.arcgis.com/home/item.html?id=07d6d656e61c4e70ad7c868bccf71bb5#overview) |
| **Prototype** | [Prototype README](README_Prototype.md) |

## What It Does

The tool finds snow-covered slopes steep enough to avalanche, follows the snow downhill, and flags each road segment it reaches. A flag means an avalanche could reach the road, not that one is expected.

<img width="650" alt="Map of the Alberta Rockies with flagged roads in red, from Jasper in the north to Waterton in the south" src="images/Big_View.png" />

*Figure 1. Flagged roads (red) across the Alberta Rockies, from Jasper to Waterton. Black outlines show the regions included.*

<img width="650" alt="Map of Peter Lougheed Provincial Park with avalanche paths in orange, flagged roads in red, and other roads in blue" src="images/Close_view_KCOUNTRY_PETERLOUGHEED.png" />

*Figure 2. A closer look at Kananaskis Country and Peter Lougheed Provincial Park. Avalanche paths are orange, the roads they reach are red, and the other roads are blue.*

<img width="650" alt="Close-up of an orange avalanche path reaching Highway 742, with the flagged stretches of highway in red" src="images/Burstall_Pass_Flag.png" />

*Figure 3. Highway 742 near Burstall Pass. Only the stretches that an avalanche path reaches are flagged.*

## How It Works

The tool is a Python toolbox that takes **4 inputs** and outputs the flagged roads, plus the avalanche paths that reach them. Each one is labelled High or Medium.

<img alt="ModelBuilder diagram with four inputs (region, snow, roads, and DEM) feeding the Flag Avalanche Roads tool, which outputs flagged roads and avalanche paths" src="images/ModelBuilder.png" />

*Figure 4. The model set up for the Alberta Rockies.*

| # | Input | Type | Alberta example |
|---|---|---|---|
| 1 | **DEM** | Raster, projected in metres, 10–30 m cells | Altalis 25 m DEM |
| 2 | **Snow data** | Raster, [IMS satellite snow map](https://usicecenter.gov/Products/ImsData) (class 4 = snow) | 1 km map from December 7, 2026 |
| 3 | **Roads** | Line features | National Road Network |
| 4 | **Region** | Polygon features | Alberta municipalities, merged into one polygon |

### What It Accounts For

- **Slope angle:** 34–45° for high, 28–55° for medium
- **Snow cover:** only snow-covered slopes can release
- **Start-zone size:** ignores areas under 5,000 m²
- **Flow direction:** snow follows the terrain, spreads, and keeps its momentum
- **Runout distance:** 1.9 × vertical drop for high, 2.2 × for medium

### Constraints

- Does not account for forest cover, snow depth, wind, or road protection such as tunnels and snow sheds
- Tuned for the Canadian Rockies, so other regions are less certain
- Limited to the Northern Hemisphere, because that is all the snow data covers
- Snow data is coarse (1–4 km) and shows a single day
- Not an avalanche forecast; for educational use only

## How to Use It

1. Open the [project page](https://unbgis.maps.arcgis.com/home/item.html?id=07d6d656e61c4e70ad7c868bccf71bb5#overview) and click **Download**.
2. Open the `.ppkx` file in ArcGIS Pro.
3. In the Catalog pane, open **Toolboxes** and run **Flag Avalanche Roads**. For another region, swap in your own 4 inputs.

## Sources

### Data

- **Weather (snow):** U.S. National Ice Center, [IMS Daily Snow and Ice Data](https://usicecenter.gov/Products/ImsData)
- **Alberta DEM (25 m):** [Altalis](https://www.altalis.com/map;gid=147)
- **Canadian DEM:** Natural Resources Canada, [CDEM](https://open.canada.ca/data/en/dataset/7f245e4d-76c2-4caa-951a-45d1d2051333) and [GEO.ca](https://natural-resources.canada.ca/science-data/data-analysis/geoca)
- **Yukon DEM:** Polar Geospatial Center, [ArcticDEM](https://www.pgc.umn.edu/data/arcticdem/)
- **Alberta roads:** Statistics Canada, [National Road Network](https://open.canada.ca/data/en/dataset/3d282116-e556-400c-9306-ca1a3cada77f/resource/ae18b505-205b-4095-9879-0f6acbf1ad0c) (Open Government Portal)
- **Alberta regions:** Government of Alberta, [Municipal Boundaries](https://open.alberta.ca/opendata/property-municipal-boundaries)
- **Forecast regions:** Avalanche Canada, [Forecast Polygons](https://github.com/avalanche-canada/forecast-polygons)
- **Basemap:** Esri, [World Topographic Map](https://goto.arcgis.com/vector/World_Topographic_Map)

Contains information licensed under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada) and the [Open Government Licence – Alberta](https://open.alberta.ca/licence).

### Model Research

- Sykes et al. (2024), slope and runout angles tuned at Bow Summit, Banff: [NHESS 24](https://doi.org/10.5194/nhess-24-947-2024)
- Sykes et al. (2022), avalanche release areas in British Columbia: [NHESS 22](https://doi.org/10.5194/nhess-22-3247-2022)
- Perla (1978), measured slab avalanche slopes: [Journal of Glaciology 20](https://www.cambridge.org/core/product/CDD30F37B03D92E3341D915326B68AF0/core-reader)
- McClung (2013), avalanche slope angles from field data: [Natural Hazards](https://doi.org/10.1007/s11069-013-0771-2)
- McClung, Mears & Schaerer (1989), runout angles in the Canadian Rockies: [Annals of Glaciology 13](https://www.cambridge.org/core/product/61EB34775C30A11F32E78AC105DF3906/core-reader)
- Schweizer & Lütschg (2000), typical slab size: [ISSW 2000](https://www.slf.ch/fileadmin/user_upload/WSL/Mitarbeitende/schweizj/Schweizer_Lutschg_SkierAvalanches_ISSW2000.pdf)
- D'Amboise et al. (2022), Flow-Py flow direction model: [GMD 15](https://doi.org/10.5194/gmd-15-2423-2022), [code](https://github.com/avaframe/FlowPy)
- Toft et al. (2024), AutoATES v2.0: [NHESS 24](https://doi.org/10.5194/nhess-24-1779-2024), [code and Bow Summit test data](https://github.com/AutoATES/AutoATES-v2.0)
- National Snow and Ice Data Center, IMS snow class documentation: [G02156](https://nsidc.org/data/g02156)
- Horn (1981), slope calculation: [Proceedings of the IEEE 69](https://people.csail.mit.edu/bkph/papers/Hill-Shading.pdf)

### Software

- Esri: [ArcGIS Pro](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview)
- Harris et al. (2020), NumPy: [Nature 585](https://doi.org/10.1038/s41586-020-2649-2)
- Virtanen et al. (2020), SciPy: [Nature Methods 17](https://doi.org/10.1038/s41592-019-0686-2)

### Avalanche Background

- Avalanche Canada: [Types of Avalanches](https://avysavvy.avalanche.ca/en-ca/types-of-avalanches)
- Avalanche Canada: [Avalanche Terrain Maps](https://avalanche.ca/)
- Parks Canada: [Avalanche Terrain Maps](https://parks.canada.ca/pn-np/mtn/securiteenmontagne-mountainsafety/avalanche/terrainsav-avterrain)
- PisteHors: [Slope Steepness](https://pistehors.com/backcountry/wiki/Avalanches/Slope-Steepness)

### Rogers Pass & Avalanche Control

- Government of Canada: [Operation PALACI](https://www.canada.ca/en/department-national-defence/services/operations/military-operations/current-operations/operation-palaci.html)
- Unofficial Networks: [Canadian Military and Rogers Pass Artillery](https://unofficialnetworks.com/2026/03/25/canadian-military-rogers-pass-artillery/)
- Jackson Hole News & Guide: [Rogers Pass Avalanche Program](https://www.jhnewsandguide.com/news/environmental/snowsheds-are-just-one-part-of-rogers-pass-extensive-avalanche-program/article_cc836cf5-f2c1-59de-bbe4-0564b91753f4.html)
