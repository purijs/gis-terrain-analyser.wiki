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

While it is possible to use the original DTM points for any spatial analysis, however, this method of inferring DTM especially to analyse how terrain features change is not ideal as terrain can not be quantified as distinct number but is rasther a continupus change over a spatial area. For instance, if there is an elevation, earth's terrain isn't distinct that we suddenly see a Mountain rather what we have is gradual increase in elevation that leads to the mountain.

To incorporate this concept that terrains are best represented by continuous numbers, it makes sense to first interpolate these points into something more of a gradient of values. This comes at a cost however, where we previously had a single `Point` with a constant number for region of area, we would now have to represent each region on land with a `float` number, significantly more points/pixels to store.

In a constrained environment of computed resources, it is hard to automate and scale this interpolation and this is what leads us to first design a efficient Database or storage schema so we can instead scale our interpolation logic and make it work in limited amount of `memory/CPU`

**Hive Like Spatial DB**

We'd want to perform OLAP based processing (interpolation in this case) on our parquet files. For this project's extent we're talking around `220 Million DTM Points` to interpolate. 

To have such a system running, especially locally and/or cheaply, needs a step away from traditional storage engines. `PostgreSQL` is of course the last choice once can make, but we can ask a question `Do I need a Database?`. To cut it short, in this case not necessarily. We want a system design that can perform interpolation at scale but we should be able to control the cost of the scaling factor.

For example, this means that the `220 Million DTM Points` that are roughly the size of `5GB` in `parquet` format need a resources that has at least twice the memory to be hold the data and results at the same time. Answer is, `spatial indexes`, or to be specific [GeoHashes](https://www.movable-type.co.uk/scripts/geohash.html). You can imagine this as a QR-code for any piece of land on Earth, identified by an `alphanumeric` string

In this project, it was founder cheaper and faster to partition the `220 Million DTM Points, buildings and parcels` to be partitioned and grouped by a GeoHash string of precision 6 `(1.2 km x 0.6 km)`. This design made the following two things easier, faster and cheaper (less resources):

1. Faster user querying simulating a DB because data is already partitioned and each partition is insignificant
2. Interpolation can be limited to the bounds of the GeoHash, cheaper on the memory use

The final structure is something like this:

```
    /db/
      ├── u4pruyd/
      │   ├── buildings.parquet
      │   └── parcels.parquet
      │   └── dtm.parquet
      │   └── rasters/slope.tif (interpolated DTM heights as raster by grid)
      ├── u4pruyf/
      │   ├── buildings.parquet
      │   └── parcels.parquet
      │   └── dtm.parquet
      │   └── rasters/slope.tif
      └── ...
    ```

**Generating Layers from Slope**

Once we have merged all the slope rasters into a single layer (not important though) we can use `gdaldem` to extract the following layers from it:

* 