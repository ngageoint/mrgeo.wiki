## Setting Up

* Download an OpenStreetMaps (OSM) planet file in pbf format (http://wiki.openstreetmap.org/wiki/Planet.osm)

* Install osmosis (this can be tricky, but it does work.  I used the latest from https://wiki.openstreetmap.org/wiki/Osmosis and run it locally)

### Rasterizing OpenStreetMaps Water-body

* Run osmosis to create an xml file of rivers and lakes
```
osmosis --read-pbf planet-latest.osm.pbf --tf accept-ways natural=water  waterway=riverbank,river,canal --tf accept-relations natural=water  waterway=riverbank,river,canal --used-node  --write-xml water.osm
```
This took about 3 1/2 hours on a local machine

* If you use QGIS, you can follow these instructions for converting the XML files to SQLLITE: http://learnosm.org/en/osm-data/osm-in-qgis/ (Name the SQLLITE db _water.osm.db_)

* Export water linesstrings
  
```ogr2ogr -f "CSV" waterlines.csv water.osm.db -sql "select OGR_GEOM_WKT from waterways_polylines" -dialect OGRSQL```

* Export water polygons
```ogr2ogr -f "CSV" waterpolys.csv water.osm.db -sql "select OGR_GEOM_WKT from waterways_polygons" -dialect OGRSQL```

* Download the OSM water coastlines shape files from http://openstreetmapdata.com/data/water-polygons

* Export the coastlines

```ogr2ogr -f "CSV" watercoastlines.csv  coastline/water_polygons.shp -sql "select OGR_GEOM_WKT from water_polygons" -dialect OGRSQL```

* Merge the three data files into one
``` 
cat watercoastlines.csv > osm-water.csv
cat waterlines.csv >> osm-water.csv
cat waterpolys.csv >> osm-water.csv
```
 * You may want to randomize the vectors in the file, which will make the rasterization _much_ more efficient.  Basically, all the big ocean polygons are in one place in the file and it that one task will take a long time in rasterization
```
shuf -o osm-water-randomized.csv osm-water.csv
mv osm-water-randomized.csv osm-water.csv
```
Now use can use that file to rasterize water (remember to move it somewhere the mrgeo cluster can access it)

### Run mrgeo and rasterize the vectors.  

This command will rasterize the water at zoom level 12 (~30m)
```
mrgeo mapalgebra -o osm-waterbodies -e "rasterizevector([/mrgeo/vectors/osm-water.csv], 'MASK', '12z')"
```

## Rasterizing OpenStreetMaps Roads

* Run osmosis to create an xml file of roads
```
osmosis --read-pbf planet-latest.osm.pbf --tf accept-ways highway=motorway,trunk,primary,secondary,tertiary,unclassified,residential,service,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link,living_street,pedestrian,track,road --tf accept-relations highway=motorway,trunk,primary,secondary,tertiary,unclassified,residential,service,motorway_link,trunk_link,primary_link,secondary_link,tertiary_link,living_street,pedestrian,track,road --used-node  --write-xml roads.osm
```

* If you use QGIS, you can follow these instructions for converting the XML files to SQLLITE: http://learnosm.org/en/osm-data/osm-in-qgis/ (Name the SQLLITE db roads.osm.db_)

 * When doing the "Export OpenStreetMap topology to SpatiaLite" step, make sure to select the "highway and maxspeed" tags.  They will be used in the next step.

* Make sure each road has a maxspeed value.  Do this by creating and joining a speed table.

| highway | maxspeed |
| --------|:-------------:|
|motorway|100|
|trunk|70|
|primary|65|
|secondary|60|
|tertiary|50|
|unclassified|30|
|residential|30|
|service|20|
|motorway_link|70|
|trunk_link|65|
|primary_link|60|
|secondary_link|50|
|tertiary_link|40|
|living_street|10|
|pedestrian|6|
|track|20|
|road|35|

Create an index on the roads_polylines table (`CREATE INDEX highway_idx ON roads_polylines`)

Use a sql editor, like spatialite_gui to make this easier.  Create the default_speeds table (maybe use the import CSV to make it easier) and index the highway field `CREATE unique INDEX default_highway_idx ON default_speeds(highway)`

Add a default speed where needed
```
UPDATE roads_polylines SET maxspeed=(SELECT maxspeed FROM default_speeds WHERE roads_polylines.highway=default_speeds.highway) WHERE maxspeed is NULL
```

* Export road linesstrings
  
```ogr2ogr -f "CSV" roads.csv roads.osm.db -sql "select OGR_GEOM_WKT,maxspeed from roads_polylines" -dialect OGRSQL```
