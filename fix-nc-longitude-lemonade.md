Sometimes when downloading weather data, you'll end up with a geotiff where the longitude values for -180 to 0 has been shifted from 180 to 360.

<img width="766" alt="Screen Shot 2021-08-10 at 7 53 54 PM" src="https://user-images.githubusercontent.com/9341928/128953438-a2650ab0-cdbb-4e86-a22c-58de0fd5c52b.png">

Here's a few ways to handle this.

### Tried & true

1. Bring the Geotiff into QGIS and save it with a WGS84 projection.

2. Use ```gdal_translate``` to *force* this file to bounds of -180/180 using the following command:

    ```gdal_translate -of GTIFF -a_srs '+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs' -a_ullr -180 90 180 -90 [INPUT.tif] [output.tif]```

3. This file is now within the correct bounds, but the half the image had been correct. We need to swap out the left and right sides of the image. We can do this in Photoshop. First though, we need to preserve the projection info. Any GeoTIFF brought into Photoshop will lose it's info, but we can save it in a TFW file.

    ```gdalwarp -co "TFW=YES" [INPUT.tif] [OUTPUT.tif]```

    Note- this is written correctly. This will spit out two files, OUTPUT.tif and OUTPUT.tfw.

4. Open it up in Photoshop, cut the left half of the image, shift the right side over the left, paste the left half back in on the now right side, and save it with the *same name* as the TFW file.

    <img width="1025" alt="Screen Shot 2021-08-10 at 8 22 05 PM" src="https://user-images.githubusercontent.com/9341928/128955752-2e38e503-4649-4826-99fe-dcd84df35991.png">
    <img width="1022" alt="Screen Shot 2021-08-10 at 8 22 11 PM" src="https://user-images.githubusercontent.com/9341928/128955755-97293d28-8fea-46d4-800c-33ed584f0fe5.png">
    <img width="1026" alt="Screen Shot 2021-08-10 at 8 22 25 PM" src="https://user-images.githubusercontent.com/9341928/128955767-c094410d-f42a-49e4-91b5-1bdd322453f2.png">


5. Open this up that saved TIF in QGIS, and click the little ? next to the layer name. Choose WGS84, and it should match up.