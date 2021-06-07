# Predictors
## Dynamical variables from ERA5
hourly data on 0.25 degrees (~30 km) grid. Available between 01.01.1979 - today.

### 2D 
see the full list of available variables [HERE](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-single-levels?tab=overview)
* 10m wind (u und v) [m/s]
* 10m wind gust [m/s]
* 100m wind (u, v) [m/s]
* 2m temperature [K] and humidity (Tdew or rel. humidity)
* z500 geopotential height at 500 hpa (over Euro-Atlantic sector) 
* SLP Sea level pressure or PS Surface pressure [hPa]
* --> weather type classification based on SLP and z500: [Link](https://www.meteoschweiz.admin.ch/home/service-und-publikationen/publikationen.subpage.html/de/data/publications/2011/5/weather-type-classification-at-meteoswiss---introduction-of-new-.html)
* Föhn Index (pressure difference between Northern and Southern Switzerland)
* Forecast surface roughness [m]
* surface stress [N m-2 s]
* Surface sensible heat flux [J m-2]
* boundary layer height [m]

### 3D (multiple layers close to the ground, usually on pressure level)
see the full list of available variables [HERE](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-single-levels?tab=overview)
* horizontal (u and v) [m/s] and vertical (w) wind [Pa s-1]
* vertical pot. temperature gradient between two layers ("stability")

## Static variables

### Topographic descriptors
see [python package](https://github.com/MeteoSwiss/topo-descriptors) by MeteoSwiss
* we can either use the COSMO-1 height [m] on a 1km grid or DEM from SRTM on a 90m grid

### Land cover types
There are multiple data sources:
* Global: https://lcviewer.vito.be/
* Europe: https://land.copernicus.eu/pan-european/corine-land-cover/clc2018
* Switzerland: https://www.wsl.ch/de/projekte/corine-schweiz.html

## SwissMetNet stations (observations)
Available between 1979 - today.
Not sure how to use the observations: as predictor or just for validation? 
* 10m wind (u and v) [m/s]
* gust wind (speed) [m/s]

# Predictands
hourly COSMO-1 analysis on a 1km grid. Only available between 01.04.2016 - 29.10.2020.
### dynamical
* 10m wind (u and v) [m/s]
* 10m wind gust (maximum wind speed) [m/s]
* 2m temperature [K]
* 2m rel. humidity [%]
* total precipitation [mm]
* surface pressure [hPa]
* surface roughness
### static
* height of surface topography [m]
* slope angle
* slope aspect