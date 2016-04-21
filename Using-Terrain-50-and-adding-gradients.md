##Terrain 50 and Gradients

I downloaded the Terrain 50 data set from the OS Opendata site [here](https://www.ordnancesurvey.co.uk/business-and-government/products/opendata-products.html). This data was a slight pain in the arse as it is split into send loads of shape files. So I unzipped all of the SU area:-

```BASH
cd su
ls *.zip | xargs -t -i unzip {}
mkdir \tmp\su
find . -name *_line* -exec mv {} \tmp\su \;
```

I then ran the *VECTOR\Data Management Tools\Merge Shapefiles to One* tool to create a single layer which I imported back into postgres using the DB manager tool. YES I KNOW OGR2OGR does this! 

Finally I added Z values to my line strings with:-

```SQL
DROP table ng_research.threed_roads_contours_t50 ;

SELECT id,ng_research.add_height_to_line_contour(wkb_geometry, 'ng_research.terr50_contours', 'prop_value') INTO ng_research.threed_roads_contour_t50 
FROM mapping_os_opendata_openmap.road WHERE wkb_geometry && 'BOX(405677 176736,408207 178054)'::BOX2D
```
That looked a lot more sensible! So on to writing some code to find the gradients

![Terrain 50 Contours](https://github.com/nautoguide/gradient_markers/blob/gh-pages/Terr50_contours.png)