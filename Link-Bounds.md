Now lets look at more complicated example.  In this case, we are interested in determining the upper bounds on winter flows in the Calvin system.   If in the examples below, you are having trouble following the _projections_ or some of the _jq_ queries, then take a look at the [Node Location](Getting-all-Node-Locations) example, which walks through these in a bit more detail.

## Determining link types

Lets, first see what kind of bounds we have on our links.  All links are of type _Diversion_ in the system.  We need to get the identification info, and the bounds info.

```{bash}
q_url=http://cwn.casil.ucdavis.edu/mqe/query;
proj='{"_id":0,"properties.prmname":1,"properties.type":1,"geometry.coordinates":1,"properties.origin":1,"properties.terminus":1,"properties.bounds":1}';
filt='[{"properties.type":"Diversion"}]';
q="$q_url filters==$filt projection==$proj"; 
http $q | jq -r '.items[].properties | [.origin,.terminus,.bounds[].type] | @csv'
```

This shows the first ten records. 

```{text}
"A101","HU101","NOB"
"A102","HU102","NOB"
"A103A","HSURC303","EQT"
"A103A","HU103A","NOB"
"A103B","HU103B","NOB"
"A104","HU104","NOB"
"A202","HSURC26","NOB"
"A202","HU202","NOB"
"A203","HU203","NOB"
"A204","HU204","NOB"
```

Lets, modify this a bit to see all the possible bound types:

```{bash}
http $q stop==3000 | jq -r '.items[].properties.bounds[].type' | sort -u
```

This selects all the possible types. 

```{text}
EQT
LBC
LBM
LBT
NOB
UBC
UBM
UBT
```

We are interested in _UBC_ = Upper Bound Constant, _UBM_ = Upper Bound Monthy, and _UBT_ = Upper Bound Time Varying.  However, we want to include all links, so we know where there are unbounded ones as well.
So, let's just add another column to our input.  Here we use an if-then statement to choose what to print as our upper bound for the diversion.

```{bash}
http $q stop==3000 | jq -r '.items[].properties | [.origin,.terminus,.bounds[].type,if .bounds[].type=="UBC" then .bounds[].bound elif .bounds[].type=="UBM" then .bounds[].bound[2][1] else -1 end] | @csv'
``` 

This gives us the origin, terminus, type and bound (using FEB for monthly flows) for every link.  It shows a -1 for unbounded links:

```{text}
...
"C116","C120","NOB",-1
"C11","HSU102C11","UBC",1.03
"C11","HSU103BC11","UBC",71.4
"C120","HAROW","UBC",15
"C120","SR-LA","UBM",42.966
...
```

However, this isn't great, we only have one month, FEB, and we don't include our upper bound time series.  We could continue down this path, but let's try something a bit different.

## Using NODE.JS

This is starting to get complicated using just JQ.  The problem is that we want to calculate winter flow. 
Let's show how you could do this with Node.JS, a javascript language for your machine, not your browser.  

```{js}
#!/usr/bin/env node
"use strict";
let inJ=[];
process.stdin.setEncoding('utf8');

process.stdin.on('readable', function() {
  var chunk = process.stdin.read();
  if (chunk !== null) { inJ.push(chunk); }
});

process.stdin.on('end', function() {
  let items=JSON.parse(inJ.join(''));
  let up=[];

  for (let i=0;i<items.length;i++) {
    let item=items[i];
    let p=item.properties;
    for (let b=0;b<p.bounds.length;b++) {
      let bound=p.bounds[b];
      switch(bound.type) {
        case('UBC'):
          up.push([p.origin,p.terminus,bound.type,bound.bound,bound.bound,bound.bound]);
          break;
        case('UBM'):
          up.push([p.origin,p.terminus,bound.type,
              bound.bound[1][1],bound.bound[2][1],bound.bound[3][1]]);
        break;
        case('UBT'):
        case('EQT'):
          let m_tot=[0,0,0,0,0,0,0,0,0,0,0,0,0];
          let m_cnt=[0,0,0,0,0,0,0,0,0,0,0,0,0];
        // Loop through time-series average months for 2000s
        for (var t=0;t<bound.bound.length;t++) {
          let ts=bound.bound[t];
          let tsd=new Date(ts[0]);
          if (tsd.getFullYear() >= 2000) {
            let m_cur=tsd.getMonth()+1;
            m_tot[m_cur]+=ts[1];
            m_cnt[m_cur]++;
          }
        }
        up.push([p.origin,p.terminus,
            bound.type,m_tot[1],m_tot[2]/m_cnt[2],m_tot[3]/m_cnt[3]]);
        break;
        case('NOB'):
          up.push([p.origin,p.terminus,bound.type,1e6,1e6,1e6]);
          break;
        default:
      }
    }
  }
    process.stdout.write(['origin','terminus','type','JAN','FEB','MAR'].join(',')+"\n");
    for (let i=0;i<up.length;i++) {
      process.stdout.write(up[i].join(',')+"\n");
    }
});
```

```{bash}
http $q stop==3000 | ./getWinter.js > winter_bounds.csv
```

We now have a table with the origin, terminus, and upper bounds for months Jan, Feb, and Mar.  This example can be found in this [Example Spreadsheet](https://docs.google.com/spreadsheets/d/1C2vqVCc4PMYp3tM9exgzVK_5RDd-H6ukULR5r1hBpsw/edit?usp=sharing).