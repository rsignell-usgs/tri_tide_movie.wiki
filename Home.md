This program plots predicted tidal vectors based on harmonic constituents from a triangular mesh model. Here's an example:![](https://raw.githubusercontent.com/rsignell-usgs/tri_tide_movie/master/images/woods_hole0009.png)

To run this program install:
* Matlab toolbox [tri_tide_movie](https://github.com/rsignell-usgs/tri_tide_movie/archive/master.zip)
* Matlab toolbox [t_tide v1.3beta](http://www.eos.ubc.ca/~rich/t_tide/t_tide_v1.3beta.zip)
* Matlab toolbox [RPSstuff](https://github.com/rsignell-usgs/RPSstuff/archive/master.zip)
* NetCDF file with tidal harmonics [ADCIRC VDATUM Gulf of Maine](
http://geoport.whoi.edu/thredds/fileServer/usgs/vault0/models/tides/vdatum_gulf_of_maine/adcirc54_38_orig.nc)

Then just edit your local copy of https://github.com/rsignell-usgs/tri_tide_movie/blob/master/tri_tide_movie.m, `<tri_tide_movie>/tri_tide_movie.m` to specify the location of the netcdf file, your start/stop time, region of interest, and other parameters. 

I've had lots of problems with Matlab's VideoWriter, so that code is commented out in favor of my simpler `anim_write` function which simply writes `png` images of each frame to a specified directory and then uses `videomach` (commercial windows software) to convert these images to the `FLC` animation format.  If you don't have `videomach`, the `anim_make` function at the end will fail, but you will still have the images of each frame. 