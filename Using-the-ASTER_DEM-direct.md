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

Mathieu had nailed almost everything in his third approach and so I nicked his code. But he had made a mistake in his generate_series routine as it did not go to the end of the line string, so I modified it and created a function to add Z values to a DEM
