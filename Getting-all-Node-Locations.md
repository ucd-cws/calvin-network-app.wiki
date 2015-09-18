Let's look at an example where you want to get the locations of all the nodes from the network.  This a fairly simple query, if we break it down into parts.  First, we'll show how to select only what you need from the server, then  we will show how to convert to csv, and finally getting every node from the system.

The final csv version of this, can be seen in this 
[example table](https://www.google.com/fusiontables/DataSource?docid=167M9BBI_I-n3nf0MN8rQI30FnJrmYWy8FL8sYve8), or this [example spreadsheet](https://docs.google.com/spreadsheets/d/1C2vqVCc4PMYp3tM9exgzVK_5RDd-H6ukULR5r1hBpsw/edit?usp=sharing) which shows the all the nodes.  If you are impatient, the query is below, read on for more information.

```{bash}
echo "prmname,type,longtude,latitude" > nodes.csv; 
http http://cwn.casil.ucdavis.edu/mqe/query \
filters=='[{"properties.type":{"$ne":"Diversion"}}]' \
projection=='{"_id":0,"properties.prmname":1,"properties.type":1,"geometry.coordinates":1}' \
stop==3000 |\
jq -r '.items[] | [.properties.prmname,.properties.type,.geometry.coordinates[]] | @csv' >> nodes.csv
```



## _get_ versus _query_ and the projection parameter

If we go back to look at our simple queries, you will notice that by default, you get more information for the item from the _get_ request as opposed to the _query_ request.  In addition, you get all this additional information about the query itself.

```{bash}
http http://cwn.casil.ucdavis.edu/mqe/get?prmname=C1
```
 returns 

```{json}
{
    "_id": "55c28ed914ebc27f694a05dd", 
    "geometry": {
        "coordinates": [
            -122.198068496186, 
            40.1534072755201
        ], 
        "type": "Point"
    }, 
    "properties": {
        "description": "Sacramento River Diversion To CVPM 2", 
        "inflows": null, 
        "origins": [
            {
                "link_prmname": "D75_C1", 
                "prmname": "D75"
            }
        ], 
        "prmname": "C1", 
        "regions": [
            "California", 
            "sacramento-river", 
            "northeast-valley"
        ], 
        "repo": {
            "branch": "master", 
            "commit": "dbc8983073d9c81728d678da0b77b2761f4f67d7", 
            "dir": "/data/sacramento-river/northeast-valley/c1", 
            "dirNodeName": "c1", 
            "filename": "node.geojson", 
            "github": "https://github.com/ucd-cws/calvin-network-data/tree/master/data/sacramento-river/northeast-valley/c1", 
            "repo": "ucd-cws/calvin-network-data", 
            "tag": "v0.30.0-alpha"
        }, 
        "sinks": null, 
        "terminals": [
            {
                "link_prmname": "C1_HSU102C1", 
                "prmname": "HSU102C1"
            }, 
            {
                "link_prmname": "C1_C4", 
                "prmname": "C4"
            }
        ], 
        "type": "Junction"
    }, 
    "type": "Feature"
}
```

Whereas with the _query_ command: 

```{bash}
http GET http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.prmname":"C1"}]'
```

Your return looks like: 

```{json}
{
  "filters": {
    "regions": [
      {
        "count": 1,
        "filter": "California"
      },
      {
        "count": 1,
        "filter": "sacramento-river"
      },
      {
        "count": 1,
        "filter": "northeast-valley"
      }
    ],
    "type": [
      {
        "count": 1,
        "filter": "Junction"
      }
    ]
  },
  "items": [
    {
      "properties": {
        "regions": [
          "California",
          "sacramento-river",
          "northeast-valley"
        ],
        "prmname": "C1",
        "description": "Sacramento River Diversion To CVPM 2",
        "type": "Junction",
        "inflows": null,
        "sinks": null,
        "repo": {
          "github": "https://github.com/ucd-cws/calvin-network-data/tree/master/data/sacramento-river/northeast-valley/c1",
          "repo": "ucd-cws/calvin-network-data",
          "tag": "v0.30.0-alpha",
          "commit": "dbc8983073d9c81728d678da0b77b2761f4f67d7",
          "branch": "master",
          "filename": "node.geojson",
          "dirNodeName": "c1",
          "dir": "/data/sacramento-river/northeast-valley/c1"
        },
        "origins": [
          {
            "link_prmname": "D75_C1",
            "prmname": "D75"
          }
        ],
        "terminals": [
          {
            "link_prmname": "C1_HSU102C1",
            "prmname": "HSU102C1"
          },
          {
            "link_prmname": "C1_C4",
            "prmname": "C4"
          }
        ]
      },
      "type": "Feature",
      "_id": "55c28ed914ebc27f694a05dd"
    }
  ],
  "stop": 10,
  "start": 0,
  "total": 1
}
```

With the projection command, you can add in any component you want from the _item_ (usually, that's the geometry information).   In addition, You can also omit things you don't want.  For our example, we'd like to only include the prmname, type, and geometry of the feature.  Now, our query command looks like this:

```{bash}
http GET http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.prmname":"C1"}]' projection=='{"_id":0,"properties.prmname":1,"properties.type":1,"geometry.coordinates":1}'
```

Where we have eliminated the default id with the ```"_id":0```, section and added in what we want to see.  Now our output includes only the data we asked for.

```{json}
{
  "filters": {
    "regions": [
      {
        "count": 1,
        "filter": "California"
      },
      {
        "count": 1,
        "filter": "sacramento-river"
      },
      {
        "count": 1,
        "filter": "northeast-valley"
      }
    ],
    "type": [
      {
        "count": 1,
        "filter": "Junction"
      }
    ]
  },
  "items": [
    {
      "properties": {
        "type": "Junction",
        "prmname": "C1"
      },
      "geometry": {
        "coordinates": [
          -122.198068496186,
          40.1534072755201
        ]
      }
    }
  ],
  "stop": 10,
  "start": 0,
  "total": 1
}
```

## Converting to CSV

If our processing from here went directly into another tool using JSON, we might be able to stop there.  However, imagine instead that we were interested in using some different tool, and we'd like to have a CSV output.  For this, we will use [jq](https://stedolan.github.io/jq/), a simple tool to modify JSON on the command line. We will pipe the JSON data through some jq commands.

```{bash}
http http://cwn.casil.ucdavis.edu/mqe/query filters=='[{"properties.prmname":"C1"}]' projection=='{"_id":0,"properties.prmname":1,"properties.type":1,"geometry.coordinates":1}' |
 jq -r '.items[] | [.properties.prmname,.properties.type,.geometry.coordinates[]] | @csv'
```

The ```_items[]``` part of the jq command selects only the _items_ part of the result and returns each element.  The second part builds an array of our four variables, and the last part renders that as a csv file.  The ```jq -r``` switch outputs raw data, ready of a csv file.  This gives us the output:

```{csv}
"C1","Junction",-122.198068496186,40.1534072755201
```

## Adding in all the nodes.

Now that we have one node figured out, we only need to change the filter to get all our nodes.  Since _Diversions_ are the only link type, let's select all others.  We will use the mongo ```$ne``` command to   get those.  Also, by default only 10 results are returned.  We will set the _stop_ parameter to a high number to get all nodes.  Finally, we'll save to a file, and add a header.  Our final query is below, and saves all 1000 or so nodes to a single file.

```{bash}
echo "prmname,type,longtude,latitude" > nodes.csv; 
http http://cwn.casil.ucdavis.edu/mqe/query \
filters=='[{"properties.type":{"$ne":"Diversion"}}]' \
projection=='{"_id":0,"properties.prmname":1,"properties.type":1,"geometry.coordinates":1}' \
stop==3000 |\
jq -r '.items[] | [.properties.prmname,.properties.type,.geometry.coordinates[]] | @csv' >> nodes.csv
```