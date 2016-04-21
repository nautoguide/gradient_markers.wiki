# Using the ASTER_DEM direct

First I downloaded the DEM data from the following link https://asterweb.jpl.nasa.gov/gdem.asp

I then loaded a single tile into a postgres schema/table as follows:-

##Postgres
```SQL
CREATE SCHEMA ng_research
```
##Shell Script

I wrote a shell script to load all of the DEM files. Sorry windows people, I'm a linux geek, but you will be sorted soon in windows 10 ;-)

```BASH
COUNTER=0

for f in `find -name *_dem.tif`
do
        if [ $COUNTER = 0 ]; then
                echo "Making table"
                COUNTER=$(($COUNTER + 1))
                /usr/local/pgsql/bin/raster2pgsql -d -s 4326 -I  $f  ng_research.aster_dem | psql -d nautoguide
        else
                echo "NOT MAKING TABLE $f"
                /usr/local/pgsql/bin/raster2pgsql -a -s 4326  $f  ng_research.aster_dem | psql -d nautoguide

        fi
done
```

I loaded my line string data into the same schema as well using QGIS. For this experiment I used the Ordnance Survey Openmap Roads line strings but you could use OSM roads if you so wished. 

Then I wrote a whole load of tacky PLPGSQL to add Z values to my line strings in postgis. To be frank it was dreadful, so I had a Google to see if anyone else had done this before and came across this excellent blog:-

http://blog.mathieu-leplatre.info/drape-lines-on-a-dem-with-postgis.html

Mathieu had nailed almost everything in his third approach and so I nicked his code. But he had made a mistake in his generate_series routine as it did not go to the end of the line string, so I modified it and created a function to add Z values to a DEM. The code for this function is [here](https://github.com/nautoguide/gradient_markers/blob/gh-pages/PLPGSQL/add_height_to_line.sql) and you can run it on a set of linestrings as follows:-

```SQL
DROP table ng_research.threed_roads ;

SELECT id,ng_research.add_height_to_line(wkb_geometry, 'ng_research.aster_dem', 20) INTO ng_research.threed_roads 
FROM mapping_os_opendata_openmap.road WHERE wkb_geometry && 'BOX(405677 176736,408207 178054)'::BOX2D

```

I used a bounding box to limit the road strings and wrote the results to a table so that I could view them in QGIS. This worked nicely BUT QGIS does not show profiles for lines with Z values. A few hours later I'd written a tacky python plugin to do this. You can find it [here](https://github.com/citizenfish/profileViewer)

Finally I loaded in a GPX file of one of the climbs that I had ridden on my bike. I chose the tracepoints layer of the GPX and then imported it into POSTGIS using the QGIS database manager. Finally I turned it into a line string with Z values as follows:-

```SQL
WITH CTE AS (

	SELECT ST_Makepoint(ST_X(wkb_geometry),
	       ST_Y(wkb_geometry),
	       ele) as point
	FROM ng_research.commute_points
            ORDER BY id ASC
) SELECT ST_MAkeLine(CTE.point) into ng_research.commute_line from CTE

```

Here is the profile of my GPX file

