##Creating the contours

The contours were created from my ASTER DEM raster as follows:-

```BASH
gdal_contour -a elevation ASTGTM2_N51W002_dem.tif ASTGTM2_N51W002_contour.shp -i 10.0
```

I then loaded them into postgres using the QGIS database manager and wrote [this function](https://github.com/nautoguide/gradient_markers/blob/gh-pages/PLPGSQL/add_height_to_line_contour.sql) to use the generated contours to add height to a line string.

```SQL
DROP table ng_research.threed_roads_contours ;

SELECT id,ng_research.add_height_to_line_contour(wkb_geometry, 'ng_research.aster_dem_contours', 'elevation') INTO ng_research.threed_roads_contour 
FROM mapping_os_opendata_openmap.road WHERE wkb_geometry && 'BOX(405677 176736,408207 178054)'::BOX2D

```
![DEM Contours](https://github.com/nautoguide/gradient_markers/blob/gh-pages/DEM%20Contours.png)
This gave a slightly better result but the dips were still there. So I decided to look at the Terrain 50 contours from Ordnance Survey. More [here](https://github.com/nautoguide/gradient_markers/wiki/Using-Terrain-50-and-adding-gradients)
