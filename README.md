![headerimage](header.png)

# Newtown Creek Landsat Imagery Analysis

Newtown Creek is a waterway that runs between Queens and Brooklyn at the East River. It was historically the site of the city's oil refining industry, as well as other heavy industrial activity. Over its history as an industrial waterway, the creek has become extremely polluted. It has been the site of many serious accidents and spills, including the Greenpoint Oil Spill. There are official remediation efforts planned within the next few years, but pilot and unofficial remediation has already begun occurring.

This project pulls Landsat imagery of Newtown Creek from 2000 to 2026, querying for the image least obstructed by clouds in each spring and summer month, then averaging these images together to end up with one high-quality median image per year. Those raster images are then clipped to the boundaries of the creek for more precise analysis. Band values and calculated metrics relevant for water quality analysis are calculated and visualized.

## Data Sources
**Satellite data from Landsat** is pulled from the [Landsat C2L2 Image Server](https://landsat.imagery1.arcgis.com/arcgis/rest/services/LandsatC2L2/ImageServer).

**Hydrography polygons** are pulled from the [NY State database](https://www.arcgis.com/apps/mapviewer/index.html?webmap=2c65e52d0185434cb4c2766484d7d82b).

## How to run this code
There are three numbered code files written in Python that pull, process, and analyze all data used in this project. Run them in numerical order to replicate the analysis. You will need to be logged into a licensed ArcGIS account to run the code in Python, since it uses the `arcpy` package.

### 1_landsatdata.ipynb
This notebook queries the Landsat C2L2 Image Server for high quality (low cloud cover) images of Newtown Creek and combines them together to get a single median raster image per year.

### 2_clipping.ipynb
This notebook takes the downloaded and averaged Landsat rasters and clips them to the boundaries of Newtown Creek using hydrography polygons from New York State.

### 3_analysis.ipynb
This notebook calculates, analyzes, and plots Landsat band values from the clipped Newtown Creek raster images.

## Processed rasters
The folder CreekRasters contains .tif files for all processed raster files for the full time frame. These raster files are yearly median images clipped to the extent of the creek. There is no raster file for 2012 due to data quality issues.
