# Gadag land cover change, 2018 vs 2025

An interactive web map comparing land use and land cover (LULC) in Gadag district, Karnataka, India. Built with Google Earth Engine and Dynamic World.

**Live map:** https://sumadhwa-kulkarni.github.io/gadag-lulc-map/

## What it shows

- Swipe slider to compare 2018 and 2025
- Hover to read the land class under the pointer
- Layer showing areas that became built-up since 2018
- Area statistics by class (hectares and % change)

## Key results

| Class | 2018 (ha) | 2025 (ha) | Change |
|---|---|---|---|
| Built-up | 13,078 | 15,813 | +20.9% |
| Cropland | 397,742 | 380,097 | -4.4% |
| Water | 2,497 | 3,483 | +39.5% |

Built-up land grew by about 2,700 ha, while cropland fell by about 17,600 ha.

## Data and method

- **Land cover:** Google Dynamic World v1 (10 m), most frequent class per calendar year
- **Boundary:** FAO GAUL 2015, Gadag district
- **Processing:** Google Earth Engine, with class areas summed over 10 m pixels
- **Map:** single-file HTML and JavaScript, no external libraries

## Limitations

- The yearly mode composite is not a single-season image, so class-to-class changes (especially trees, shrub and grass) are indicative only.
- Results are not accuracy-assessed against field data.
- The map has no background basemap.

## Author

Sumadhwa Kulkarni. GIS and remote sensing. [LinkedIn](YOUR-LINKEDIN-URL)
