# Quickstart

## Installation
Prepare the conda environment:

```bash
conda activate downscale_dev
conda install -c conda-forge rasterio  
conda install -c conda-forge elevation
pip install topo-descriptors
```

## Download SRTM 90m
We use package [elevation](http://elevation.bopen.eu/en/stable/index.html) for easy access to global terrain digital elevation models, for example SRTM 30m DEM and SRTM 90m DEM.  
Here, we download SRTM 90m and clip it around Switzerland with bounding box [6.02260949059, 45.7769477403, 10.4427014502, 47.8308275417] 

```bash
eio --product SRTM3 clip -o Switzerland-90m-DEM.tif --bounds 6.00 45.76 10.45 47.84
```

For the COMSO-1 domain, the bounding box is [-0.672729 42.1354 17.5385 50.39].

## Python
In python we can use [xarray](http://xarray.pydata.org/en/stable/) and [rasterio](https://rasterio.readthedocs.io/en/latest/) to import the DEM.

```python
import xarray as xr

dem = xr.open_rasterio("Switzerland-90m-DEM.tif")
dem = dem.isel(band=0, drop=True)
dem.plot()
```
![](https://github.com/OpheliaMiralles/WindDownscaling_EPFL_UNIBE/blob/master/docs/figures/switzerland_dem_90.png)

Next, we can use the MeteoSwiss package [topo-descriptors](https://github.com/MeteoSwiss/topo-descriptors) to calculate topographical descriptors. 