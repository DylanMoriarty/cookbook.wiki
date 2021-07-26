## Google Earth Wha?

- Syntax
- Explain Geotiffs – how to open, bands, max/min
- Finding which data to use
- Image vs image collections
- How to get it to preview in GEE
- How to export it to your drive folder
- How to open / style in QGIS
- Quick note on GDAL and CLI operations


## Sentinel-2 Fetcher

```
var s2 = ee.ImageCollection('COPERNICUS/S2');

function maskS2clouds(image) {
  var qa = image.select('QA60');
  var cloudBitMask = ee.Number(2).pow(10).int();
  var cirrusBitMask = ee.Number(2).pow(11).int();
  var mask = qa.bitwiseAnd(cloudBitMask).eq(0).and(
             qa.bitwiseAnd(cirrusBitMask).eq(0));
  return image.updateMask(mask).divide(10000);
}

var composite = s2.filterDate('2016-01-01', '2020-12-31')
                  // Pre-filter to get less cloudy granules.
                  .filter(ee.Filter.lt('CLOUDY_PIXEL_PERCENTAGE', 30))
                  .map(maskS2clouds)
                  .median();

Map.setCenter(35.1678707,20, 5); //nile
Map.addLayer(composite, {bands: ['B3', 'B2', 'B1'], min: 0, max: 0.3});

var visualizedImage = composite.visualize({bands: ['B3', 'B2', 'B1'], min: 0, max: 0.3});
Export.image.toDrive({
  image: visualizedImage,
  crs: "EPSG:4326",
  scale: 10,
  maxPixels: 100000000000
});
```


## Forestry Layer

```
var image = ee.Image('WCMC/biomass_carbon_density/v1_0/2010');

Map.addLayer(ee.Image(1), {min: 0, max: 1}, 'base_map');
Map.addLayer(
    image, {
      min: 1,
      max: 180,
      palette: ['d9f0a3', 'addd8e', '78c679', '41ab5d', '238443', '005a32']
    },
    'carbon_tonnes_per_ha');

var settings = {
  min: 1,
  max: 180,
  palette: ['d9f0a3', 'addd8e', '78c679', '41ab5d', '238443', '005a32'],
  bands: 'carbon_tonnes_per_ha'
}

var visualizedImage = image.visualize(settings).toInt16()

Export.image.toDrive({
  image: visualizedImage,
  crs: "EPSG:4326",
  scale: 300
});
```

## SRTM

```
var roi = ee.Geometry.Rectangle([-112.75389696854711, 46.777799752465612, -114.379778628121358, 47.661426540376347]);
Map.setCenter(-113.45478,47.22, 10.35);

var dataset = ee.Image('USGS/SRTMGL1_003');

var dem = {
  bands: ["elevation"]
}

Map.addLayer(dataset, dem)
var visualizedImage = dataset.visualize(dem).toInt16();



Export.image.toDrive({
  image: visualizedImage,
  crs: "EPSG:4326",
  scale: 30,
  region: roi
});
```





## NAIP 

```
var roi = ee.Geometry.Rectangle([-112.08042464609528, 46.299746707562242, -114.87222712342418, 47.767424706558337]);

var dataset = ee.ImageCollection('USDA/NAIP/DOQQ')
                  .filter(ee.Filter.date('2011-01-01', '2021-7-01'))
                  .median()

var trueColor = dataset.select(['R', 'G', 'B']);
var trueColorVis = {
  min: 0.0,
  max: 255.0,
  bands: ['R', 'G', 'B']
};

Map.setCenter(-113.45478,47.22, 10.35);
Map.addLayer(trueColor, trueColorVis, 'True Color');

print(trueColor)

var visualizedImage = dataset.visualize(trueColorVis);

Export.image.toDrive({
  image: visualizedImage,
  crs: "EPSG:4326",
  scale: 100,
  region: roi
});
```