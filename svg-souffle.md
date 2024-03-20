Typically when you want to make a nice styled map, the route is GIS FILES -> QGIS -> Illustrator, where QGIS is used to project and export the shapefiles of the world into ready-to-edit SVG's. Turns out, Mapshaper can do this too!

```
Caveat: the actual styling is pretty limited, and 
you have to format the command and input data in a 
very particular way for it to work. That's what this 
doc should help with.
```

**Step 1** - Preparing the data

There's two ways you could go about this. One would be to, for each of your data layers, run them individually through mapshaper and ending up with a pile of separate svg files. This step will allow us to instead export everything in the same file, which imo is much prefered.

We're going to make a command that first processes each data layer and assigns it an attribute, then finally merges those all together into a topojson.

```
  mapshaper sections-simp/$$s.json \
    -each 'TYPE="O"' \
    -o overlays/section-$$s/$$s.shp; \
```