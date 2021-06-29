This guide shows how to pull real-time live data from NOAA for mapping weather phenomena.

We're going to use RTMA, or Real-Time Mesoscale Analysis. The resolution of this data is 2.5km, and focused on the contiguous U.S.

You can view the general page for [RTMA here](https://www.nco.ncep.noaa.gov/pmb/products/rtma/), which also includes links to Hawaii, Alaska, and Puerto Rico. You can also find this dataset via [Google Earth Engine](https://developers.google.com/earth-engine/datasets/catalog/NOAA_NWS_RTMA#description).

### Step-by-step guide

1. First go to this FTP website: [https://nomads.ncep.noaa.gov/pub/data/nccf/com/rtma/prod/](https://nomads.ncep.noaa.gov/pub/data/nccf/com/rtma/prod/)

2. Look for the folders that start with: `rtma2p5_ru.2021XXYY`. The XX will be month, YY day, and you should see the past 10 days here. For the day's data you're after, click into its corresponding folder.

3. _More mystery files!_ The ones you'll be interested in here are gonna be: `rtma2p5.tXXz.2dvaranl_ndfd.grb2_wexp`. In this case, the XX corresponds to the hour **IN GMT**. You can subtract four hours from that to get the ET time.

4. Good news – QGIS can open up this monstrosity. Kick it into QGIS. 

