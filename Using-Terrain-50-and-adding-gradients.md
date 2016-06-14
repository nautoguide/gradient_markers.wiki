##Terrain 50 and Gradients

I downloaded the Terrain 50 data set from the OS Opendata site [here](https://www.ordnancesurvey.co.uk/business-and-government/products/opendata-products.html). This data was a slight pain in the arse as it is split into shed loads of shape files. So I unzipped all of the SU area:-

```BASH
cd su
ls *.zip | xargs -t -i unzip {}
mkdir \tmp\su
find . -name *_line* -exec mv {} \tmp\su \;
```

I then ran the QGIS *VECTOR\Data Management Tools\Merge Shapefiles to One* tool to create a single layer which I imported back into postgres using the DB manager tool. YES I KNOW OGR2OGR does this! 

Finally I added Z values to my line strings with:-

```SQL
DROP table ng_research.threed_roads_contours_t50 ;

SELECT id,ng_research.add_height_to_line_contour(wkb_geometry, 'ng_research.terr50_contours', 'prop_value') INTO ng_research.threed_roads_contour_t50 
FROM mapping_os_opendata_openmap.road WHERE wkb_geometry && 'BOX(405677 176736,408207 178054)'::BOX2D
```
That looked a lot more sensible! So on to writing some code to find the gradients

![Terrain 50 Contours](https://github.com/nautoguide/gradient_markers/blob/gh-pages/Terr50_contours.png)

I wrote a PGPSQL routine to scan a line string with Z values and output a series of records. Each record has a geometry to locate the gradient marker, a value in percentage to indicate the gradient and an azimuth in decimal degrees to show its direction down the road. I also added the ability to clarify gradients into single and double chevron gradients as the OS do. You can see the code [https://github.com/nautoguide/gradient_markers/blob/gh-pages/PLPGSQL/gradient_finder.sql](here)

Running it found too classified gradients on my road

![Gradients](https://github.com/nautoguide/gradient_markers/blob/gh-pages/Gradients.png)

The good news is that they were in roughly the right place. The red one was marked 21%, I don't agree with this I think the road is nearer 17% at the point. The black one 14% which I believe is close.

So, I am getting there. The Terrain 50 approach is the best so far, but not ideal for the following reasons:-

* I'd like to add this data to Openstreetmap, but I can't if an OS attribution is required
* the gradients are still not accurate enough. More analysis required

The gradient function also needs work. At the moment it does not space markers and the map could end up cluttered with them on steep hills. I have an idea as to how to do this using a recursive CTE which will find the steepest gradient, then remove a section of road X metres either side of it then keep looking till not road is left. I also need to look at joining road line strings before searching for gradients as we may miss one if a road is split into segments.

##Update June 2016

I have improved the whole process using an interpolation mechanism for adding Z values to gradients. This has been coded in the function

[add_height_to_line_contour_V2.sql](https://github.com/nautoguide/gradient_markers/blob/gh-pages/PLPGSQL/add_height_to_line_contour_V2.sql)

This appears to give me a much closer fit to the original GPX profile. I've also written a function to select the best gradient within an area of X to prevent gradient clusters occurring. 

[Gradient spacer](https://github.com/nautoguide/gradient_markers/blob/gh-pages/PLPGSQL/gradient_spacer.sql)

This needs improvement to limit itself to only gradients on a connected line string. Otherwise gradients from adjacent roads could be ignored.