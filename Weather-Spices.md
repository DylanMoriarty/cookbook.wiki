## Sources

### Goddard Earth Observing System – Forward Processing (GEOS-FP)

**Use case**: Near-real-time values of global temperature or wind data at the country level. Data provided in GMT.

**Details**

> "GEOS FP ("forward processing") is the current operational met data product from NASA/GMAO. GEOS-FP has finer native horizontal resolution (0.25° lat x 0.3125° lon) and temporal resolution (hourly data and 3-hourly data) than older GMAO met products such as GEOS-5.2.0, the MERRA reanalysis, and GEOS-4."

[Read more about this dataset here](http://wiki.seas.harvard.edu/geos-chem/index.php/GEOS-FP)

**File type**: nc4

**Datasets**:

| Dataset      | Units | Subdataset |
| ----------- | ----------- | ----- |
| Surface air temperature | K | "FILE.nc4":TLML |
| Surface wind speed | m/s | "FILE.nc4":SPEEDLML |
| Surface humidity | kg | "FILE.nc4":QLML |
| Surface pressure | [hPa](https://www.metoffice.gov.uk/weather/learn-about/weather/how-weather-works/high-and-low-pressure#:~:text=Pressure%20is%20measured%20in%20hectoPascals,on%20the%20area%20around%20it.) | "FILE.nc4":PS |

[Field details](https://wiki.seas.harvard.edu/geos-chem/index.php/List_of_GEOS-FP_met_fields) 

**Resolution**: 4 pixels per latitude. (0.25° lat x 0.3125° lon)

**Frequency**: Hourly

**Updates**: Every six hours, updates with the latest six hours worth of data.

**Delay**: 

**FTP portal**: [https://portal.nccs.nasa.gov/datashare/gmao/geos-fp/das/](https://portal.nccs.nasa.gov/datashare/gmao/geos-fp/das/)

------

### Real-Time Mesoscale Analysis (RTMA)

**Use case**: Great resolution, real-time data for the United States only. Updates very close to real time.

**File type**: grb2

**Datasets**: 

| Dataset      | Units | Band | Code |
| ----------- | ----------- | ----- | ---- |
| Temperature | °C | 2 | TMP |
| Wind speed* | m/s | 8 | WIND |
| Wind speed (gust)* | m/s | 9 | GUST |
| Wind direction | deg true | 7 | WDIR |
| Total cloud cover | % | 11 | TCDC |
| Dew point temperature | °C | 3 | DPT |
| Pressure | Pa | 2 | PRES |

*Wind speeds are _sustained_ speeds. Gust are sudden bursts, which can still be useful for hurricane mapping.

**Resolution**: 44 pixels per latitude. (0.023° lat)

**Frequency, Updates, Delay**: Hourly (wow!)

**Note**: Only past 15 days are stored on the FTP site.

**FTP portal**: [https://nomads.ncep.noaa.gov/pub/data/nccf/com/rtma/prod/](https://nomads.ncep.noaa.gov/pub/data/nccf/com/rtma/prod/)

------

### Global Forecast System (GFS)

**Use case**: Near-real-time values of global temperature or wind data at the country level. Data provided in GMT.

**File type**: nc4

**Datasets**: [Details](https://wiki.seas.harvard.edu/geos-chem/index.php/List_of_GEOS-FP_met_fields) 

| Dataset      | Units | Subdataset |
| ----------- | ----------- | ----- |
| Surface air temperature | K | "FILE.nc4":TLML |
| Surface wind speed | m/s | "FILE.nc4":SPEEDLML |
| Surface humidity | kg | "FILE.nc4":QLML |
| Surface pressure | [hPa](https://www.metoffice.gov.uk/weather/learn-about/weather/how-weather-works/high-and-low-pressure#:~:text=Pressure%20is%20measured%20in%20hectoPascals,on%20the%20area%20around%20it.) | "FILE.nc4":PS |

**Resolution**: 4 pixels per latitude. (0.25° lat x 0.3125° lon)

**Frequency**: Hourly

**Updates**: Every six hours, updates with the latest six hours worth of data.

**Delay**: 

**FTP portal**: [https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/](https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/)




