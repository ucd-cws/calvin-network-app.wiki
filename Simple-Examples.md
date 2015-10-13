# Examples

* single node/link - This first query is not a standard mongo query, but allows for getting a single item 
from the system.
```
http://cwn.casil.ucdavis.edu/mqe/get?prmname=C1
```
## Query by filters 

The "filters" can filter one or multiple kinds of data you want.

### Filter by type

To show all those belong to a "type", which include: Power Plant, Agricultural Demand, Junction, Pump Plant, Water Treatment, Surface Storage, Urban Demand, Sink, Groundwater Storage, Non-Standard Demand (case sensitive).
For example filtering all "Power Plant" or "Junction":

* Web browser
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Power Plant"}]
```
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Junction"}]
```
* Terminal command
```
http GET http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.type":"Power Plant"}]'
```
```
http GET http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.type":"Junction"}]'
```

### Filter by region

To show all those belong to a "region", which include: Central Coast, Colorado River, North Coast, North Lahontan, Sacramento River, San Francisco Bay, San Joaquin River, South Coast, South Lahontan, Tulare Lake (case sensitive).
For example filtering all belong to "Central Coast" or "Tulare Lake":

* Web browser
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.region”:”Central Coast"}]
```
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.region”:”Tulare Lake"}]
```
* Terminal command
```
http GET http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.region”:”Central Coast"}]'
```
```
http GET http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.region”:”Tulare Lake"}]'
```
* Why we have to use ”:” here, instead of ":" for the type filter?
* How to filter subregion, for example the "Central Coast" include "Northern" and "Southern" two subregions?
* For the Terminal command, starting with "http" or "http GET"?

### Filter by bounding box

Look at the Geometry for a bbox query

### Multiple filters
To filter multiple kinds of data, for example those belong to "Diversion" in type, and {"$gt":0} in amplitude:
* Web browser
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Diversion"},{"properties.amplitude":{"$gt":0}}]
```
* Terminal command
```
http http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.type":"Diversion"},{"properties.amplitude":{"$gt":0}}]'
```
### Text Query

The text query for text, this queries the name, description, and links. For example, querying "yolo":

* Web Browser
```
http://cwn.casil.ucdavis.edu/mqe/query?text=yolo
```
* Terminal command
```
http http://cwn.casil.ucdavis.edu/mqe/query text==yolo
```

##  Projections - Use projection to limit the values to get back
For example limiting the values of only "prmname" after filtering for "Diversion" in type, and {"$gt":0} in amplitude:

* Web browser
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Diversion"},{"properties.amplitude":{"$gt":0}}]&projection={"properties.prmname":1}
```
* Terminal command
```
http http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.type":"Diversion"},{"properties.amplitude":{"$gt":0}}]' projection=='{"properties.prmname":1}'
```


Query paging.  
You can limit the number of requests that are returned, for example starting from 10 and stopping at 16:
* Web browser
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Junction"}]&start=10&stop=16
```
* Terminal command
```
http http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.type":"Junction"}]' start==10 stop==16
```
The default is starting from 0 and stopping at 10, or stopping at the starting if starting is greater than 10 and stoping is not defined. You can limit only the starting or only the stopping, for example starting from 12 or stopping at 15:
* Web browser
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Junction"}]&start=12
```
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Junction"}]&stop=15
```
* Terminal command
```
http http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.type":"Junction"}]' start==12
```
```
http http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.type":"Junction"}]' stop==15
```

Combination - You can use all parameters at once. For example, querying text of "farm", filtering for "Junction" in type, starting from 10 and stopping at 16:
* Web browser
```
http://cwn.casil.ucdavis.edu/mqe/query?text=farm&filters[{"properties.type":"Junction"}]&start=10&stop=16
```
* Terminal command
```
http http://cwn.casil.ucdavis.edu/mqe/query text==farm filters=='[{"properties.type":"Junction"}]' start==10 stop==16
```

## Extended queries

A good method of further expanding the power of the query tool, is to include standard JSON tools to modify the output of the queries.  You can use this to remove the headers from the response, or to modify the JSON itself.

* Initial Storage - This query returns the initial storage capacity for all reservoirs in the system.  It uses [httpie](https://github.com/jkbrzt/httpie) a simple command-line tool and [jq](http://stedolan.github.io/jq/), a commandline JSON manipulation tool.
```
http 'http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Surface Storage"}]&projection={"_id":0,"properties.prmname":1,"properties.initialstorage":1}&start=0&stop=100'  |
 jq -r '.items[].properties | "\(.prmname),\(.initialstorage)" ' 
```