# Vector Carto Commands

**Point CSV to shp**

```
mapshaper input.csv -points x=[LAT FIELD] y=[LON FIELD] -o format=shapefile [OUTPUT]
```

Ex.

```
mapshaper data/2020-data.csv \
  -points \
  x=LON \
  y=LAT \
  -o format=shapefile data/container-locations/2020-data.shp
```

# Raster Carto Commands

**Cropping a raster by a shapefile**

```
gdalwarp -of GTiff -cutline [INPUT SHP] -crop_to_cutline [INPUT RASTER] [OUTPUT RASTER]
```

Ex.

```
gdalwarp \
  -of GTiff \
  -cutline coastline-japan/coastline-japan-proj.shp \
  -crop_to_cutline \
  mosiac-proj.tif \
  mosiac-cropped.tif; \
```

**Create TFW of Geotiff (for preserving projection data)**

```
gdalwarp -co "TFW=YES" [OUTPUT] [INPUT]
```

Ex.

```
gdalwarp -co "TFW=YES" blender/dem-clip.tif blender/dem-proj.tif
```



# ImageMagick


# Video

**Folder of images to mp4**

`ffmpeg -r [FRAME SPEED] -f image2 -s [EXPORT SIZE] -pattern_type glob -i "[FOLDER OF IMAGES]" -vcodec libx264 -crf 25  -pix_fmt yuv420p [OUTPUT]`


Ex.

`ffmpeg -r 20 -f image2 -s 1060x880 -pattern_type glob -i "2020_output_fin/*.png" -vcodec libx264 -crf 25  -pix_fmt yuv420p 2020.mp4`

