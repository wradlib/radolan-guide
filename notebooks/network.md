---
jupytext:
  formats: md:myst
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  name: python3
  display_name: Python 3
title: Network
subtitle: The German weather radar network and its contribution to RADOLAN products.
---

# Network

In this chapter the RW-product is shown in WGS84 and the RADOLAN {ref}`Polar Stereographic Projection <grid-projection>`. All radars which are used for the compositing process are extracted from the metadata and plotted with their respective maximum range rings and location information.

```{code-cell} python
import certifi
import datetime
import glob
import io
import os
import shutil
import urllib3
import warnings

warnings.filterwarnings("ignore")

import matplotlib as mpl
import matplotlib.pyplot as plt
import numpy as np
import pyproj
import wradlib as wrl
import xarray as xr
import xradar as xd
```

```{note}
This will download the latest RW product from opendata.dwd.de server!
```

```{code-cell} python
f = "raa01-rw_10000-latest-dwd---bin.hdf5"
opendata_url1 = f"https://opendata.dwd.de/weather/radar/radolan/rw/"

http = urllib3.PoolManager(cert_reqs="CERT_REQUIRED", ca_certs=certifi.where())
with http.request(
    "GET", os.path.join(opendata_url1, f), preload_content=False
) as r, open(f, "wb") as out:
    shutil.copyfileobj(r, out)
```

```{code-cell} python
rw_ds = xr.open_dataset(f, engine="radolan")
```

```{code-cell} python
display(rw_ds)
```

```{code-cell} python
# print the available attributes
print("RW DS Attributes:", rw_ds.attrs)
print("RW DS Attributes:", rw_ds.ACRR.attrs)
```

```{code-cell} python
# create wgs84 projection object
proj_wgs = pyproj.CRS.from_epsg(4326)
proj_stereo = xd.georeference.get_crs(rw_ds)
y2d, x2d = xr.broadcast(rw_ds["y"], rw_ds["x"])
rw_ds2 = rw_ds.assign_coords(x=x2d, y=y2d)
rw_ds2 = rw_ds2.wrl.georef.reproject(trg=proj_wgs, coords=dict(x="x", y="y"))
rw_ds2.x.attrs = xd.model.get_longitude_attrs()
rw_ds2.y.attrs = xd.model.get_longitude_attrs()
```

```{code-cell} python
radars = dict(
    deasb=dict(name="ASR Borkum", lat=53.564011, lon=6.748292, alt=36.0),
    deboo=dict(name="Boostedt", lat=54.00438, lon=10.04687, alt=124.56),
    dedrs=dict(name="Dresden", lat=51.12465, lon=13.76865, alt=263.36),
    deeis=dict(name="Eisberg", lat=49.54066, lon=12.40278, alt=798.79),
    deemd=dict(name="Emden", lat=53.33872, lon=7.02377, alt=58.0),
    deess=dict(name="Essen", lat=51.40563, lon=6.96712, alt=185.1),
    defbg=dict(name="Feldberg", lat=47.87361, lon=8.00361, alt=1516.1),
    defld=dict(name="Flechtdorf", lat=51.31120, lon=8.802, alt=627.88),
    dehnr=dict(name="Hannover", lat=52.46008, lon=9.69452, alt=97.66),
    deneu=dict(name="Neuhaus", lat=50.50012, lon=11.13504, alt=878.04),
    denhb=dict(name="Neuheilenbach", lat=50.10965, lon=6.54853, alt=585.84),
    deoft=dict(name="Offenthal", lat=49.9847, lon=8.71293, alt=245.8),
    depro=dict(name="Prötzel", lat=52.64867, lon=13.85821, alt=193.92),
    demem=dict(name="Memmingen", lat=48.04214, lon=10.21924, alt=724.4),
    deros=dict(name="Rostock", lat=54.17566, lon=12.05808, alt=37.0),
    deisn=dict(name="Isen", lat=48.17470, lon=12.10177, alt=677.77),
    detur=dict(name="Türkheim", lat=48.58528, lon=9.78278, alt=767.62),
    deumd=dict(name="Ummendorf", lat=52.16009, lon=11.17609, alt=183.0),
)
```

```{code-cell} python
def plot_radar(radar, ax, proj):
    site = (radar["lon"], radar["lat"], radar["alt"])
    
    # range array 150 km
    r = np.arange(1, 151) * 1000
    # azimuth array 1 degree spacing
    az = np.linspace(0, 360, 361)[0:-1]

    # build polygons for maxrange rangering
    polygons = wrl.georef.spherical_to_polyvert(r, az, 0, site, crs=proj)
    polygons = polygons[..., 0:2]
    polygons.shape = (len(az), len(r), 5, 2)
    polygons = polygons[:, -1, :, :]

    x_loc, y_loc = wrl.georef.reproject(
        site[0], site[1], src_crs=proj_wgs, trg_crs=proj
    )

    # create PolyCollections and add to respective axes
    polycoll = mpl.collections.PolyCollection(
        polygons, closed=True, edgecolors="r", facecolors="r"
    )
    ax.add_collection(polycoll, autolim=True)

    # plot radar location and information text
    ax.plot(x_loc, y_loc, "r+")
    ax.text(x_loc, y_loc, radar["name"], color="r")
```

```{code-cell} python
fig1 = plt.figure(figsize=(12, 10))
ax1 = fig1.add_subplot(111)
pm = rw_ds2.ACRR.plot()
start = "T".join([rw_ds2.ACRR.attrs["startdate"], rw_ds2.ACRR.attrs["starttime"]])
stop = "T".join([rw_ds2.ACRR.attrs["enddate"], rw_ds2.ACRR.attrs["endtime"]])
plt.title(
    "RADOLAN RW Product \n"
    + f"{start} - {stop}" 
    + "\n WGS84"
)
plt.grid(color="r")
for radar_id in rw_ds2.attrs["radarlocations"].split(","):
    # get radar coords etc from dict
    radar_id = radar_id.strip("'")
    if radar_id == "mhp":
        continue
    radar = radars[radar_id]
    plot_radar(radar, ax1, proj_wgs)
```

```{code-cell} python
fig2 = plt.figure(figsize=(12, 10))
ax2 = fig2.add_subplot(111)
pm = rw_ds.ACRR.plot()
start = "T".join([rw_ds.ACRR.attrs["startdate"], rw_ds.ACRR.attrs["starttime"]])
stop = "T".join([rw_ds.ACRR.attrs["enddate"], rw_ds.ACRR.attrs["endtime"]])
plt.title(
    "RADOLAN RW Product \n"
    + f"{start} - {stop}" 
    + "\n Polar Stereographic Projection"
)
plt.grid(color="r")
for radar_id in rw_ds.attrs["radarlocations"].split(","):
    # get radar coords etc from dict
    radar_id = radar_id.strip("'")
    if radar_id == "mhp":
        continue
    radar = radars[radar_id]
    plot_radar(radar, ax2, proj_stereo)
```
