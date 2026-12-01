# Oyo State Soil Erosion Risk Map

Mapping soil erosion risk for a watershed in Oyo State, Nigeria, using the Revised Universal Soil Loss Equation (RUSLE) with open satellite and soil data in Google Earth Engine.

## Question

Where in the watershed is soil most at risk of erosion, and what drives that risk?

1. What is the estimated average annual soil loss across the watershed?
2. Which areas fall into high and very high erosion risk classes?
3. Which RUSLE factor (rainfall, soil, slope or land cover) contributes most to high-risk areas?

Erosion reduces farmland productivity and fills rivers and reservoirs with sediment. A risk map shows where conservation measures would have the most effect.

## Method: RUSLE

```
A = R × K × LS × C × P
```

| Factor | Meaning | Data source |
| :--- | :--- | :--- |
| A | Average annual soil loss (t/ha/yr) | Output |
| R | Rainfall erosivity | CHIRPS daily rainfall |
| K | Soil erodibility | SoilGrids (texture, organic carbon) |
| LS | Slope length and steepness | SRTM 30 m elevation |
| C | Cover management | ESA WorldCover land cover |
| P | Support practice | Set from land use (often 1 where no conservation practice exists) |

Watershed boundaries come from HydroSHEDS. The formulas and coefficients for each factor are taken from published RUSLE studies in Nigeria and West Africa, cited in `docs/references.md`.

## Steps

- Select and clip the study watershed
- Calculate each RUSLE factor as a raster layer
- Resample all layers to a common resolution and multiply them
- Classify soil loss into risk classes
- Compare results with published estimates for similar areas in southwest Nigeria
- Analyse which factors drive the high-risk areas

## Project status

📋 Planned. MSc year 1. A candidate for my MSc thesis in Soil and Water Conservation at the University of Ibadan.

- [x] Repository set up
- [ ] Select study watershed
- [ ] Literature review of RUSLE factor methods
- [ ] R factor
- [ ] K factor
- [ ] LS factor
- [ ] C and P factors
- [ ] Soil loss map and risk classes
- [ ] Validation against published studies
- [ ] Summary of findings

## Results

To be added as the analysis progresses.

## Repository structure

```
oyo-erosion-risk-map/
├── gee/                # Google Earth Engine scripts
├── notebooks/          # Python analysis (geemap, rasterio)
├── docs/
│   └── references.md   # Sources for formulas and coefficients
├── figures/            # Maps and charts
└── README.md
```

## How to run

1. Register for [Google Earth Engine](https://earthengine.google.com/) (free for non-commercial and academic use).
2. Clone the repository and install the dependencies:
   ```bash
   git clone https://github.com/<your-username>/oyo-erosion-risk-map.git
   cd oyo-erosion-risk-map
   conda create -n erosion -c conda-forge python geemap rasterio geopandas matplotlib jupyter
   conda activate erosion
   ```
3. Authenticate Earth Engine and open the notebooks:
   ```bash
   earthengine authenticate
   jupyter notebook
   ```

## Tools

Google Earth Engine, Python, geemap, GeoPandas, rasterio, QGIS

## Author

Oladapo Ayodeji, Agricultural and Environmental Engineering graduate, University of Ibadan

## Data acknowledgement

Rainfall: CHIRPS, Climate Hazards Center, UC Santa Barbara. Soil: ISRIC SoilGrids. Elevation: NASA SRTM. Land cover: ESA WorldCover. Watersheds: WWF HydroSHEDS.
