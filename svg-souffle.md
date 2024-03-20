Typically when you want to make a nice styled map, the route is GIS FILES -> QGIS -> Illustrator, where QGIS is used to project and export the shapefiles of the world into ready-to-edit SVG's. Turns out, Mapshaper can do this too!

```
Caveat: the actual styling is pretty limited, and 
you have to format the command and input data in a 
very particular way for it to work. That's what this 
doc should help with.
```

**Use Cases**

- Processing multiple 'chunks' of a map based on a larger dataset. For example, the Washington Post's Eclipse piece, where the map was made out of one large collection of North American datasets split into eight chunks that all had to processed the same way.
- Programmatically export a fully styled* map. This tutorial only shows how to get an svg that has the layers individually colored for pulling apart in Illustrator, but you can go pretty ham on how the exported svg gets styled. [Full documentation here](https://github.com/mbloch/mapshaper/blob/master/REFERENCE.md#-style).

**Step 1** - Preparing the data

There's two ways you could go about this. One would be to, for each of your data layers, run them individually through mapshaper and ending up with a pile of separate svg files. This step will allow us to instead export everything in the same file, which imo is much prefered.

We're going to make a command that first processes each data layer and assigns it an attribute, then finally merges those all together into a topojson.

```
processData:
  mapshaper raw-data/outline.json \
    -each 'TYPE="O"' \
    -filter-field TYPE \
    -o processed-data/outline.json; \
  mapshaper raw-data/urban-areas.json \
    -dissolve2
    -each 'TYPE="U"' \
    -o processed-data/urban-areas.json; \
  mapshaper raw-data/fed-land.json \
    -filter 'FEATURE1 == "Indian Reservation"' \
    -each 'TYPE="N"' \
    -filter-fields TYPE \
    -o processed-data/fed-land.json; \
```

First bit we need to do is clean our data and most importantly give each an attribute that's shared between them. Included above are some examples of other processing you could do too, but making sure each layer has a TYPE we can reference later is key. Each TYPE _must_ be unique.

**Step 2** - Merge our data

```
  mapshaper \
    processed-data/outline.json \
    processed-data/urban-areas.json \
    processed-data/fed-land.json \
    combine-files \
    rename-layers outline,urban,native \
    -proj "+proj=aea +lat_0=40 +lon_0=-96 +lat_1=20 +lat_2=60 +x_0=0 +y_0=0 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs" \
    -o processed-data/merged.json \
    format=topojson;
```

Next, we're going to take advantage of topojson's ability to include multiple datasets in one file. We can also assign the desired projection at this stage. Worth noting that when we do the 'rename-layers' function of mapshaper, it just goes in order of the inputs. This isn't a crucial bit, but correctly naming your layers will help debugging if you run into errors in the following step.

**Step 3** - Export as an SVG

```
  mapshaper \
    processed-data/merged.json \
      -style stroke='#000000' stroke-width=1 where='TYPE=="O"' \
      -style fill='#bceb9a' where='TYPE=="U"' \
      -style fill='#dddddd' where='TYPE=="N"' \
      -o output.svg target=outline,urban,native; \
```

Finally we get to the svg-makin'-bit. While powerful, Mapshaper is a little tricky to get to correctly export multiple datalayers. By default it will just apply the same style definitions to _everything_ in the input, so I've found the easiest way to get it to correctly separate roads from the urban areas is to filter the style query. This is why we made sure in step one that each feature has the same attribute that we can now filter by.

The resulting SVG should be good to pull into Illustrator, with each layer selectable, all without opening a GIS app!