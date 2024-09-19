The project is built on majorly three sources of original data inputs and one external _soil data source_:
1. buildings.parquet
2. parcels.parquet
3. Digital Terrain Data from [German State Gov.](bw.de/#/%28sidenav:product/3%29)

**Soil Data**

To estimate soil erosion risk that could be potentially useful for terrain risk analysis, following soil property rasters were acquired
`pH, Soil Organic Carbon, Bulk Density, clay, sand`

---

The CRS of the provided parquet file was observed to be in [EPSG:25832 - ETRS89 / UTM zone 32N](https://epsg.io/25832) projection and was converted to something more standard `EPSG:4326`

The DTM data extracted was divided by tile grids, while the usable data was in files with `.xyz` extension, also re-projected to `EPSG:4326`

---
This table provides a high-level summary for different stages of processing the files undergo to generate analytical layers from the input data

|Execution Order | File | Input | Output |
|--|--|--|--|
| 1 | [terrainDataSourcer.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/terrainDataSourcer.py "terrainDataSourcer.py") | .xyz | .parquet |
| 2 | [parquetToGridConverter.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/parquetToGridConverter.py "parquetToGridConverter.py")| .parquet | grid_resolution_6.gpkg, grid_resolution_8.gpkg |
| 3 | [dbGenerator.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/dbGenerator.py "dbGenerator.py")| .gpkg | db/{geohash}/ |
| 4 | [DTMRasterInterpolator.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/DTMRasterInterpolator.py "DTMRasterInterpolator.py")| db/{geohash}/ | db/{geohash}/raster/ |
| 5 | [rasterProcessor.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/rasterProcessor.py "rasterProcessor.py")| db/{geohash}/raster | slope_raster.tif |
| 6 | [terrainLayersExtractor.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/terrainLayersExtractor.py "terrainLayersExtractor.py")| slope_raster.tif | {aspect,tri,tpi,roughness}_raster.tif |
| 7 | [derivedVariablesExtractor.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/derivedVariablesExtractor.py "derivedVariablesExtractor.py")| grid_resolution_8.gpkg | grid_resolution_8_derived.gpkg |
| 8 | [derivedVariablesInterpolator.py](https://github.com/purijs/terrain-mapper/blob/main/preprocess/derivedVariablesInterpolator.py "derivedVariablesInterpolator.py")| grid_resolution_8_derived.gpkg | SER.tif, Solar_Potential.tif, Terrain_Risk.tif |

---

### Data Flow Architecture

This diagram depicts the high-level working of different scripts for preparing the data

![](https://github.com/purijs/terrain-mapper/blob/main/images/credium.drawio.png)

### Workflow Highlights

The data preparation steps are broken into multiple files so as to scale each component independently, this section provides more conceptual detail for each step considering data engineering best practices

The nature of this project makes it a `OLAP` heavy workload rather than a `OLTP`, this understanding can help us choose the relevant tools and ensure a relevant system design. As a first, we would like to extract insights at scale (Country level or continent level) and not really perform any real-time transactions. The real-time querying is however a secondary objective where users would like to interact with the derived results in real-time.

**Data Normalisation (xyz To Parquet)**

Before any kind of analysis is performed, it is ideal to have multiple data sources converged into a cost-efficient and scalable format. Spatial data have particularly this problem where each `coordinate` is a `float` value, this becomes potentially costly in terms of cost and performance when we talk about complex `Polygons` or a lot of **simple Polygons**.
´üp
`Parquet` supports complex data types, is columnar (`OLAP` friendly) making it an ideal format to store any `on-disk` data. As a result, all input `xyz` files are converted into `Parquet` or rather `GeoParquet` because it stores the spatial attributes as well.

**Interpolation of DTM**

It is 

