

Interfacing MCFOST
------------------
```
Pre-processor flags: -DWIND -DSINK_RADIATION -DDUST_NUCLEATION -DMCFOST -DINJECT_PARTICLES -DLIVE_ANALYSIS

Install ds9 for visualization

mcfost -get_para
mv ref4.1.para wind.para

edit parameter card
```

MCFOST postprocessing
---------------------


The main parameters for the post-processing of the Phantom dumps are

**MAPS**

```
Defines the number of grid points in the plnae (nx,ny), the inclinations and the azimuth

  301 301 50.            grid (nx,ny), size [AU]
  0.  90.  2  F          imin, imax, n_incl, centered ?
  0    324.   10         az_min, az_max, n_az angles
```

**Symetries**

```
 Should be put to false when using Phantom dumps
```

**Grain properties**

```
 one should use the correct extinction coefficients from the list of files in $MCFOST_INSTALL/utils/Dust/
 For amorphous carbon, one should use : **ac_opct.dat**
```

**Grid geometry and size, Disk physics, Density structure Star Properties**

```
 no use with Phantom dumps
```

**Star properties**
```
overwritten, taken from dump header by Phantom

```

Luminosity curves
-----------------

```
 import pymcfost
 test = pymcfost.Image("data_1.6/")
 plt.plot(np.sum(test.image[0,:,1,:,:],axis=(1,2)))
```