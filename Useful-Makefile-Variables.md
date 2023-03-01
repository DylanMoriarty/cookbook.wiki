## Get list of all files in a folder

```FILES=$(basename $(notdir $(wildcard FOLDER/*)))```

Useful for running a command over each file in a folder, like so:

```
for f in $(FILES); do \
  mapshaper -info FOLDER/$$f.shp
done;
```

To break it down, ```wildcard``` allow us to use * to get each filename in the folder. It does, however, copy the whole path - so in this case that'd be FOLDER/FILE1.shp, FOLDER/FILE2.shp, and so on.

```notdir``` removes the folder name from the list. Carrying on the previous example, our list now reads FILE1.shp, FILE2.shp, etc.

```basename``` removes the file extension from our list. Leaving us with: FILE1, FILE2, and beyond.

Dropping the directory and file extension can be very helpful for files you're doing multiple processes too. Let's say you need to clip and then colorize a series of geotiff. By removing the directory and extension, you can use the same list for each step of the process, even if each step outputs to different folders.

```
for f in $(FILES); do \
  gdalwarp -of GTiff -cutline crop.shp -crop_to_cutline FOLDER/$$f.tif  -overwrite CLIPPED/$$f.tif; \
  gdaldem color-relief CLIPPED/$$f.tif color.txt COLORIZED/$$f.tif; \
done;
```

This lets you check exactly what the output looks like for each step, and most importantly *doesn't overwrite your source data*.

## Date
Create a string variable based on the current date & time.

```DATE= `date +'%y-%m-%d--%H-%M'` ```

The above will return ```21-08-17--10-31```. You could also do:

 ```DATE= `date +'%y%m%d'` ```

Which returns `210817`, or

```DATE= `date +'%m%d_%H'` ```

which returns `0817_10`.

It's pretty forgiving, thankfully.


## Colors
Color the shell response from ```echo``` commands.

**Variable**

```RED='\033[0;31m'```

**In use**

``` echo "${RED}oh no red error${NC}\n"; \ ```

The ${NC}\n bit is necessary to exit the coloring. Without it, everything your shell spits out will remain that color.

Additional colors: https://gist.github.com/vratiu/9780109


## Animations

**gif to mp4**. Scaling is necessary on the off chance your gif doesn't have an even width.

```
ffmpeg -i [INPUT.gif] -movflags faststart -pix_fmt yuv420p -vf "scale=trunc(iw/2)*2:trunc(ih/2)*2" [OUTPUT].mp4
```

Change video speed, via replacing SPEED below with a number. Greater than 1 slows it down, decimals less than 1 (0.5 for example) quicken it.

```
ffmpeg -i video.mp4 -filter_complex "[0:v]setpts=SPEED*PTS[v]" -map "[v]" output.mp4
```
