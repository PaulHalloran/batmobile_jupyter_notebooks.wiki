Reading shapely files:

import matplotlib.pyplot as plt
import geopandas
from cartopy import crs as ccrs

file = '/data/BatCaveNAS/ph290/tmp/atlantic/iho.shp'
#from http://www.marineregions.org/gazetteer.php?p=details&id=1902
df = geopandas.read_file(file)
# Add a column we'll use later
df

df.plot()