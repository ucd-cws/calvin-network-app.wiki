Welcome to the ca-water-network wiki!

# Queries

The water network application is driven by a number of queries from the client to the server.  The response from all server requests are JSON responses.  Users can use this same interface to make their own specialized queries to the system.  The water network is stored in a mongodb style database, and the query interface allows queries similar to what is allowed via that interface.  Any part of the JSON schema can be queried.  The actual [schema](https://github.com/ucd-cws/calvin-network-data/tree/master/json-schema) for the data can be investigated or simple example data examples can be taken from the application.  As in [mongodb](http://docs.mongodb.org/manual/tutorial/query-documents/) query interface supports a filter parameter and a projection parameter.  

* [Getting all Node Locations](Getting-all-Node-Locations) shows a more detailed example of getting all the node locations into a CSV file.
* [Simple Examples](Simple-Examples) show some simple example queries.

## Examples

* single node/link - This first query is not a standard mongo query, but allows for getting a single item 
from the system.
```
http://cwn.casil.ucdavis.edu/mqe/get?prmname=C1
```

* query by filters.  ex: query by type
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Junction"}]
```

* multiple filters
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Diversion"},{"properties.amplitude":{"$gt":0}}]
```
* query for text, this queries the name, description, and links.
```
http://cwn.casil.ucdavis.edu/mqe/query?text=yolo

```

* Projections - Use projection to limit the values to get back
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Diversion"},{"properties.amplitude":{"$gt":0}}]&projection={"properties.prmname":1}
```

* query paging.  You can limit the number of requests that are returned.
```
http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Junction"}]&start=10&stop=16
```

* Combination - You can use all parameters at once
```
http://cwn.casil.ucdavis.edu/mqe/query?text=farm&filters[{"properties.type":"Junction"}]&start=10&stop=16
```

## Extended queries

A good method of further expanding the power of the query tool, is to include standard JSON tools to modify the output of the queries.  You can use this to remove the headers from the response, or to modify the JSON itself.

* Initial Storage - This query returns the initial storage capacity for all reservoirs in the system.  It uses [httpie](https://github.com/jkbrzt/httpie) a simple command-line tool and [jq](http://stedolan.github.io/jq/), a commandline JSON manipulation tool.
```
http 'http://cwn.casil.ucdavis.edu/mqe/query?filters=[{"properties.type":"Surface Storage"}]&projection={"_id":0,"properties.prmname":1,"properties.initialstorage":1}&start=0&stop=100'  |
 jq -r '.items[].properties | "\(.prmname),\(.initialstorage)" ' 
```