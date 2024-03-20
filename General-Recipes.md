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

**Fix no-negative longitude geotiffs**

```
gdalwarp [INPUT] [OUTPUT] -s_srs '+proj=longlat +datum=WGS84 +lon_warp=180' -t_srs '+proj=longlat +datum=WGS84' 
```


# ImageMagick

**Brighten Exposure**

```convert [INPUT] -a 20 [OUTPUT]```

**Montage Images**

`montage -geometry [WIDTH]x[HEIGHT] -tile [ROWS]x[COLS] -alpha background -bordercolor [COLOR] -border [SIZE] [INPUTS] [OUTPUT]`

Ex.

```
montage \
  -geometry 500x500 \
  -tile 23x16 \
  -alpha background \
  -bordercolor white \
  -border 5 \
  $(SQUAREDIMGS) out.png
```

**Square images**

```convert [INPUT] -flatten -gravity center -crop 1:1 +repage [OUTPUT]```

**Resize images**

```convert [INPUT] -resize [WIDTH]x[HEIGHT] [OUTPUT]```


# Video

**Folder of images to mp4**

`ffmpeg -r [FRAME SPEED] -f image2 -s [EXPORT SIZE] -pattern_type glob -i "[FOLDER OF IMAGES]" -vcodec libx264 -crf 25  -pix_fmt yuv420p [OUTPUT]`


Ex.

`ffmpeg -r 20 -f image2 -s 1060x880 -pattern_type glob -i "2020_output_fin/*.png" -vcodec libx264 -crf 25  -pix_fmt yuv420p 2020.mp4`

# Blender

Blender renders from the safety of your terminal!

```
BLEND=/Applications/Blender.app/Contents/MacOS/Blender

blender:
	$(BLEND) \
		-b blends/$(FILE).blend \
		-o ./renders/scene_$(FILE)_ \
		-F PNG -f $(FILE);

blenders:
	mkdir -p renders
	for b in $(SECTIONS); do \
		$(BLEND) \
		-b blends/$$b.blend \
		-o ./renders/scene_$$b_ \
		-F PNG -f $$b; \
	done
```